# Changes in this fork

A fork of [ciceklab/RNA-X](https://github.com/ciceklab/RNA-X), used by the RNAtlas
project. Upstream is CC BY-NC-SA 2.0 (academic use only); that licence is unchanged
and applies to this fork. This file records what differs, as the licence requires.

Forked at upstream commit `990f025`.

## Why this fork exists

Two reasons, both about reproducibility rather than disagreement with upstream:

1. **A build must not change underneath us.** RNAtlas clones this repository during
   its container build. Cloning upstream directly means a rebuild can pick up
   whatever changed since the last one, with no record of the difference.
2. **One import has to be corrected** for the generation path to run at all. See
   below.

Changes are kept minimal and listed here so the diff against upstream stays readable.

## The changes

### 1. `src/generation/setup.py` — corrected an import

```diff
-from embeddings import create_embedder, EmbeddingConfig
+from src.representation.embedder import create_embedder, EmbeddingConfig
```

Upstream imports `create_embedder` and `EmbeddingConfig` from a module named
`embeddings`, which does not exist in the repository. The repository contains
`embeddings.ipynb` (a notebook, not importable) and `embedding.py` (singular, which
defines neither name). Both definitions are in `src/representation/embedder.py` —
`EmbeddingConfig` at line 28, `create_embedder` at line 733.

The import is at module scope, so a clean checkout raises `ModuleNotFoundError`
before any model is loaded, whatever the configuration. It presumably works on a
machine with an untracked `embeddings.py` left in the repository root.

Nothing else is changed: the names, signatures and behaviour are upstream's.

## Not changed

No model code, no weights handling, no generation logic, no defaults. If a future
change touches any of those, it belongs in this list with its reasoning.
