# austrian-migration-discourse
This study tracks Austrian print migration discourse (2015–2026) using XLM-RoBERTa embeddings, KMeans clustering, and semantic network analysis. We compare thematic framing of Syrian and Ukrainian displacement across election cycles, showing how media representation and concept links evolve over time.

# The Evolution of the Image of Immigrants in Austrian Print Media, 2015–2026

Research Project B, MSc Communication Science, University of Vienna
Supervisor: Univ.-Prof. Dr. Hajo Boomgaarden

**Authors:** Dale Asa Roy, Gleb Trufanov

## Research questions

1. How has the linguistic representation of Ukrainians and Syrians in the Austrian media evolved over the years we study?
2. How did the representation of Syrians (2017, 2019) and Ukrainians (2024) in Austrian print media change in the six months prior to the parliamentary elections in Austria in comparison to non-electoral years?
3. How has the semantic network of the representation of Ukrainians and Syrians in the Austrian print media changed between 2015 and 2026 in terms of the most empirically co-occurring words?

## Status

Pilot study complete. Full-corpus analysis is planned for December 2026. Final paper deadline: 1 February 2027.

## Pipeline

1. **Preprocessing and modelling** (`src/1_preprocessing.py`)
   - Reads the APA PDF files and splits them into individual articles.
   - Cleans the German text (URLs, metadata, punctuation) and removes articles shorter than 250 characters.
   - Creates XLM-RoBERTa (`xlm-roberta-base`) embeddings, one mean-pooled vector per article.
   - Clusters the embeddings with KMeans (k = 5).
   - Assigns articles to groups by keyword detection and saves `processed_data.pkl` and an Excel file.
2. **Visualizations and networks** (`src/2_visualizations.py`)
   - Loads `processed_data.pkl`.
   - Produces the frame distribution charts, keyword trends, and the yearly keyword co-occurrence networks.

## Repository structure

```
.
├── README.md
├── requirements.txt
├── .gitignore
├── src/
│   ├── 1_preprocessing.py
│   └── 2_visualizations.py
└── docs/            proposal, slides, notes
```

## Data

The raw APA articles are **not** included in this repository, because they are licensed content. They are shared through the team's drive. Put them in a local `data/` folder, which is excluded from version control.

## How to run

1. Install Python 3.10 or newer.
2. Install the packages:
   ```
   pip install -r requirements.txt
   python -m spacy download de_core_news_sm
   ```
3. Open each script in `src/` and set the folder paths at the top (`BASE_DIR`, `OUTPUT_DIR` / `OUTPUT_FOLDER`) to your local data and output folders.
4. Run the scripts in order:
   ```
   python src/1_preprocessing.py
   python src/2_visualizations.py
   ```

The first script downloads the XLM-RoBERTa model on first use and runs faster on a GPU.

## Contributing

- Do not commit directly to `main`. Create a branch for your task:
  ```
  git checkout -b your-task-name
  ```
- Commit with a short, clear message, push the branch, and open a pull request on GitHub.
- Another team member reviews and merges it.
- Never commit raw data, `.pkl` files, or output files.

## Contributions by section

- **Dale Asa Roy:** abstract, introduction, literature review, methodology (semantic network analysis), timeline, limitations
- **Gleb Trufanov:** pilot study (case proposition), methodology
