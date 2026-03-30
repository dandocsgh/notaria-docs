# CLAUDE.md — AI Assistant Guide for notaria-docs

## Repository Overview

**notaria-docs** is a documentation repository for a Mexican notary office (*notaría*). It stores legal reference documents used by the notary's practice. This is **not a software project** — there is no source code, build system, or test suite.

- **Purpose:** Centralized storage of legal reference materials relevant to notary operations in Mexico.
- **Primary language:** Spanish (legal texts).
- **Audience:** Notaries, legal staff, and AI assistants helping with document management.

---

## Repository Structure

```
notaria-docs/
├── CLAUDE.md          # This file — AI assistant guide
├── README.md          # Brief project description
└── LFPIORPI.txt       # Ley Federal para la Prevención e Identificación de
                       # Operaciones con Recursos de Procedencia Ilícita
```

### Document Inventory

| File | Description | Source |
|------|-------------|--------|
| `LFPIORPI.txt` | Full text of Mexico's federal anti-money laundering law. 966 lines, 76 KB. | DOF (Diario Oficial de la Federación), published 17-10-2012, effective 17-07-2013 |

---

## Key Document: LFPIORPI

**Full title:** Ley Federal para la Prevención e Identificación de Operaciones con Recursos de Procedencia Ilícita
**Short name:** LFPIORPI (colloquially referred to as the "Ley Anti-Lavado")

### Why it matters for a notaría

Notaries (*Fedatarios Públicos*) are explicitly named as entities subject to this law. Key obligations include:

- Identifying clients and beneficial owners (*Beneficiario Controlador*) in covered transactions.
- Filing *Avisos* (reports) with the SAT (Servicio de Administración Tributaria) for *Actividades Vulnerables*.
- Maintaining records of transactions above defined monetary thresholds.
- Restricting cash payments beyond legal limits in real estate and other notarial acts.

### Document structure

The law is organized as follows:

- **Capítulo I** — Disposiciones Preliminares (Arts. 1–13): Purpose, definitions, and scope.
- **Capítulo II** — De las Entidades Financieras (Arts. 14–16): Obligations for financial institutions.
- **Capítulo III** — De las Actividades Vulnerables (Arts. 17–23): Obligations for non-financial entities including notaries, real estate agents, accountants, etc.
- **Capítulo IV** — Del Ejercicio de Facultades de Comprobación (Arts. 24–27): Audit and enforcement powers.
- **Capítulo V** — De las Infracciones y Sanciones (Arts. 28–55): Penalties and sanctions.
- **Transitorios** — Transitional provisions.

---

## Development Conventions

### Adding new documents

1. Place new legal documents or reference files in the repository root.
2. Use descriptive filenames in UPPERCASE (acronym-style) for laws (e.g., `LFPIORPI.txt`), or clear Spanish names for other reference materials.
3. Prefer `.txt` for plain legal texts; use `.pdf` only when layout is essential and a text version is unavailable.
4. Update this `CLAUDE.md` document inventory table when adding files.
5. Update `README.md` if the addition changes the scope or focus of the repository.

### Commit messages

- Write in Spanish or English — be consistent within a session.
- Be descriptive: include the document name and the nature of the change.
- Examples:
  - `Agrega texto completo de la LFPIORPI`
  - `Actualiza CLAUDE.md con inventario de documentos`
  - `Add RCGPLD reference document`

### Branch strategy

- `main` — stable, reviewed content.
- Feature branches for additions or updates before merging (e.g., `add-lfpiorpi`, `update-reglamento`).

---

## Working with this Repository

### When asked to find legal information

- Search within the `.txt` files using `Grep` for article numbers, key terms, or definitions.
- Legal articles follow the pattern `Artículo N.` — use this to locate specific provisions.
- Defined terms are typically introduced with `se entenderá por` or similar phrasing in Article 3.

### When asked to add a document

1. Confirm the source (official government source, DOF, etc.).
2. Use plain text format when possible.
3. Preserve the original formatting and numbering of the legal text.
4. Do not paraphrase or summarize within the stored document — keep original text intact.

### When asked to summarize or interpret a document

- Clearly label any AI-generated summaries as interpretive, not authoritative.
- Always cite the specific article(s) being referenced.
- Note the law's effective date and any known amendments.

---

## Important Notes for AI Assistants

- **Do not modify legal texts.** The documents in this repository must remain verbatim copies of official sources. Never paraphrase or alter the content of stored legal documents.
- **No build steps exist.** There is nothing to compile, test, or deploy.
- **No secrets or credentials** are stored or expected in this repository.
- **Language:** Default to Spanish when writing or updating documentation unless the user requests English, since the repository serves a Spanish-speaking legal context.
