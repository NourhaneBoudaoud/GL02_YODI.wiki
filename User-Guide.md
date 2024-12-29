### **User Guide**

Welcome to the User Guide for `GL02_YODI`. This guide will help you understand the primary functionalities of the software and how to use it effectively.

---

#### **1. Features**

The software includes the following key features:
- Analyze and process GIFT files.
- Define an exam profile based on questions.
- Export visual graphs using **Vega** and **Vega-Lite**.
- Generate PDF documents with **Puppeteer** and **PDFKit**.
- Support for various question types:
  - Multiple-choice
  - True/False
  - Short answer
  - Matching
  - Cloze (fill-in-the-blank) questions

---

#### **2. Installation**

Follow these steps to install the application:

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd gl02_yodi
   ```

2. Install the dependencies:
   ```bash
   npm install
   ```

3. Start the application:
   ```bash
   npm start
   ```

Ensure that **Node.js (v18.xx or newer)** is installed on your system before proceeding.

---

#### **3. How to Use**

1. Launch the application with:
   ```bash
   npm start
   ```

2. The application will prompt you to upload or process a GIFT file.
3. Follow the interactive terminal instructions to:
   - Analyze a file.
   - Create or edit questions.
   - Export visualizations or PDFs.

---

#### **4. Project Structure**

Here’s a quick overview of the project’s structure:

```plaintext
gl02_yodi/
├── index.js           # Entry point of the application
├── src/               # Source code directory
│   ├── processGiftFiles.js  # Handles GIFT file analysis and processing
│   ├── examManager.js       # Manages exam creation and analysis
│   ├── questionManager.js   # Manages question-related functionalities
├── data/              # Contains sample data and files
│   ├── questions.json       # Example question file
├── README.md          # Project documentation
├── package.json       # Project metadata and dependencies
```
