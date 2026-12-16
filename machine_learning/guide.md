# Machine Learning Workshop: Student Guide

Welcome! This guide explains what is in this folder and how to use it.
You do **not** need any machine learning experience. If you know a little Python, you are ready.

---

## 1. What will I learn?

By the end of the workshop you will be able to:

1. **Clean** a messy table of data and **draw charts** from it.
2. **Prepare** data so a machine learning model can use it.
3. **Understand** the most common machine learning algorithms.
4. **Build and test** your own models that predict real things (who survived the Titanic, how much insurance costs).

---

## 2. What is in this folder?

```
machine_learning/
├── guide.md                  <- you are here
├── presentations/            <- slides and an interactive demo
│   ├── Data Cleaning and Visualization with pandas, NumPy and Matplotlib.pptx
│   ├── Data Preprocessing for Machine Learning.pptx
│   ├── Machine Learning Algorithms.pptx
│   └── ML algorithm playground.html
└── notebooks/                <- hands-on practice (Python)
    ├── Beginner Practice - Cleaning and Charts (Exercises).ipynb
    ├── Beginner Practice - Cleaning and Charts (Solutions).ipynb
    ├── Preprocessing Practice (Exercises).ipynb
    ├── Preprocessing Practice (Solutions).ipynb
    ├── 01_titanic_classification_student.ipynb
    ├── 01_titanic_classification_solution.ipynb
    ├── 02_insurance_regression_student.ipynb
    └── 02_insurance_regression_solution.ipynb
```

### The slides (`presentations/`)

| File | What it covers | Size |
| --- | --- | --- |
| **Data Cleaning and Visualization with pandas, NumPy and Matplotlib** | Fix messy data (missing values, duplicates, typos, outliers) and pick the right chart | 33 slides |
| **Data Preprocessing for Machine Learning** | Turn a clean table into model-ready numbers, without cheating | 31 slides |
| **Machine Learning Algorithms** | A visual tour of 10 algorithms and how they learn | 21 slides |
| **ML algorithm playground** (`.html`) | 11 interactive demos. Open it in your web browser. | - |

### The notebooks (`notebooks/`)

A **notebook** (`.ipynb`) is a page where you write Python in small blocks called **cells** and run them one by one. You see the result right under each cell.

Most notebooks come in **two versions**:

- **Exercises / Student**: has blanks for you to fill in. **Start here.**
- **Solutions / Solution**: has the finished answers. **Open it only after you try.** Peeking too early is the fastest way to learn nothing.

---

## 3. Suggested order

Follow this path. Each step builds on the one before.

| Step | Do this | Why |
| --- | --- | --- |
| 1 | Slides: **Data Cleaning and Visualization** | Learn the three tools: NumPy, pandas, Matplotlib |
| 2 | Notebook: **Beginner Practice - Cleaning and Charts (Exercises)** | Practise those tools on small examples |
| 3 | Slides: **Data Preprocessing for Machine Learning** | Learn how to prepare data for a model |
| 4 | Notebook: **Preprocessing Practice (Exercises)** | Practise the full preparation pipeline |
| 5 | Slides: **Machine Learning Algorithms** + the **playground** | Learn how the models think |
| 6 | Notebook: **01 Titanic (student)** | Your first real prediction project |
| 7 | Notebook: **02 Insurance (student)** | A second project, where you lead more |

Short on time? Do steps 5, 6 and 7 first. Come back to the rest later.

---

## 4. Set up your computer

You have two choices. **Option A is easier** for beginners.

### Option A: Google Colab (no installation)

1. Go to <https://colab.research.google.com> and sign in with a Google account.
2. Click **File → Upload notebook** and choose a `.ipynb` file from the `notebooks` folder.
3. Start working. Everything you need is already installed.

Colab runs in your browser, so you need an internet connection.

### Option B: On your own computer

1. Install **Python 3.9 or newer** from <https://www.python.org/downloads/>.
2. Open a terminal (Command Prompt or PowerShell on Windows, Terminal on Mac) and install the tools:

   ```
   pip install numpy pandas matplotlib seaborn scikit-learn jupyter
   ```

3. Go to the `machine_learning` folder and start Jupyter:

   ```
   cd machine_learning
   jupyter notebook
   ```

4. Your browser opens. Click the `notebooks` folder, then click a notebook to open it.

> **Tip:** VS Code also opens `.ipynb` files if you install its *Python* and *Jupyter* extensions.

### Internet needed?

- The two **Titanic** and **Insurance** notebooks download their data from the internet, so you must be online when you run them.
- The **Beginner Practice** and **Preprocessing Practice** notebooks make their own small data tables, so they work offline.

---

## 5. How to use a notebook

You only need to learn a few things.

| I want to... | Do this |
| --- | --- |
| Run a cell | Click it, then press **Shift + Enter** |
| Run the whole notebook | Menu: **Run → Run All** (or **Runtime → Run all** in Colab) |
| Fix a mistake | Edit the cell and run it again. Nothing breaks. |
| Start fresh | Menu: **Kernel → Restart** (or **Runtime → Restart session** in Colab) |

**Golden rule: run the cells from top to bottom, in order.** Later cells use things created by earlier cells. If you skip one, you will see an error.

### The little signs in the practice notebooks

| Sign | Meaning |
| --- | --- |
| 👀 **EXAMPLE** | A worked example. Just run it and read the result. |
| ✏️ **YOUR TURN** | Your task. Replace each `___` with your answer, then run the cell. |
| ▶️ **Run me to check** | Run it to see if you are right. ✅ means correct. ❌ gives you a tip. |
| 💡 **Need a hint?** | Click it to open a hint. |

In the **Titanic** and **Insurance** notebooks, the blanks are written as `...` and the tasks start with `# Your turn`. Replace the `...` with your own code.

---

## 6. What is in each notebook?

### Beginner Practice: Cleaning and Charts
For complete beginners. Four parts:

1. **NumPy**: work with lists of numbers
2. **pandas**: clean a table (like a spreadsheet)
3. **Matplotlib**: draw charts
4. **Which chart should I use?**: a short quiz

### Preprocessing Practice
Prepare a table of customers to predict who will **cancel** their subscription. Eight parts:

1. Explore and clean (duplicates, useless columns, messy text, impossible values)
2. Split into train and test sets
3. Fill missing values
4. Turn words into numbers (encode)
5. Scale numbers
6. Check class balance
7. Put it all in one **Pipeline**, test it, tune it and save it
8. Quick quiz

### 01 Titanic: who survived?
**Task:** predict if a passenger survived (yes or no). This is called **classification**.
The notebook walks through a full project:

Meet the data → split and set a baseline → explore and plot → clean → try three models → create better features → check results → make a submission file.

### 02 Insurance: how much will it cost?
**Task:** predict a number, the yearly medical cost in dollars. This is called **regression**.
The steps are similar to the Titanic notebook, but you do more of the work yourself.

---

## 7. The interactive playground

Open `presentations/ML algorithm playground.html` by double-clicking it. It opens in your browser.

You will find **11 demos**: linear regression, logistic regression, k-nearest neighbours, decision trees, support vector machines, neural networks, bagging (random forests), boosting, k-means, PCA and Q-learning.

In each demo you can:

- **Click** to add data points
- **Drag** points around
- **Move the sliders** to change the settings
- **Watch** the model learn in real time

Don't just read about the algorithms, play with them. Try to break a model, then see why it broke.

---

## 8. Key words in plain language

| Word | Simple meaning |
| --- | --- |
| **Machine learning** | The computer finds the rules from examples, instead of a person writing the rules |
| **Model** | The thing that learns from data and makes predictions |
| **Feature** | One piece of information about each row (for example age or fare) |
| **Target** | The thing you want to predict (for example *survived*) |
| **Training set** | The data the model learns from |
| **Test / validation set** | Data kept hidden, like a secret exam, to check the model honestly |
| **Baseline** | The simplest possible guess. Your model must beat it. |
| **Classification** | Predicting a category (yes/no, cat/dog) |
| **Regression** | Predicting a number (a price, a temperature) |
| **Missing value** | An empty cell in the table (shown as `NaN`) |
| **Outlier** | A value far away from the others |
| **Encoding** | Turning words into numbers |
| **Scaling** | Putting numbers on a similar size so big numbers do not dominate |
| **Pipeline** | All the preparation steps and the model chained into one object |
| **Overfitting** | The model memorises the training data and fails on new data |
| **Data leakage** | Information from the answers or the test set sneaks into training, so the score looks better than it really is |
| **Cross-validation** | Testing the model several times on different slices of the data, to avoid a lucky result |
| **Accuracy** | The share of predictions that are correct |
| **MAE** | Mean absolute error: on average, how far off a number prediction is (lower is better) |

---

## 9. Three habits of good data scientists

1. **Split first.** Put the test data away before you explore or clean anything. Never let the model see it early.
2. **Start simple.** Build a baseline, then see if a fancier model really beats it.
3. **Check your work.** Look at the data, check your score more than once, and ask "does this make sense?"

---

## 10. Problems and fixes

| Problem | Fix |
| --- | --- |
| `NameError: name 'df' is not defined` | You skipped a cell. Run the notebook from the top. |
| `ModuleNotFoundError: No module named 'seaborn'` (or another name) | Install it: `pip install seaborn` (use the name from the error). |
| A cell shows `...` or `___` and gives an error | You have not filled in that blank yet. |
| The data does not download | Check your internet connection and run the cell again. |
| Results look strange after many edits | Restart the kernel and **Run All** from the top. |
| The ❌ will not go away | Open the 💡 hint. Still stuck? Ask a mentor, or look at the matching solutions notebook. |
| The playground looks plain | It loads fonts from the internet. It still works offline, only the font changes. |

---

## 11. Tips for success

- **Type the code yourself** instead of copy-pasting. You learn more.
- **Change things and see what happens.** You cannot break anything: just re-run the cell.
- **Read error messages.** The last line usually says what is wrong.
- **Ask questions.** Every expert was once a beginner.
- **Take breaks.** A short walk often solves the bug.

Have fun, and happy learning! 🚀
