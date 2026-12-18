# NOAA Storm Events, 2004–2023

This is my STAT/BIST 5225 final project. I used NOAA's Storm Events Database for 2004–2023 to look at injuries, reported property damage, and where fatalities happened. The report is `report.pdf`.

## How to run

I used Python 3.13, and the package versions are in `requirements.txt`. You also need the `sqlite3` command.

From the project folder, run:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
bash rebuild.sh
```

The first run downloads the NOAA files and can take a while. Later runs use the files already in `data/raw/`. The figures, tables, and query output are written to `figures/`, `tables/`, and `output/`.

## Rebuild the report

The report needs pandoc and xelatex. From the project folder, run:

```bash
pandoc report.md -o report.pdf --pdf-engine=xelatex \
  -V geometry:margin=0.85in -V fontsize=11pt -V colorlinks=true
```

The cleaning and data decisions are described in `report.pdf`.
