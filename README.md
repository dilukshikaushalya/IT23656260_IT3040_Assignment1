# IT3040 – Assignment 1  
## Transliteration Accuracy Testing (Option 1)

**Student Name:** Dilukshi Kaushalya  
**Registration Number:** IT23656260  

---

## 📌 Project Overview

This project focuses on evaluating the accuracy of a Sinhala transliteration system that converts **chat-style Singlish input into Sinhala output**.

The application tested:  
👉 https://www.pixelssuite.com/chat-translator  

The objective is to identify incorrect transliterations and automate testing using **Playwright**.

---

## 🎯 Objectives

- Test the accuracy of Singlish → Sinhala transliteration
- Identify at least **50 failing test cases**
- Cover **24 Singlish input types**
- Automate testing using **Playwright**
- Record results in an Excel file

---

## 🛠️ Technologies Used

- Python 3.11 / 3.12  
- Playwright  
- OpenPyXL  
- Microsoft Excel  

---

## ⚙️ Setup Instructions

### 1. Install Prerequisites

- Install Python (3.11 or 3.12)
- Install Google Chrome

---

### 2. Clone the Repository

```bash
git clone https://github.com/dilukshikaushalya/IT23656260_IT3040_Assignment1.git
cd IT23656260_IT3040_Assignment1
3. Install Dependencies
pip install -U pip
pip install playwright openpyxl
playwright install
4. Prepare Test Cases

Open the Excel file:

Assignment 1 - Test cases.xlsx
Fill the following columns:
TC ID
Input length type (S / M / L)
Input
Expected Output

❗ Do NOT fill:

Actual Output
Status
5. Run the Automation Script
python test_automation.py --excel "test_automation/Assignment 1 - Test cases.xlsx" --url "https://www.pixelssuite.com/chat-translator" --wait-ms 5000 --type-delay-ms 80 --slow-mo-ms 200 --save-every 1 --keep-open
6. Check Results
Open the Excel file again
Verify:
Actual Output
Status (Pass / Fail)
7. Final Step (Manual)

Add these columns to Excel:

Singlish input types covered
Evidence or rationale

Fill them based on your analysis.

📂 Project Structure
IT23656260_IT3040_Assignment1/
│
├── test_automation/
│   ├── test_automation.py
│   ├── Assignment 1 - Test cases.xlsx
│
├── README.md
🧪 Test Case Guidelines
Total: 50 test cases
All should be negative cases (failures)
Must cover:
Questions
Commands
Greetings
Slang
Emojis
Numbers
Dates
English mix usage
and more...
⚠️ Important Notes
Repository must be public
Do not copy test cases (plagiarism < 10%)
Rename files using your registration number
Submit before deadline
📬 Submission

Submit:

GitHub repository link
Completed Excel file
🙌 Acknowledgement

This project was completed as part of the IT3040 – ITPM module.


---

✅ You can copy this and paste into your `README.md` file directly.

If you want, I can also:
- :contentReference[oaicite:0]{index=0}  
- Or :contentReference[oaicite:1]{index=1} 👍
