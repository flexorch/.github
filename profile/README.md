## FlexOrch

Turn unstructured documents into LLM-ready datasets — automatically.

Upload a PDF, DOCX, invoice, or spreadsheet. Get back structured fields, PII masked, quality scored, and ready to fine-tune or index.

[flexorch.com](https://flexorch.com) · [docs.flexorch.com](https://docs.flexorch.com) · [app.flexorch.com](https://app.flexorch.com)

---

### Open Source

**[flexorch-audit](https://github.com/flexorch/flexorch-audit)** — Zero-dependency PII detection, quality scoring, and noise analysis for documents. Covers 46 PII types across TR, EU, and US jurisdictions. No model required.

```bash
pip install flexorch-audit        # Python
npm install @flexorch/audit       # TypeScript / Node.js
```

[GitHub (Python)](https://github.com/flexorch/flexorch-audit) · [GitHub (JS)](https://github.com/flexorch/flexorch-audit-js) · [PyPI](https://pypi.org/project/flexorch-audit/) · [npm](https://www.npmjs.com/package/@flexorch/audit) · [Docs](https://docs.flexorch.com/open-source/overview)

---

**[flexorch-sdk](https://github.com/flexorch/flexorch-sdk)** — Python and TypeScript SDKs for the FlexOrch platform API. Process documents, poll jobs, build datasets, and export results in a few lines.

```bash
pip install flexorch-sdk          # Python
npm install @flexorch/sdk         # TypeScript / Node.js
```

[GitHub (Python)](https://github.com/flexorch/flexorch-sdk) · [GitHub (JS)](https://github.com/flexorch/flexorch-sdk-js) · [Docs](https://docs.flexorch.com/sdk/python/quickstart)

---

**[flexorch-mcp](https://github.com/flexorch/flexorch-mcp)** — MCP server for FlexOrch. Connect Claude, Cursor, or any MCP-compatible agent to your document pipeline.

```bash
pip install flexorch-mcp
```

[GitHub](https://github.com/flexorch/flexorch-mcp) · [PyPI](https://pypi.org/project/flexorch-mcp/) · [Quickstart](https://docs.flexorch.com/mcp/quickstart)

---

### Platform

The FlexOrch platform processes documents through a deterministic + LLM pipeline:

```
Upload → Classify → Extract → PII detect & mask → Quality score
→ Export  JSONL · CSV · Parquet · Markdown · RAG · HuggingFace
```

9 extraction schemas: invoice, expense report, purchase order, payroll, bank statement, sales proposal, budget, delivery note, tax declaration.

KVKK & GDPR-aligned · EU-hosted (Hetzner, Germany) · No model training on customer data.

[Get started free →](https://app.flexorch.com/signup)

---

Use `flexorch-audit` locally — free, zero dependencies — to detect PII, score quality, and redact text before it reaches your models.

When you need to go further — parse raw PDFs and DOCX files, run batch pipelines, connect cloud storage, build exportable datasets, and manage team access — that's FlexOrch Cloud.

---

### Documentation

Full API reference, guides, and SDK docs at [docs.flexorch.com](https://docs.flexorch.com).
