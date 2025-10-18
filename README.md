# Evidence Synthesis Streamlit App (v4.2a)

This patch adds a **safe fallback** when `matplotlib` is missing so the app won't crash
when using `pandas.Styler.background_gradient`.

## Install
Pick one requirements file and install:

- Default (no PyMuPDF, **includes matplotlib**):
  ```bash
  pip install -r requirements.txt
  ```

- macOS + Python 3.13 (no PyMuPDF, **includes matplotlib**, newer numpy/pandas):
  ```bash
  pip install -r requirements-macos-313.txt
  ```

- With PyMuPDF (Python 3.12 recommended):
  ```bash
  pip install -r requirements-with-fitz.txt
  ```

If you still want to skip matplotlib entirely, the app will just render an **unstyled** heatmap table and show an info message.

## Run
```bash
streamlit run app.py
```
