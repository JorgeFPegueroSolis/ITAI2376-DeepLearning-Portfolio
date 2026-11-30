# Module 2: The Deep Learning Toolkit

## What this module taught
- **Languages:** Python as the industry standard; Julia, R and Wolfram as alternatives.
- **Environments:** local machine (GPU, 16–32 GB RAM, SSD), cloud (AWS SageMaker, Google Colab/Vertex AI, Azure ML) and hybrid setups, plus how to choose between them based on data size, budget and collaboration needs.
- **Practice platforms:** Kaggle, GitHub and Hugging Face.
- **Frameworks:** PyTorch (research), TensorFlow/Keras (production) and JAX (high-performance research), with their learning curves and communities.

## What I learned
- The right setup depends on the project: develop and prototype locally, then scale training on the cloud.
- Frameworks are tools with different strengths, not competitors with one winner.
- **AutoML** automates data preparation, feature engineering, model selection and hyperparameter tuning. It saves time and lowers the expertise barrier, but it offers limited customization, produces black-box models, can be costly and can overfit.
- **AutoGluon (AWS)** has a high-level, modular API and covers deep learning well, but has no built-in distributed computing. **H2O AutoML** is distributed, supports Python, R, Java and Scala, offers a web UI, and gives more control through `max_models`, `max_runtime_secs` and `h2o.explain()`.

## Assignment: AutoGluon vs. H2O AutoML
I compared the two AutoML tools in two deliverables:
- [`A02a_JorgePeguero_ITAI2376.pdf`](A02a_JorgePeguero_ITAI2376.pdf): slide presentation.
- [`A02b_JorgePeguero_ITAI2376.pdf`](A02b_JorgePeguero_ITAI2376.pdf): written report.

Both cover what AutoML is, its pros and cons, each tool's key features, a real-world case for each (Amazon supply chain for AutoGluon, predictive maintenance for H2O) and a side-by-side comparison. I also ran a regression comparison notebook (*AutoGluon_vs_H2O_AutoML_Regression.ipynb*).
