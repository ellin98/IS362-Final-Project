# IS 362 Final Project

## Exploited vs. Severe: Do Vulnerability Scores Predict Real Attacks?

**Student:** Ellin Jahan

This is the completed version of the Week 11 proposal, **Cybersecurity Vulnerabilities by Severity Level**. The final analysis narrows the time period to the first quarter of 2024 and adds CISA's KEV catalog as a second data source so severity can be compared with known real-world exploitation.

This project compares CVSS severity scores from the National Vulnerability Database (NVD) with CISA's Known Exploited Vulnerabilities (KEV) catalog. It asks whether a high severity score can predict whether a vulnerability is known to have been exploited.

## Main result

- 8,681 non-rejected CVEs published from January 1 through March 31, 2024 were analyzed.
- 35 of those CVEs appear in the current CISA KEV catalog.
- The median CVSS score was 8.2 for KEV vulnerabilities and 6.5 for other vulnerabilities.
- A CVSS-only model reached an ROC AUC of 0.69, so CVSS helps but is not enough by itself.

## Files

- `Ellin_Jahan_Final_Project_Proposal.txt` — ready-to-paste proposal paragraph
- `Ellin_Jahan_IS362_Final_Cybersecurity.ipynb` — complete, executed Jupyter Notebook
- `Ellin_Jahan_IS362_Final_Presentation.pptx` — 3–5 minute presentation
- `Ellin_Jahan_Presentation_Script.txt` — simple speaking script
- `SUBMISSION_CHECKLIST.txt` — exact upload steps
- `requirements.txt` — Python package list
- `data/` — included source snapshots and SQLite database
- `figures/` — saved analysis graphics

## How to run the notebook

1. Download the entire project folder.
2. Open the notebook in Jupyter Notebook or Google Colab.
3. Keep the `data` folder next to the notebook.
4. Choose **Runtime > Run all** in Colab.

If the included CSV snapshots are missing, the notebook downloads fresh data from the official public sources. The NVD API may take about one minute because it requires pagination and rate-limit pauses.

## Data sources

- CISA Known Exploited Vulnerabilities Catalog: https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- CISA official KEV data mirror: https://github.com/cisagov/kev-data
- NVD CVE API: https://nvd.nist.gov/developers/vulnerabilities

This product uses data from the NVD API but is not endorsed or certified by the NVD.
