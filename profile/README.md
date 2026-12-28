<p align="center">
  <a href="https://tag-ontology.github.io/">
    <img src="https://tag-ontology.github.io/assets/banner.png" alt="Tag Ontology — One index for people and AI to find the right book, not a snippet." width="100%">
  </a>
</p>

<p align="center">
  <strong>English</strong> | <a href="https://github.com/tag-ontology/.github/blob/main/docs/readme/README.ko.md">한국어</a>
</p>

<p align="center">
  <a href="https://tag-ontology.github.io/">Website</a> ·
  <a href="https://tag-ontology.github.io/docs/">Documentation</a> ·
  <a href="https://tag-ontology.github.io/docs/philosophy/">Philosophy</a> ·
  <a href="https://tag-ontology.github.io/stats/">Distribution Stats</a>
</p>

# Tag Ontology

> **One index for people and AI to find the right book, not a snippet.**
>
> Instead of chunking and embedding document bodies, Tag Ontology indexes only the **map** (concept tags, aliases, descriptions, and their hierarchy) in a plain JSON dictionary so both humans and AI agents can explore original documents intact.

---

## Ecosystem Repositories

Every tool in the ecosystem reads the same plain JSON dictionary (`tow/tag-dictionary.json` in Obsidian vaults, `.tow/tag-dictionary.json` in code repositories) and shares the deterministic `tag-ontology` core.

| Repository | Role | Distribution |
| --- | --- | --- |
| [`obsidian-tag-ontology`](https://github.com/tag-ontology/obsidian-tag-ontology) | Obsidian plugin (desktop & mobile) with visual dictionary sidebar and 6 interactive graph modes | [Obsidian Community Plugins](https://community.obsidian.md/plugins/tag-ontology) |
| [`vscode-tag-ontology`](https://github.com/tag-ontology/vscode-tag-ontology) | VS Code / Cursor extension for project docs and connected Obsidian vaults | [Open VSX](https://open-vsx.org/extension/namhyeonko/tag-ontology) · [VS Marketplace](https://marketplace.visualstudio.com/items?itemName=namhyeonko.tag-ontology) |
| [`tag-ontology`](https://github.com/tag-ontology/tag-ontology) | Shared core library, deterministic CLI (`tag-ontology`), and browser graph engine (`@tag-ontology/ui`) | [npm `tag-ontology`](https://www.npmjs.com/package/tag-ontology) · [`@tag-ontology/ui`](https://www.npmjs.com/package/@tag-ontology/ui) |
| [`tag-ontology-wiki`](https://github.com/tag-ontology/tag-ontology-wiki) | **TOW** — agent skills and the `tow` command that keep the tags and frontmatter of notes in order, for Claude Code, Codex, and Google Antigravity | [Install Guide](https://tag-ontology.github.io/docs/tow/installation/) |
| [`tag-ontology.github.io`](https://github.com/tag-ontology/tag-ontology.github.io) | Official ecosystem website, unified documentation hub, and live distribution trends | [tag-ontology.github.io](https://tag-ontology.github.io/) |

---

## Philosophy

### 1. The problem: RAG retrieves fragments, not structure

Traditional RAG splits documents into chunks and embeds every paragraph so a vector store can pull similar snippets in one shot. The moment you chunk a document, however, you lose the document-level gist and its relationships to other concepts. Most modern RAG patches (contextual prefixes, parent/child chunks, hierarchical summaries, entity graphs) exist to reconstruct the structure that chunking destroyed.

Agentic retrieval moves in the right direction—searching iteratively, refining queries, and opening full files—but still relies on blind similarity search or guessing exact keywords with `grep`.

### 2. The principle: a textbook's index and table of contents

People do not memorize every sentence of a textbook. They use the **index** at the back to find a concept, check the **table of contents** to see what a section covers, and open the full page only when it matches.

| Textbook | Tag Ontology | Role |
| --- | --- | --- |
| Back-of-book index | **Concept tags + Tag dictionary** | Maps concepts to documents; `broader` / `related` links replace *"see also"* |
| Table of contents | **Descriptions & headings** | Judge relevance before opening a full document |
| Pages | **Original Markdown & code** | Read intact—never chunked, never rewritten |
| Skimming the text | **Full-text search (`rg`, Obsidian Search)** | Always-available fallback for specific details not in the index |

Indexing only the map keeps the index small, deterministic, and human-readable text even as a vault or repository grows.

### 3. One shared map for humans and AI agents

The difference between a second brain and RAG is only **who builds and reads the index**. Because the tag dictionary is a plain JSON file with SKOS-style relations (`broader`, `related`, `aliases`, `facet`), **humans and AI agents share the exact same map**:

- **Humans** browse, edit, and visually explore concept hierarchies in [Obsidian](https://github.com/tag-ontology/obsidian-tag-ontology) and [VS Code](https://github.com/tag-ontology/vscode-tag-ontology).
- **AI agents** inspect the tag catalog, run deterministic set/hierarchy queries (including descendant roll-up and `AND`/`OR`/`NOT`), check candidate metadata, and open only the needed source files via [TOW (`tag-ontology-wiki`)](https://github.com/tag-ontology/tag-ontology-wiki).

### 4. Five design principles

1. **Leave source documents untouched.** Indexing lives in metadata and the dictionary JSON (or `.tow/` overlay files when even frontmatter should not be touched).
2. **Deterministic engine for set and hierarchy logic.** Models suggest and choose tags; deterministic code decides which documents match.
3. **Humans own the vocabulary.** AI proposes tags and dictionary edits; humans review and approve them through visual graph tools.
4. **Same query, same answer everywhere.** Obsidian, VS Code, the CLI, and agent skills all run on the shared [`tag-ontology`](https://github.com/tag-ontology/tag-ontology) core.
5. **Coexist with full-text search.** The concept map is the primary exploration path; full-text search (`rg`, BM25, native search) remains the fallback for granular facts.

---

Maintained by [@NamhyeonKo](https://github.com/NamhyeonKo) · Licensed under [Apache-2.0](https://github.com/tag-ontology/.github/blob/main/LICENSE).
