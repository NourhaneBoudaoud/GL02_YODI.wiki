
# Developer Guide

Welcome to the Developer Guide for `GL02_YODI`. This guide provides instructions for understanding, maintaining, and enhancing the project.

---

## 1. Project Overview

`GL02_YODI` is a Node.js application that simplifies the creation and management of GIFT (General Import Format Technology) files for educational purposes. The application supports file analysis, question management, and data visualization.

---

## 2. Project Structure

The project is organized as follows:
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
---

## 3. Dependencies

The project uses the following dependencies:

- **[canvas](https://www.npmjs.com/package/canvas)**: Renders SVG graphics for visualizations.
- **[chalk](https://www.npmjs.com/package/chalk)**: Styles terminal output for readability.
- **[fs-extra](https://www.npmjs.com/package/fs-extra)**: Provides advanced file system utilities.
- **[inquirer](https://www.npmjs.com/package/inquirer)**: Creates interactive terminal prompts.
- **[pdfkit](https://www.npmjs.com/package/pdfkit)**: Generates PDF documents.
- **[puppeteer](https://www.npmjs.com/package/puppeteer)**: Uses headless Chrome for PDF generation.
- **[vega](https://www.npmjs.com/package/vega)** and **[vega-lite](https://www.npmjs.com/package/vega-lite)**: Create data visualizations.

---

## 4. Coding Standards

To maintain code consistency and quality:

1. Use **ESLint** for linting.
2. Follow the **Airbnb JavaScript Style Guide** or another recognized standard.
3. Use meaningful names for variables and functions, e.g., `analyzeGiftFile()` instead of `analyze()`.
4. Write clear comments for all modules and functions.

---

## 5. How to Contribute

To contribute to the project:

1. Clone the repository:
```
   git clone <repository-url>
   cd gl02_yodi
```
Install dependencies:

```
npm install
```
Create a new branch:
```
git checkout -b feature/your-feature-name
```
Make and test changes locally:

```
npm start
```
Commit and push changes:

```
git add .
git commit -m "Add feature: your-feature-name"
git push origin feature/your-feature-name
```
Open a pull request for review.

# 6. Testing Guidelines
Manual Testing
Prepare a GIFT file or use data/questions.json.
Run the application with:
```
npm start
```
Verify results in the terminal or generated files.
Future Automated Testing
Add tests using Mocha or Jest.
Place tests in a tests/ directory.
Write both unit and integration tests.
# 7. Future Evolution

Suggestions for future improvements:

Automated Testing: Implement comprehensive test coverage.
Enhanced Error Handling: Improve messages for invalid inputs or system errors.
Web Interface: Create a graphical user interface to replace terminal-based interactions.
Question Templates: Add support for reusable question templates.
File Format Support: Expand compatibility to other formats, such as QTI.
# 8. Getting Started for Developers
Set Up the Environment:

Install Node.js (v18.xx or newer).
Install dependencies:
```
npm install
```
Understand the Core Modules:
```
processGiftFiles.js: Handles GIFT file analysis.
examManager.js: Manages exams and data.
questionManager.js: Handles question-related operations.
```
Test Locally:
```
Use data/questions.json as an example to explore functionalities.
```
# 9. Contact

For questions or support, contact the project authors:
```
JAN Yohan
WAFO KAMGUE Jerry
DIOUF Ndeye Bineta
```




