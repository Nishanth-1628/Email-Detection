# 📧 Phishing Email Detection Using Machine Learning

## 📌 Project Overview

The **Phishing Email Detection System** is a Machine Learning-based project developed using Python. It identifies whether a given email or message is a phishing message or a legitimate message.

This project uses the **Multinomial Naive Bayes Algorithm** and Natural Language Processing (NLP) techniques to classify text messages based on their content.

## 🚀 Features

- **Phishing Detection:** Identifies suspicious and fraudulent messages.
- **Legitimate Email Detection:** Recognizes normal and genuine messages.
- **Text Processing:** Converts text into numerical features using CountVectorizer.
- **Machine Learning:** Uses the Multinomial Naive Bayes algorithm.
- **Model Evaluation:** Calculates accuracy score and classification report.
- **Dataset Processing:** Uses Pandas DataFrame to manage sample data.

## 🛠️ Technologies Used

- Python
- Pandas
- Scikit-learn
- CountVectorizer
- Multinomial Naive Bayes
- Natural Language Processing (NLP)

## 📂 Project Structure

```text
Phishing-Email-Detection/
│
├── phishing_detection.py
└── README.md
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Folder

```bash
cd Phishing-Email-Detection
```

### 3. Install Required Libraries

```bash
pip install pandas scikit-learn
```

### 4. Run the Project

```bash
python phishing_detection.py
```

## 🧠 Machine Learning Algorithm

**Multinomial Naive Bayes**

This algorithm is used for text classification. It predicts whether a message belongs to the phishing or legitimate category based on word-frequency features.

## 🔄 Working Process

1. Create a sample dataset containing phishing and legitimate messages.
2. Convert the dataset into a Pandas DataFrame.
3. Separate text data and classification labels.
4. Split the dataset into training and testing data.
5. Convert text into numerical features using CountVectorizer.
6. Train the Multinomial Naive Bayes model.
7. Predict the test dataset results.
8. Evaluate the model using accuracy score and classification report.

## 📊 Dataset Labels

| Label | Category |
|---|---|
| 1 | Phishing |
| 0 | Legitimate |

## 🎯 Project Objective

The main objective of this project is to demonstrate how Machine Learning and Natural Language Processing techniques can be used to identify phishing messages and improve awareness of email-based cyber threats.

## 🔐 Disclaimer

This project is developed for educational and learning purposes. The model uses a small sample dataset and is not intended for production-level phishing detection.

## 👨‍💻 Author

**Nishanth S**

GitHub: https://github.com/Nishanth-1628

---

⭐ If you find this project useful, consider giving it a star!
