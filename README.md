# DNA Sequence Analyzer

Explore a DNA sequence in Streamlit. The five sidebar tools cover base counts, GC percentage, translation, reverse complement and codon usage.

## Run locally

From this directory in a fresh Python environment, run

```sh
python -m pip install streamlit
python -m streamlit run app.py
```

## Try a nine-base example

Paste `ATGGCTGCT` without a FASTA header. Select a tool and click **Run Analysis**.

| Tool | Expected result |
| --- | --- |
| DNA Analyzer | A = 1, T = 3, G = 3, C = 2 |
| GC Content | 5 of 9 bases, or 55.56% |
| Protein Translator | MAA |
| Reverse Complement | AGCAGCCAT |
| Codon Usage | ATG × 1 and GCT × 2 |

Whitespace and case are normalized. Use A, C, G and T only. Translation and codon counts use complete triplets starting at the first base. A trailing partial triplet is ignored.
