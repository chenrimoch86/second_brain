# Second Brain

LLM-powered personal knowledge base using Claude Code and Karpathy's [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).

## Stages

**1. Initialization** — scaffold the vault (folders, schema, index, log)  
**2. Ingestion** — drop files into `raw/`, Claude processes and links them  
**3. Querying** — ask questions inside the wiki folder

---

## 1. Initialization

```bash
mkdir knowledge_base && cd knowledge_base
```

Open Claude Code in that folder, then paste the prompt from [`prompts/01-init.md`](prompts/01-init.md).

## 2. Ingestion

Add files to `raw/`, then in Claude Code paste the prompt from [`prompts/02-ingest.md`](prompts/02-ingest.md).

## 3. Querying

Open Claude Code inside `knowledge_base/` and ask questions in plain language.
