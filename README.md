# Phishing Website Detection Using Machine Learning

This project tackles the growing threat of phishing websites — fake webpages that mimic legitimate ones to steal sensitive user data — using supervised machine learning techniques. Our objective is to build a classifier that can detect such sites with a strong focus on minimizing **false negatives**, which pose a severe security risk.

---

## Business Use Case

Phishing websites pose a serious risk to:
- **E-commerce companies** (brand impersonation and customer theft)
- **Financial services** (banking credential fraud)
- **Any online platform** where users submit sensitive information

### Why It Matters
- **False negatives (missed phishing sites)** → High security risk, legal consequences, loss of user trust.
- **False positives (flagging legit sites)** → Inconvenience, but lower risk.

An accurate detection system helps:
- Safeguard user data and brand trust
- Comply with cybersecurity standards
- Prevent financial losses

---

## ML Concepts & Techniques Used

### Models Implemented
- **Logistic Regression** – Interpretable linear baseline
- **K-Nearest Neighbors (KNN)** – Non-parametric distance-based approach
- **Support Vector Classifier (SVC)** – Kernel-based decision boundary for complex separation

### Preprocessing Steps
- Cleaned and encoded categorical features
- Feature scaling (for SVC and KNN)

### Evaluation Metrics
Each model was evaluated using:

| Metric            | Purpose                                                                 |
|------------------|--------------------------------------------------------------------------|
| **Confusion Matrix** | To visualize TP, FP, FN, TN                                          |
| **Precision / Recall / F1-score** | Key metrics for imbalanced binary classification     |
| **ROC Curve & AUC** | To assess model's discriminatory ability                              |
| **Precision-Recall Curve** | Especially useful when focusing on minimizing false negatives |

### Error Type Analysis
- **False Negatives** → Highest risk (phishing site marked as safe)
- **False Positives** → Inconvenient but less risky (legitimate site flagged)

---

## Results & Model Comparison

- **SVC** performed best in minimizing **false negatives**, making it ideal for security-first applications.
- **Logistic Regression** was interpretable and fairly accurate.
- **KNN** required careful scaling and tuning but performed competitively.

---


## Business Recommendations

- Adopt the SVC model for production use where security risk must be minimized.
- Combine ML model with rule-based heuristics for layered defense.
- Invest in real-time detection systems to continuously flag new phishing attempts.

---

## Potential Extensions

- Use ensemble methods (e.g., Voting Classifier, Random Forest)
- Apply real-time feature extraction from URLs
- Integrate detection into a Flask/Streamlit API for browser add-ons or server middleware
- Explore deep learning for more dynamic phishing site detection

---

## Conclusion

This project demonstrates how machine learning can empower businesses to combat phishing threats effectively. Through a strong evaluation strategy and risk-based thinking, the final recommendations prioritize security without sacrificing performance.

> Made by Sohan L V | University of South Florida |


