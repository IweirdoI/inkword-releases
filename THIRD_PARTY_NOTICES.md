# Third-party notices / 第三方声明

Inkword includes the following open-source components. These licenses apply to the respective third-party components, independently of the application source license.

## OCR models and SDK

- PaddleOCR PP-OCRv5_mobile_det and PP-OCRv5_mobile_rec ONNX models, PaddlePaddle Authors, Apache License 2.0. Official distribution: https://github.com/PaddlePaddle/PaddleOCR and https://huggingface.co/PaddlePaddle . Models are unmodified; tar archives are copied into the offline package. SHA-256 digests and source URLs are pinned in scripts/prepare-paddle.mjs and dist/paddle/models.json.
- @paddleocr/paddleocr-js 0.4.2, PaddlePaddle Authors, Apache License 2.0. https://github.com/PaddlePaddle/PaddleOCR/tree/main/paddleocr-js . Official worker is distributed unmodified. The application routes inference to that dedicated worker; its main-thread bundle uses an OpenCV guard to avoid loading a duplicate runtime.
- Tesseract.js and English trained data, Apache License 2.0. https://github.com/naptha/tesseract.js and https://github.com/tesseract-ocr/tessdata . Included as an optional English compatibility engine.
- ONNX Runtime Web, Microsoft Corporation, MIT License. https://github.com/microsoft/onnxruntime . WASM runtime assets are copied unmodified from the npm package.
- OpenCV.js, OpenCV contributors, Apache License 2.0. https://github.com/opencv/opencv . Bundled in the official PaddleOCR worker.
- Clipper, Angus Johnson, Boost Software License 1.0. https://www.angusj.com/delphi/clipper.php . Used by the PaddleOCR SDK.
- js-yaml, Vitaly Puzrin and contributors, MIT License. https://github.com/nodeca/js-yaml . Used by the PaddleOCR SDK.

## Desktop runtime

Electron, MIT License, includes Chromium, Node.js and SQLite and their corresponding third-party notices. Electron's LICENSE and LICENSES.chromium.html are included with the packaged runtime.

Full additional license texts are included in resources/licenses in the application archive. No user notebook photographs, vocabulary records, backups, API keys or developer-specific data directories are included in the release package. Models are bundled for local CPU inference; model confidence is not a measurement of recognition accuracy on a user's notes.

## Optional dictionary enrichment

Free Dictionary API (https://dictionaryapi.dev/) supplies optional word definitions, IPA, example sentences and recording URLs. The application preserves each saved entry's source URLs and returned license metadata; recordings retain separate license metadata when provided. Dictionary content is not bundled as a developer vocabulary database and is fetched only on the user's explicit lookup. Sources are credited in the word detail and example review views. These content licenses are independent of the application license.

## Offline spelling and local recommendations

NSpell 2.1.5 (MIT), https://github.com/wooorm/nspell . US and British English Hunspell dictionaries from dictionary-en-us and dictionary-en-gb (MIT/BSD terms as distributed in their full license files). Dictionary and NSpell license texts are included under resources/licenses. The app's small word-relation table is an independently authored learning reference; it is not a complete thesaurus or an evaluation corpus.


## Offline reference wordbooks

ECDICT, https://github.com/skywind3000/ECDICT , upstream MIT License (Copyright (c) 2025 Linwei), revision 39cfb9672c0906b63569e0453c2e6abfb9ab182a. A filtered subset of translations, phonetics and examination tags is included in resources/dictionary/exam.json. License text: resources/licenses/ECDICT-LICENSE.txt. Build script, pinned revision, counts and SHA-256 manifest are included in this project. Six-level reference list includes CET4-tagged entries. These are upstream reference tags, not a claim to reproduce the latest official examination syllabus or a commercial dictionary. No commercial app's UI assets, recordings or paid wordbooks have been copied. Small authored glosses and OCR confusion hints are labelled separately.

The lookup view also uses ECDICT parts of speech and inflections. It displays original ECDICT examination tags, including IELTS. The CET-6 browsing list includes the CET-4 foundation.

The compressed companion index resources/dictionary/phonetics.json.gz contains additional phonetic transcriptions from the same pinned ECDICT source and license. It extends local IPA lookup beyond the examination subset and adds no examination tags or invented transcriptions.

Princeton WordNet 3.0 supplies sense glosses, synonyms, antonyms and derivational relations. The filtered derivative dataset is in resources/dictionary/wordnet.json. It was generated from the WordNet 3.0 corpus distributed with NLTK data. The archive SHA-256 is stored in the dataset. The complete original license is in resources/licenses/WORDNET-LICENSE.txt. Source: https://wordnet.princeton.edu/ . Licence: https://wordnet.princeton.edu/license-and-commercial-use .

The exam association graph in resources/dictionary/exam-graph.json is a separate derived index of WordNet senses, derivations, antonyms and broader/narrower terms, plus ECDICT inflections. Only terms present in the bundled reference dictionary are indexed.

## Machine translation runtime and optional model downloads

The desktop packages include the Transformers.js runtime. The worker may fetch the language-direction model on demand from the configured mirror. Reference revisions and credits are provided below.

- University of Helsinki Language Technology Research Group, OPUS-MT English to Chinese, Apache-2.0. Original model and credits: https://huggingface.co/Helsinki-NLP/opus-mt-en-zh . This distribution uses the Xenova quantized ONNX conversion from https://huggingface.co/Xenova/opus-mt-en-zh .
- University of Helsinki Language Technology Research Group, OPUS-MT Chinese to English, CC BY 4.0. Original model and credits: https://huggingface.co/Helsinki-NLP/opus-mt-zh-en . This distribution uses the Xenova quantized ONNX conversion from https://huggingface.co/Xenova/opus-mt-zh-en . Licence: https://creativecommons.org/licenses/by/4.0/ .
- Transformers.js 3.8.1, Hugging Face, Apache-2.0, https://github.com/huggingface/transformers.js . The runtime bundle uses ONNX Runtime Web. Licence copies are in resources/licenses. The model manifest records the pinned conversion revisions and SHA-256 hashes.

## PDF import

PDF.js (pdfjs-dist 6.5.438), Mozilla contributors, Apache License 2.0. https://github.com/mozilla/pdf.js . The local distribution includes the library license, character maps, font, ICC profile and decoder licenses in dist/pdfjs.
