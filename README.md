<div align="center">

<img src="assets/divider.svg" width="100%" alt=""/>

## 📚 Table of Contents

- [Topics Covered](#-topics-covered)
- [At a Glance](#-at-a-glance)
- [Scoreboard](#-scoreboard)
- [The Projects](#-the-projects)
- [Learn by Topic](#-learn-by-topic)
- [Algorithms Used](#-algorithms-used)
- [Tech Stack](#-tech-stack)
- [How to Use This Hive](#-how-to-use-this-hive)
- [About the Author](#-about-the-author)

<img src="assets/divider.svg" width="100%" alt=""/>

## 🧭 Topics Covered

<div align="center">
<img src="assets/topics.svg" alt="Regression, Classification, NLP and Computer Vision" width="100%"/>
</div>

<img src="assets/divider.svg" width="100%" alt=""/>

## ⚡ At a Glance

<!--
ADD A NEW PROJECT: copy one row below, paste it at the bottom of this table,
and change the number, name, task, model, score and repo link.
-->

| # | Project                              | Task                      | Model                        |                                      Score                                      |                                               Repo                                               |
| :-: | ------------------------------------ | ------------------------- | ---------------------------- | :-----------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------------: |
| 1 | 🍷 Wine Quality Prediction           | Classification            | Random Forest                |   ![](https://img.shields.io/badge/Accuracy-92.8%25-38bdf8?style=flat-square)   |                 [Open](https://github.com/KinGMssN/Wine-Quality-Prediction-Model)                 |
| 2 | 🏠 House Price Prediction            | Regression                | XGBoost                      |    ![](https://img.shields.io/badge/R%C2%B2-0.837-34d399?style=flat-square)    |                 [Open](https://github.com/KinGMssN/House-price-prediction-model)                 |
| 3 | 💳 Credit Card Fraud Detection       | Imbalanced Classification | Logistic Regression          |   ![](https://img.shields.io/badge/Accuracy-92.9%25-38bdf8?style=flat-square)   |               [Open](https://github.com/KinGMssN/Credit-Card-Fraud-Detection-Model)               |
| 4 | 🩺 Diabetes Prediction               | Classification            | Linear SVM                   |   ![](https://img.shields.io/badge/Accuracy-77.3%25-38bdf8?style=flat-square)   |                   [Open](https://github.com/KinGMssN/Diabetes-Prediction-Model)                   |
| 5 | 🏦 Loan Status Prediction            | Classification            | Linear SVM                   |   ![](https://img.shields.io/badge/Accuracy-79.2%25-38bdf8?style=flat-square)   |                 [Open](https://github.com/KinGMssN/Loan-Status-Prediction-Model)                 |
| 6 | 🪙 Gold Price Prediction             | Regression                | Random Forest                |    ![](https://img.shields.io/badge/R%C2%B2-0.991-34d399?style=flat-square)    |                  [Open](https://github.com/KinGMssN/Gold-price-Prediction-Model)                  |
| 7 | 🚗 Car Price Prediction              | Regression                | Linear Regression / Lasso    |    ![](https://img.shields.io/badge/R%C2%B2-0.9068-34d399?style=flat-square)    |                  [Open](https://github.com/KinGMssN/Car-price-prediction-model)                  |
| 8 | 📰 Fake News Prediction              | NLP Classification        | TF-IDF + Logistic Regression |  ![](https://img.shields.io/badge/Accuracy-94.78%25-a78bfa?style=flat-square)  |                  [Open](https://github.com/KinGMssN/Fake-News-Prediction-Model)                  |
| 9 | 🪨 Rocks vs Mines Prediction         | Signal Classification     | Logistic Regression          |   ![](https://img.shields.io/badge/Accuracy-76.2%25-38bdf8?style=flat-square)   |                [Open](https://github.com/KinGMssN/Rocks-vs-Mines-Prediction-Model)                |
| 10 | 🎥 Footfall & Congestion Heatmapping | Computer Vision           | YOLOv8 + ByteTrack           | ![](<https://img.shields.io/badge/HackAP-3rd%20Place-f59e0b?style=flat-square>) | [Open](https://github.com/KinGMssN/Footfall-Density-Congestion-Heatmapping-from-Low-Quality-CCTV) |

<img src="assets/divider.svg" width="100%" alt=""/>

## 🏆 Scoreboard

<!--
ADD A NEW PROJECT: copy one line, change the name, the score, and the number of
filled blocks (█ = filled, ░ = empty, 20 blocks total, 1 block = 5%).
-->

```text
PROJECT                     SCORE       PROGRESS
─────────────────────────────────────────────────────────────
Gold Price Prediction       R2  0.991   ████████████████████ †
Fake News Prediction        Acc 94.78%  ███████████████████░
Credit Card Fraud Detection Acc 92.9%   ███████████████████░
Wine Quality Prediction     Acc 92.8%   ███████████████████░
Car Price Prediction        R2  0.9068  ██████████████████░░
House Price Prediction      R2  0.837   █████████████████░░░
Loan Status Prediction      Acc 79.2%   ████████████████░░░░
Diabetes Prediction         Acc 77.3%   ███████████████░░░░░
Rocks vs Mines Prediction   Acc 76.2%   ███████████████░░░░░ *
─────────────────────────────────────────────────────────────
Footfall & Congestion
```

> Acc = test accuracy · R2 = test R² (shown as a percentage in the bar)
> † Shuffled split on time-ordered data, so optimistic · \* Small test set (about 21 samples), a rough estimate
> Every score is the headline test-set metric from that project's own README.

<img src="assets/divider.svg" width="100%" alt=""/>

## 🧪 The Projects

### 1. 🍷 Wine Quality Prediction

**Predicts whether a red wine is Good or Bad from its physicochemical properties.**

|                          |                                                                                    |
| ------------------------ | ---------------------------------------------------------------------------------- |
| **Model**          | Random Forest classifier                                                           |
| **Inputs**         | Acidity, sulphates, alcohol and other lab measurements                             |
| **Test accuracy**  | **92.8%**                                                                    |
| **You will learn** | How ensemble trees handle many numeric features in a binary classification problem |

🔗 **[Wine-Quality-Prediction-Model](https://github.com/KinGMssN/Wine-Quality-Prediction-Model)**

---

### 2. 🏠 House Price Prediction

**Predicts the median house value from census data on the California Housing dataset.**

|                          |                                                             |
| ------------------------ | ----------------------------------------------------------- |
| **Model**          | XGBoost regressor                                           |
| **Inputs**         | 8 census features such as income, location and house age    |
| **Test R²**       | **0.837**                                             |
| **You will learn** | Gradient-boosted regression on a classic real-world dataset |

🔗 **[House-price-prediction-model](https://github.com/KinGMssN/House-price-prediction-model)**

---

### 3. 💳 Credit Card Fraud Detection

**Flags fraudulent transactions in a dataset where only about 0.17% of rows are fraud.**

|                          |                                                                            |
| ------------------------ | -------------------------------------------------------------------------- |
| **Model**          | Logistic Regression                                                        |
| **Technique**      | Undersampling to balance the classes                                       |
| **Test accuracy**  | **92.9%** (on a balanced test set)                                   |
| **You will learn** | Why imbalanced data needs special handling, and how undersampling fixes it |

🔗 **[Credit-Card-Fraud-Detection-Model](https://github.com/KinGMssN/Credit-Card-Fraud-Detection-Model)**

---

### 4. 🩺 Diabetes Prediction

**Predicts whether a patient has diabetes from 8 clinical measurements.**

|                          |                                                 |
| ------------------------ | ----------------------------------------------- |
| **Model**          | Linear SVM classifier                           |
| **Inputs**         | Glucose, BMI, blood pressure and more           |
| **Test accuracy**  | **77.3%**                                 |
| **You will learn** | Support Vector Machines on medical tabular data |

🔗 **[Diabetes-Prediction-Model](https://github.com/KinGMssN/Diabetes-Prediction-Model)**

---

### 5. 🏦 Loan Status Prediction

**Predicts loan approval from applicant details.**

|                          |                                                                                  |
| ------------------------ | -------------------------------------------------------------------------------- |
| **Model**          | Linear SVM classifier                                                            |
| **Inputs**         | Income, education, property area and more                                        |
| **Test accuracy**  | **79.2%**, versus about 69% for always predicting "approved"               |
| **You will learn** | How to judge a model against a naive baseline instead of trusting accuracy alone |

🔗 **[Loan-Status-Prediction-Model](https://github.com/KinGMssN/Loan-Status-Prediction-Model)**

---

### 6. 🪙 Gold Price Prediction

**Forecasts gold prices from historical price data.**

|                          |                                                           |
| ------------------------ | --------------------------------------------------------- |
| **Model**          | Random Forest regressor                                   |
| **Test R²**       | **0.991**                                           |
| **You will learn** | Time-series data and why a shuffled split inflates scores |

> ⚠️ The repo's README notes this figure is optimistic, because a shuffled split was used on time-ordered data. A great case study in evaluation pitfalls.

🔗 **[Gold-price-Prediction-Model](https://github.com/KinGMssN/Gold-price-Prediction-Model)**

---

### 7. 🚗 Car Price Prediction

**Predicts the selling price of a used car.**

|                          |                                                                   |
| ------------------------ | ----------------------------------------------------------------- |
| **Models**         | Linear Regression vs Lasso, compared on the same split            |
| **Inputs**         | Year, kilometres driven, fuel type, transmission, previous owners |
| **Test R²**       | **0.9068** (Linear Regression, the winner)                  |
| **You will learn** | Comparing regularised and plain linear models fairly              |

🔗 **[Car-price-prediction-model](https://github.com/KinGMssN/Car-price-prediction-model)**

---

### 8. 📰 Fake News Prediction

**Detects fake news articles from their text.**

|                          |                                                                                 |
| ------------------------ | ------------------------------------------------------------------------------- |
| **Model**          | TF-IDF features + Logistic Regression                                           |
| **Test accuracy**  | **94.78%** on 14,427 test articles                                        |
| **You will learn** | Turning raw text into numbers and classifying it with a simple, strong baseline |

🔗 **[Fake-News-Prediction-Model](https://github.com/KinGMssN/Fake-News-Prediction-Model)**

---

### 9. 🪨 Rocks vs Mines Prediction

**Tells rocks apart from mines using sonar signals alone: no camera, no image, just signal.**

|                          |                                                                                       |
| ------------------------ | ------------------------------------------------------------------------------------- |
| **Model**          | Logistic Regression classifier                                                        |
| **Test accuracy**  | **76.2%**                                                                       |
| **You will learn** | Classification on raw signal data, and how to read a score from a very small test set |

> ℹ️ The repo's README advises treating 76.2% as a rough estimate, since the test set has only about 21 samples.

🔗 **[Rocks-vs-Mines-Prediction-Model](https://github.com/KinGMssN/Rocks-vs-Mines-Prediction-Model)**

---

### 10. 🎥 Footfall Density & Congestion Heatmapping from Low-Quality CCTV

**Turns noisy, low-resolution CCTV footage into a unique-person footfall count, a top-view heat density map, and congestion graded A to F using Fruin's Level of Service.**

🏆 **3rd Place, HackAP Hackathon (Campus Vision AI theme), 6 Dec 2026, Andhra University, Visakhapatnam**

<div align="center">
<img src="assets/pipeline.svg" alt="Footfall pipeline: CCTV video to YOLOv8 to ByteTrack to self-calibration to count, heatmap and grade to Streamlit dashboard" width="100%"/>
</div>

|                          |                                                                            |
| ------------------------ | -------------------------------------------------------------------------- |
| **Detection**      | YOLOv8                                                                     |
| **Tracking**       | ByteTrack                                                                  |
| **Calibration**    | Self-calibrates from the people visible in the frame                       |
| **Output**         | Footfall count, heatmap, Fruin Level of Service grade (A to F)             |
| **Interface**      | Streamlit dashboard                                                        |
| **Hardware**       | Runs on CPU only                                                           |
| **You will learn** | An end-to-end computer vision pipeline, from raw video to a live dashboard |

🔗 **[Footfall-Density-Congestion-Heatmapping-from-Low-Quality-CCTV](https://github.com/KinGMssN/Footfall-Density-Congestion-Heatmapping-from-Low-Quality-CCTV)**

<img src="assets/divider.svg" width="100%" alt=""/>

## 🎓 Learn by Topic

Pick a topic and follow the projects in order.

| Topic                                  | Start here               | Then                            | Finally                            |
| -------------------------------------- | ------------------------ | ------------------------------- | ---------------------------------- |
| **Regression**                   | 🚗 Car Price             | 🏠 House Price                  | 🪙 Gold Price                      |
| **Classification**               | 🍷 Wine Quality          | 🩺 Diabetes                     | 🏦 Loan Status                     |
| **Imbalanced data & evaluation** | 💳 Credit Card Fraud     | 🏦 Loan Status (baseline check) | 🪨 Rocks vs Mines (small test set) |
| **NLP**                          | 📰 Fake News             |                                 |                                    |
| **Computer vision**              | 🎥 Footfall & Congestion |                                 |                                    |

### 🧭 Lessons each project teaches

| Lesson                                              | Project              |
| --------------------------------------------------- | -------------------- |
| Ensemble methods                                    | 🍷 Wine, 🪙 Gold     |
| Gradient boosting                                   | 🏠 House Price       |
| Handling class imbalance with undersampling         | 💳 Fraud             |
| Support Vector Machines                             | 🩺 Diabetes, 🏦 Loan |
| Beating a naive baseline                            | 🏦 Loan              |
| Spotting an over-optimistic evaluation              | 🪙 Gold              |
| Comparing Linear Regression and Lasso               | 🚗 Car               |
| Text vectorisation with TF-IDF                      | 📰 Fake News         |
| Reading results from a tiny test set                | 🪨 Rocks vs Mines    |
| Detection, tracking and calibration in one pipeline | 🎥 Footfall          |

<img src="assets/divider.svg" width="100%" alt=""/>

## 🧮 Algorithms Used

| Algorithm           | Family                         | Used in                          |
| ------------------- | ------------------------------ | -------------------------------- |
| Random Forest       | Ensemble (bagging)             | Wine Quality, Gold Price         |
| XGBoost             | Ensemble (boosting)            | House Price                      |
| Logistic Regression | Linear classifier              | Fraud, Fake News, Rocks vs Mines |
| Linear SVM          | Margin-based classifier        | Diabetes, Loan Status            |
| Linear Regression   | Linear regressor               | Car Price                        |
| Lasso               | Regularised linear regressor   | Car Price (compared)             |
| TF-IDF              | Text feature extraction        | Fake News                        |
| YOLOv8              | Deep learning object detection | Footfall                         |
| ByteTrack           | Multi-object tracking          | Footfall                         |

<img src="assets/divider.svg" width="100%" alt=""/>

## 🛠 Tech Stack

<div align="center">

<img src="assets/divider.svg" width="100%" alt=""/>

## 🚀 How to Use This Hive

1. **Browse** the [At a Glance](#-at-a-glance) table and pick a project that matches what you want to learn.
2. **Open the repo** using the link in its card.
3. **Read its README** for the dataset, the steps and the full results.
4. **Clone and run it** yourself, then change the model or the features and see how the score moves.

```bash
git clone https://github.com/KinGMssN/<repo-name>.git
cd <repo-name>
pip install -r requirements.txt
```

<img src="assets/divider.svg" width="100%" alt=""/>

## 👤 About the Author

<div align="center">

<img src="assets/footer.svg" width="100%" alt=""/>
