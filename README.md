# CellExLink:  cell-type extraction tool
![License: Apache 2.0](https://img.shields.io/github/license/almihan/CellExLink)
[![CI](https://github.com/almihan/CellExLink/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/almihan/CellExLink/actions/workflows/ci.yml)
![Language](https://img.shields.io/github/languages/top/almihan/CellExLink)


CellExLink is a biomedical text-mining package for cell-type named entity
recognition, Cell Ontology normalization, and end-to-end cell-type extraction
from biomedical text. 

Software package documentation, including more details about installation and usage, is available at [CellExLink documentation](https://shahriyarilab.github.io/CellExLink/).


## Features

- Cell-type mention recognition from biomedical text
- Cell Ontology linking for recognized or user-provided cell-type mentions
- End-to-end cell-type extraction
- Plain-text and BioC XML support
- Python API and command-line interface
- Benchmark, evaluation, testing, and training utilities

## Installation

CellExLink requires Python >=3.10.

Create and activate a Python environment:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

On Windows, activate the environment with:

```bash
.venv\Scripts\activate
```

Install CellExLink from GitHub:

```bash
python -m pip install "git+https://github.com/ShahriyariLab/CellExLink.git"
```

For editable development installation:

```bash
git clone https://github.com/ShahriyariLab/CellExLink.git
cd CellExLink
python -m pip install -e ".[dev]"
```

Check the installation:

```bash
python - <<'PY'
import cellexlink
from cellexlink import CellExLinkPipeline

print("CellExLink version:", cellexlink.__version__)
print("Pipeline class:", CellExLinkPipeline.__name__)
PY
```

Check the command-line interface:

```bash
cellexlink --help
```

## Model checkpoints

The default model checkpoints used by the recognition and ontology-linking components are hosted on Hugging Face and are not stored in this repository.

Default checkpoints:

- Recognition model: [`almire/CellExLink-bioformer16L`](https://huggingface.co/almire/CellExLink-bioformer16L)
- Ontology-linking embedding-retrieval model: [`almire/CellExLink-Sapbert`](https://huggingface.co/almire/CellExLink-Sapbert)

Download the default checkpoints with:

```bash
cellexlink download-models --output-dir models
```

This creates a local model directory such as:

```text
models/
├── CellExLink-bioformer16L/
├── CellExLink-Sapbert/
└── models.json
```

## Quick start

```python
from cellexlink import CellExLinkPipeline

pipe = CellExLinkPipeline.from_pretrained(
    ner_model="models/CellExLink-bioformer16L",
    nen_model="models/CellExLink-Sapbert",
)

text = "CD8+ T cells infiltrated the tumor and macrophages accumulated nearby."

results = pipe.extract_text(text, document_id="example-1")

for result in results:
    print(result.to_dict())
```

## Command-line example

```bash
mkdir -p outputs

cellexlink predict-text \
  --text "CD8+ T cells infiltrated the tumor and macrophages accumulated nearby." \
  --output outputs/text_predictions.jsonl \
  --ner-model models/CellExLink-bioformer16L \
  --nen-model models/CellExLink-Sapbert
```

The installed command-line interface includes:

```text
cellexlink download-models
cellexlink predict-text
cellexlink predict-bioc
cellexlink normalize-bioc
```

## Benchmark data 

The BioC XML evaluation splits used in the CellExLink paper are provided under [`benchmarks/data/`](benchmarks/data/) to support reproducibility. These files are evaluation splits only and are not intended to replace the full original third-party corpora.

Detailed dataset sources, preprocessing notes, and license/citation requirements are documented in [`benchmarks/data/README.md`](benchmarks/data/README.md).


## Additional guidance

Additional repository README files are available for development workflows:

- [`benchmarks/README.md`](benchmarks/README.md)
- [`benchmarks/evaluation/README.md`](benchmarks/evaluation/README.md)
- [`benchmarks/baselines/README.md`](benchmarks/baselines/README.md)
- Test suite: [`tests/README.md`](tests/README.md)
- Training workflows: [`training/README.md`](training/README.md)

## Citation

If you use CellExLink, please cite the software version you used. Citation metadata are provided in [`CITATION.cff`](CITATION.cff).

## License

CellExLink is released under the Apache License 2.0. See [`LICENSE.txt`](LICENSE.txt).


## Getting in touch
Do not hesitate to [open an issue](https://github.com/ShahriyariLab/CellExLink/issues) to get in touch with us with requests or questions. Any community contributions are encouraged! 
