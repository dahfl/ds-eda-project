# King County Housing EDA Project

Exploratory Data Analysis (EDA) of the **King County housing dataset** (home sales in and around Seattle, USA, 2014/15). The analysis is written for one client, and its findings are turned into recommendations for them.

> **Client: Jacob Phillips (buyer).** Unlimited budget, 4+ bathrooms *or* a smaller house nearby, a big lot (tennis court & pool), close to golf, historic, no waterfront.

**Quick links:** [Final notebook](05_submission.ipynb) · [Presentation (PDF)](presentation/presentation.pdf) · [Assignment brief](01_assignment.md) · [Data dictionary](column_names.md)

---

## Table of Contents

- [Project Summary](#project-summary)
- [Repository Structure](#repository-structure)
- [Where to Start](#where-to-start)
- [Setup](#setup)
- [References & Further Reading](#references--further-reading)

---

## Project Summary

### Assumptions

How we turned the client's wishes into filters:

| Client wish             | How we measure it                                                                                      |
| ----------------------- | ------------------------------------------------------------------------------------------------------ |
| Historic                | Built 50 or more years ago                                                                             |
| Pool + Tennis court => Big lot                 | Lot of at least 16,000 sqft                                                                            |
| Golf                    | Golf course at most 10 miles away (straight line)                                                      |
| No waterfront           | `waterfront == 0`. Houses with a missing value are left out, so we take no risk.                       |
| 4+ bathrooms (one house) | At least 3.75 bathrooms, so one bathroom may lack a tub                                               |
| Smaller house nearby    | Main house with 3 or more bathrooms, plus a historic small house (at most 1,000 sqft living space and 5,000 sqft lot) in the same zipcode |

### Hypotheses and Results

| # | Hypothesis                                          | Result    | Finding                                                                        |
| - | --------------------------------------------------- | --------- | ------------------------------------------------------------------------------ |
| 1 | The older the house, the fewer bathrooms.           | **True**  | Historic houses with 3+ bathrooms are rare, which limits the client's options. |
| 2 | The older the house, the more likely a waterfront.  | **False** | The waterfront share stays mostly the same. The 1930s spike comes from fewer houses built overall. |
| 3 | The older the house, the bigger the lot.            | **False** | Lot sizes grew from the 1900s to the late 1980s, then dropped.                 |

### Conclusions and Recommendations

68 houses meet the client's criteria (single-house and split-house options together).

1. All 68 houses are within 10 miles of a golf course (straight line). Watch out for Mercer Island: its bridges are only at the north end.
2. For a lot over 70,000 sqft, look at houses with up to 4.25 bathrooms.
3. More than 4.25 bathrooms limits the lot to under 70,000 sqft. The client can have many bathrooms or a large estate, but not both.
4. Single-house options tend to be closer to a golf course than split-house options.

---

## Repository Structure

```text
.
├── 01_assignment.md                 # Project brief and list of clients
├── 02_workflow.md                   # Recommended EDA workflow
├── 03_fetching_the_data_eda.ipynb   # Load the data from PostgreSQL and save it as CSV
├── 04_eda.ipynb                     # Working notebook (exploration, drafts, figure creation)
├── 05_submission.ipynb              # Final, cleaned-up analysis
├── column_names.md                  # Data dictionary
├── data/                            # eda.csv goes here (not tracked by git)
├── presentation/
│   ├── presentation.tex             # Beamer (LaTeX) source of the slides
│   ├── presentation.pdf             # Compiled slides for the client
│   └── figures/                     # Figures used in the slides
├── .env.example                     # Template for database credentials
├── pyproject.toml                   # Project configuration and dependencies
├── uv.lock                          # Dependency lock file
└── LICENSE
```

### Notebooks and Documents

| File                                                         | Description                                                                                                                          |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| [**01 - Assignment**](01_assignment.md)                      | The project brief: the dataset, tasks, deliverables, and the clients to choose from.                                                 |
| [**02 - Workflow**](02_workflow.md)                          | A recommended EDA workflow, from understanding the data through cleaning, relationships, and presenting.                             |
| [**03 - Fetching the Data**](03_fetching_the_data_eda.ipynb) | Connects to PostgreSQL with psycopg2 and SQLAlchemy, joins the house details and sales tables, and saves the result to `data/eda.csv`. |
| [**04 - EDA**](04_eda.ipynb)                                 | Our working notebook: first checks, filters, golf course distances, maps, and the code for the presentation figures.                 |
| [**05 - Submission**](05_submission.ipynb)                   | The final analysis: client and assumptions, data cleaning, hypothesis tests, filtering for the client, visuals, and conclusions.      |
| [**Column Names**](column_names.md)                          | Data dictionary describing each column of the dataset.                                                                               |

### Presentation

| File                                                     | Description                                                                                       |
| -------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| [**presentation.pdf**](presentation/presentation.pdf)    | The slides for the client: assumptions, hypotheses, filter logic, map, and conclusions.           |
| [**presentation.tex**](presentation/presentation.tex)    | LaTeX Beamer source (metropolis theme). The other `presentation.*` files are LaTeX build output.  |
| [**figures/**](presentation/figures/)                    | PNG figures exported from the notebooks and used in the slides.                                   |

### Configuration

| File                                 | Description                                                                         |
| ------------------------------------ | ----------------------------------------------------------------------------------- |
| [**.env.example**](.env.example)     | Template for the database credentials. Copy it to `.env` and fill in your values.  |
| [**pyproject.toml**](pyproject.toml) | Project configuration and dependencies (pandas, seaborn, plotly, missingno, SQLAlchemy, psycopg). |
| [**uv.lock**](uv.lock)               | Dependency lock file.                                                               |
| [**.python-version**](.python-version) | The Python version used by the project.                                          |

---

## Where to Start

- **To see the results**, open the [presentation](presentation/presentation.pdf) or the [final notebook](05_submission.ipynb).
- **To reproduce the analysis**, follow the [Setup](#setup), run [03 - Fetching the Data](03_fetching_the_data_eda.ipynb) to create `data/eda.csv`, then run [05 - Submission](05_submission.ipynb).
- **To understand the task**, read the [assignment](01_assignment.md) and the [workflow](02_workflow.md).

> [!TIP]
> The data lives in the **eda** schema of the database and is split across two tables (`king_county_house_details` and `king_county_house_sales`). See [Column Names](column_names.md) for what each field means.

---

## Setup

Use [uv](https://docs.astral.sh/uv/getting-started/installation/) 0.13.5 or newer and Python 3.13.17 or a newer 3.13 patch release, as defined in [`.python-version`](.python-version).

### 1. Clone the Repository and Install Dependencies

```bash
git clone <repository-ssh-url>
cd <repo-name>
uv sync
```

`uv sync` installs all dependencies into a virtual environment in `.venv/`.

> [!TIP]
> To add a library, run `uv add <package-name>`. This updates `pyproject.toml` and `uv.lock`. Commit both files; others then run `uv sync` after pulling.

### 2. Set up the Database Credentials

The data-fetching notebook reads the connection details from a `.env` file:

```bash
cp .env.example .env
```

Open `.env` and replace the placeholders with the credentials for the King County housing database.

> [!CAUTION]
> `.env` holds secrets and must never be committed. It is already listed in `.gitignore`.

### 3. Run the Notebooks

Open VS Code from the project root so it detects the environment created by `uv sync`:

```bash
code .
```

Select the `.venv` Python environment as the kernel, run [03 - Fetching the Data](03_fetching_the_data_eda.ipynb) once to create `data/eda.csv`, then run the analysis notebooks.

### 4. Build the Presentation (Optional)

The slides need a LaTeX distribution with the Beamer `metropolis` theme:

```bash
cd presentation
pdflatex presentation.tex
```

---

## References & Further Reading

- [**House Sales in King County dataset**](https://www.kaggle.com/datasets/harlfoxem/housesalesprediction): The source dataset, with column descriptions and community notebooks.
- [**Pandas user guide**](https://pandas.pydata.org/docs/user_guide/index.html): The official guide to data manipulation with pandas.
- [**Seaborn tutorial**](https://seaborn.pydata.org/tutorial.html): Statistical data visualization in Python.
- [**SQLAlchemy documentation**](https://docs.sqlalchemy.org/en/20/): The database toolkit used to query PostgreSQL from Python.
- [**Hypothesis generation for EDA**](https://www.analyticsvidhya.com/blog/2020/11/an-efficient-way-of-performing-eda-hypothesis-generation/): How to form research questions and hypotheses before diving into the data.
- [**EDA Checklist**](https://github.com/neuefische/datascience-infographics/blob/main/EDA_Checklist.md): A phase-by-phase checklist for an exploratory analysis.
- [**Detailed EDA with Python**](https://www.kaggle.com/code/ekami66/detailed-exploratory-data-analysis-with-python): A worked example of a thorough EDA notebook.
- [**Tips for data science presentations**](https://www.dataknowsall.com/storytelling.html): Storytelling techniques for presenting results to a non-technical audience.

## License

See [LICENSE](LICENSE).
