# Ali Almarhoun

This repository hosts my website configuration and the following open-source project.

## Arabic EPUB Toolkit

[Project documentation and source](arabic-epub-toolkit/README.md)

A local, dependency-free Python toolkit for Arabic text normalization, reflowable
RTL EPUB creation from a small Markdown manuscript format, and provenance-aware
JSONL export for search and retrieval. The original Arabic reading text and
diacritics are preserved; normalization creates a separate search representation.

Version 0.1.0 includes a CLI, a Python API, original demonstration text, 23 tests,
and Linux/Windows CI across Python 3.10-3.14. The demo passes EPUBCheck with no
errors or warnings. PDF extraction and OCR remain future work.

```sh
git clone https://github.com/AliAlmarhoun-mse/AliAlmarhoun-mse.github.io.git
cd AliAlmarhoun-mse.github.io/arabic-epub-toolkit
python -m pip install -e .
python examples/run_demo.py
```

The toolkit code is available under the [MIT license](arabic-epub-toolkit/LICENSE).
That license applies to the toolkit directory; it does not relicense unrelated
website content or books supplied by users.

