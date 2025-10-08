# Google Search (Custom Search Engine)

A single-page web application that allows **searching via Google** and **exporting results to JSON**.  
The design is intentionally minimalist – the main focus was on functionality and data handling.

---

## Project Overview
The project enables searching through **Google Custom Search Engine (CSE)** and saving the results.  
The goals were to:
- integrate the CSE search widget into a web page,  
- export results (title, link, snippet) to a machine-readable file (JSON),  
- demonstrate working with the **DOM, MutationObserver**, and dynamic elements in JavaScript.

---

## Technologies Used
- **HTML5 & CSS3** – structure and simple styling of the page  
- **JavaScript (vanilla)** – observing the DOM, manipulating search results, generating and downloading JSON files  
- **Google Custom Search Engine (CSE)** – embedded search widget  

---

## What the Project Demonstrates
- Integration of an external service (Google CSE) into a web application  
- Dynamic DOM manipulation and creation of custom UI elements (the "Save" button)  
- Exporting data into a machine-readable format (JSON)  
- Minimalist, functional front-end design  

---

## How to Run the Project
1. Download or clone the repository.  
2. Open the `index.html` file in a web browser.  
3. Enter any search term, and once the results are displayed, click **"Save Results"** to download the `search_results.json` file.
