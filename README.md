# Python, Flask API & Machine Learning Workbench

A structured portfolio featuring core Python programming modules, a full-stack CRUD REST API built with Flask, and a supervised Machine Learning regression application for real estate price estimation.

---

## Table of Contents
1. [Repository Structure](#repository-structure)
2. [01 — Python Fundamentals](#01--python-fundamentals)
3. [02 — Movie Review REST API (Flask)](#02--movie-review-rest-api-flask)
4. [03 — House Price Prediction Model (ML)](#03--house-price-prediction-model-ml)
5. [Requirements & Installation](#requirements--installation)
6. [Application Output Previews](#application-output-previews)

---

## Repository Structure

| Module | Directory | Description |
| :--- | :--- | :--- |
| **01** | [`01-python-fundamentals`](./01-python-fundamentals) | Six standalone Python programs covering CLI operations, file I/O, data structures, OOP, and REST API integration. |
| **02** | [`02-flask-movie-api`](./02-flask-movie-api) | A Flask web application and JSON-backed REST API supporting full CRUD operations for movie reviews. |
| **03** | [`03-house-price-ml`](./03-house-price-ml) | A supervised regression model (`scikit-learn`) paired with a web interface to predict residential property prices. |

---

## 01 — Python Fundamentals

* **Basic Arithmetic Operations:** Interactive program accepting user inputs to compute addition, subtraction, multiplication, and division.
* **Palindrome Checker:** String validation function that evaluates whether a given word or sequence reads identically backward.
* **File Handling:** Text-processing utility that reads an input file, calculates total word count, and exports the result to a new output file.
* **Data Structures (Lists & Dictionaries):** In-memory student record system supporting Create, Read, Update, and Delete (CRUD) operations.
* **Object-Oriented Programming (OOP):** Encapsulated `Student` class managing attributes (`name`, `age`, `grades`) with methods to display profile details and compute average scores.
* **Public API Request:** Web client built with `requests` that queries a live Weather API, parses the JSON payload, and renders city coordinates, temperature (Kelvin & Celsius), atmospheric pressure, and humidity.

---

## 02 — Movie Review REST API (Flask)

A lightweight backend service built with **Flask** and a responsive web frontend for filtering movie recommendations and managing user reviews.

### Key Capabilities
* **Filter & Recommend:** Query titles by genre, release year, minimum rating, and country.
* **CRUD Operations:** Create new reviews, read existing ratings, update feedback, and delete entries via RESTful endpoints.
* **JSON Data Schema:** Stores movie release year, genre, country, rating (1–5 stars), review text, and reviewer entry.

---

## 03 — House Price Prediction Model (ML)

A supervised machine learning regression pipeline trained on structured housing attributes to estimate property valuations in INR.

### Model Input Features
* Proximity to Airport (`0` = No, `1` = Yes)
* Total Area (Square Feet)
* Number of Bedrooms & Bathrooms
* Number of Floors
* Age of Property (Years)
* Local Population Density (per sq. km)
* Average Area Income Level (INR)

### Tech Stack
* Python 3, `scikit-learn`, `pandas`, `numpy`, `Flask`

---

## Requirements & Installation

Install all required dependencies using `pip`:

```bash
pip install flask requests scikit-learn pandas numpy
```

---

## Application Output Previews

### 01 — Weather API Request Output
![Weather API Request Output](assets/01-api-request-output.jpg)

### 02 — Flask Movie Review Database Output
![Flask Movie Review API Output](assets/02-flask-movie-api-output.jpg)

### 03 — House Price Prediction Model Output
![House Price Prediction Model Output](assets/03-ml-price-prediction-output.jpg)
