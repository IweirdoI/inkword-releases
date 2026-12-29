# 拾词 Inkword

**3.0.5** · Windows x64 · 手机网页 / Mobile web

**桌面下载请点下方 EXE，手机直接点网页。** 本仓库只发布成品、反馈入口和文档。

Choose a Windows EXE below or open the mobile page. This repository hosts downloads, guides and feedback.

[中文使用手册](docs/guide.zh-CN.md) · [English guide](docs/guide.en.md) · [English overview](#inkword-in-english) · [下载与校验 / Releases](https://github.com/IweirdoI/inkword-releases/releases/latest) · [联系与贡献 / Contributing](CONTRIBUTING.md)

**把纸上记过的内容，变成能查回原页的笔记。** 比如你记得老师讲过“谱半径”，却想不起在哪一页。保存一次关键词和框选位置，下次搜这三个字，就能回到当时那道题的推导。英语笔记还可以从一行一条的原文直接开始识别。

**按功能找**　[查词与翻译](#lookup-zh) · [词库与考试词书](#library-zh) · [联想词](#graph-zh) · [辨词与复习](#study-zh) · [数学框选](#math-zh) · [联网与备份](#data-zh) · [手机版](#phone-zh)

**Find a feature**　[Lookup and translation](#tools-en) · [Vocabulary](#library-en) · [Related words](#graph-en) · [Practice and review](#study-en) · [Phone](#phone-en)

## 先选一个版本

| 你要做什么 | 入口 | 使用前先了解 |
| --- | --- | --- |
| 查词翻译、整理英语笔记、辨词和复习 | [纯英语笔记版 · Windows x64](https://github.com/IweirdoI/inkword-releases/releases/download/v3.0.5/Inkword-3.0.5-English-Windows-Portable.exe) | 侧栏只显示英语。支持中英对照笔记，界面为中文。 |
| 英语和数学错题一起整理，或记录其他学科 | [多科目笔记版 · Windows x64](https://github.com/IweirdoI/inkword-releases/releases/download/v3.0.5/Inkword-3.0.5-Multi-Windows-Portable.exe) | 同样有英语工具，另有数学、语文、物理等独立入口。复杂题请手工框选。 |
| 手机上查已存词条、看原图、复习 | [打开手机轻量版](https://iweirdoi.github.io/inkword-releases/mobile.html) | 在浏览器中使用。先在电脑处理图片，靠 JSON 备份传到手机。 |

Windows 10/11 64 位用户下载一个 **Portable.exe** 就能用。在 Releases 下方展开 Assets 选择程序。GitHub 自动生成的 Source code ZIP 仅包含公开说明和示例。发布包没有数字签名，可用 [SHA256SUMS.txt](https://github.com/IweirdoI/inkword-releases/releases/download/v3.0.5/SHA256SUMS.txt) 核对文件。  

**版本更新**　先在旧版导出完整备份，再退出旧版。手机端换了网址。若旧网址仍能离线打开，请先在原浏览器导出备份，再到新网址恢复。恢复会替换当前记录，清理网站数据前请保留原副本。

**Upgrading**　Back up first. The mobile URL has changed. If your previous page still opens offline, export there in the original browser before restoring at the new address. Restore replaces the destination. Keep a copy before clearing site data.
[如何校验下载文件 / Check a download](docs/verify.md)

**第一次用？** 打开软件，跳过或看完引导。在「英语」里点「添加笔记原页」，选一张正面拍摄的清晰照片。勾选「导入后逐页识别、校对」，点导入。对照左侧原图修改右侧文字和释义，取消勾选页眉和误识别的行，再保存。回列表搜索单词，点原始笔记位置验证能否找回。

![英文原页与识别校对，左侧是原图，右侧为单词、短语和句子](docs/screenshots/ocr.png)

上图实测识别了 `serendipity`、`look forward to` 和 `Practice makes perfect.`。你可以下载这张[三行练习图片](https://github.com/IweirdoI/inkword-releases/blob/master/docs/example.png)先试一次。**一行一条、字迹清楚的英语笔记效果较好。** 手写别太潦草，英文和中文释义尽量排在同一行，行间留白。保存前请核对拼写，尤其是字母、数字和连字符。

<a id="lookup-zh"></a>

## 没有照片也能开始学英语

两个 Windows 版都有以下工具。在侧栏「查词与翻译」试查单词 **adapt** 和短语 **take into account**。想快速体验辨词，先收藏 **adapt**，再存入 **adopt** 和 **adept**，给三个单词各写一条不同的中文释义。

### 查单词、翻句子、收藏表达

| 查单词时看哪些信息 | 查到好用的表达怎么保存 |
| --- | --- |
| ![查 adapt，查看音标、词性、考试标签、词形变化和双语例句](docs/screenshots/lookup.png) | ![查询 take into account，译文下方可以查看来源、重译或收藏](docs/screenshots/translate-phrase.png) |

- **单词**　输入 `adapt`，点「查词 / 翻译」。本机词典按词条提供音标、词性、中文释义、考试标签、词形、双语例句。展开相关词，按义项查看同义词、反义词和派生词。启用兼容 API 后也可让模型补充释义和例句。点「朗读」听发音，可在设置里选美音、英音和语速。打开词条还能用联网词典补单词的音标、例句、来源和可用录音，核对后再保存。
- **短语和句子**　一次最多输入 5,000 个字符，可选自动识别、英译中或中译英。看译文下方的来源，常用短语可能直接命中本机资料。长句翻译首次使用某个方向时可能需要联网下载模型。也可在「翻译设置」接入兼容 API，重译后对照语境选用。
- **存入自己的词库**　上图中的 `take into account` 译为“把……考虑在内”。点结果下的「收藏」，检查类型，改成自己熟悉的释义，按行补最多 10 条例句及对应译文，勾选「日常积累」或自建词库，点「保存记录」。只有文字时也可以直接「手动录入」。

<details>
<summary>查看收藏时可以改哪些字段</summary>

![把短语、中文笔记和自己的双语例句存进日常积累](docs/screenshots/translation-save.png)

</details>

<a id="library-zh"></a>

### 英语词书、个人词库和原页回看

| 我想做什么 | 从哪里开始 |
| --- | --- |
| 从零准备考试 | 侧栏「英语词书」可离线翻页、搜索四级、六级和雅思参考词表。六级包含四级基础词。选中想学的词，点「收藏到词库」。设置里可选推荐范围和数量，每次最多推荐两个词。考试标签仅供参考。 |
| 把课堂笔记和阅读生词分开 | 「纸质笔记」放带图的内容，「日常积累」记随手遇到的表达，「错题本」记做错的题。「新建笔记本」或「整理与导入」可建文件夹和词库，改名、设颜色、置顶、拖放分组。多科目版可从「···」修改学科名。 |
| 一份笔记放进多个词库 | 勾选多条后点「整理所选」，也可在详情改归类。移出一本词库仍能在其他归类找到。删除记录会影响所有引用它的词库，删除原页也会删除关联条目。 |
| 找出总在查的词 | 在列表输原文、释义或原页名筛选。点「查询并计次」优先统计原文完全匹配的条目，若无则统计当前筛选结果。可按查询次数或页序排列，筛选「常查记录」「需巩固」「已收藏」，点星标留下重点。 |
| 回看老师当时怎么讲 | 从详情选择来源，点「查看笔记原页」跳到标记处。同一个词出现多次时，可逐处核对语境。也能切到「原页」按纸面顺序看，编辑拼写、音标、释义、例句和定位。只有图片时先识别并保存，或手动加检索词。 |

| 在参考词书里挑词 | 在个人列表查释义、来源和查询次数 |
| --- | --- |
| ![英语考试词书](docs/screenshots/exam.png) | ![个人词库里的单词、短语和句子](docs/screenshots/list.png) |

<a id="graph-zh"></a>

### 联想图里怎么区分相似的词

在「英语」打开词库，切到「联想图」，输入 `adapt`，点「查看关联」。图里的 **adopt**（采用、收养）和 **adept**（熟练的）容易拼混。要找与“适应、调整”相近的意思，看「同义词」里的 **adjust**。同义关系可能只适用于其中一个义项。

![以 adapt 为中心，分别查看易混词、同义词和上位词，节点会注明笔记已收录或参考词](docs/screenshots/graph.png)

- **沿着词找词**　点节点更换中心词，回看路径，或点「换一组关联」。可按词条查看词族、词根、易混词、同义词和上下位词等资料。勾选「拓展到考试范围外」可以继续探索。错题和邻近笔记提供的「待确认线索」由你决定是否建立联系。
- **加自己的记法**　先收藏中心词，点「个人联系」输入单词或短语，也可以从中心拖动连线到另一个节点。给 `adapt → adopt` 加一句“适应环境用 adapt，采用方案用 adopt”。可以编辑、移除、撤销和重做。
- **单独分享助记**　「导出个人图」只带个人联系。导入 JSON 前可预览重复和冲突，默认保留冲突的本地笔记。要带走原图和进度请用完整备份。[个人联想图操作与导入限制](docs/personal-graph.md)

<a id="study-zh"></a>

### 英语辨词和复习怎么选

| 想试试能否认对近形词 | 想试试能否自己想起答案 |
| --- | --- |
| ![英语辨词，给 adept 选择中文释义](docs/screenshots/quiz-live.png) | ![复习 adapt，显示答案后自行判断是否记住](docs/screenshots/review.png) |

**「英语辨词」练选择。** 打开「练习设置」，选词库、看英文选中文或看中文选英文，每组可选 5、10、20 题，也可排除已掌握的词。想混合出题选「均衡推荐」，还可选「随机回忆」「错词巩固」「未练新词」。每组同一词最多出一次，实际题数受词库大小限制。答错后看看自己的笔记和用法，答题记录会影响后续推荐。

**开始按钮点不了？** 当前练习范围至少要有 **两个中文释义能区分的英文单词**。一个单词加一个短语或句子仍然只有一个可用单词。先收藏 `adapt`（适应）和 `adopt`（采用），再检查词库范围、练习模式和已掌握筛选。

**「英语复习」或「学科复习」练回忆。** 先选学科，进入「今日回忆」，看题面或听英语发音，想好后点「显示答案」。想不起来就点「再学一次」，约一分钟后可再试。记牢后点「记住了」。这条记录会标为已掌握，移出待复习队列。请留意，复习页的「重置学习进度」会把**所有学科的全部条目**恢复为待复习，并保留查询次数。辨词答对一次后，仍可在复习里检验自己能否独立回想。

<a id="math-zh"></a>

### 数学怎么用

目前**整页自动按题分块还不可靠**，上下标、分式、矩阵和多行推导容易散开。更实用的方法是把纸面当作答案，把文字当作索引。进入「数学 → 错题本」，导入时取消逐页识别，在原页点「录入词条」，拖框圈住整道题，手动填上你能想起的关键词和易错点。图中“矩阵范数与谱半径”是手工写的检索词。

非英语学科可以手动录入知识点、摘要和笔记或题目。多行内容已被拆散时，可在校对页勾选属于同一题的几行，点「合并选中为一条」，再核对顺序。图表和复杂公式也可只保存框选位置、题名和易错点。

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

<a id="data-zh"></a>

### 再看几个常用操作

| 你的情况 | 操作 |
| --- | --- |
| 照片太淡、文字跨行 | 在原页试「增强照片清晰度」，可选本机 PaddleOCR，英文也可切换 Tesseract。拖框后点「识别框选」，对照原图修正。批量导入时可跳过重复页，暂停后再打开已保存的原页校对。非英语页可勾选多行，点「合并选中为一条」。 |
| 想用在线模型或自己的模型 | 打开「设置与数据 → 管理模型与 API」，选兼容服务，填 Base URL、模型 ID 和自己的密钥，启用、保存，再测试已保存的连接。支持本机兼容服务。需看图片时另选支持图像的模型并启用视觉 API。也能导入配套的本地文字检测和识别模型。[联网设置与图片发送范围](docs/guide.zh-CN.md#online) |
| 只想给同学一份词表 | 在词库里导出 JSON，对方用「导入词库」追加归类，文件不带原图和定位。整库搬家用完整备份，恢复前另存接收端现有内容。[备份区别与换盘](docs/guide.zh-CN.md#backup) |
| 想换磁盘或找回旧数据 | 「设置与数据」可打开或更改存储目录、迁移旧版记录、手动创建和恢复本地备份、清理缓存。每天首次修改前及删除、恢复前会保留已有数据的本地副本。查询次数和学习进度可分别重置。 |
| 日常设置和故障 | 可切换跟随系统、浅色或深色主题，调整语音、语速和考试推荐，重看新手引导和使用指南。[程序打不开、照片搜不到、翻译失败或没声音](docs/guide.zh-CN.md#faq) |

<a id="phone-zh"></a>

### 电脑做好笔记，手机怎么带走？

电脑「设置与数据 → 导出完整备份」→ 自己传 JSON → 手机「数据 → 恢复完整备份」。**恢复前先导出手机原有数据**。单文件上限 100 MB，超出时可只传词库，改用「追加导入词库」。手机端第一次联网打开，在「数据」等离线页面准备好。更换浏览器或清除网站数据前记得导出。

手机底栏可直接操作。

- **词库**　按原文或释义查找，手动添加、编辑、朗读或删除表达。
- **原页**　查看完整备份中的原图和定位。照片、PDF、幻灯片识别，以及模型翻译、考试词书、联想图和辨词请在电脑上操作。
- **复习**　先回忆，再看答案并自评。
- **数据**　建词库、导入导出、恢复上次替换或删除前的副本、申请持久存储。可把网页添加到主屏幕。手机录入后要带回电脑，请先备份电脑，再恢复手机导出的完整 JSON。两端独立修改时，完整恢复会覆盖接收端的修改。

<img src="docs/screenshots/mobile.png" width="270" alt="手机词库、搜索和手动添加"> <img src="docs/screenshots/transfer.png" width="270" alt="手机的数据与备份页">

## Inkword in English

Inkword lets you search a word or a label you wrote and jump straight back to its position on a notebook page. These editions have a **Chinese interface**. “English” describes the notebook workspace.

[Lookup and translation](#tools-en) · [Vocabulary](#library-en) · [Related words](#graph-en) · [Practice and review](#study-en) · [Phone transfer](#phone-en) · [Online setup](docs/guide.en.md#online) · [Troubleshooting](docs/guide.en.md#help)

| Edition | What to download | Who it fits |
| --- | --- | --- |
| English notes | [Windows x64 portable](https://github.com/IweirdoI/inkword-releases/releases/download/v3.0.5/Inkword-3.0.5-English-Windows-Portable.exe) | One English workspace for words, phrases and sentences, including Chinese glosses. |
| Multi-subject notes | [Windows x64 portable](https://github.com/IweirdoI/inkword-releases/releases/download/v3.0.5/Inkword-3.0.5-Multi-Windows-Portable.exe) | All English tools plus separate subject folders. Add keywords and draw boxes for worked problems. |
| Mobile companion | [Open in a browser](https://iweirdoi.github.io/inkword-releases/mobile.html) | Look up entries, view pages and review on the go. Transfer a JSON backup manually. |

Download one Windows executable from [Releases](https://github.com/IweirdoI/inkword-releases/releases/latest). It is unsigned. Verify its [SHA-256](https://github.com/IweirdoI/inkword-releases/releases/download/v3.0.5/SHA256SUMS.txt) before opening. The auto-generated ZIP contains the public guide and examples only. Pick a Windows EXE under Releases → Assets. On first launch, choose **英语 → 添加笔记原页**, select a [sample image](https://github.com/IweirdoI/inkword-releases/blob/master/docs/example.png), leave recognition enabled, check each row against the original and save. Search for a saved word and follow its source back to the page.

![Word, phrase and sentence saved against the original note](docs/screenshots/source.png)

<a id="tools-en"></a>

### Look up a word and save an expression

Both Windows editions include these tools. Try them with an empty library. Open **查词与翻译** in the sidebar and enter `adapt`. Then try `take into account`.

| Look up a single word | Translate a phrase and check its source |
| --- | --- |
| ![Local dictionary result for adapt with forms and an example](docs/screenshots/lookup.png) | ![Translation of take into account with a Save button](docs/screenshots/translate-phrase.png) |

1. **Listen and check usage.** The local dictionary can show pronunciation, parts of speech, Chinese meanings, exam tags, inflections, bilingual examples and related words by sense. Choose US or UK speech and playback speed in settings. From an entry, an optional online dictionary can add phonetics, examples, source links and available recordings for a single word. Check the result before saving. With a compatible API you can request extra definitions and examples.
2. **Translate phrases or sentences.** Choose automatic detection, English to Chinese or Chinese to English, up to 5,000 characters. Check the source under the result. Common expressions can come from built-in data. Local sentence translation may need an initial model download for each direction. With a compatible API enabled, phrases and sentences can use that service first.
3. **Keep the useful expression.** Click **收藏** under the English phrase’s Chinese translation. Edit the meaning, add up to ten matched examples and translations, select a book such as **日常积累** and click **保存记录**. You can also use **手动录入** to type an entry directly. [See the save form](docs/screenshots/translation-save.png).

<a id="library-en"></a>

### Build a vocabulary library and find the original context

| Goal | What to click |
| --- | --- |
| Start with a reference list | **英语词书** lets you browse and search offline CET-4, CET-6 and IELTS lists. CET-6 includes CET-4 basics. Use **收藏到词库** to add selected words to your own collection. Set the recommendation range and count (up to two words) in settings. Exam labels are study references. [Browse the exam screen](docs/screenshots/exam.png) |
| Organize personal notes | Use **纸质笔记** for paper, **日常积累** for everyday expressions and **错题本** for mistakes. Create books and folders, color, pin and drag them into groups. Select entries and use **整理所选** to organize several at once. One record can belong to multiple books. Removing a membership keeps the record. Deleting the record affects every book, and deleting a source page deletes the linked entries. |
| Find words you keep looking up | Filter by original text, meaning or page name. Submit **查询并计次** to count a lookup. Exact text matches take priority. Otherwise the filtered results get the count. Sort by page order or lookup count, star important items and filter by frequent lookups, words to strengthen or favorites. [See the list](docs/screenshots/list.png) |
| Recover the context | Choose an occurrence and click **查看笔记原页** to see its marked position. Switch between list and original pages. Correct spelling, pronunciation, notes, examples and page location. Save a searchable caption or checked recognition results for image-only pages. |

<a id="graph-en"></a>

### Explore related words in 联想图

Open an English collection, choose **联想图**, search for `adapt` and select **查看关联**. In the screenshot, **adopt** (take up or adopt) and **adept** (skilled) are spelling traps. **Adjust** shares a sense with **adapt**. Read the group label before learning a pair.

![The graph places adopt and adept under confusable spellings and adjust under synonyms](docs/screenshots/graph.png)

- Select a neighbor to make it the center, retrace your path, cycle suggestions or expand beyond the exam range. Available references include word families, roots, similar spellings, synonyms, antonyms, derivations and broader or narrower terms. You decide whether to keep a suggested link from a mistake or nearby note.
- Save the center word. Click **个人联系** or drag a line to a target. Add a word or phrase, label the connection and write a mnemonic, such as “adapt to a change, adopt a plan.” Edit, remove, undo or redo your links.
- Export your personal links as JSON. Preview duplicates and conflicts before importing, with local notes kept by default on conflicts. Use a full backup for page images and progress. [Personal graph instructions in Chinese](docs/personal-graph.md)

<a id="study-en"></a>

### Practice with choices or recall from memory

| 英语辨词 · Choose a meaning for adept | 英语复习 / 学科复习 · Recall adapt before revealing |
| --- | --- |
| ![Multiple-choice practice from a seven-word library](docs/screenshots/quiz-live.png) | ![Review after revealing the answer with audio and self-rating](docs/screenshots/review.png) |

**Multiple choice.** Open **练习设置** to pick a book, direction, 5, 10 or 20 questions, and whether to exclude mastered words. Choose balanced recommendations, random recall, mistakes or untried words. Each target appears once per set at most. Answers guide future practice. A correct choice alone leaves the word available for review.

**Start disabled?** Save at least **two individual English words with different Chinese meanings** in the selected pool, such as `adapt` (适应) and `adopt` (采用). A phrase or sentence cannot serve as the second word. Check the book, mode and mastery filter if the pool is still too small.

**Recall.** Select a subject, open **英语复习** in the English edition or **学科复习** in Multi, and try to answer before pressing **显示答案**. Listen to an English entry or check your own examples. Choose **再学一次** to try again in about a minute or **记住了** to mark it mastered and remove it from the queue. The review screen’s **重置学习进度** returns **all entries across subjects** to review and preserves lookup counts.

### Capture, storage and optional online features

- **Capture.** Clear handwriting with one item per line works best. Keep each meaning beside its English entry. Check every candidate before saving. Desktop accepts images, PDF, PPT and PPTX. Presentations require desktop PowerPoint on Windows or LibreOffice. Slides are stored as still images.
- **Math.** Automatic question grouping is unreliable. Draw a box around the problem, enter a searchable title and use it to find the original derivation later. The highlighted box below was placed manually.
- **Privacy.** Both Windows editions use the same local data directory by default. Export a full backup before changing devices. Restore replaces the current library. The mobile page uses local browser storage. Online lookups, initial translation model downloads and optional vision services have different network requirements. [Read the full English guide](docs/guide.en.md) before sending a page to an external provider.

- **Import and correct.** Select, drag or paste images. Each batch accepts up to 30 files totaling 300 MB, with a 20 MB limit per photo. Duplicate pages can be skipped. Resume checking from a saved page. Try photo enhancement, built-in PaddleOCR, Tesseract for English, a manually drawn region or a compatible custom detector and recognizer. Merge selected lines during non-English proofreading. Keep the original documents separately.
- **Subjects.** Rename subjects with **···** in the Multi edition. Add knowledge points, summaries and problems. For a formula or diagram, save the entire marked area with a short title you can recall. [See an example search](docs/screenshots/search.png) and [its original location](docs/screenshots/locate.png).
- **Online setup.** Go to **设置与数据 → 管理模型与 API**. Choose a compatible service, set the base URL, model ID and key, enable the API, save and test the saved connection. Compatible local servers also work. Model-assisted definitions, examples and proofreading use selected text. Enable vision separately for image input. The selected provider receives the current page or crop and may charge for requests. Choose a local engine for private pages. [Connection and model instructions](docs/guide.en.md#online)
- **Settings and recovery.** Switch between light, dark and system themes, replay onboarding, change voice and speed, reopen the guide, move the data directory, migrate old records, create or restore local snapshots and clear caches. Reset lookup counts and learning progress separately. Export a book to append text and categories on another device. Use a full backup for images, positions, links and progress. [Backup and migration steps](docs/guide.en.md#backup) · [Troubleshooting](docs/guide.en.md#help)

![Manually indexing the second problem in a handwritten numerical analysis note](docs/screenshots/math.png)

For problems and suggestions, use [Issues](https://github.com/IweirdoI/inkword-releases/issues), [2312809203@qq.com](mailto:2312809203@qq.com) or QQ 2312809203. Please read the [Issue and PR guidelines](CONTRIBUTING.md) and remove private notes, backups, local paths and keys before posting.

<a id="phone-en"></a>

### Phone transfer

Choose **导出完整备份** on the PC, transfer the JSON privately, then **数据 → 恢复完整备份** on mobile. Back up the destination first. Full restore replaces its contents. The phone accepts up to 100 MB per file. Use wordbook import for smaller, text-only additions. Wait for offline readiness on the first online visit.

Use **词库** to search original text or meanings, add, edit, listen to and delete entries. **原页** displays transferred images and positions. **复习** lets you reveal and rate answers. In **数据**, create books, request persistent storage or recover the copy kept before the last replacement or deletion. Add the site to your home screen after offline setup. Use Windows for document recognition, model translation, exam lists, association graphs and multiple choice. To bring mobile edits back, first back up the PC, then restore the phone’s full export on the PC. The two copies do not merge automatically. [Mobile screen](docs/screenshots/mobile.png) · [Backup screen](docs/screenshots/transfer.png)

## 下载与声明 / Downloads and notices

[核对下载文件 / Verify downloads](docs/verify.md) · [第三方许可 / Third-party notices](THIRD_PARTY_NOTICES.md) · [个人联想图 / Personal graph](docs/personal-graph.md)

两种桌面版从同一版本构建，手机轻量版独立构建。演示截图使用临时资料库。下载后从空白记录开始，已在这台电脑上使用过的用户会重新读到自己的本地资料。

Both desktop editions come from the same revision. Mobile is a separate web build. The screenshots use a temporary demonstration library. A fresh profile starts empty. An existing profile reopens its own local notes.


本仓库提供下载、使用指南、反馈与示例。桌面端应用源码保存在私有仓库。GitHub 自动生成的 ZIP 只有公开资料。

This repository distributes builds and documentation. Desktop application sources are private. For Windows, choose an EXE in Releases.
