
# 🏬 IndiaMart Products Scraping

## 📌 Overview

This project automates the extraction of **product and supplier data from IndiaMart**.
It scrapes key details such as **product name, price, supplier, contact information, and location**, providing a structured dataset useful for B2B market research and lead generation.

---

## ⚙️ Key Features

* **Automated Product Data Extraction** → Scrapes product listings and supplier details.
* **Contact Information** → Collects phone numbers, company details, and supplier location.
* **Structured Output** → Stores data in Firestore and supports Excel/CSV export.
* **Multi-Category Support** → Works across diverse product searches.

---

## 🔄 Workflow

1. **Input** → Provide product keyword(s) or category (e.g., *“CCTV Camera suppliers in Chennai”*).
2. **Scraper navigates** to IndiaMart search results.
3. **Extracted data fields**:

   * Product Name
   * Price (if available)
   * Supplier / Company Name
   * Contact Number
   * Location (City/State)
   * Product URL
4. **Data stored** in Firestore and exportable as Excel/CSV.
5. **Optional UI** → Filter by location, supplier, or category.

---

## 📸 Sample Output Screenshots

![WhatsApp Image 2025-09-09 at 22 19 09_d029ee7b](https://github.com/user-attachments/assets/fae6de98-6ac4-4b07-8e07-9041f164c93e)
![WhatsApp Image 2025-09-09 at 22 19 11_73b16bc3](https://github.com/user-attachments/assets/4516e8f3-d1a3-45e0-933e-6d2f58c0e34b)


---

## 🚀 Tech Stack

* **Node.js + Puppeteer** → Scraping automation
* **Pandas** → Data cleaning & structuring
* **Excel/CSV Export** → Data sharing

---

## ✅ Use Cases

* **B2B Lead Generation** → Build contact lists of suppliers for targeted industries.
* **Price Benchmarking** → Compare product prices across multiple suppliers.
* **Market Research** → Analyze supplier distribution across regions.
