# Inkword field guide · 3.0.5

[Download](../README.md) · [中文版](guide.zh-CN.md) · [Import a page](#first) · [Handwritten math](#math) · [Network and privacy](#online) · [Backups](#backup) · [Troubleshooting](#help)

## Choose a workspace

| Device | Download or open | What you get |
| --- | --- | --- |
| Windows 10/11 x64 | [English notes](https://github.com/IweirdoI/inkword-releases/releases/download/v3.0.5/Inkword-3.0.5-English-Windows-Portable.exe) | A single English workspace including Chinese meanings, phrases, sentences and English learning tools. |
| Windows 10/11 x64 | [Multi-subject notes](https://github.com/IweirdoI/inkword-releases/releases/download/v3.0.5/Inkword-3.0.5-Multi-Windows-Portable.exe) | The same English workspace plus separate subject areas such as mathematics, physics and history. |
| iPhone, iPad, Android or a modern browser | [Mobile web app](https://iweirdoi.github.io/inkword-releases/mobile.html) | Lookup, original pages from a backup, manual entries, review and data transfer. |

The interface is in Chinese. Choose one portable EXE from the release assets. The auto-generated ZIP contains the public guide and examples only. Pick a Windows EXE under Releases → Assets. Windows binaries are unsigned. Check [SHA-256 sums](https://github.com/IweirdoI/inkword-releases/releases/download/v3.0.5/SHA256SUMS.txt) before launch. If the hash differs, discard the file and download it again from the release page. This release targets Windows x64. Other systems can use the [mobile companion](https://iweirdoi.github.io/inkword-releases/mobile.html).

Both portable programs use the same Windows profile by default. Export a full backup and close the running edition completely before switching. The English view hides other subject shortcuts. Restores and resets can affect the shared library. The EXE contains the application, while the notes live in a separate directory. Use separate Windows accounts for separate learners.

| English notes | Multi-subject notes |
| --- | --- |
| ![Single subject navigation](screenshots/english.png) | ![Separate subject folders](screenshots/multi.png) |

<a id="first"></a>

## 1. Try three entries

1. Save [the sample PNG](../docs/example.png). In **英语** (English), select **纸质笔记** (paper notes), then **添加笔记原页** (add a page). Pick the image or drop it onto the library. Pasting a screenshot also works.
2. Remove any unwanted files with ×. Keep **导入后逐页识别、校对** (recognize and check each page) enabled and click **导入**. The first local run can take time. To save pages for later, turn that checkbox off. Reopen a page under **笔记原页** and click **识别这一页** when ready.
3. Select a row on the right to see its position. Correct its spelling, meaning, pronunciation and type. Uncheck page numbers, headers or accidental lines. Add missing items by hand. Use **保存选中的词条** (save selected entries) or **保存并识别下一页** (save and continue). **稍后校对** stops the queue but keeps the pages.
4. Type `look forward to` or its Chinese gloss into the library search field and click **查询并计次** (search and count). Open the result and select **查看笔记原页** to revisit the marked area. **手动录入** also works without a photo.

![Mixed desktop file import](screenshots/upload.png)

![Actual recognition on a word, a phrase and a sentence](screenshots/ocr.png)

### Get a cleaner result

Keep the page flat, light it evenly and keep the camera parallel to it. Zoom in before importing. If pencil strokes have vanished or glare covers a word, retake the photo. Write clearly, leave space between lines and keep a meaning next to its English item. Avoid arrows through the text and overlapping columns. Try one page first.

Check `I / l / 1`, `O / 0`, apostrophes, hyphens and missing spaces even when confidence looks high. Compare results with and without **增强照片清晰度** (enhance image). To capture one item across several lines, open **录入词条**, drag a rectangle over the page, wait for the result, correct it, and save. Redraw the rectangle or choose **识别框选** to retry. Review spelling suggestions yourself, especially names.

![Checking stored entries against the source](screenshots/source.png)

### File requirements

| Input | What to expect |
| --- | --- |
| JPG/JPEG, PNG, WEBP, GIF, BMP, AVIF | Up to 20 MB and 50 million pixels per photo. Convert HEIC, animated or unsupported images to a still JPEG or PNG first. |
| PDF | The first page and count appear in the preview. Each page becomes an image, including for text PDFs. Unlock encrypted files first. Split large scans into chapters. |
| PPT, PPTX | Install desktop PowerPoint on Windows or LibreOffice. Conversion runs locally when you click import. Hidden slides are included. Animations and sound are lost. If fonts shift or conversion fails, export the desired pages to PDF in your office application. |
| JSON | Use the backup, wordbook or personal graph importer matching the exported file. |

A batch accepts **30 files, 300 MB total**. A PDF or slide deck counts as one file. A converted document can occupy considerably more disk space. Inkword stores page images with the file stem and page numbers. Keep original documents separately. Identical page images in the same target book are skipped. Stopping keeps pages already saved. If you stop during slide conversion, wait for that conversion to finish. Retry failed files after checking the reported page number.

<a id="math"></a>

## 2. Index a math problem by hand

**Automatic grouping into complete problem blocks is unreliable.** A single derivation may split into many candidates. Fractions, matrices, roots, superscripts and subscripts often lose their layout. Use the image as the reference and the text as a searchable index.

1. In Multi, choose **数学 → 错题本** (Math → Mistakes), import the page with automatic recognition off, and choose **录入词条**.
2. Drag around the question and the steps you want to revisit. Wait for any recognition to finish. Replace fragmented text with a title such as **矩阵范数与谱半径** (matrix norms and spectral radius). Add the question number and a hint in the notes field. Check the destination and save.
3. Search for **谱半径** in Math. Open the result, then its original page. The highlighted area is the box you drew. Search relies on saved text, so pick words you will remember. A photo alone does not supply the title.

![A manually labelled handwritten problem](screenshots/math.png)

| Search by a saved keyword | Open the corresponding page |
| --- | --- |
| ![Search result](screenshots/search.png) | ![Original formula and working inside the saved rectangle](screenshots/locate.png) |

If you already ran OCR, select related lines in the non-English correction view and choose **合并选中为一条**. Check the order and symbols again. Use the same approach for a paragraph, circuit diagram or chemistry problem. Multi has ten subject slots. The ··· control changes the displayed subject name. Renaming does not turn a subject into an English vocabulary workspace.

## 3. Organize a library

- **Scope.** Pick a subject and a book first. Use **纸质笔记** for paper sources, **日常积累** for everyday expressions and **错题本** for errors. Check the current scope if a saved item seems missing.
- **Folders and books.** Use **新建笔记本** or **整理与导入**. Name, color, pin and nest groups. Drag to organize, select several items and choose **整理所选**, or edit membership in a detail view. One entry can belong to several books. Removing a book removes its classification. Deleting an entry affects every book using it.
- **Search.** Filter by type, frequent lookups, items needing work or starred entries. Sort by page or lookup count. Clear the search, scope and book filters to see more. Searching the personal library and looking up an unfamiliar word in the dictionary are separate actions.
- **Details.** Edit wording, meaning, type, examples, pronunciation and location. Star a record, change its memberships or jump to its source. Rename or renumber a page as needed. Deleting a page also removes its linked records. Check the backup first.
- **Views.** The list is useful for search. The paper view groups entries by source. The original pages section also shows pages that have no entries yet. Manual entries may have no source.

![Saved list with lookup counts and source links](screenshots/list.png)

## 4. English study tools

| Tool | How to use it |
| --- | --- |
| 查词与翻译 · Lookup and translation | Look up an English word for local meanings, phonetics, word class, forms and exam tags. Choose automatic, English to Chinese, or Chinese to English for longer text. Check the source label and save selected results. |
| Dictionary, examples and audio | Get additional IPA, examples and recordings online for a single word. Review before saving. Edit your own translation or example. System speech depends on installed voices. Choose US/UK and rate in settings. |
| 英语词书 · Exam references | Browse CET-4, CET-6 or IELTS and collect individual entries into a book. CET-6 includes the CET-4 foundation. Adjust recommendation level and count in settings. These are reference tags, not an official current syllabus. |
| 联想图 · Associations | Switch an English book to graph view, explore neighbors or change the center. Save a central word, then add a personal connection, drag a link, edit its label or mnemonic, remove it, undo or redo. Reference edges are read-only. Confirm suggestions before saving. Export or preview a personal graph JSON separately, up to 5 MB. |
| 英语辨词 · Practice | Prepare at least two single words with distinguishable meanings. Choose books, direction, group size, balanced, random, mistakes or new words and optionally exclude mastered items. Correct answers influence scheduling. Mastery is a separate decision. |
| 复习 · Review | Choose the subject, recall before revealing, then rate your answer. The review reset returns all entries across subjects to review and keeps lookup counts. |
| 设置与数据 · Settings | Change appearance, voice, speech rate or recommendations. Reopen the usage guide, manage models, locate your data directory, export or restore, clear caches and reset counters or study progress separately. |

| Reference vocabulary | Practice with too few eligible single words |
| --- | --- |
| ![Exam wordbooks](screenshots/exam.png) | ![A word plus a phrase and a sentence cannot create two word choices](screenshots/quiz.png) |

<a id="online"></a>

## 5. Local use and optional online services

Local note storage, search, built-in OCR, dictionaries and review work without signing in or purchasing a key. On first use of machine translation in a language direction, the app may download OPUS-MT weights through a Hugging Face mirror and cache them. Try a sentence in both directions while connected, then retry offline. Clearing caches or changing profiles may trigger downloads again. A single-word dictionary lookup uses local reference data. Explicit online dictionary enrichment contacts Free Dictionary API with the word. Playing online audio or following a source link contacts the corresponding host.

**Connecting an optional model**

1. Open **设置与数据 → 管理模型与 API** and scroll down. Pick a preset or supply an HTTPS base URL for an OpenAI-compatible Chat Completions endpoint. Inkword appends `/chat/completions` if needed. Use the actual model ID and a key from your provider. Local Ollama often uses `http://127.0.0.1:11434/v1`, LM Studio `http://127.0.0.1:1234/v1`. Start the server and load a model first. Loopback HTTP is accepted. Leave the key blank only for a service that allows it.
2. Enable the API, click **保存 API 配置**, then **测试已保存的连接**. A changed base URL clears the previous key. Try a harmless phrase. Look at the displayed source. A working text test does not establish image support.
3. For image input, enable **视觉 API** only with a vision-capable model. Only enable JSON mode if supported. A full-page request sends the page, a selection sends that area. Translation, model examples and assisted proofreading send the relevant text. The provider may charge for requests and retain input. Check its terms. Choose a specific local OCR engine for sensitive work. Automatic mode can fall back locally on failure.
4. Disable the service with **关闭 API** and remove any saved key with **清除密钥**. Keys can remain in the current session or be encrypted using Windows desktop storage when selected. The optional `INKWORD_API_KEY` environment variable must be removed separately. Do not include keys in support reports.

![The API form with its key field empty](screenshots/api.png)

To install local OCR models, supply compatible PaddleOCR.js DB detection and CTC recognition TAR files, each containing `inference.onnx` and `inference.yml`, up to 250 MB combined. Set a name, validate, import, then select the default or choose per page. For an incompatible model, switch back to the built-in engine. Keep the model archives for migration.

<a id="backup"></a>

## 6. Back up before changing anything

On Windows the default folders are `%APPDATA%\Inkword` for SQLite, page images, OCR caches and local backups, and `%APPDATA%\InkwordConfig` for configuration. Check **设置与数据 → 打开数据目录** for the active path. Moving the EXE alone does not move your work. Reinstalling may reopen your own data.

| Task | File | Import behavior |
| --- | --- | --- |
| Transfer the library with photos, locations, groups, progress and personal links | **导出完整备份** (full JSON backup) | **恢复备份** replaces current data. Preserve a separate export first. Keep original PDF/PPT, model files and API settings separately. |
| Add entries without photos | Wordbook export under **导出** | Wordbook import appends a new book. Identical entries may be reused. Up to 100 MB. |
| Share only learning links | Personal graph JSON | Preview additions, duplicates and conflicts. The default keeps existing notes. Up to 5 MB. |

- **Move to another PC.** Export a full backup, transfer it privately, back up the destination, then restore. Check entry counts, photos and one saved location. Desktop restore requests are limited to 500 MB. Large JSON backups can exceed this after image encoding.
- **Move to another disk.** Use the storage migration tool, select an empty directory, preview the plan and wait for completion. The database alone does not include the photos. Legacy browser migration requires the original browser profile and origin.
- **Maintenance.** The app keeps up to 20 local snapshots, including before the first change of a day with existing data, deletion and restore. Save an independent copy on another device. Check and compact storage, clear caches, reset lookup counts, reset progress and erase all data are separate operations. A backup may contain entire pages. Keep it private.

## 7. Take a copy to your phone

**Upgrading**　Back up first. The mobile URL has changed. If your previous page still opens offline, export there in the original browser before restoring at the new address. Restore replaces the destination. Keep a copy before clearing site data.

1. From the desktop, export a full JSON backup. Transfer it yourself. Open the [mobile page](https://iweirdoi.github.io/inkword-releases/mobile.html) in a normal browser, use **数据** and wait for the offline-ready message. Add it to the home screen if supported. Test a second launch offline. Use the mobile link above and bookmark it.
2. Export existing phone data first. Choose **恢复完整备份** and select a file of at most **100 MB**. Large photo collections may exceed the limit. For just words, use **追加导入词库** instead. A replace/delete recovery copy is also available in the data panel.
3. **词库** searches and edits entries, reads aloud and adds expressions. **原页** displays backed-up photos and locations. **复习** lets you recall, reveal and rate. **数据** manages books, import/export, persistent storage and offline page caching. Desktop handles OCR, slides, PDF, graphs, full exam resources, quizzes and translation.
4. To return to Windows, export a new full backup on the phone and restore on the desktop. Work on one device at a time. Changes are not merged automatically. Give each export a date.

<img src="screenshots/mobile.png" width="270" alt="Mobile vocabulary library"> <img src="screenshots/transfer.png" width="270" alt="Mobile data and restore controls">

Mobile uses IndexedDB in the current browser and origin. Changing browser, address or device, clearing site data, private browsing or storage eviction may hide or erase notes. Request persistent storage and export backups regularly. Clearing the offline page cache requires a fresh connection. The web edition was checked in a desktop Chromium phone-size viewport. Device-specific installation and file pickers still need real-device feedback.

<a id="help"></a>

## 8. Troubleshooting

| Symptom | Check first |
| --- | --- |
| No EXE in my download | Open Release assets and choose a Portable.exe. The automatic source archive contains the documentation and examples. |
| The old window opens | Close the running edition before opening the other. Both share the single-instance lock. |
| Imported a page but search returns nothing | Confirm you saved at least one checked record. Select the right subject and clear filters. Add keywords manually to image-only pages. |
| OCR is slow or joins columns | Try a single straight photo, compare enhancement on/off, select one row or switch engines. Try Tesseract on English. |
| Slides fail or the layout changes | Check for passwords, missing fonts and installed office software. Export a PDF yourself. |
| Translation fails while word lookup works | Download the direction model once online or check the API URL, available model, key, quota, JSON and vision settings. Local dictionary entries are separate. |
| Silent audio | Check the system voice pack, selected accent and volume. Network recordings may be unavailable. |
| Mobile is blank after switching browsers | Reopen the same address and original browser. Restore the latest full backup if needed. Wordbook-only imports contain no images. |
| Data survives reinstall | Open the data directory. Reinstalling the application can leave the existing profile intact. Back up before clearing or restoring. |

[Report a problem](https://github.com/IweirdoI/inkword-releases/issues/new/choose) · [Email](mailto:2312809203@qq.com) · QQ 2312809203 · [Issue and PR rules](../CONTRIBUTING.md)
