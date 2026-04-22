# Enterprise Vector Investigation Studio

Investigation teams need vector search systems that feel like analyst tools, not just indexing libraries.

Inspired by [facebookresearch/faiss](https://github.com/facebookresearch/faiss).

## What is included

- Production-style FastAPI app scaffold
- 3D GitHub Pages landing page
- Upstream issue and pull request review memo
- Docker, Compose, CI, and smoke test

## Run locally

```bash
pip install -r requirements.txt
uvicorn src.app.main:app --reload
```

## Pages target

`https://r-behera.github.io/enterprise-vector-investigation-studio/`
