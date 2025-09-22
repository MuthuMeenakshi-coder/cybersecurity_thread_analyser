# Cyber Security AI Threat Analyzer 🔐

An AI-powered tool to analyze and classify **URLs, emails, file paths, and network activity** to detect potential **phishing, malware, brute-force, and DDoS attacks**.  
The project is designed to run in **Jupyter / Google Colab** and also supports an **interactive Gradio interface**.

---

## 🚀 Features
- **Phishing Detection**: Trains a RandomForest model to detect phishing URLs.
- **Malware URL Detection**: Uses n-gram features + RandomForest to classify malicious URLs.
- **Email Handling (Fixed)**: Correctly identifies safe vs malicious email domains.
- **Brute Force Detection**: Simple heuristic based on login/password attempt patterns.
- **DDoS Detection**: JSON-based heuristic using packet counts and flow rates.
- **Interactive Interface**: Gradio UI for testing inputs quickly.

---

## 📂 Project Structure
├── README.md
├── requirements.txt
├── finalieee.ipynb                   # or notebook.ipynb — main script that trains/loads models and runs Gradio                   
│          
├── datasets/
│   ├── phishing_site_urls.csv 
|   |── cybersecurity_intrusion_data.csv     # CSV used by train_phishing_model
│   └── synthetic_malware_url_dataset.csv
