<div align="center">

# 📜 Poetry NLP, Knowledge Graphs & RAG

### Can NLP tell what makes a poem prize-worthy?

**Predicting Pushcart Prize-likeness of poems with linguistic features and clustering, then linking poems to real-world articles through a knowledge graph, a FAISS vector database and Gemini**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![spaCy](https://img.shields.io/badge/spaCy-09A3D5?style=for-the-badge&logo=spacy&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge&logo=meta&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_1.5_Flash-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
<br>
![Sentence Transformers](https://img.shields.io/badge/Sentence_Transformers-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![NetworkX](https://img.shields.io/badge/NetworkX-2C5BB4?style=for-the-badge)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)

</div>

---

## 💡 The idea

The [Pushcart Prize](https://www.pushcartprize.com/) honors the best work from small literary presses. This project asks two questions:

1. **Prediction:** do Pushcart-nominated poems share measurable linguistic traits, and how "Pushcart-like" is a new poem?
2. **Retrieval:** can a knowledge graph plus retrieval-augmented generation (RAG) connect a poem's themes to real-world articles, and explain why they match?

---

## 🔄 Pipeline

```
 Scrape poems ──▶ NLP features ──▶ Golden cluster ──▶ Pushcart-likeness score
 (nominated +      POS ratios,       centroid of          distance → 0–1 score
  random recent)   LDA topics,       nominated poems,
                   sentiment,        PCA + K-Means
                   readability
        │
        ▼
 Knowledge graph ──▶ Article scraping ──▶ SVO triples ──▶ Embeddings ──▶ FAISS ──▶ Gemini
 (spaCy + NetworkX,   related articles     subject–verb–     Sentence-        top-k      ranks matches
  transitive closure) by topic overlap     object facts      Transformers     retrieval  and explains why
```

| Stage | What it does | Tools |
|---|---|---|
| 1. Data | Scrapes 20+ Pushcart-nominated poems and random recent poems | BeautifulSoup |
| 2. Features | Part-of-speech ratios, LDA topics, sentiment, readability | spaCy, Gensim, TextBlob, textstat |
| 3. Golden cluster | Builds the "average nominated poem" and scores new poems by distance to it | NumPy, PCA, K-Means |
| 4. Knowledge graph | Turns poems into a graph of related words and concepts, with transitive closure | spaCy, NetworkX |
| 5. RAG | Finds related articles, extracts subject–verb–object triples, embeds and indexes them, retrieves the best matches | Sentence-Transformers, FAISS |
| 6. LLM evaluation | Gemini ranks the retrieved facts against the poem and explains the connection, with a human in the loop | Gemini 1.5 Flash |

---

## 📊 What the data showed

- **Nominated poems read at a harder level:** average Flesch-Kincaid grade **14.2** vs. **10.1** for the comparison poems.
- **Nominated poems use more nouns** relative to other parts of speech, visible in the boxplot below.
- **Scoring two recent poems:** *"Is This My Last Ferry Trip?"* scored **0.08** and *"A Force of Nature"* **0.003** on the 0–1 Pushcart-likeness scale, so neither sits close to the nominated profile.

<table>
<tr>
<td align="center" width="50%"><img src="images/pos-boxplot-nominated-vs-not.png" alt="POS ratios, nominated vs. non-nominated" width="100%"><br><sub>Part-of-speech ratios: nominated vs. non-nominated poems</sub></td>
<td align="center" width="50%"><img src="images/pca-clusters-golden-center.png" alt="PCA clusters with golden cluster centre" width="100%"><br><sub>Poems clustered with PCA + K-Means; ⭐ marks the golden-cluster centre</sub></td>
</tr>
<tr>
<td align="center" width="50%"><img src="images/pos-radar-golden-vs-poem.png" alt="POS radar: golden cluster vs. a new poem" width="85%"><br><sub>A new poem's linguistic profile vs. the golden cluster</sub></td>
<td align="center" width="50%"><img src="images/retrieval-by-embedding-model.png" alt="Retrieved sources by embedding model" width="100%"><br><sub>How the choice of embedding model changes which articles are retrieved</sub></td>
</tr>
</table>

> With about 20 nominated poems, the likeness score is an exploratory heuristic for comparing linguistic profiles, not a validated predictor of the prize.

---

## 🧪 Retrieval experiments

Seven experiments tested what drives retrieval quality in the poem-to-article pipeline:

| Experiment | Finding |
|---|---|
| **Chunk size** | 2-sentence chunks gave finer-grained matches; larger chunks were more coherent but less diverse |
| **Prompt temperature** | Emotionally tuned queries produced stronger matches with medium-overlap articles |
| **Embedding model** | `all-MiniLM-L6-v2` aligned better with emotional and thematic content than `paraphrase-MiniLM` |
| **Poem variants** | Rephrasing a poem changed which facts were retrieved, showing sensitivity to syntax and metaphor |
| **Gemini ranking** | Gemini gave human-style justifications and emotional ranking of retrieved facts |
| **Truncated documents** | Shorter articles kept the high-value facts while reducing noise |
| **Full poem vs. one line** | Full-poem queries gave more contextually aligned results than single lines |

**Biggest lesson:** retrieval quality depends heavily on input design. Chunk size, embedding model and especially **prompt wording** changed what the system considered "relevant".

---

## 👥 Team & my contributions

Team project with **Rutuja Patil**, **Harshavardhan Reddy** and **Aditya Rajpurohit**. All three of us built the core pipeline together: scraping, the baseline scoring model, the golden cluster, LDA, the knowledge graph and the Gemini integration.

**My individual contributions:**
- 🧪 Ran the retrieval experiments on **chunk size**, **prompt temperature** and the **embedding-model comparison**
- 📋 Built the summary tables and the final **Gemini retrieval evaluations**
- 📊 Refined the radar plots, boxplots and final visualizations

---

## ▶️ Running it

Open [`Pushcart_Prediction_using_NLP_Knowledge_Graphs_Gemini_LLM.ipynb`](Pushcart_Prediction_using_NLP_Knowledge_Graphs_Gemini_LLM.ipynb) in Google Colab and run all cells. The Gemini steps need your own API key from [Google AI Studio](https://aistudio.google.com/apikey). Store it in Colab's 🔑 **Secrets** panel instead of pasting it into the code.
