# Temperature Converter Website 🌡️⚡

A clean, minimalist, and highly responsive web application designed to compute and display temperature conversions across Celsius, Fahrenheit, and Kelvin scales simultaneously. Developed as part of the **Web Development & Designing Internship** at **Oasis Infobyte** (Task 3).

---

## 📌 Project Objective
The core purpose of this project was to create an accurate and functional conversion utility. It ensures that when a value is input into a specified unit system, the system computes the relevant transformations across all alternative scales dynamically upon action trigger.

---

## 🛠️ Tools & Technologies Used
* **HTML5:** Semantic elements for structured card panels, text fields, and reference metrics.
* **CSS3:** Designed with a soft light-theme backdrop paired with vibrant pink/lavender highlight properties, custom rounded input panels, and clean box shadows.
* **JavaScript (ES6):** Powering the math calculation engine, scale tracking, error handling, and multi-unit display injection.

---

## 📋 Key Features & Design Layout
The application features an intuitive layout that makes switching and calculating units simple:

1. **Input Fields:** A dedicated clear numeric area for quick temperature data logging.
2. **Unit Selection Toggles:** Accessible interactive state buttons allowing users to seamlessly declare the starting scale (**Celsius**, **Fahrenheit**, or **Kelvin**).
3. **Simultaneous Results Panel:** Outputs calculations across all 3 metrics together inside clearly highlighted responsive summary blocks.
4. **Formula & Reference Cards:** Features structural display blocks showing the exact conversion formulas used, alongside an anchoring "Quick Reference" matrix for everyday milestones (like Body Temp and Water Boiling points).

---

## ⚙️ Mathematical Formulas Applied
The calculations are handled dynamically using standard thermodynamic equations:

* **From Celsius ($C$):**
  * $F = (C \times 9/5) + 32$
  * $K = C + 273.15$
* **From Fahrenheit ($F$):**
  * $C = (F - 32) \times 5/9$
  * $K = ((F - 32) \times 5/9) + 273.15$
* **From Kelvin ($K$):**
  * $C = K - 273.15$
  * $F = ((K - 273.15) \times 9/5) + 32$

---

## 🚀 Steps Performed
1. **UI Structuring:** Coded clear forms, selection states, and response grids using logical semantic elements.
2. **Formula Architecture:** Authored core evaluation pathways to check active states and handle conversions precisely.
3. **State Management:** Tied click-action triggers to read value tokens, run equations, and instantly update output tags.
4. **Aesthetic Enhancements:** Implemented uniform padding configurations, card layouts, and status colors to ensure high visual quality.

---

## 🎯 Project Outcome
A reliable, user-friendly tool that demonstrates strong state tracking and clean client-side utility styling.
