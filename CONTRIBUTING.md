# 反馈与贡献 / Feedback and contributions

## 遇到问题，先判断该发到哪里

想问用法、建议改进或反馈识别效果，欢迎在 [Issues](https://github.com/IweirdoI/inkword-releases/issues/new/choose) 留言，也可通过 [2312809203@qq.com](mailto:2312809203@qq.com) 或 QQ 2312809203 联系。**GitHub 的 Issue、评论、PR、分支和提交记录均可公开查看。** 如果涉及密钥、隐私泄露、可被利用的安全问题，请先私下联系。已暴露的密钥应尽快在服务商处吊销。

### 一个容易复现的 Issue

先查[已有反馈](https://github.com/IweirdoI/inkword-releases/issues?q=is%3Aissue)，一个问题一帖。标题举例 `[多科目][PDF] 停止导入后再次选择时缺少第 3 页`。可以直接使用模板，以下信息最有帮助。

- 版本号、英语 / 多科目 / 手机、Windows 版本或手机系统与浏览器。下载的是哪一个发布文件，还是源码启动？
- 从哪一页开始，点了什么，期望看到什么，实际发生什么？每次都能遇到吗？
- 导入问题写明格式、大小、页数、识别引擎、是否增强、PPT 转换软件。联网问题说清是否本机服务、文本还是视觉、脱敏后的报错。手机问题说明使用的网址类型、是否在隐私窗口、离线页是否就绪。
- 最好用[公开样页](docs/example.png)或自己新写的一小段虚构笔记复现。只附裁过的必要画面。**不要发**完整备份、数据库、原笔记 PDF、个人公式页、访问令牌、API Key、账号、含用户名的路径、手机号或校名。日志也要先检查。
- 功能建议请说具体场景、现在怎样做、卡在哪一步、改完如何判断有效。欢迎写“我搜什么词，希望回到哪一页”这样的例子。

### 提交文档 PR

本仓库接受手册修订、翻译、无隐私的演示素材和反馈模板。涉及应用功能的修改请先开 Issue，说明目标与复现案例，通过私下沟通安排后续。

1. 从最新 master 分支创建一个小分支，一个 PR 解决一个问题并关联 Issue。
2. 改动操作步骤时注明软件版本和平台，检查中英描述、相对链接、图片说明和文件名。
3. 只提供有权发布的演示内容。确认截图没有原始路径、账号、密钥、其他人的笔记。不要提交程序源码、备份、未审核的二进制文件和个人资料。

## English

For setup questions, suggestions or bug reports, use [Issues](https://github.com/IweirdoI/inkword-releases/issues/new/choose), [2312809203@qq.com](mailto:2312809203@qq.com) or QQ 2312809203. Security or private-data reports belong in private correspondence. Revoke exposed credentials with their provider promptly.

**Issues.** Search existing issues first. Open one report per problem, with an edition and symptom in the title. Include the version, operating system or browser, steps, expected behavior, actual outcome and frequency. For OCR, specify the file type, size, page count, engine and enhancement. For slides, identify the converter. For online services, note local/cloud and text/vision. For mobile, include browser mode and offline readiness. Reproduce with a [public fixture](docs/example.png) or a made-up example. Remove identifiers, keys, paths and private data from every screenshot or log. Never attach a full export, original private page or database. For a suggestion, describe the task, current workaround and a concrete success criterion.

**Documentation pull requests.** This distribution repository accepts guide corrections, translations, issue templates and privacy-safe examples. For application changes, open an Issue to discuss the problem first. Branch from the current master, focus on one change, reference the issue and check both languages, links, screenshots, platform and version. Use material you have permission to publish. Do not attach source bundles, binaries, private notes or backups.
