# Web Mining and Applied NLP Project Report

Web Mining and Applied NLP | Project 06 | Example Report

## Overview

This project introduces a complete
natural language processing pipeline
for analyzing text extracted from web documents.

The objective is to acquire HTML,
validate document structure,
extract and clean text,
engineer NLP features,
analyze vocabulary patterns,
and persist the results.

The project extends the earlier EVTL architecture
by introducing an explicit Analyze stage.

The resulting architecture is
Extract, Validate, Transform, Analyze, Load (EVTAL).

## Tools and Methods

The project uses:

- Python for pipeline orchestration and processing.
- Requests for retrieving HTML documents.
- BeautifulSoup for parsing and extracting HTML content.
- spaCy for tokenization and linguistic text processing.
- Pandas for structured data transformation.
- Token counts and type-token ratios for describing vocabulary.
- Matplotlib for token frequency visualizations.
- WordCloud for visual exploration of vocabulary.
- CSV for persistent output.
- Logging for execution records.
- Ruff, ty, and pytest for code verification.
- Zensical and GitHub Pages for published documentation.

The example retrieves an academic paper's
abstract page from arXiv.

The pipeline implements five stages:

- **Extract** - retrieve HTML and preserve the raw document.
- **Validate** - verify the expected HTML structure.
- **Transform** - extract metadata, clean text, and engineer NLP features.
- **Analyze** - compute token frequencies and create visualizations.
- **Load** - save the processed dataset to a CSV file.

The Transform stage uses spaCy
with the `en_core_web_sm` English language model.

The example calculates token counts,
unique token counts, type-token ratios,
and other derived text features.

The Analyze stage produces a token frequency chart
and a word cloud.

## Verification

A successful execution displays:

    Pipeline executed successfully!

The pipeline records execution details in a project log.

The following artifacts are created:

- `data/raw/case_raw.html` - original HTML document.
- `data/processed/case_processed.csv` - processed NLP dataset.
- `data/processed/case_top_tokens.png` - token frequency chart.
- `data/processed/case_wordcloud.png` - word cloud visualization.

These results demonstrate that the pipeline can
acquire, validate, transform, analyze,
and persist web text data.

Automated tests provide additional verification
of the pipeline's expected behavior.

## Interpretation

Natural language processing requires
more than extracting text from documents.

Text must be represented in ways
that support meaningful analysis.

Token frequencies describe recurring vocabulary,
while unique token counts and type-token ratios
provide measures of vocabulary diversity.

Visualizations help reveal dominant terms
and suggest questions for further investigation.

Preprocessing decisions affect these results.
Removing punctuation, normalizing text,
and filtering stopwords may reduce noise,
but can also remove meaningful linguistic information.

These techniques remain relevant
for inspectable NLP workflows,
even as modern language models provide
additional approaches to language understanding.

## Documentation Index

- **Home** - this landing page
- [**Project Instructions**](project-instructions.md)
- [**Glossary**](glossary.md)
- [**NLP Evolution**](nlp-evolution.md)

## Project Links

- [GitHub Repository](https://github.com/denisecase/nlp-06-nlp-pipeline)
- [Example Pipeline](https://github.com/denisecase/nlp-06-nlp-pipeline/blob/main/src/nlp/pipeline_web_html.py)
- [Example Configuration](https://github.com/denisecase/nlp-06-nlp-pipeline/blob/main/src/nlp/config.py)
- [Transform Stage](https://github.com/denisecase/nlp-06-nlp-pipeline/blob/main/src/nlp/stage03_transform.py)
- [Analyze Stage](https://github.com/denisecase/nlp-06-nlp-pipeline/blob/main/src/nlp/stage04_analyze.py)

## Project Resources

- [Project Instructions](project-instructions.md)
- [NLP Evolution](nlp-evolution.md)
- [Professional Python Guide](https://denisecase.github.io/pro-analytics-02/)
- [Professional Python Project Explainer](https://pup-pack.github.io/professional-python-project-explainer/)

# Part D2: Technical Modification.

For my technical modification I decided to keep it very simple. I just change the number of top tokens displayed, changing it from the top 20 to the top 10 tokens. I chose to narrow it down to 10 because the 10th most frequent token had a frequency of 1, so all of the other tokens had a frequency of 1 as well. Meaning all of the other words in the abstract had the same frequency and we could accurately capture the words with the highest frequency by just displaying the top 10.

Additionally, I changed the names of the bar graph and word cloud produced as that is something that I will need to make sure that I do for the custom application. When I did this, I noted that they were put into the data/processed folder. Normally images are in the docs/images folder, so I started to look at how to send them to the correct folder. At first I over complicated the process because I thought that stage 4 was where the csvs were created as well, so I was worried about changing the file path because I wanted to make sure those paths didn't change. After I did a bunch of work, I realized that the csvs are created in stage 5, so I could just change the output_dir location and that fixed the problem.

Top 10 Tokens

![Top 10 tokens](images/phase4_top_tokens.png)

Bar Graph and Word Cloud in the Correct Folder

![Corrected location of pngs](images/folders.png)

## Running D2:

To run the pipeline, use the command:
  uv run python -m nlp.pipeline_web_html_phase4

It will run the files:

- [pipeline_web_html_phase4.py](/src/nlp/pipeline_web_html_hummel.py)
- [config.py](/src/nlp/config.py)
- [stage01_extract.py](/src/nlp/stage01_extract.py)
- [stage02_validate.py](/src/nlp/stage02_validate.py)
- [stage03_transform.py](/src/nlp/stage03_transform.py)
- [stage04_analyze_phase4.py](/src/nlp/stage04_analyze_phase4.py)
- [stage05_load.py](/src/nlp/stage05_load.py)

# Part D3: Custom Application

I originally wanted to find a website besides arxiv to use for the custom application. I spent a very long time trying to find one. When I did finally find a website that didn't give me a 403 error and that I could successfully validate the data, I started to look at transforming it. I realized that there was no way I would finish in time. So I decided to switch the website again and go back to arxiv.

I decided to focus on the difference of the data before and after stop-word removal. I ran the transform and analyze stages twice, once with the stop words still included and once with the stop words removed.

## Basic Data Before Stop-Word Removal

![Basic Data Info](/docs/images/data_basics.png)

![Top Ten With](/docs/images/D3_with_top_tokens.png)

![Word Cloud With](/docs/images/D3_with_wordcloud.png)

## Data After Stop Word Removal

![After Basic Data](/docs/images/data_basics_after.png)

![Top Ten After](/docs/images/D3_without_top_tokens.png)

![Word Cloud After](/docs/images/D3_without_wordcloud.png)

After removing the stop words, there were fewer tokens as was to be expected. The type token ratio increased with the removal of the stop words, from 64% up to 76%.

In the initial run, the top three words were "a", "the", & "and". These words do not provide any context or meaning towards the abstract so it makes sense to remove them. The top 10 words after the removal of the stop words provide much more context for the meaning of the abstract.

## Running D3:

To run the pipeline, use the command:
  uv run python -m nlp.pipeline_web_html_d3

It will run the files:

- [pipeline_web_html_d3.py](/src/nlp/pipeline_web_html_d3.py)
- [config_d3.py](/src/nlp/config_d3.py)
- [stage01_extract.py](/src/nlp/stage01_extract.py)
- [stage02_validate.py](/src/nlp/stage02_validate.py)
- [stage03_transform_d3.py](/src/nlp/stage03_transform_d3.py)
- [stage04_analyze_d3.py](/src/nlp/stage04_analyze_d3.py)
- [stage03b_transform_d3.py](/src/nlp/stage03b_transform_d3.py)
- [stage04b_analyze_d3.py](/src/nlp/stage04b_analyze_d3.py)
- [stage05_load.py](/src/nlp/stage05_load.py)
