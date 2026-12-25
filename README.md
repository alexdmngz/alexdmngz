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

How do you split money between several investments with the least risk? This Python program calculates it, and checks the answer with **61 years of data from 10 US industries**.

> **It lowered risk, but it also earned less.**  
> 22% less volatility than equal parts, with 9.9% growth a year against 11.3%. For each unit of risk, both earned practically the same.

- **Optimization:** the minimum volatility portfolio of Markowitz, solved with SciPy.
- **Validation:** the decision is repeated every month from 1965 to 2026, using only earlier data and paying trading costs.
- **Limits, also measured:** the reduction in risk went from 29% in 1965–1979 to 13% since 2013.

<details>
<summary><strong>See the results</strong></summary>

![Volatility of the formula and of equal parts, from 1966 to 2026](assets/portfolio-risk.png)

![Value of one dollar invested in 1965 with the formula and with equal parts](assets/portfolio-growth.png)

*Study and learning project, not investment advice. Industry returns from the Kenneth R. French Data Library.*

</details>

**[Explore the code](https://github.com/alexdmngz/portfolio-optimizer)** · [See how it works](https://github.com/alexdmngz/portfolio-optimizer#how-it-works)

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
