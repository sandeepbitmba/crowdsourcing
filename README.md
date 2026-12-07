# Crowdsourcing Research: A Bibliometric and Thematic Analysis

This repository accompanies a bibliometric study of crowdsourcing research. It organises the study's screening outputs, visualisations, and supplementary table.

## Study overview

The study maps the development of crowdsourcing research and examines publication patterns, thematic clusters, and relationships among research themes. The bibliometric dataset was retrieved from **Scopus** and covers publications from **2015 to 2026**.

The supplied files indicate the following dataset counts:

| Dataset stage | Records |
|---|---:|
| Initial Scopus export (`databib.csv`) | 7,128 rows |
| Unique EIDs in initial export | 7,125 |
| Final screened dataset (`2357.csv`) | 2,357 records |
| Duplicate EIDs in final dataset | 0 |

All records in the supplied final dataset are journal articles and are marked as included. The 2026 records represent the coverage available in the export and should be treated as a partial-year count.

## Repository structure

```text
.
├── README.md
├── data/
│   └── README.md
├── documentation/
│   └── REPRODUCIBILITY_NOTES.md
├── figures/
│   ├── Figure_2_Annual_Publications.png
│   ├── Figure_2_Annual_Publications_Trendline.png
│   ├── Figure_4_Selected_vs_Actual_Articles_Numbers.png
│   ├── Figure_4_Selected_vs_Actual_Articles_Percentage.png
│   ├── Figure_5_Annual_Publications_by_Cluster.png
│   ├── Figure_6_Top_Journals.png
│   ├── Figure_7_Correlation_Wheel_Colored.png
│   ├── Figure_7_Correlation_Wheel_Main_Concepts.png
│   └── figure_8_clusters/
│       ├── Cluster_1.png
│       ├── Cluster_2.png
│       ├── Cluster_3.png
│       ├── Cluster_4.png
│       ├── Cluster_5.png
│       ├── Cluster_6.png
│       ├── Cluster_7.png
│       └── Figure8_All_Clusters_Combined.png
└── tables/
    ├── Table_1_Future_Research_Directions.docx
    ├── Table_1_Future_Research_Directions.xlsx
    └── Figure8_Cluster_Data.xlsx
```

## Figures and supplementary materials

- **Figure 2:** Annual number of articles, with and without a trendline.
- **Figure 4:** Selected articles compared with actual annual publication counts, shown as numbers and percentages.
- **Figure 5:** Annual number of papers assigned to each identified cluster.
- **Figure 6:** Journals with the largest number of selected papers.
- **Figure 7:** Correlation-wheel visualisations for the main concepts.
- **Figure 8:** Seven cluster-level visualisations and a combined cluster figure.
- **Table 1:** Proposed future research directions aligned with the identified clusters.

The Excel workbook associated with Figure 8 is provided as a supplementary output. The table files are supplied in editable Word and Excel formats.

## Data availability and Scopus terms

The analysis used bibliographic metadata exported from Scopus. The original export and screened record-level dataset are **not included in this public repository by default**. Scopus records and abstracts may be subject to Elsevier/Scopus licence and redistribution conditions. Before making either CSV publicly downloadable, the authors should check the applicable institutional and database terms and obtain any required permission.

The local analysis files used in preparing the study are identified as:

- `databib.csv` — original Scopus export (7,128 rows; 7,125 unique EIDs).
- `2357.csv` — screened dataset (2,357 included records).

Researchers seeking to reproduce the analysis should obtain Scopus access, rerun the documented search strategy from the manuscript, and apply the stated eligibility and screening procedures. The precise search string, retrieval date, screening rules, and processing code should be reported in the manuscript or added to this repository before claiming full computational reproducibility.

## Reproducibility notes

The archive supplied for preparing this repository contains the CSV datasets, figures, and table workbooks, but does not contain the analysis notebook or source code used to generate every output. Therefore, this repository is currently a **research-output and supplementary-material repository**, not a complete one-click replication package.

See [`documentation/REPRODUCIBILITY_NOTES.md`](documentation/REPRODUCIBILITY_NOTES.md) for the current file-level notes and items to complete.

## Suggested citation

Bhattacharjee, S. (Year). *Crowdsourcing research: A bibliometric and thematic analysis* [Research data and supplementary materials]. GitHub. [Insert repository URL]

Replace “Year” and the repository URL with the final publication year and repository address. Update the title if the published article uses a different title.

## Contact

For questions about the study and its supplementary materials, contact the corresponding author identified in the associated manuscript.
