# Pipeline Description

This directory (`v1.0`) contains the first version of the pipeline for monitoring the impact of the ESS, developed by the iPP-CSIC team.

The following sections provide a detailed description of its contents, as well as the hyperparameters and the different execution modes.

## Pipeline Structure

The pipeline is divided into 5 stages, each organized within its own folder together with the required code and configuration files. The pipeline can be run stage by stage or end to end automatically (a detailed description of execution and the associated time/computational cost is provided below).

The pipeline structure is as follows:

```
v1.0/
├── 01_SEARCH_STRATEGY/   # Code and resources for carrying out the search strategy on Google Scholar.
├── 02_DEDUPLICATION/     # Code and resources for removing duplicates and ESS-unrelated results from the previous stage.
├── 03_ENRICHMENT/        # Code and resources for enriching results with metadata from Crossref and OpenAlex.
├── 04_FULL_TEXT/         # Code and resources for downloading the full texts of all documents retrieved in the
│                         # previous stages, and for correcting any detected errors (e.g., document versioning issues).
├── 05_ANALYSIS/          # Code and resources for running the different analyses on the information retrieved
│                         # by the pipeline (see list below).
├── main.py               # Main execution script that runs the complete pipeline.
├── conf.txt              # Configuration file with the execution hyperparameters for main.py.
└── requirements.txt      # Requirements file listing the resources for the virtual environment needed to run
                          # the full pipeline.
```

The analyses performed in **`05_ANALYSIS/`** are:

- Document language.
- Document type.
- Authors and their institutional affiliation.
- Mentions, countries, and data used by the documents.
- Publication source of the document and its thematic classification.
- Thematic classification of the document.

The entire pipeline is developed in Python and relies on dozens of external libraries and resources. The required virtual environment must be created using the `requirements.txt` file.

Each stage contains its own `README.md` with detailed explanations of its contents and operation.

## Execution

### Virtual Environment

*Pending*

### Running the Pipeline with `main.py`

*Pending*
