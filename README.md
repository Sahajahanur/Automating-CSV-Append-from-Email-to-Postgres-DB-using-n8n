# Automating-CSV-Append-from-Email-to-Postgres-DB-using-n8n
Automatically append the monthly CSV data sent to your Gmail into your main Postgres database — no manual imports needed.

## 🚀 Project Overview

This project uses [**n8n**](https://n8n.io) (a fair-code automation tool) to automate the process of retrieving CSV attachments from Gmail and inserting the parsed data directly into a PostgreSQL database.

The goal is to eliminate the repetitive, error-prone task of manually downloading, opening, and importing CSV files — especially useful for recurring reports like monthly sales.

---

## 🛠️ Tech Stack

- **n8n** (Cloud-hosted)
- **Gmail API**
- **PostgreSQL**
- **CSV Parser (n8n built-in)**

---

## 📂 Workflow Overview

### 🔄 Trigger
- **Gmail Trigger**: Listens for new emails every **1 hour**.
- **Filters**:
  - Labeled as `Inbox`
  - Subject line contains the word **"Sales"**

### 📥 Extract
- Downloads the CSV file attached to the email.
- Parses the CSV into structured JSON.

### 📤 Insert
- Inserts each row into a specified table in your **PostgreSQL** database.

---

## 🖼️ Workflow Screenshot

Here’s what the workflow looks like in n8n:

![n8n Workflow Screenshot](./path-to-your-screenshot.png) <!-- Replace with actual GitHub image path -->

---

## 📌 Use Cases

- Monthly **Sales Reports**
- **Attendance Logs**
- **Inventory Updates**
- Any recurring CSV-based data push to a DB

---

## ⚙️ Setup Instructions

1. **Sign up** for an [n8n Cloud account](https://n8n.io/cloud) or self-host n8n.
2. Create a **Gmail Trigger** node:
   - Configure label as `Inbox`
   - Filter subject with keyword `Sales`
3. Add **Extract from File** node:
   - Extract data from CSV attachments.
4. Add **Insert Row** node:
   - Connect to your **PostgreSQL DB**
   - Map fields to your target table
5. **Schedule execution** to run every 1 hour.
6. Test with a sample email and CSV.
7. Deploy and monitor.

---

<img width="1905" height="858" alt="image" src="https://github.com/user-attachments/assets/57ea5132-6278-4f43-b587-d0fcfd05522e" />


<img width="1918" height="872" alt="image" src="https://github.com/user-attachments/assets/f36e5515-a9e9-4a3b-9b59-df3c8fe7949d" />


## 📈 Future Improvements

- Add error handling & fallback emails/notifications
- Validate CSV format before inserting
- De-duplicate rows based on timestamp or primary key
- Add Slack/Discord notifications

---

## 📃 License

This project is released under the [MIT License](LICENSE).

---

## 🙌 Acknowledgements

Thanks to the **n8n** community and developers for building an open and extensible automation platform.

---


##  📬 Contacts  

[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:connectingsrl@gmail.com)  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sahajahanur-laskar/)
