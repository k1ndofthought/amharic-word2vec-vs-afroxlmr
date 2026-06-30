# Word2Vec vs. Afro-XLM-R for Amharic Semantic Similarity

Undergraduate thesis project (Sivas Cumhuriyet University, Dept. of Statistics & Computer Science, 2026) comparing a static word embedding model (**Word2Vec**) against a contextual multilingual transformer (**Afro-XLM-R**) on Amharic semantic textual similarity — evaluated both for **accuracy** and for **computational efficiency**, framed through a **Green AI** lens.

> Amharic is a morphologically rich, low-resource language with very few ready-made NLP tools, labeled datasets, or pretrained models. This project asks: for a low-resource language *and* low-resource hardware, is a lightweight 2013-era embedding model still a reasonable choice against a modern transformer?

## Results

A hand-built evaluation set of 50 Amharic sentence pairs (human-rated 0–5 for semantic similarity) was scored by both models using cosine similarity over mean-pooled sentence embeddings, then correlated against human judgments.

| Model | Spearman ρ | p-value | Pearson r | Inference time (50 pairs) | Model size |
|---|---|---|---|---|---|
| Word2Vec (Skip-gram, 200d) | 0.360 | 0.131 | 0.368 | 0.002 s | 2.4 MB |
| Afro-XLM-R (feature extraction) | 0.410 | 0.081 | 0.368 | 3.91 s | 1,060.7 MB |

**Word2Vec is ~1,600x faster and ~440x smaller on disk**, at the cost of a modestly lower rank correlation with human judgment. Afro-XLM-R's contextual representations track human similarity judgments slightly better, but the accuracy gain is small relative to the jump in compute and memory footprint — illustrating the accuracy/efficiency trade-off that Green AI research is concerned with.

<p align="center">
  <img src="results/semantic_similarity_results.png" alt="Regression plots: model cosine similarity vs. human evaluation scores" width="700">
</p>

## Method

- **Word2Vec**: Skip-gram architecture (`vector_size=200, window=5, min_count=5, epochs=30`), trained from scratch on a corpus of Amharic news sentences using Gensim. Sentence vectors are the mean of in-vocabulary word vectors.
- **Afro-XLM-R** (`Davlan/afro-xlmr-base`): used in feature-extraction mode (no fine-tuning, due to lack of labeled Amharic data). Sentence vectors are the mean-pooled last hidden states over tokens.
- Both models are scored with cosine similarity and compared to human ratings via **Spearman** (primary, rank-based) and **Pearson** correlation.
- Efficiency is measured directly: wall-clock inference time over the evaluation set and on-disk/parameter-derived model size — operationalizing "Green AI" as a measurable criterion rather than a purely theoretical one.

Full methodology, theoretical background (Word2Vec architectures, self-attention, cosine similarity, Spearman correlation, Green AI), and literature review are in the [thesis PDF](thesis/salih_kedir_thesis.pdf) (Turkish).

## Repository structure

```
.
├── notebooks/
│   └── amharic_word2vec_vs_afroxlmr.ipynb   # full pipeline, runnable end-to-end
├── data/
│   ├── evaluation_set.csv                   # 50 hand-labeled Amharic sentence pairs
│   ├── news_amharic_sentences.txt.gz        # full Word2Vec training corpus (gzipped)
│   └── news_amharic_sample.txt              # first 300 lines, for a quick look
├── results/
│   └── semantic_similarity_results.png      # regression plots (model vs. human scores)
├── thesis/
│   └── salih_kedir_thesis.pdf               # full thesis (Turkish)
├── requirements.txt
└── LICENSE
```

## Running it yourself

```bash
git clone https://github.com/<your-username>/amharic-word2vec-vs-afroxlmr.git
cd amharic-word2vec-vs-afroxlmr
pip install -r requirements.txt
gunzip -k data/news_amharic_sentences.txt.gz
jupyter notebook notebooks/amharic_word2vec_vs_afroxlmr.ipynb
```

The Afro-XLM-R weights (~1 GB) download automatically from Hugging Face Hub on first run. The Word2Vec model trains from the included corpus in well under a minute on a standard laptop CPU — no GPU required for either model in this setup.

## Citation

If you reference this work:

```
Kedir, S. Y. (2026). Yeşil Yapay Zeka Perspektifinden Word2Vec ve Afro-XLM-R:
Amharca Anlamsal Benzerlik Görevinde Performans-Verimlilik Karşılaştırması.
Undergraduate thesis, Sivas Cumhuriyet University.
```

## Acknowledgments

Supervised by Öğr. Gör. Nihal Duman Suna, Dept. of Statistics and Computer Science, Sivas Cumhuriyet University.

## License

Code is released under the [MIT License](LICENSE). The thesis PDF is included for reference; please cite if you use it.
