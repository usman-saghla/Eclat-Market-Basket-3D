## Eclat Market Basket Analysis (with 3D Visualization)

This project performs market basket analysis on `Market_Basket_Optimisation.csv` using frequent itemset mining and renders both tabular outputs and an interactive 3D network visualization of co-purchased items.

### Repository Structure
- `eclat.ipynb` — main Jupyter notebook with data loading, mining, and visualization
- `Market_Basket_Optimisation.csv` — sample dataset of transactions (rows) with up to 20 items per transaction
- `README.md` — this documentation

### Key Features
- Frequent itemset mining (pairs) with support filtering
- Clean results table sorted by support
- Interactive 3D network graph of top co-purchases (dark theme, vibrant colors)

---

## 1) Setup

### Requirements
- Python 3.8+ (Anaconda recommended)
- Jupyter Notebook or JupyterLab

### Install Dependencies
Inside your Python environment, install the required packages:

```bash
pip install apyori plotly pandas numpy
```

Note: The notebook also includes a `%pip install apyori` cell. If using Jupyter, you can run that cell directly.

---

## 2) Dataset
- File: `Market_Basket_Optimisation.csv`
- Format: 7,501 transactions, each row contains up to 20 comma-separated items (no header).
- The notebook reads the file with `header=None` and transforms each row into a list of string items.

If you place the dataset elsewhere, update the path in the notebook cell that loads the CSV.

---

## 3) Notebook Walkthrough
Open `eclat.ipynb` and run cells top to bottom:

1. Imports and optional dependency install
2. Load dataset and build `transactions` list
3. Mine frequent item associations (pairs)
4. Convert rules to a tidy `DataFrame` (`resultsinDataFrame`) with columns: `Product 1`, `Product 2`, `Support`
5. Display the top results by support
6. Explore the interactive 3D visualization

### About the Mining Step
The notebook uses the `apyori` package (Apriori-style output) configured for pair mining, which effectively mirrors the classic “Eclat pairs” outcome under these parameters. If you want a pure Eclat implementation, you can replace the mining section with an Eclat library or implement a vertical bitset approach. For most business uses of top co-purchases, the current configuration is sufficient.

---

## 4) Parameters You Can Tweak

- `min_support` (default in notebook: `0.003`)
  - Minimum fraction of transactions that must contain the itemset

- `min_confidence` (default: `0.2`)
  - Confidence threshold for generated rules (relevant if you expand beyond pure pairs)

- `min_lift` (default: `3`)
  - Minimum lift for filtering stronger associations

- `min_length`, `max_length` (defaults: `2`, `2`)
  - Restrict to pairs; increase `max_length` to explore triplets or larger itemsets

### Tips
- Start stricter (higher thresholds) to get a concise set, then relax to discover more
- For larger itemsets, expect longer runtimes; consider sampling or segmenting the data

---

## 5) Results and Visualization

### Tabular Results
- The notebook builds `resultsinDataFrame` with top co-purchased pairs and their `Support`
- Use `nlargest(n=10, columns='Support')` (as in the notebook) to view the top results

### 3D Interactive Network (Plotly)
At the end of the notebook, a cell titled “3D Interactive Network of Top Co‑purchased Items” creates a graph where:
- Nodes are products; node size and color reflect a node strength proxy (sum of connected supports)
- Edges connect top `TOP_N` pairs; color theme is dark with vibrant `Turbo` colorscale
- You can rotate/zoom and hover for details

Run the earlier cells first so `resultsinDataFrame` is available, then execute the 3D cell. If you run the 3D cell alone, it attempts to rebuild `resultsinDataFrame` from `results` if present.

#### Customizing the Visualization
- `TOP_N`: number of highest-support pairs to display (default 30)
- Colorscale: switch `Turbo` to `Viridis`, `Plasma`, etc.
- Labels: adjust `textfont.size` and `marker.size` for readability

---

## 6) Reproducible Run (Quick Start)

```bash
# 1) (Optional) Create & activate a fresh env
conda create -n eclat-ml python=3.10 -y
conda activate eclat-ml

# 2) Install deps
pip install jupyter apyori plotly pandas numpy

# 3) Launch notebook
jupyter notebook eclat.ipynb
```

Run the notebook cells sequentially. The final two cells provide a project wrap-up and the 3D network graph.

---

## 7) Troubleshooting

- Plotly figure does not show in Jupyter:
  - Ensure you are not in a headless environment
  - In JupyterLab, install `jupyterlab-plotly` if needed or open in classic Notebook

- `ModuleNotFoundError: apyori`:
  - Re-run the `%pip install apyori` cell or `pip install apyori` in your environment

- Empty results:
  - Lower `min_support` and/or `min_lift`, or increase `TOP_N`
  - Confirm the CSV path and that the dataset has content

- Unicode/product name formatting:
  - Product names come as strings; handle special characters when exporting/printing

---

## 8) Adapting to Your Data

- Replace `Market_Basket_Optimisation.csv` with your transactional dataset
- Ensure each row is a list of items purchased together
- Adjust thresholds to fit your store size and purchase density

---

## 9) Notes for GitHub Upload

- Keep `eclat.ipynb`, `Market_Basket_Optimisation.csv`, and `README.md` at the repository root (or update paths accordingly)
- Add a `.gitignore` if you create virtual environments locally (e.g., `env/`, `.venv/`, `__pycache__/`)
- Consider adding a license (e.g., MIT) if the repo will be public

---

## 10) Acknowledgements

- Inspired by classic market basket analysis techniques (Eclat/Apriori)
- `apyori` Python package for association rule mining
- Plotly for interactive 3D visualization


