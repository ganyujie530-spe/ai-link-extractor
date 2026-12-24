# AI 链接提取 / AI Link Extractor

把 **ChatGPT、Gemini、Claude、Grok、DeepSeek、Kimi、豆包、千问的公开分享链接**导出成 Markdown。

这个仓库**只放打包好的安装包**（Windows 的 `.exe` 和安卓的 `.apk`），不含源代码。
拿来直接用就行。

## 下载

到右边的 **Releases（发布）** 页，下载最新一个版本里的文件：

- `AI_Link_Extractor_*.exe` —— Windows 电脑
- `AI_Link_Extractor_*.apk` —— 安卓手机

## 怎么用

**电脑（exe）**：双击打开，把分享链接粘贴或拖进左边，点「开始提取」，导出的 Markdown 默认存到桌面（可以换文件夹）。
提取过的都在左边的历史里，点一下就能看排好版的对话。Claude 的链接会临时弹一个浏览器窗口来读取数据，用完自动关掉。
第一次打开时 Windows 可能提示「已保护你的电脑」：点「更多信息」→「仍要运行」。

**手机（apk）**：安装后打开，粘贴分享链接、点「开始提取」，文件存到「下载 / AI链接提取」文件夹。

> 安装时手机 / 系统可能提示「来自未知来源」或要确认，这是正常的（没有上架应用商店的 App 都会这样）。
> 华为等部分手机每次安装都要手动确认几步。

## 支持的链接

- `chatgpt.com/share/…`
- `gemini.google.com/share/…`（或 `share.gemini.google/…`）
- `claude.ai/share/…`
- `grok.com/share/…`
- `chat.deepseek.com/share/…`
- `kimi.com/share/…`
- `doubao.com/thread/…`（国际版 `dola.com/thread/…`）
- `qianwen.com/share/chat/…`（国际版 `chat.qwen.ai/s/…`；国内版的链接过一段时间会失效，分享后早点提取）

导出的是**公开分享**的对话；私有、需要登录的链接取不到。

## 说明

个人项目，按现状提供，不保证随时更新或修复。
