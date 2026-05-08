# financial-report-extractor

Extract key financial metrics from local PDF financial reports using rule-based page location plus a vision LLM.

## Scope

Version 1 supports:

- One company per request
- One report type per request
- One target year per request
- Local PDF files only
- Mock task loading from a local JSON file

Version 1 does not support:

- PDF downloading
- Authentication
- Databases
- Batch companies or years
- Numeric normalization
- Currency or unit conversion
- Cross-page table merging

## Setup

```bash
python3.11 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
cp .env.example .env
```

Set `OPENAI_API_KEY` in `.env` before calling the vision extraction flow.

## Usage

CLI:

```bash
financial-report-extractor extract \
  --company-code 000001 \
  --report-type-code financial_summary \
  --target-year 2026 \
  --task-file examples/tasks/mock_extraction_task.json \
  --output-file data/output/json/000001_financial_summary_2026.json
```

Before running the sample task, place the target PDF at `data/work/pdf_files/annual_report_2026.pdf` or update the task file to point at your local PDF.

Python:

```python
from financial_report_extractor.main import extract

output = extract(
    company_code="000001",
    report_type_code="financial_summary",
    target_year=2026,
)
print(output.model_dump())
```

## Flow

1. Parse `ExtractionRequest`
2. Load `ExtractionTask` from `MockTaskService`
3. Read PDF page text with PyMuPDF
4. Locate the best page for each page rule
5. Render the page to an image
6. Call the page-level vision extraction agent once per page rule
7. Build `ExtractionOutput`
8. Save JSON output

## Development

Run tests:

```bash
pytest
```

Project configuration lives in [configs/app.yaml](/Users/gavinzhang/ws-ai-recharge-2026/financial-report-extractor/configs/app.yaml). The page-level prompt template lives in [configs/prompts/vision_extract_metrics.md](/Users/gavinzhang/ws-ai-recharge-2026/financial-report-extractor/configs/prompts/vision_extract_metrics.md).
