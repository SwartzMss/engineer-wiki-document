# Engineer Wiki Document

独立的 Python 文档解析组件，为 Engineer LLM Wiki、Engineer Wiki Web 及其他工具提供一致的 DOCX 解析能力。

本仓库是解析器的唯一实现来源。它不依赖 Engineer Wiki Web，也不包含任何 Wiki 业务逻辑。

## 能力范围

- DOCX 正文段落和标题样式。
- 表格单元格。
- 可读取的页眉、页脚及其中的表格。
- 原始文件 SHA-256、解析器版本和稳定的原文 Locator。
- 按关键字搜索内容块，并返回原始 Locator。
- 本地离线解析，不访问网络，不修改原始文档。

暂不支持旧版 .doc、PDF、图片 OCR 和复杂嵌套对象的完整提取。

## 安装

### 在线安装

在仓库根目录执行：

~~~bash
python -m pip install .
~~~

开发模式：

~~~bash
python -m pip install -e ".[dev]"
~~~

安装时 pip 会根据项目元数据自动安装 python-docx 及其依赖（包括 lxml），并注册 engineer-wiki-document 命令。使用者不需要单独安装或调用 python-docx。

### 离线安装

在一台可以访问 Python 包索引的机器上，使用**目标机器相同的操作系统、CPU 架构和 Python 主次版本**构建离线包：

~~~bash
python scripts/build_offline.py
~~~

默认生成：

~~~text
dist/offline/
├── wheelhouse/
│   ├── engineer_wiki_document-0.1.0-py3-none-any.whl
│   ├── python_docx-*.whl
│   ├── lxml-*.whl
│   └── 其他运行时依赖.whl
├── manifest.json
└── INSTALL.md
~~~

将整个 dist/offline 目录复制到内网机器，进入该目录，在目标 Python 环境中执行：

~~~bash
python -m pip install --no-index --find-links=wheelhouse engineer-wiki-document
~~~

Windows PowerShell：

~~~powershell
py -3.11 -m pip install --no-index --find-links=wheelhouse engineer-wiki-document
~~~

离线包中的 lxml 是平台相关的二进制 Wheel，因此不要把 Windows 的 wheelhouse 用于 Linux，反之亦然。Python 主次版本也应匹配。CI 会为 Windows / Linux、Python 3.11 / 3.12 / 3.13 分别构建离线包，可在 GitHub Actions 的 Workflow Artifacts 中下载对应产物。

离线安装不需要 Git、网络或额外的解析脚本；wheelhouse 已包含本工具及全部运行时依赖。不要将 dist/offline 中的 Wheels 混合不同平台的产物。

## 命令行

搜索 DOCX 内容块：

~~~bash
engineer-wiki-document search path/to/design.docx "startup"
~~~

解析完整文档为 JSON：

~~~bash
engineer-wiki-document parse path/to/design.docx
engineer-wiki-document parse path/to/design.docx --output result.json
~~~

查看版本和帮助：

~~~bash
engineer-wiki-document --version
engineer-wiki-document --help
~~~

输出为 UTF-8 JSON。默认写入 stdout；只有指定 --output 时才写入文件。

## Python API

~~~python
from engineer_wiki_document import (
    DocumentParserError,
    parse_document_bytes,
    parse_document_path,
    search_document,
)

parsed = parse_document_path("design.docx")
matches = search_document(parsed, "startup")

# 对已有原始 bytes 进行解析时，显式传入文件名以确定格式。
# parsed = parse_document_bytes(raw_bytes, "design.docx")
~~~

主要输出字段：

- source.filename、source.format、source.size、source.sha256。
- parser、parser_version、parser_backend。
- blocks[]：每个内容块包含 locator、kind、text，必要时包含标题级别或表格坐标。

Evidence 应同时绑定原始文件路径、不可变 Source Revision、原始文件 SHA-256 和 block Locator。解析后的文本不能替代原始文件，也不能把 JSON 行号当成原文位置。

## 资源限制与失败处理

- 默认单个原始文件上限 64 MiB，内容块上限 100,000。
- DOCX 容器检查 ZIP 条目数量、解压总大小、单条目大小和压缩比。
- 不支持的格式、损坏文件和超限文档返回 DocumentParserError；CLI 返回非零退出码。
- 解析器不会自动忽略失败文档。调用方必须把失败项纳入未读取或未核验范围。

## 开发与测试

~~~bash
python -m pip install -e ".[dev]"
python -m pytest
python scripts/verify_offline_install.py
~~~

CI 在 Windows 和 Ubuntu 上测试 Python 3.11 / 3.12 / 3.13，并验证离线 wheelhouse 能在无索引环境中完成安装和 DOCX 解析。

## 许可证

MIT
