[← Portfolio](https://github.com/rashadjafarov01)  /  04  /  pandas

# Netflix catalog analysis

**How does the mix of newly added titles change over time?**

The TV share peaked at 40.2% in 2021 across 2,000 valid titles.

![Netflix catalog analysis results](result.svg)



## Method and limits

The default sample simulates the Netflix titles schema. To analyze a real export, supply netflix_titles.csv in this folder with show_id, type and date_added. Counts represent additions, not audience demand.

## Reproduce

Use Python 3.12 in a fresh virtual environment. From the cloned repository run

```sh
python -m pip install -r requirements.txt
python analysis.py
```

This regenerates the chart and finding.txt. The summary describes the default sample. This portfolio exercise was developed with AI assistance.

[Analysis](analysis.py) · [Chart code](common.py)
