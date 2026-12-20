@[TOC](目录)
# 简介
## R2 对象存储
- R2 是CloudFlare对象存储产品，类似阿里云的OSS。 适用于多种场景，包括但不限于：
	- 图片等文件存储
	- 数据湖（分析和大数据）
	- 用于大批量处理的云存储输出，如机器学习模型工件或数据集
- 初次使用需要激活，建议先注册 [https://www.paypal.com](https://www.paypal.com) 然后绑定支付方式激活。
- 免费套餐支持 A 类操作(包括创建、列出和复制对象以及管理存储桶在内的操作) 100 万次请求 / 每月 ， B 类操作(包括读取对象及其关联元数据以及读取存储桶配置在内的操作) 1000 万次请求 / 每月， 免费存储容量10GB。 出站流量免费。
- 注意：**低频访问存储不享受 10GB 免费额度**

## D1 SQLite 数据库
- D1 SQLite 是CloudFlare提供的无服务数据库产品。供 `Workers` 、 `Pages` 项目使用。兼容SQLite SQL语法，自带容灾恢复能力。时间回溯支持将数据库恢复到保留窗口内任意时间点,免费套餐保留窗口为 7 天，付费套餐最长支持 30 天。
- 免费套餐支持10个库，总存储5G，每个库最多500M。每日最多读取 500 万行。每日最多写入 10 万行。



# R2 对象存储
## 准备
- 创建存储桶
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/9e2b3e0534894787b310f139114f0457.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/2cd8aa97d35044b586fecc054ee59c6d.png)

- 绑定域名

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/0d4402d7747c441d9c60f2525cb6f258.png)

##   核心代码

```js
/**
 * R2 文件管理 Worker
 *
 * 路由：
 *   GET    /                    静态页面（assets 自动命中 public/index.html）
 *   POST   /api/upload          上传文件（multipart/form-data，字段 file）
 *   GET    /api/list            对象列表（?prefix=&cursor=）
 *   GET    /files/*             下载文件（流式返回）
 *   DELETE /api/files?key=xxx   删除文件
 *
 * Token 校验：配置了 UPLOAD_TOKEN（wrangler.jsonc vars 或 secret）时启用，
 * 请求需携带 X-Token 头；未配置则不校验。
 */

/**
 * 通过全局声明合并为 Env 补充可选的 UPLOAD_TOKEN（通过 secret 或 vars 注入时生效）。
 * 写在业务代码里而非 worker-configuration.d.ts，避免被 wrangler types 覆盖。
 */
declare global {
	interface Env {
		UPLOAD_TOKEN?: string;
	}
}

function json(data: unknown, status = 200): Response {
	return new Response(JSON.stringify(data), {
		status,
		headers: { "Content-Type": "application/json" },
	});
}

function checkToken(request: Request, env: Env): Response | null {
	if (!env.UPLOAD_TOKEN) return null;
	if (request.headers.get("X-Token") === env.UPLOAD_TOKEN) return null;
	return json({ error: "token 无效或未提供" }, 401);
}

export default {
	async fetch(request, env, ctx): Promise<Response> {
		const url = new URL(request.url);
		const { pathname } = url;

		// 上传
		if (pathname === "/api/upload" && request.method === "POST") {
			const denied = checkToken(request, env);
			if (denied) return denied;

			const formData = await request.formData();
			const file = formData.get("file");
			if (!(file instanceof File) || file.size === 0) {
				return json({ error: "缺少 file 字段或文件为空" }, 400);
			}

			const key = (formData.get("key") as string) || file.name;
			const object = await env.SAMPLE_BUCKET.put(key, file.stream(), {
				httpMetadata: {
					contentType: file.type || "application/octet-stream",
				},
			});
			if (!object) return json({ error: "写入失败" }, 500);
			return json({ key: object.key, size: object.size });
		}

		// 列表
		if (pathname === "/api/list" && request.method === "GET") {
			const listed = await env.SAMPLE_BUCKET.list({
				prefix: url.searchParams.get("prefix") || undefined,
				cursor: url.searchParams.get("cursor") || undefined,
				limit: 500,
			});
			return json({
				objects: listed.objects.map((o) => ({
					key: o.key,
					size: o.size,
					uploaded: o.uploaded.toISOString(),
					contentType: o.httpMetadata?.contentType ?? null,
				})),
				truncated: listed.truncated,
				cursor: listed.truncated ? listed.cursor : null,
			});
		}

		// 删除
		if (pathname === "/api/files" && request.method === "DELETE") {
			const denied = checkToken(request, env);
			if (denied) return denied;

			const key = url.searchParams.get("key");
			if (!key) return json({ error: "缺少 key 参数" }, 400);
			await env.SAMPLE_BUCKET.delete(key);
			return json({ deleted: key });
		}

		// 下载
		if (pathname.startsWith("/files/") && request.method === "GET") {
			const key = decodeURIComponent(pathname.slice("/files/".length));
			if (!key) return json({ error: "缺少 key" }, 400);

			const object = await env.SAMPLE_BUCKET.get(key);
			if (!object) return json({ error: "文件不存在" }, 404);

			const headers = new Headers();
			object.writeHttpMetadata(headers);
			headers.set("etag", object.httpEtag);
			if (!headers.has("Content-Disposition")) {
				headers.set(
					"Content-Disposition",
					`inline; filename="${encodeURIComponent(key.split("/").pop() || key)}"`,
				);
			}
			return new Response(object.body, { headers });
		}

		// 兜底：交给静态资源（命中 public/index.html 等）
		if (request.method === "GET" || request.method === "HEAD") {
			return env.ASSETS.fetch(request);
		}

		return json({ error: "not found" }, 404);
	},
} satisfies ExportedHandler<Env>;


```


```
<!doctype html>
<html lang="zh-CN">
	<head>
		<meta charset="utf-8" />
		<meta name="viewport" content="width=device-width, initial-scale=1" />
		<title>R2 文件管理</title>
		<style>
			* { box-sizing: border-box; }
			body {
				font-family: system-ui, -apple-system, "Segoe UI", sans-serif;
				max-width: 860px;
				margin: 0 auto;
				padding: 24px 16px;
				color: #1f2328;
				background: #f6f8fa;
			}
			h1 { font-size: 22px; }
			.card {
				background: #fff;
				border: 1px solid #d0d7de;
				border-radius: 8px;
				padding: 16px;
				margin-bottom: 16px;
			}
			#drop {
				border: 2px dashed #b6c2cf;
				border-radius: 8px;
				padding: 28px;
				text-align: center;
				color: #57606a;
				cursor: pointer;
			}
			#drop.over { border-color: #0969da; background: #ddf4ff; }
			input[type="text"], input[type="password"] {
				padding: 6px 10px;
				border: 1px solid #d0d7de;
				border-radius: 6px;
				font-size: 14px;
			}
			#token { width: 220px; }
			button {
				padding: 6px 14px;
				border: 1px solid #d0d7de;
				border-radius: 6px;
				background: #f6f8fa;
				font-size: 14px;
				cursor: pointer;
			}
			button.primary { background: #1f883d; border-color: #1f883d; color: #fff; }
			button.danger { background: #cf222e; border-color: #cf222e; color: #fff; }
			button:disabled { opacity: 0.5; cursor: not-allowed; }
			#status { min-height: 20px; font-size: 14px; margin-top: 10px; white-space: pre-wrap; }
			#status.ok { color: #1a7f37; }
			#status.err { color: #cf222e; }
			table { width: 100%; border-collapse: collapse; font-size: 14px; }
			th, td { text-align: left; padding: 8px 10px; border-bottom: 1px solid #eaeef2; }
			th { color: #57606a; font-weight: 600; }
			td.key { word-break: break-all; max-width: 380px; }
			td.ops { white-space: nowrap; width: 130px; }
			.empty { color: #57606a; padding: 16px 0; text-align: center; }
		</style>
	</head>
	<body>
		<h1>R2 文件管理 <small style="font-size: 13px; color: #57606a">bucket: cloudflare-sample</small></h1>

		<div class="card">
			<div id="drop">
				点击选择文件，或拖拽到这里（可多选）
				<input type="file" id="file" multiple hidden />
			</div>
			<div id="picknames" style="margin-top: 8px; font-size: 13px; color: #57606a"></div>
			<div style="margin-top: 12px; display: flex; gap: 8px; align-items: center; flex-wrap: wrap">
				<input type="password" id="token" placeholder="Token（服务端未配置可留空）" autocomplete="off" />
				<button id="upload" class="primary" disabled>上传</button>
				<button id="refresh">刷新列表</button>
			</div>
			<div id="status"></div>
		</div>

		<div class="card">
			<table>
				<thead>
					<tr><th>Key</th><th>大小</th><th>上传时间</th><th>操作</th></tr>
				</thead>
				<tbody id="rows"></tbody>
			</table>
			<div class="empty" id="empty" hidden>（空）</div>
			<div style="margin-top: 10px" id="more"></div>
		</div>

		<script>
			const $ = (id) => document.getElementById(id);
			const drop = $("drop"), fileInput = $("file"), uploadBtn = $("upload");
			const tokenInput = $("token"), statusEl = $("status"), rows = $("rows");
			let files = [], nextCursor = null;

			tokenInput.value = localStorage.getItem("r2_token") || "";
			tokenInput.addEventListener("change", () => localStorage.setItem("r2_token", tokenInput.value));

			drop.addEventListener("click", () => fileInput.click());
			fileInput.addEventListener("change", () => setFiles(fileInput.files));
			["dragover", "dragenter"].forEach((ev) =>
				drop.addEventListener(ev, (e) => (e.preventDefault(), drop.classList.add("over"))),
			);
			["dragleave", "drop"].forEach((ev) =>
				drop.addEventListener(ev, (e) => (e.preventDefault(), drop.classList.remove("over"))),
			);
			drop.addEventListener("drop", (e) => setFiles(e.dataTransfer.files));

			function setFiles(list) {
				files = [...list];
				$("picknames").textContent = files.length ? "已选：" + files.map((f) => f.name).join("、") : "";
				uploadBtn.disabled = files.length === 0;
			}

			function fmtSize(n) {
				if (n < 1024) return n + " B";
				if (n < 1048576) return (n / 1024).toFixed(1) + " KB";
				return (n / 1048576).toFixed(2) + " MB";
			}

			function say(msg, ok) {
				statusEl.textContent = msg;
				statusEl.className = ok ? "ok" : "err";
			}

			async function req(url, opts = {}) {
				opts.headers = Object.assign({ "X-Token": tokenInput.value.trim() }, opts.headers);
				const res = await fetch(url, opts);
				const data = await res.json().catch(() => ({}));
				if (!res.ok) throw new Error(data.error || res.status + " " + res.statusText);
				return data;
			}

			uploadBtn.addEventListener("click", async () => {
				uploadBtn.disabled = true;
				try {
					for (const f of files) {
						say("上传中：" + f.name + " ...");
						const fd = new FormData();
						fd.append("file", f);
						await req("/api/upload", { method: "POST", body: fd });
					}
					say("上传完成（" + files.length + " 个文件）", true);
					setFiles([]);
					fileInput.value = "";
					load();
				} catch (e) {
					say("上传失败：" + e.message);
				} finally {
					uploadBtn.disabled = files.length === 0;
				}
			});

			async function load(cursor) {
				try {
					const data = await req("/api/list" + (cursor ? "?cursor=" + encodeURIComponent(cursor) : ""));
					if (!cursor) rows.innerHTML = "";
					for (const o of data.objects) {
						const tr = document.createElement("tr");
						tr.innerHTML =
							'<td class="key"></td><td>' + fmtSize(o.size) + "</td><td>" +
							new Date(o.uploaded).toLocaleString() + "</td>" +
							'<td class="ops"><button class="dl">下载</button> <button class="del danger">删除</button></td>';
						tr.querySelector(".key").textContent = o.key;
						tr.querySelector(".dl").onclick = () => (location.href = "/files/" + encodeURIComponent(o.key));
						tr.querySelector(".del").onclick = async () => {
							if (!confirm("删除 " + o.key + " ？")) return;
							try {
								await req("/api/files?key=" + encodeURIComponent(o.key), { method: "DELETE" });
								say("已删除 " + o.key, true);
								load();
							} catch (e) {
								say("删除失败：" + e.message);
							}
						};
						rows.appendChild(tr);
					}
					$("empty").hidden = rows.children.length > 0;
					nextCursor = data.truncated ? data.cursor : null;
					$("more").innerHTML = nextCursor ? '<button id="morebtn">加载更多</button>' : "";
					if (nextCursor) $("morebtn").onclick = () => load(nextCursor);
				} catch (e) {
					say("加载列表失败：" + e.message);
				}
			}

			$("refresh").addEventListener("click", () => load());
			load();
		</script>
	</body>
</html>

```

- wrangler.jsonc
```
"r2_buckets": [
		{
			"binding": "SAMPLE_BUCKET",
			"bucket_name": "cloudflare-sample"
		}
	],
```

##  设置token

- 设置上传token `npx wrangler secret put UPLOAD_TOKEN`


## 部署效果

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/d0c91419d14447e487426ea95fe7b3b2.png)

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/314726cbf9314d3c809237006cd3e1d4.png)








- 可直接用cdn域名预览
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/b0c6bad8b22849feb87e73dfec025483.png)






 


# D1 SQLite 数据库

##  准备
- 创建数据库
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/95517a6cb75e434386be5e2b664a4a52.png)

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/9a0f85b2e46a48c89288585f21f72499.png)


## 核心代码

```
/**
 * D1 用户管理示例：单 Worker 同时提供 /api/users CRUD 与静态页面（assets）。
 *
 * - 本地开发：npm run dev（需先用 schema.sql 初始化本地库 --local）
 * - 类型生成：npm run cf-typegen（变更 bindings 后执行）
 * - ADMIN_TOKEN 通过 wrangler secret put ADMIN_TOKEN 注入；为空时写操作不校验
 */

declare global {
	interface Env {
		ADMIN_TOKEN?: string;
	}
}

interface UserRow {
	id: number;
	name: string;
	account: string;
	email: string;
	password: string;
	create_time: string;
	update_time: string;
}

/** 对外返回的用户结构：剔除 password */
type UserPublic = Omit<UserRow, "password">;

const PBKDF2_ITERATIONS = 100000;

function b64encode(buf: ArrayBuffer): string {
	return btoa(String.fromCharCode(...new Uint8Array(buf)));
}

function b64decode(text: string): Uint8Array {
	const bin = atob(text);
	const bytes = new Uint8Array(bin.length);
	for (let i = 0; i < bin.length; i++) bytes[i] = bin.charCodeAt(i);
	return bytes;
}

/** 用 PBKDF2-SHA256 加随机盐哈希密码，格式：pbkdf2$迭代次数$盐$哈希 */
async function hashPassword(password: string): Promise<string> {
	const salt = crypto.getRandomValues(new Uint8Array(16));
	const key = await crypto.subtle.importKey(
		"raw",
		new TextEncoder().encode(password),
		"PBKDF2",
		false,
		["deriveBits"],
	);
	const bits = await crypto.subtle.deriveBits(
		{ name: "PBKDF2", salt, iterations: PBKDF2_ITERATIONS, hash: "SHA-256" },
		key,
		256,
	);
	return `pbkdf2$${PBKDF2_ITERATIONS}$${b64encode(salt)}$${b64encode(bits)}`;
}

function json(data: unknown, status = 200): Response {
	return Response.json(data, { status });
}

/** 写操作条件性鉴权：ADMIN_TOKEN 为空则放开，非空则要求 X-Admin-Token 头匹配 */
function checkAdmin(request: Request, env: Env): Response | null {
	if (!env.ADMIN_TOKEN) return null;
	if (request.headers.get("X-Admin-Token") === env.ADMIN_TOKEN) return null;
	return json({ error: "unauthorized", message: "缺少或错误的 X-Admin-Token" }, 401);
}

function parseId(pathname: string): number | null {
	const m = pathname.match(/^\/api\/users\/(\d+)$/);
	return m ? Number(m[1]) : null;
}

async function readBody(request: Request): Promise<Record<string, string> | null> {
	try {
		const body = (await request.json()) as Record<string, unknown>;
		const out: Record<string, string> = {};
		for (const key of ["name", "account", "email", "password"]) {
			out[key] = typeof body[key] === "string" ? (body[key] as string).trim() : "";
		}
		return out;
	} catch {
		return null;
	}
}

/** 把 D1 的 UNIQUE 约束错误转成友好提示，其他错误返回 null */
function uniqueError(e: unknown): Response | null {
	const msg = e instanceof Error ? e.message : String(e);
	if (/UNIQUE constraint failed/i.test(msg)) {
		const field = /account/i.test(msg) ? "account" : "email";
		return json({ error: "duplicate", message: `${field} 已存在，请换一个` }, 409);
	}
	return null;
}

async function handleList(env: Env, url: URL): Promise<Response> {
	const page = Math.max(1, Number(url.searchParams.get("page")) || 1);
	const size = Math.min(100, Math.max(1, Number(url.searchParams.get("size")) || 10));
	const keyword = (url.searchParams.get("keyword") || "").trim();
	const like = `%${keyword}%`;
	const where = keyword
		? "WHERE name LIKE ? OR account LIKE ? OR email LIKE ?"
		: "";

	const countStmt = env.DB.prepare(
		`SELECT COUNT(*) AS total FROM users ${where}`,
	).bind(...(keyword ? [like, like, like] : []));
	const count = await countStmt.first<{ total: number }>();

	const listStmt = env.DB.prepare(
		`SELECT id, name, account, email, create_time, update_time FROM users ${where} ORDER BY id DESC LIMIT ? OFFSET ?`,
	).bind(...(keyword ? [like, like, like] : []), size, (page - 1) * size);
	const { results } = await listStmt.run<UserPublic>();

	return json({
		results: results ?? [],
		total: count?.total ?? 0,
		page,
		size,
	});
}

async function handleCreate(request: Request, env: Env): Promise<Response> {
	const body = await readBody(request);
	if (!body) return json({ error: "bad_json", message: "请求体必须是 JSON" }, 400);
	if (!body.name || !body.account || !body.email || !body.password) {
		return json(
			{ error: "bad_request", message: "name/account/email/password 均为必填" },
			400,
		);
	}
	if (!/^[^@\s]+@[^@\s]+\.[^@\s]+$/.test(body.email)) {
		return json({ error: "bad_request", message: "email 格式不正确" }, 400);
	}

	const now = new Date().toISOString();
	const password = await hashPassword(body.password);
	try {
		const { meta } = await env.DB.prepare(
			"INSERT INTO users (name, account, email, password, create_time, update_time) VALUES (?, ?, ?, ?, ?, ?)",
		)
			.bind(body.name, body.account, body.email, password, now, now)
			.run();
		return json({ id: meta.last_row_id, message: "创建成功" }, 201);
	} catch (e) {
		return uniqueError(e) ?? json({ error: "db", message: String(e) }, 500);
	}
}

async function handleUpdate(
	request: Request,
	env: Env,
	id: number,
): Promise<Response> {
	const body = await readBody(request);
	if (!body) return json({ error: "bad_json", message: "请求体必须是 JSON" }, 400);
	if (!body.name || !body.account || !body.email) {
		return json(
			{ error: "bad_request", message: "name/account/email 均为必填" },
			400,
		);
	}

	const exists = await env.DB.prepare("SELECT id FROM users WHERE id = ?")
		.bind(id)
		.first();
	if (!exists) return json({ error: "not_found", message: "用户不存在" }, 404);

	// password 留空表示不修改
	const fields = ["name = ?", "account = ?", "email = ?", "update_time = ?"];
	const values: (string | number)[] = [
		body.name,
		body.account,
		body.email,
		new Date().toISOString(),
	];
	if (body.password) {
		fields.push("password = ?");
		values.push(await hashPassword(body.password));
	}
	values.push(id);

	try {
		await env.DB.prepare(
			`UPDATE users SET ${fields.join(", ")} WHERE id = ?`,
		)
			.bind(...values)
			.run();
		return json({ message: "更新成功" });
	} catch (e) {
		return uniqueError(e) ?? json({ error: "db", message: String(e) }, 500);
	}
}

async function handleDelete(env: Env, id: number): Promise<Response> {
	const { meta } = await env.DB.prepare("DELETE FROM users WHERE id = ?")
		.bind(id)
		.run();
	if (!meta.changes) return json({ error: "not_found", message: "用户不存在" }, 404);
	return json({ message: "删除成功" });
}

export default {
	async fetch(request, env, ctx): Promise<Response> {
		const url = new URL(request.url);
		const { pathname } = url;

		if (pathname === "/api/users" || pathname === "/api/users/") {
			if (request.method === "GET") return handleList(env, url);
			if (request.method === "POST") {
				const denied = checkAdmin(request, env);
				if (denied) return denied;
				return handleCreate(request, env);
			}
			return json({ error: "method_not_allowed" }, 405);
		}

		const id = parseId(pathname);
		if (id !== null) {
			if (request.method === "GET") {
				const row = await env.DB.prepare(
						"SELECT id, name, account, email, create_time, update_time FROM users WHERE id = ?",
					)
					.bind(id)
					.run<UserPublic>();
				return row.results?.length
					? json(row.results[0])
					: json({ error: "not_found", message: "用户不存在" }, 404);
			}
			if (request.method === "PUT") {
				const denied = checkAdmin(request, env);
				if (denied) return denied;
				return handleUpdate(request, env, id);
			}
			if (request.method === "DELETE") {
				const denied = checkAdmin(request, env);
				if (denied) return denied;
				return handleDelete(env, id);
			}
			return json({ error: "method_not_allowed" }, 405);
		}

		// 非 /api 路径交给静态资源（index.html 等）
		return env.ASSETS.fetch(request);
	},
} satisfies ExportedHandler<Env>;

```



```
<!doctype html>
<html lang="zh-CN">
	<head>
		<meta charset="UTF-8" />
		<meta name="viewport" content="width=device-width, initial-scale=1.0" />
		<title>用户管理</title>
		<style>
			* { box-sizing: border-box; margin: 0; padding: 0; }
			body {
				font-family: system-ui, -apple-system, "Segoe UI", sans-serif;
				background: #f5f6fa; color: #333; padding: 24px;
			}
			h1 { font-size: 20px; margin-bottom: 16px; }
			.toolbar { display: flex; gap: 8px; margin-bottom: 12px; flex-wrap: wrap; }
			input, select, button {
				padding: 8px 12px; font-size: 14px; border: 1px solid #ccc;
				border-radius: 6px; background: #fff;
			}
			button { cursor: pointer; background: #4a6cf7; color: #fff; border: none; }
			button:hover { opacity: .9; }
			button.ghost { background: #fff; color: #4a6cf7; border: 1px solid #4a6cf7; }
			button.danger { background: #e74c3c; }
			button.small { padding: 4px 10px; font-size: 13px; }
			table { width: 100%; border-collapse: collapse; background: #fff; border-radius: 8px; overflow: hidden; box-shadow: 0 1px 3px rgba(0,0,0,.08); }
			th, td { padding: 10px 12px; font-size: 14px; text-align: left; border-bottom: 1px solid #eee; }
			th { background: #fafafa; font-weight: 600; }
			tr:hover td { background: #f8f9ff; }
			.pager { display: flex; align-items: center; gap: 12px; margin-top: 12px; font-size: 14px; }
			.msg { position: fixed; top: 16px; right: 16px; padding: 10px 16px; border-radius: 6px; color: #fff; font-size: 14px; display: none; z-index: 200; }
			.msg.ok { background: #27ae60; display: block; }
			.msg.err { background: #e74c3c; display: block; }
			.mask { position: fixed; inset: 0; background: rgba(0,0,0,.4); display: none; z-index: 100; }
			.mask.show { display: flex; align-items: center; justify-content: center; }
			.modal { background: #fff; border-radius: 10px; padding: 24px; width: 380px; max-width: 92vw; }
			.modal h2 { font-size: 16px; margin-bottom: 16px; }
			.modal label { display: block; font-size: 13px; color: #666; margin-bottom: 4px; }
			.modal input { width: 100%; margin-bottom: 12px; }
			.modal .actions { display: flex; justify-content: flex-end; gap: 8px; margin-top: 8px; }
			.empty { text-align: center; color: #999; padding: 32px 0; }
		</style>
	</head>
	<body>
		<h1>用户管理（D1 · users）</h1>

		<div class="toolbar">
			<input id="keyword" placeholder="搜索姓名/账号/邮箱" style="width: 220px" />
			<select id="size">
				<option value="10">10 条/页</option>
				<option value="20">20 条/页</option>
				<option value="50">50 条/页</option>
			</select>
			<button onclick="search()">查询</button>
			<button class="ghost" onclick="openForm()">+ 新增用户</button>
		</div>

		<table>
			<thead>
				<tr>
					<th>ID</th><th>姓名</th><th>账号</th><th>邮箱</th>
					<th>创建时间</th><th>更新时间</th><th>操作</th>
				</tr>
			</thead>
			<tbody id="tbody"></tbody>
		</table>

		<div class="pager">
			<button class="ghost small" onclick="goPage(page - 1)" id="prevBtn">上一页</button>
			<span id="pageInfo"></span>
			<button class="ghost small" onclick="goPage(page + 1)" id="nextBtn">下一页</button>
		</div>

		<div class="mask" id="mask">
			<div class="modal">
				<h2 id="formTitle">新增用户</h2>
				<label>姓名 *</label>
				<input id="f_name" maxlength="50" />
				<label>账号 *</label>
				<input id="f_account" maxlength="50" />
				<label>邮箱 *</label>
				<input id="f_email" maxlength="100" />
				<label>密码 <span id="pwdHint">*（至少 6 位）</span></label>
				<input id="f_password" type="password" placeholder="编辑时留空表示不修改" />
				<div class="actions">
					<button class="ghost" onclick="closeForm()">取消</button>
					<button onclick="submitForm()">保存</button>
				</div>
			</div>
		</div>

		<div class="msg" id="msg"></div>

		<script>
			let page = 1;
			let total = 0;
			let editingId = null;

			function getToken() {
				return localStorage.getItem("ADMIN_TOKEN") || "";
			}

			function toast(text, ok) {
				const el = document.getElementById("msg");
				el.textContent = text;
				el.className = "msg " + (ok ? "ok" : "err");
				setTimeout(() => (el.className = "msg"), 2500);
			}

			async function api(path, options = {}, retry = true) {
				const headers = { "Content-Type": "application/json" };
				const token = getToken();
				if (token) headers["X-Admin-Token"] = token;
				const res = await fetch(path, { ...options, headers });
				if (res.status === 401 && retry) {
					const input = prompt("请输入管理员 Token（未设置可留空）：");
					localStorage.setItem("ADMIN_TOKEN", input || "");
					return api(path, options, false);
				}
				const data = await res.json().catch(() => ({}));
				if (!res.ok) throw new Error(data.message || "请求失败 (" + res.status + ")");
				return data;
			}

			function fmtTime(iso) {
				return iso ? iso.replace("T", " ").slice(0, 19) : "-";
			}

			const ESC_MAP = { "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" };

			function esc(s) {
				return String(s).replace(/[&<>"']/g, (c) => ESC_MAP[c]);
			}

			async function load() {
				const keyword = document.getElementById("keyword").value.trim();
				const size = document.getElementById("size").value;
				const params = new URLSearchParams({ page, size });
				if (keyword) params.set("keyword", keyword);
				try {
					const data = await api("/api/users?" + params);
					total = data.total;
					render(data.results);
				} catch (e) {
					toast(e.message, false);
				}
			}

			function render(rows) {
				const tbody = document.getElementById("tbody");
				if (!rows.length) {
					tbody.innerHTML =
						'<tr><td colspan="7" class="empty">暂无数据</td></tr>';
				} else {
					tbody.innerHTML = rows
						.map(
							(r) => `<tr>
							<td>${r.id}</td>
							<td>${esc(r.name)}</td>
							<td>${esc(r.account)}</td>
							<td>${esc(r.email)}</td>
							<td>${fmtTime(r.create_time)}</td>
							<td>${fmtTime(r.update_time)}</td>
							<td>
								<button class="small ghost" onclick="openForm(${r.id})">编辑</button>
								<button class="small danger" onclick="removeUser(${r.id}, '${esc(r.account)}')">删除</button>
							</td>
						</tr>`
						)
						.join("");
				}
				const pages = Math.max(1, Math.ceil(total / Number(document.getElementById("size").value)));
				document.getElementById("pageInfo").textContent = `第 ${page} / ${pages} 页，共 ${total} 条`;
				document.getElementById("prevBtn").disabled = page <= 1;
				document.getElementById("nextBtn").disabled = page >= pages;
			}

			function search() {
				page = 1;
				load();
			}

			function goPage(p) {
				page = Math.max(1, p);
				load();
			}

			async function openForm(id) {
				editingId = id ?? null;
				document.getElementById("formTitle").textContent = id ? "编辑用户" : "新增用户";
				document.getElementById("pwdHint").textContent = id
					? "（留空表示不修改）"
					: "*（至少 6 位）";
				["f_name", "f_account", "f_email", "f_password"].forEach((k) => {
					document.getElementById(k).value = "";
				});
				if (id) {
					try {
						const u = await api("/api/users/" + id);
						document.getElementById("f_name").value = u.name;
						document.getElementById("f_account").value = u.account;
						document.getElementById("f_email").value = u.email;
					} catch (e) {
						toast(e.message, false);
						return;
					}
				}
				document.getElementById("mask").className = "mask show";
			}

			function closeForm() {
				document.getElementById("mask").className = "mask";
			}

			async function submitForm() {
				const body = {
					name: document.getElementById("f_name").value.trim(),
					account: document.getElementById("f_account").value.trim(),
					email: document.getElementById("f_email").value.trim(),
					password: document.getElementById("f_password").value,
				};
				if (!body.name || !body.account || !body.email) {
					toast("姓名/账号/邮箱为必填", false);
					return;
				}
				if (!editingId && body.password.length < 6) {
					toast("新增用户密码至少 6 位", false);
					return;
				}
				try {
					if (editingId) {
						await api("/api/users/" + editingId, {
							method: "PUT",
							body: JSON.stringify(body),
						});
						toast("更新成功", true);
					} else {
						await api("/api/users", {
							method: "POST",
							body: JSON.stringify(body),
						});
						toast("创建成功", true);
					}
					closeForm();
					load();
				} catch (e) {
					toast(e.message, false);
				}
			}

			async function removeUser(id, account) {
				if (!confirm(`确定删除用户「${account}」(ID: ${id}) 吗？此操作不可恢复。`)) return;
				try {
					await api("/api/users/" + id, { method: "DELETE" });
					toast("删除成功", true);
					load();
				} catch (e) {
					toast(e.message, false);
				}
			}

			document.getElementById("keyword").addEventListener("keydown", (e) => {
				if (e.key === "Enter") search();
			});
			document.getElementById("size").addEventListener("change", search);

			load();
		</script>
	</body>
</html>


```

- 创建表语句
```
CREATE TABLE IF NOT EXISTS users (
	id INTEGER PRIMARY KEY AUTOINCREMENT,
	name TEXT NOT NULL,
	account TEXT NOT NULL UNIQUE,
	email TEXT NOT NULL UNIQUE,
	password TEXT NOT NULL,
	create_time TEXT NOT NULL,
	update_time TEXT NOT NULL
) STRICT;

```



- wrangler.jsonc
```
"d1_databases": [
		{
			"binding": "DB",
			"database_name": "sample-db",
			"database_id": "4d7c6136-eeb8-4c79-a11a-e817a93c1b45"
		}
	],

```
##  初始化
- 初始化表结构
```
npx wrangler d1 execute sample-db --remote --file=./schema.sql
```

- 设置token 
```
npx wrangler secret put ADMIN_TOKEN
```

## 部署效果
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/e50b35756ad14787992610e6d968fb19.png)

- 在数据库中也能看到
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/6634cfccec09431a9025dafed4fb8194.png)





# 参考
- https://developers.cloudflare.com/d1
- https://developers.cloudflare.com/r2
- qwen3.8-flash













