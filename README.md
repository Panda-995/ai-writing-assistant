# 妙笔生花 · AI 写作助手

![React 18](https://img.shields.io/badge/React-18-61DAFB.svg)
![TypeScript 5](https://img.shields.io/badge/TypeScript-5-3178C6.svg)
![Tailwind CSS CDN](https://img.shields.io/badge/Tailwind-CDN-38B2AC.svg)
![Vite 5](https://img.shields.io/badge/Vite-5-646CFF.svg)
[![AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-blue.svg)](LICENSE)

写完一篇长文，先看逻辑树里有没有缺失的论据，再逐条核对错字和病句。妙笔生花把这两步放在同一页，还能给出备选标题和全文润色稿，方便对照原文修改，最后导出 Word 文档。

[模型请求实现](services/geminiService.ts) · [Word 导出](services/exportService.ts) · [反馈问题](https://github.com/Panda-995/ai-writing-assistant/issues)

## 本地启动

建议使用 Node.js 22 LTS 和 npm。项目采用 React 18、TypeScript 和 Vite 5。

```bash
git clone https://github.com/Panda-995/ai-writing-assistant.git
cd ai-writing-assistant
npm install
npm run dev
```

打开终端显示的地址，通常是 [localhost:5173](http://localhost:5173)。要检查生产构建，依次执行 `npm run build` 和 `npm run preview`。

## 第一次分析

1. 在设置中选择服务商，填入自己的 API Key 和该服务商支持的模型名。
2. 先贴一段不含敏感信息的短文。分析完成后，查看可读性、逻辑、情感和创意评分，再对照具体修改意见。评分只用来辅助判断。
3. 展开逻辑树核对结构。导出润色稿前，尤其要检查人名、数字、引文和图片。

| 接口 | 怎么填 |
| --- | --- |
| Gemini | 使用 Google 的密钥和可用模型。直连时可留空自定义地址。 |
| OpenAI | 直连时留空自定义地址。兼容接口填服务根地址，例如 `https://example.com`，程序会追加 `/v1/chat/completions`。 |

如果出现 `404`，先排查地址里是否重复了 `/v1`；如果浏览器提示跨域错误，确认服务商允许从当前网页发起请求。

## Docker 部署

在仓库根目录运行，访问 [localhost:3000](http://localhost:3000)：

```bash
docker build -t ai-writing-assistant:local .
docker run -d --name ai-writing-assistant -p 127.0.0.1:3000:3000 ai-writing-assistant:local
```

[Dockerfile](Dockerfile) 用 Nginx 托管静态文件，运行容器时传入 `-e API_KEY=...` 不会改写已构建的前端。建议从网页设置填写密钥，不要把真实密钥打进镜像或发布到公共站点。

**数据去向：** 设置保存在当前浏览器的 `localStorage`；发起分析时，正文会发送到选定的模型服务。请保留原稿，不要把浏览器设置当作文章备份。

## 许可证

[AGPL-3.0](LICENSE)

---

## Support | 支持

如果这个项目对你有帮助，欢迎赞赏支持！

<p align="center">
  <img src=".github/赞赏码.png" width="200" alt="赞赏码">
  <br>
  <sub>赞赏码</sub>
</p>
