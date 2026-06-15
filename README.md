# 📱 SMS Spam Classifier

A machine learning project that classifies SMS messages as **spam** or **ham (not spam)** using Natural Language Processing (NLP) and a Multinomial Naive Bayes model.

---

## 🧠 How It Works

1. Raw SMS messages are cleaned (lowercased, punctuation removed)
2. Text is converted to numerical features using **TF-IDF Vectorization**
3. A **Multinomial Naive Bayes** model is trained on 80% of the data
4. The model is evaluated on the remaining 20%
5. An interactive loop lets you test any message in real time

---

## 📊 Dataset

- **Source:** [UCI SMS Spam Collection Dataset](https://archive.ics.uci.edu/ml/datasets/SMS+Spam+Collection)
- **Size:** 5,574 SMS messages
- **Distribution:** ~87% Ham, ~13% Spam
- **Format:** Tab-separated file with `Label` and `Message` columns

---

## 🗂️ Project Structure

```
sms-spam-classifier/
│
├── SMSSpamCollection        # Raw dataset (tab-separated)
├── covertspamtocsv.py       # Script to convert raw file to spam.csv
├── spam_classifier.py       # Main ML model script
├── spam.csv                 # Generated CSV (auto-created by converter)
│
├── CODE_EXPLAINED.md        # Line-by-line explanation of the code
├── requirements.txt         # Python dependencies
├── .gitignore               # Files to exclude from Git
└── README.md                # This file
```

---

## ⚙️ Setup & Installation

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/sms-spam-classifier.git
cd sms-spam-classifier
```

### 2. Create a Virtual Environment (Recommended)

```bash
python -m venv venv

# Activate on Windows
venv\Scripts\activate

# Activate on macOS/Linux
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🚀 Usage

### Step 1: Convert the Dataset

```bash
python covertspamtocsv.py
```

This reads `SMSSpamCollection` and generates `spam.csv`.

> ⚠️ **Note:** Update the file path inside `covertspamtocsv.py` to match your local directory before running.

### Step 2: Run the Classifier

```bash
python spam_classifier.py
```

The script will:
- Train the model
- Print evaluation metrics
- Start an interactive loop where you can test messages

### Example Interaction

```
Accuracy : 0.9847
Precision: 0.9726
Recall   : 0.9310
F1 Score : 0.9514

Enter a message (or 'quit'): Congratulations! You've won a FREE iPhone. Click here to claim now!
[[0.003 0.997]]
SPAM

Enter a message (or 'quit'): Hey, are you coming to the meeting tomorrow?
[[0.998 0.002]]
HAM

Enter a message (or 'quit'): quit
```

---

## 📈 Model Performance

| Metric | Score |
|--------|-------|
| Accuracy | ~98.5% |
| Precision | ~97.3% |
| Recall | ~93.1% |
| F1 Score | ~95.1% |

> Results may vary slightly depending on the random split.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.x | Programming language |
| pandas | Data loading and manipulation |
| scikit-learn | TF-IDF, model training, evaluation |
| re (built-in) | Text cleaning with regular expressions |

---

## 📖 Learn More

See [`CODE_EXPLAINED.md`](CODE_EXPLAINED.md) for a detailed, line-by-line explanation of every part of the code — ideal if you are learning ML or NLP.

---

## 🙋 Author

**Your Name**
- GitHub: [@your-username](https://github.com/your-username)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
