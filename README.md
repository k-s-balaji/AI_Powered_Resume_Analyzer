# AI-Powered Resume Analyzer

Upload your resume, type the roles you want, and get live remote jobs ranked by how well you fit, plus a short plan of which skills to learn next.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)]
[(https://colab.research.google.com/github/k-s-balaji/AI_Powered_Resume_Analyzer/blob/main/AI_Powered_Resume_Analyzer.ipynb)]

## What it does
1. **Fetches jobs** for your chosen roles from the Himalayas job API and cleans the listings (HTML removal, deduplication, senior roles and mismatched titles filtered out).
2. **Reads your resume** (PDF, via PyMuPDF) and extracts skills using a keyword list.
3. **Ranks jobs** with a weighted score:
   - 50% semantic similarity (Sentence-BERT, `all-MiniLM-L6-v2`)
   - 20% TF-IDF cosine similarity
   - 30% skill coverage
4. **Groups jobs** into *Good fit*, *Almost there* and *Stretch*, based on skill match and the years of experience asked.
5. **Plans your learning:** finds the top 3 skills that bring the most extra jobs within reach.

## Sample run (role: data analyst)
- 1,200 listings fetched, 93 relevant jobs after cleaning
- Jobs within reach: 4
- Suggested skills: Excel, Statistics, Power BI
- After learning those three: 4 → 14 jobs within reach

## Tech stack
Python, Pandas, scikit-learn (TF-IDF, cosine similarity), Sentence-Transformers, PyMuPDF, BeautifulSoup, Matplotlib, REST API

## How to run
1. Click the **Open in Colab** badge above.
2. Run all cells.
3. Enter the roles you want (comma separated) and upload your resume PDF when asked.

## Limitations
- Skills are matched from a fixed keyword list, so skills outside the list aren't detected.
- Experience requirements are read from phrases like "3 years", which can miss unusual wording.
- Results depend on what the job API returns at the time you run it.

## Credits
Job data from the [Himalayas](https://himalayas.app) API.

## Author
Balaji K S · [LinkedIn](https://linkedin.com/in/balajiks) · [Portfolio](https://k-s-balaji.github.io/Portfolio)

## License
MIT
