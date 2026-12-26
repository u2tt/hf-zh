<div align="center">
  <h1>Hugging Face 界面汉化</h1>
  <p>把 Hugging Face 的固定界面文字译成中文的用户脚本</p>
  <p>
    <a href="https://raw.githubusercontent.com/u2tt/hf-zh/main/hf-zh.user.js"><strong>安装脚本</strong></a>
    &nbsp;·&nbsp;
    <a href="https://huggingface.co">访问 Hugging Face</a>
  </p>
  <p>
    <a href="https://github.com/u2tt/hf-zh/blob/main/hf-zh.user.js"><img src="https://img.shields.io/badge/Userscript-1.0.0-4c8bf5?style=flat-square" alt="用户脚本版本 1.0.0"></a>
    <a href="https://github.com/u2tt/hf-zh/blob/main/hf-zh.user.js"><img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat-square" alt="MIT 许可"></a>
    <a href="https://github.com/u2tt/hf-zh/stargazers"><img src="https://img.shields.io/github/stars/u2tt/hf-zh?style=flat-square" alt="GitHub Stars"></a>
    <a href="https://github.com/u2tt/hf-zh"><img src="https://img.shields.io/badge/Language-JavaScript-F7DF1E?style=flat-square" alt="JavaScript"></a>
    <a href="https://huggingface.co"><img src="https://img.shields.io/badge/Site-Hugging%20Face-FFD21E?style=flat-square" alt="支持 Hugging Face"></a>
  </p>
</div>

版本号与许可标注分别来自脚本头部的 `@version` 和 `@license`。项目是用户脚本，不是 Hugging Face 官方产品。

## 界面截图

![Hugging Face 首页中文界面截图](screenshots/home.png)

*首页汉化示例。*

![Hugging Face 模型列表中文界面截图](screenshots/models.png)

*模型列表页汉化示例。*

![Hugging Face 数据集页中文界面截图](screenshots/dataset.png)

*数据集页面汉化示例。*

![Hugging Face Spaces 列表中文界面截图](screenshots/spaces.png)

*Spaces 列表页汉化示例。*

![Hugging Face 定价页中文界面截图](screenshots/pricing.png)

*定价页面汉化示例。*

## 项目用途

Hugging Face 的导航、筛选和排序等界面固定文案以英文为主。本脚本在浏览器页面中把收录的界面文字替换为中文，便于阅读和使用；不会改写服务端数据。

## 功能

- 翻译导航、搜索提示、筛选项、排序选项和分页等界面文字。
- 覆盖模型、数据集、Spaces、定价、文档、社区与组织等页面的部分界面文案。
- 处理部分动态文本，例如相对时间、数量和带计数的标签。
- 跟随 Hugging Face 的单页应用页面更新重新扫描界面。
- 左下角按钮或 `Alt+Z` 可关闭汉化。当前实现会恢复已追踪的文本节点；部分元素属性和页面标题可能仍保持已翻译状态，刷新页面后恢复。

## 隐私

脚本通过 `@grant none` 运行，不加载远程代码，也不主动发起网络请求或上传数据。它只在当前页面本地处理文字，并用浏览器 `localStorage` 中的 `hf-zh:enabled` 项记住开关状态（`1` 为开启，`0` 为关闭）。

## 安装与使用

1. 先安装 Tampermonkey、Violentmonkey 等用户脚本管理器。
2. 点击页面顶部的「安装脚本」，在管理器中确认安装；也可以打开 [`hf-zh.user.js`](https://github.com/u2tt/hf-zh/blob/main/hf-zh.user.js)，复制源码并在管理器中新建脚本。
3. 打开支持的站点，脚本会自动运行。支持域名以脚本头部的 `@match` 为准：`huggingface.co`、`www.huggingface.co`、`hf.co`、`*.hf.co` 和 `hf-mirror.com`。

左下角显示「中」时汉化已开启，点击按钮或按 `Alt+Z` 可切换。选择会保存在本地，刷新后仍保留。

## 开发

仓库当前公开的用户脚本文件是 [`hf-zh.user.js`](hf-zh.user.js)，固定词条位于 `DICT`，动态文本规则位于 `rules()`。仓库未包含独立构建流程或自动化测试；发现漏译时可通过 Issues 提交页面地址和建议译法。

## 已知限制

- 采用整段文本匹配；文本节点短于 2 或长于 90 个字符、属性值长于 90 个字符时会跳过，站点新增或改写的文案也可能仍显示英文。
- 有意跳过代码、模型/数据集卡正文、README 等内容区域；图表或 Canvas 内的文字也不属于可处理的网页文本。
- 登录后的账单、访问令牌等设置页面覆盖较少。
- 移动端与触屏环境尚未验证。

## 反馈与许可

发现漏译或错译，请在 [GitHub Issues](https://github.com/u2tt/hf-zh/issues) 提交页面地址、原文和建议译法。

许可为 MIT（见脚本头部）。本项目与 Hugging Face 官方无关。
