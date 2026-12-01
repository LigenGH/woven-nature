# WOVEN NATURE V1.0

纯静态网站，无依赖。项目目录运行 `python3 -m http.server 8000`，浏览器打开 http://localhost:8000 。

## GitHub Pages
1. 登录 GitHub，新建公开仓库 `woven-nature`。
2. 将本目录内所有文件（包括 assets 文件夹）上传到仓库根目录，提交到 main 分支。不要把整个目录作为额外的嵌套目录上传。
3. Settings → Pages → Build and deployment → Deploy from a branch → main / (root) → Save。
4. 等待部署完成，在 Pages 页面复制实际访问链接，通常为 `https://你的用户名.github.io/woven-nature/`。

## 功能与限制
- 中英文提示词、随机组合、色卡、可输入自定义素材、收藏、最近随机/复制/生图历史、JSON 导出。
- 自定义中文素材和补充要求在英文模式保留原文，不调用翻译服务。
- 随机按钮更换除比例外的各项；素材库有限但支持自定义。艺术协调由提示词引导，不是完整生物学验证器。
- 收藏与历史存储在当前浏览器 localStorage，不跨设备同步；清理浏览器数据会丢失。导出为备份，V1.0 暂无导入。
- 母版为前述十五项规则的完整结构化整理，非逐字复刻；具体生成提示词为其精简执行版。
- 图片来自本次对话生成的示例作品。

## AI 生图接口
app.js 中 IMAGE_ENDPOINT 默认空字符串。设置为你自己的 HTTPS 后端地址后，网页发送 POST JSON `{prompt, ratio}`，后端成功返回 `{imageUrl: "https://..."}`。后端应负责认证、限流、内容审核、费用控制、参数验证、API 密钥保管及必要 CORS 配置。不要把密钥写入前端或公开仓库。GitHub Pages 不运行后端；需要另行部署。当前未连接实际生图服务。
