<h1 align="center">Alejandro Domínguez</h1>

<p align="center">
  <strong>Economics · Mathematics · Data Science</strong><br>
  Universidad Complutense de Madrid
</p>

<p align="center">
  <a href="#projects">Projects</a> ·
  <a href="#toolkit">Toolkit</a> ·
  <a href="https://www.linkedin.com/in/alejandrodominguezlopez">LinkedIn</a> ·
  <a href="mailto:alejandro.dominguez.business@gmail.com">Email</a>
</p>

---

## About

I'm studying **Economics, Mathematics and Data Science at Universidad Complutense de Madrid**. My interests are increasingly centred on AI, particularly **language models, information retrieval and the mathematics behind them**.

My recent work includes a **retrieval benchmark** and a **portfolio optimizer** tested on six decades of market data.

## Projects

### [Retrieval Benchmark](https://github.com/alexdmngz/rag-mpe-benchmark)

*Information retrieval · Language model evaluation*

> **Finalist — 2025/26 Modelización de Problemas de la Empresa contest**  
> Developed with Shadi Fedriani Abdallah.

We compared **BM25, dense and hybrid retrieval** with a Gemini baseline on **70 multiple-choice questions** about the *REFRAG* research paper.

- **Evaluation:** answer accuracy, coverage of reference passages and the amount of context supplied to the model.
- **Pipeline:** MPNet embeddings in ChromaDB, with a MiniLM cross-encoder for reranking.
- **Included:** the question set, a local BM25 evaluation and the full Gemini experiment, with individual prompts and responses saved alongside the results.

**[Explore the code](https://github.com/alexdmngz/rag-mpe-benchmark)** · [Read the report (Spanish)](https://github.com/alexdmngz/rag-mpe-benchmark/blob/main/docs/Report%20%26%20Results.pdf)

---

### [Portfolio Optimizer](https://github.com/alexdmngz/portfolio-optimizer)

*Financial algorithms · Optimization · Backtesting*

Does optimizing a portfolio beat splitting the money equally, once you test on later data and pay trading costs? I built the optimizer in Python and tested it on **10 US industry portfolios from 1965 to 2026**.

> **It lowered risk, but did not clearly improve the return earned for that risk.**  
> Minimum volatility had 22% less volatility than equal weights, with a Sharpe ratio of 0.48 against 0.49.

- **Optimization:** minimum volatility and maximum Sharpe portfolios solved with SciPy, plus a minimum volatility version with Ledoit–Wolf shrinkage.
- **Validation:** walk-forward testing with trading costs, and block bootstrap intervals to judge whether differences are clear.
- **Application:** a Streamlit interface and command-line tools that read CSV or Excel holdings, with an offline demo on synthetic data.

<details>
<summary><strong>See the results</strong></summary>

![Growth and volatility of each strategy against equal weights](assets/portfolio-results.png)

*Study and learning project, not investment advice. Industry returns from the Kenneth R. French Data Library.*

</details>

**[Explore the code](https://github.com/alexdmngz/portfolio-optimizer)** · [Read the methodology](https://github.com/alexdmngz/portfolio-optimizer/blob/main/docs/methodology.md)

## Toolkit

| Focus | Tools |
| :--- | :--- |
| **Languages** | Python · R · SQL |
| **Data & numerical computing** | NumPy · Pandas · SciPy · scikit-learn |
| **Retrieval & evaluation** | BM25 · ChromaDB · Sentence Transformers · Gemini API |
| **Apps, charts & imports** | Streamlit · Matplotlib · yfinance · OpenPyXL |
| **Development & testing** | Git · GitHub Actions · unittest |

My mathematical interests centre on **probability, statistical inference, linear algebra and numerical methods**.

## Let's connect

I'm currently looking for **internship opportunities in AI and data science**.

[Email me](mailto:alejandro.dominguez.business@gmail.com) · [Find me on LinkedIn](https://www.linkedin.com/in/alejandrodominguezlopez)
