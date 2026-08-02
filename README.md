# BRT MCDM Implementation

A Python implementation of a Spherical Fuzzy multi-criteria decision-making (MCDM) pipeline, combining SF-SWARA (criteria weighting) and SF-EDAS (strategy ranking).

## Requirements

- Python >= 3.14

## Setup

1. Clone the repository and move into it:

   ```bash
   git clone <repo-url>
   cd BRT_MCDM_Impl
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   ```

   - macOS/Linux: `source .venv/bin/activate`
   - Windows (PowerShell): `.venv\Scripts\Activate.ps1`

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

## Usage

Run the pipeline from the project root:

```bash
python main.py
```

This loads the CSV data in `data/`, computes SF-SWARA criteria weights, runs SF-EDAS strategy ranking, and prints the results to the console.

## Project structure

```
data/            Input CSV files (criteria, strategies, evaluations, linguistic scale)
src/             Core implementation (loader, spherical fuzzy math, SF-SWARA, SF-EDAS, validation)
utils/           Helper scripts
main.py          Entry point
```
