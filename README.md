# 拾词 Inkword

**3.0.5** · Windows x64 · 手机网页 / Mobile web

**桌面下载请点下方 EXE，手机直接点网页。** 本仓库只发布成品、反馈入口和文档。

Choose a Windows EXE below or open the mobile page. This repository hosts downloads, guides and feedback.

[中文使用手册](docs/guide.zh-CN.md) · [English guide](docs/guide.en.md) · [English overview](#inkword-in-english) · [下载与校验 / Releases](https://github.com/IweirdoI/inkword-releases/releases/latest) · [联系与贡献 / Contributing](CONTRIBUTING.md)

**把纸上记过的内容，变成能查回原页的笔记。** 比如你记得老师讲过“谱半径”，却想不起在哪一页。保存一次关键词和框选位置，下次搜这三个字，就能回到当时那道题的推导。英语笔记还可以从一行一条的原文直接开始识别。

## 先选一个版本

| 你要做什么 | 入口 | 使用前先了解 |
| --- | --- | --- |
| 只记英语单词、短语和例句 | [纯英语笔记版 · Windows x64](https://github.com/IweirdoI/inkword-releases/releases/download/v3.0.5/Inkword-3.0.5-English-Windows-Portable.exe) | 侧栏只显示英语。支持中英对照笔记，界面为中文。 |
| 英语和数学错题一起整理，或记录其他学科 | [多科目笔记版 · Windows x64](https://github.com/IweirdoI/inkword-releases/releases/download/v3.0.5/Inkword-3.0.5-Multi-Windows-Portable.exe) | 同样有英语工具，另有数学、语文、物理等独立入口。复杂题请手工框选。 |
| 手机上随身查词、看原图、复习 | [打开手机轻量版](https://iweirdoi.github.io/inkword-releases/mobile.html) | 在浏览器中使用。先在电脑处理图片，靠 JSON 备份传到手机。 |

Windows 10/11 64 位用户下载一个 **Portable.exe** 就能用。在 Releases 下方展开 Assets 选择程序。GitHub 自动生成的 Source code ZIP 仅包含公开说明和示例。发布包没有数字签名，可用 [SHA256SUMS.txt](https://github.com/IweirdoI/inkword-releases/releases/download/v3.0.5/SHA256SUMS.txt) 核对文件。  

**版本更新**　先在旧版导出完整备份，再退出旧版。手机端换了网址。若旧网址仍能离线打开，请先在原浏览器导出备份，再到新网址恢复。恢复会替换当前记录，清理网站数据前请保留原副本。

**Upgrading**　Back up first. The mobile URL has changed. If your previous page still opens offline, export there in the original browser before restoring at the new address. Restore replaces the destination. Keep a copy before clearing site data.
[如何校验下载文件 / Check a download](docs/verify.md)

**第一次用？** 打开软件，跳过或看完引导。在「英语」里点「添加笔记原页」，选一张正面拍摄的清晰照片。勾选「导入后逐页识别、校对」，点导入。对照左侧原图修改右侧文字和释义，取消勾选页眉和误识别的行，再保存。回列表搜索单词，点原始笔记位置验证能否找回。

![英文原页与识别校对，左侧是原图，右侧为单词、短语和句子](docs/screenshots/ocr.png)

上图实测识别了 `serendipity`、`look forward to` 和 `Practice makes perfect.`。你可以下载这张[三行练习图片](https://github.com/IweirdoI/inkword-releases/blob/master/docs/example.png)先试一次。**一行一条、字迹清楚的英语笔记效果较好。** 手写别太潦草，英文和中文释义尽量排在同一行，行间留白。保存前请核对拼写，尤其是字母、数字和连字符。

### 数学怎么用

目前**整页自动按题分块还不可靠**，上下标、分式、矩阵和多行推导容易散开。更实用的方法是把纸面当作答案，把文字当作索引。进入「数学 → 错题本」，导入时取消逐页识别，在原页点「录入词条」，拖框圈住整道题，手动填上你能想起的关键词和易错点。图中“矩阵范数与谱半径”是手工写的检索词。

| ① 只搜“谱半径” | ② 打开记录，查看笔记原页 |
| --- | --- |
| ![按关键词找错题](docs/screenshots/search.png) | ![返回原页，黄色区域是已保存的手动选框](docs/screenshots/locate.png) |

### 导入、存储和联网

- **电脑导入**可用图片、PDF、PPT、PPTX，支持多选、拖拽和粘贴截图。每批最多 30 个文件、共 300 MB，单张照片最多 20 MB。幻灯片需安装 Windows 桌面版 PowerPoint 或 LibreOffice。文档按页保存为静态图片，请保留源文件。
- **学习记录存在本机**。两种 Windows 版默认共用同一用户的数据目录。只拷贝 EXE 会漏掉笔记。换版、换机或恢复前，先在「设置与数据」导出完整备份。恢复会替换当前内容。手机按浏览器和网站地址保存，双方不会自动同步。
- **网络功能按需使用**。本机 OCR 和笔记检索可离线使用。下载翻译模型、查在线词典或使用第三方 API 会联网。启用视觉 API 会把原页或框选区域发往所选服务。先用普通样例测试，涉及隐私的原页请选择本机引擎。[配置 API、迁移数据与排错](docs/guide.zh-CN.md#online)
- **反馈**可到 [Issues](https://github.com/IweirdoI/inkword-releases/issues) 提交问题或建议，或邮件 [2312809203@qq.com](mailto:2312809203@qq.com)、QQ 2312809203。截图请遮住姓名、学校、路径和密钥。[Issue 与 PR 规范](CONTRIBUTING.md)

| 纯英语版的空白首页 | 多科目版的英语列表 |
| --- | --- |
| ![英语笔记版](docs/screenshots/english.png) | ![原页识别后的一词一条列表](docs/screenshots/list.png) |

[完整中文手册](docs/guide.zh-CN.md)覆盖文件导入与逐页校对、框选、原页回溯、文件夹与词库、查词与翻译、联想图、英语词书、辨词与复习、手机版、备份恢复、联网隐私、常见故障。

### 电脑做好笔记，手机怎么带走？

电脑「设置与数据 → 导出完整备份」→ 自己传 JSON → 手机「数据 → 恢复完整备份」。**恢复前先导出手机原有数据**。单文件上限 100 MB，超出时可只传词库，改用「追加导入词库」。手机端第一次联网打开，在「数据」等离线页面准备好。更换浏览器或清除网站数据前记得导出。

<img src="docs/screenshots/transfer.png" width="270" alt="手机的数据与备份页">

## Inkword in English

Inkword lets you search a word or a label you wrote and jump straight back to its position on a notebook page. These editions have a **Chinese interface**. “English” describes the notebook workspace.

| Edition | What to download | Who it fits |
| --- | --- | --- |
| English notes | [Windows x64 portable](https://github.com/IweirdoI/inkword-releases/releases/download/v3.0.5/Inkword-3.0.5-English-Windows-Portable.exe) | One English workspace for words, phrases and sentences, including Chinese glosses. |
| Multi-subject notes | [Windows x64 portable](https://github.com/IweirdoI/inkword-releases/releases/download/v3.0.5/Inkword-3.0.5-Multi-Windows-Portable.exe) | All English tools plus separate subject folders. Add keywords and draw boxes for worked problems. |
| Mobile companion | [Open in a browser](https://iweirdoi.github.io/inkword-releases/mobile.html) | Look up entries, view pages and review on the go. Transfer a JSON backup manually. |

Download one Windows executable from [Releases](https://github.com/IweirdoI/inkword-releases/releases/latest). It is unsigned. Verify its [SHA-256](https://github.com/IweirdoI/inkword-releases/releases/download/v3.0.5/SHA256SUMS.txt) before opening. The auto-generated ZIP contains the public guide and examples only. Pick a Windows EXE under Releases → Assets. On first launch, choose **英语 → 添加笔记原页**, select a [sample image](https://github.com/IweirdoI/inkword-releases/blob/master/docs/example.png), leave recognition enabled, check each row against the original and save. Search for a word and follow its source back to the page.

![Word, phrase and sentence saved against the original note](docs/screenshots/source.png)

- **Capture.** Clear handwriting with one item per line works best. Keep each meaning beside its English entry. Check every candidate before saving. Desktop accepts images, PDF, PPT and PPTX. Presentations require desktop PowerPoint on Windows or LibreOffice. Slides are stored as still images.
- **Math.** Automatic question grouping is unreliable. Draw a box around the problem, enter a searchable title and use it to find the original derivation later. The highlighted box below was placed manually.
- **Privacy.** Both Windows editions use the same local data directory by default. Export a full backup before changing devices. Restore replaces the current library. The mobile page uses local browser storage. Online lookups, initial translation model downloads and optional vision services have different network requirements. [Read the full English guide](docs/guide.en.md) before sending a page to an external provider.

![Manually indexing the second problem in a handwritten numerical analysis note](docs/screenshots/math.png)

For problems and suggestions, use [Issues](https://github.com/IweirdoI/inkword-releases/issues), [2312809203@qq.com](mailto:2312809203@qq.com) or QQ 2312809203. Please read the [Issue and PR guidelines](CONTRIBUTING.md) and remove private notes, backups, local paths and keys before posting.

### Phone transfer

Choose **导出完整备份** on the PC, transfer the JSON privately, then **数据 → 恢复完整备份** on mobile. Back up the destination first. Full restore replaces its contents. The phone accepts up to 100 MB per file. Use wordbook import for smaller, text-only additions. Wait for offline readiness on the first online visit.

## 下载与声明 / Downloads and notices

[核对下载文件 / Verify downloads](docs/verify.md) · [第三方许可 / Third-party notices](THIRD_PARTY_NOTICES.md) · [个人联想图 / Personal graph](docs/personal-graph.md)

两种桌面版从同一版本构建，手机轻量版独立构建。演示截图使用临时资料库。下载后从空白记录开始，已在这台电脑上使用过的用户会重新读到自己的本地资料。

Both desktop editions come from the same revision. Mobile is a separate web build. The screenshots use a temporary demonstration library. A fresh profile starts empty. An existing profile reopens its own local notes.


本仓库提供下载、使用指南、反馈与示例。桌面端应用源码保存在私有仓库。GitHub 自动生成的 ZIP 只有公开资料。

This repository distributes builds and documentation. Desktop application sources are private. For Windows, choose an EXE in Releases.
