@[TOC](目录)
# 简介
- Cloudflare 是全球领先的连通云厂商，全球有众多边缘节点网络。以反向代理架构提供 CDN 加速、DDoS 防护、WAF、DNS、零信任、边缘计算等一体化服务。Pages、Worker、R2 、D1、AI等系列产品慷慨的免费额度，被大家称为“互联网大善人”。
- 本文要介绍的就是用Worker建站。为啥不用Pages呢？因为官方建议新项目用Worker，如下图所示(原文地址https://developers.cloudflare.com/pages/)。
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/bda130d4d6ea45e8a90122996f499ea3.png)

# 前置准备
- NodeJS 24
- cloudflare 账户
- 域名，可以从dpdns申请免费域名
# Worker
- 创建workers的主要方式有4种。
	- 1、官网页面控制台创建，直接在网页写代码。
	- 2、绑定Git 仓库自动部署
	- 3、CLI
- 我这里用的是 `CLI`的方式。
## 创建项目

- 使用命令如下，cloudflare-sample是项目名称
```shell
npm create cloudflare@latest -- cloudflare-sample
```
- 后面会出现选项

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/883fe78290dc4ff6a2d8d777dc8c4dba.png)

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/06def79a28bc4cf4a6bb15a7efe9e90c.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/ad68aeb1fdfa480bb06b84ce03c5634a.png)

- cloudflare 紧跟时代，贴心地提供 `AGENTS.md` 方便让AI接管写代码。
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/aff5798c49a3454ab82d3c08ba1db27d.png)

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/f9be32c1df9242d8bcc451ae97c79701.png)
- 先不部署，选No
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/3a0ca48b9c9844efaf0b99c4ad58e3f9.png)

- 核心代码已经生成了
```js
/**
 * Welcome to Cloudflare Workers! This is your first worker.
 *
 * - Run `npm run dev` in your terminal to start a development server
 * - Open a browser tab at http://localhost:8787/ to see your worker in action
 * - Run `npm run deploy` to publish your worker
 *
 * Bind resources to your worker in `wrangler.jsonc`. After adding bindings, a type definition for the
 * `Env` object can be regenerated with `npm run cf-typegen`.
 *
 * Learn more at https://developers.cloudflare.com/workers/
 */

export default {
	async fetch(request, env, ctx): Promise<Response> {
		return new Response("Hello World!");
	},
} satisfies ExportedHandler<Env>;

```

## 部署
- 先登录,执行后会进入浏览器询问授权

```
npx wrangler login
```

- 部署
```
npx wrangler deploy
```
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/d5d3524a814c40d6974a319bcc732a66.png)
- 在控制台预览
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/610b75ace63f4d7988aaa33fb20b1b15.png)

# 绑定域名
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/860d672badcd46f4ae635729f16756df.png)
- 设置托管质询保护网站。

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/7169fd796e354dd4b55dfb63e35ad817.png)

# 验证
- 新会话首次进入会有托管质询

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/ebedd515ab574f599abd48c8b466fbcf.png)
- 过一会儿进入网站页面
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/c5718484ecc3414bb6be25e074afce84.png)




























# 参考
- [https://developers.cloudflare.com/workers/](https://developers.cloudflare.com/workers/)
- qwen3.8-flash


