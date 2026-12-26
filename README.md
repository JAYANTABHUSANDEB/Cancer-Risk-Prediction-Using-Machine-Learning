# Cancer Risk Prediction Using Machine Learning

This educational project uses a class-weighted XGBoost model to classify records into Low, Medium, and High risk labels. It includes a Streamlit interface, the training notebook, model artifacts, and a project report. The model has no established clinical validity. Use synthetic examples when testing the interface.

## Run the demo

From the repository root, use the Python version in `.python-version`.

```bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

The training notebook expects an authorized local copy of `cancer-risk-factors.csv`. The public repository excludes that file because its redistribution status could not be verified.

- [Model report](Cancer%20Prediction%20-%20Report.pdf)
- [Deployment notes](Deployment.txt)
- [Upstream project referenced in the supplied deployment notes](https://github.com/pik1989/Cancer-Risk-Prediction)
