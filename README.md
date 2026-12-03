# IndofinQA

**IndofinQA** is a visual question-answering dataset built from Indonesian financial and economic publications. Each question is grounded in rendered page images of official reports from **Bank Indonesia (BI)** and the **Financial Services Authority (OJK)**, and covers text, tables, and charts in Bahasa Indonesia.

The dataset includes single-page and multi-page (2–3 page) QA pairs. The QA pairs were generated automatically by three vision-language models (VLMs) and are intended as a base for human annotation and verification.

---

## Overview

| | |
|---|---|
| **Language** | Indonesian (`id`) |
| **Domain** | Central bank and financial regulator publications (macroeconomics, banking, capital markets, insurance, sharia finance, carbon trading, etc.) |
| **Modality** | Page images (PNG) + text QA |
| **Sources** | Bank Indonesia (`bi_*`) and OJK (`ojk_*`) publications |
| **Settings** | Single-page (`single`) and multi-page, 2–3 pages (`multi` / `multipage`) |
| **Question types** | 6 categories (see below) |
| **Answer types** | `short` / `pendek` and `long` / `panjang` |

## Question Categories

| Category | Description |
|---|---|
| **Text-Text Inference** | Reasoning over narrative statements, with or without numbers |
| **Table-Numerical Calculation** | Calculations over values read from a table (e.g., differences, ratios) |
| **Table-Comparison and Sorting** | Comparing or ranking values across table rows or columns |
| **Chart-Information Extraction** | Reading information directly from a chart or diagram |
| **Chart-Numerical Calculation** | Calculations over values read from a chart |
| **Chart-Time-Sensitive** | Questions that depend on a specific time period shown in a chart |

## Dataset Contents

Each QA file corresponds to one source collection, one setting, and one generating model.

| File | Source | Setting | Model | Records | QA pairs |
|---|---|---|---|---:|---:|
| `qa/bi_single_qwen25_vl.jsonl` | BI | Single-page | Qwen2.5-VL | 169 | 504 |
| `qa/bi_single_final_internvl.jsonl` | BI | Single-page | InternVL2.5 | 169 | 507 |
| `qa/bi_single_batch2_gemma3_4b.jsonl` | BI | Single-page | Gemma 3 4B | 170 | 507 |
| `qa/bi_multipage_qwen_v4_new.jsonl` | BI | Multi-page | Qwen2.5-VL | 56 | 144 |
| `qa/bi_multipage_internvl_v4.jsonl` | BI | Multi-page | InternVL2.5 | 56 | 67 |
| `qa/bi_multipage_gemma_v4.jsonl` | BI | Multi-page | Gemma 3 4B | 56 | 154 |
| `qa/ojk_single_qwen25_vl.jsonl` | OJK | Single-page | Qwen2.5-VL | 182 | 546 |
| `qa/ojk_single_final_internvl.jsonl` | OJK | Single-page | InternVL2.5 | 182 | 546 |
| `qa/ojk_single_final_gemma3_4b.jsonl` | OJK | Single-page | Gemma 3 4B | 182 | 546 |
| `qa/ojk_multipage_qwen25_vl_v4.jsonl` | OJK | Multi-page | Qwen2.5-VL | 56 | 82 |
| `qa/ojk_multipage_internvl_v4.jsonl` | OJK | Multi-page | InternVL2.5 | 56 | 111 |
| `qa/ojk_multipage_gemma_v4.jsonl` | OJK | Multi-page | Gemma 3 4B | 56 | 144 |

**Total:** 3,858 QA pairs across 12 files. The same page is often answered by all three models, so the files overlap and are not deduplicated.

The metadata spreadsheets in `metadata/` list the BI source PDFs used for sampling (`random_65_pdfs_with_pages.xlsx`, `random_75_pdfs_with_pages.xlsx`), including period, province, page count, and source URL.

## Data Format

### Single-page records

One JSON object per line:

```json
{
  "file": "Buku 20Mengenal 20dan 20Memahami 20Perdagangan 20Karbon 20bagi 20SJK_p065.png",
  "source_path": "ojk_images/single/Buku 20Mengenal 20dan 20Memahami 20Perdagangan 20Karbon 20bagi 20SJK_p065.png",
  "attempts": 1,
  "qa": {
    "result": [
      {
        "query": "Bagaimana metodologi perhitungan emisi di Indonesia ditemukan?",
        "category": "Text-Text Inference",
        "answer": "Melalui Tim Panel Metodologi",
        "answer_type": "pendek"
      }
    ]
  }
}
```

### Multi-page records

Multi-page records group 2–3 consecutive pages and add page references and evidence:

```json
{
  "group_key": "Analisis_Uang_Beredar_Posisi_Agustus_2022::p001-p002",
  "document": "Analisis_Uang_Beredar_Posisi_Agustus_2022",
  "pages": [1, 2],
  "source_paths": [
    "bi_images/multi/Analisis_Uang_Beredar_Posisi_Agustus_2022_p001.png",
    "bi_images/multi/Analisis_Uang_Beredar_Posisi_Agustus_2022_p002.png"
  ],
  "attempts": 1,
  "qa": {
    "result": [
      {
        "query": "Bagaimana perkembangan pertumbuhan uang beredar pada bulan Agustus 2022, khususnya terkait pertumbuhan M1 dan pertumbuhan pansa?",
        "category": "Text-Text Inference",
        "answer": "Pada Agustus 2022, pertumbuhan M1 tumbuh 1,3% dibandingkan tahun sebelumnya. Sementara itu, pertumbuhan pansa mencapai 4,7% dibandingkan tahun sebelumnya.",
        "answer_type": "long",
        "source_pages": [1, 2],
        "evidence": [
          {
            "page": 1,
            "type": "table",
            "subject": "Pertumbuhan M1",
            "value": "1,3",
            "unit": "% yoy",
            "period": "Agustus 2022",
            "statement": "Pertumbuhan M1 pada Agustus 2022 tumbuh 1,3% (yoy)."
          }
        ],
        "answer_source": "model"
      }
    ]
  }
}
```

### Field reference

| Field | Present in | Description |
|---|---|---|
| `file` / `document` | all | Source file name, or document name for multi-page records |
| `source_path(s)` | all | Path to the page image(s) |
| `pages` / `source_pages` | multi-page | Page numbers in the group |
| `attempts` | all | Number of generation attempts for the record |
| `query` | all | Question (Indonesian) |
| `category` | all | One of the six categories above |
| `answer` | all | Reference answer (Indonesian) |
| `answer_type` | all | `short`/`pendek` or `long`/`panjang` |
| `evidence` | multi-page | Facts per page used to build the question: `page`, `type` (`text`/`table`/`chart`), `subject`, `value`, `unit`, `period`, `statement` |
| `answer_source` | multi-page | `model` if the answer was phrased by the VLM; `template` if a deterministic fallback template was used |

Note: the `bi_images/` and `ojk_images/` prefixes in `source_path(s)` map to the `images/bi_*` and `images/ojk_*` folders in this repository.

## Repository Structure

```
IndofinQA/
├── README.md
├── images/
│   ├── bi_single/        # Single-page PNGs from BI publications
│   ├── bi_multi/         # Multi-page PNGs from BI publications
│   ├── ojk_single/       # Single-page PNGs from OJK publications
│   └── ojk_multi/        # Multi-page PNGs from OJK publications
├── metadata/             # Source PDF sampling spreadsheets (BI)
├── prompts_and_generations/
│   ├── multi_qwen_v2.py      # Multi-page generation (Qwen2.5-VL)
│   ├── multi_internvl_v2.py  # Multi-page generation (InternVL2.5)
│   └── multi_gemma_v2.py     # Multi-page generation (Gemma 3)
└── qa/                   # QA outputs (JSON Lines), one file per collection/setting/model
```

## Generation Pipeline

The multi-page scripts use a four-stage pipeline. It has no LLM-as-a-judge and no automated VLM verification step, and it is designed for human annotation.

1. **Per-page extraction.** Each page image is sent once to the VLM, which returns structured facts: narrative `text`, `table` cells with row and column labels, and `chart` series with printed data labels.
2. **Deterministic verification.** Python cleans the extracted facts, normalises Indonesian number formats and units, and removes duplicates across pages.
3. **Slot assignment and reference math.** For each 2–3 page group, at most one question is assigned per slot (narrative, table/chart calculation, table/chart comparison). All differences, rankings, and trends are computed in Python, so reference answers do not depend on the model's arithmetic.
4. **Text-only phrasing.** The VLM, in text-only mode, phrases the Indonesian question and answer around the precomputed facts. If phrasing validation fails after retries, a deterministic template is used instead (recorded in `answer_source`).

The single-page QA files were generated with the same family of models but by separate scripts.

## Limitations

- **Machine-generated, not fully verified.** Questions and answers come from small VLMs (Qwen2.5-VL 3B, Gemma 3 4B, InternVL2.5). Some answers are incorrect, ambiguous, or unsupported by the page. Human review is needed before using this dataset as a gold benchmark.
- **Noisy outputs in some files.** A subset of records, especially in `bi_single_batch2_gemma3_4b.jsonl`, contains malformed or nonsensical text. Filter these before evaluation.
- **Overlapping files.** The three models answer the same pages, so files should not be concatenated without deduplication or a clear choice of model.
- **OCR-like artifacts.** Some source OCR and numeric formatting (for example `1,270,5`) is inherited from the model outputs.
- **Filename artifacts.** Some file names contain `20` where a space was URL-encoded (e.g., `Buku 20Mengenal ...`). Keep the names as-is to match the `source_path` values.
- **Scripts are incomplete.** The three `multi_*_v2.py` scripts import a shared `multi_pipeline_v2` module and reference group files (for example `bi_multi_groups.txt`) that are not included here. The single-page generation scripts are also not included.

## Usage

Load a file and iterate over QA pairs:

```python
import json

def load_qa(path):
    with open(path, encoding="utf-8") as f:
        for line in f:
            record = json.loads(line)
            qa = record.get("qa") or {}
            for item in qa.get("result") or []:
                yield {
                    "source": record.get("document") or record.get("file"),
                    "pages": record.get("pages"),
                    **item,
                }

for item in load_qa("qa/ojk_single_qwen25_vl.jsonl"):
    print(item["category"], "|", item["query"], "->", item["answer"])
```

Some records have a missing or null `qa` field, so the loader above handles that case.

## Source Documents and Licensing

The page images are rendered from public reports published by Bank Indonesia and OJK. The copyright for these documents belongs to their publishers. Check the terms of use before redistributing the images or using them commercially.

The license for the QA annotations and code has not been specified yet. Add a `LICENSE` file before publishing.
