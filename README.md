# 🏏 CrickEye Pro – AI-Based Cricket Shot Classification & Biomechanical Comparison

CrickEye Pro is an interactive frontend dashboard designed to **classify cricket shots, analyze batting biomechanics, and compare player performance against ideal reference metrics**.  
The system demonstrates how AI-driven insights can be visualized effectively for **sports performance analysis and coaching applications**.

🔗 **Live Demo**: https://Sukriti77.github.io/crickeye-dashboard/

---

## 📌 Project Overview

This project focuses on **shot-level intelligence**, where each delivery in an over is:

- Classified by shot type (e.g., Straight Drive, Pull Shot)
- Evaluated using biomechanical indicators
- Compared against ideal / elite reference values
- Aggregated to produce an **AI performance verdict**

The dashboard simulates how outputs from a **computer vision or ML pipeline** can be translated into **actionable feedback** for players and coaches.

---

## 🎯 Key Features

### 🏏 Shot Classification
- Automatic categorization of shots such as **Straight Drive** and **Pull Shot**
- Visual differentiation using color-coded shot maps
- Ball-by-ball selection via an interactive timeline

### 🧬 Biomechanical Analysis
For each shot, the dashboard displays:
- Timing efficiency (%)
- Bat middling (%)
- Impact angle (°)
- Backlift angle (°)

These metrics represent values typically extracted from **pose estimation and motion analysis models**.

### 📊 Comparative Performance Analysis
- Player angles are compared against **ideal / elite reference values**
- Over-level aggregation of timing and consistency
- Identification of strong vs weak shot patterns

### 🤖 AI Performance Verdict
- An automated verdict summarizes the over as:
  - Strong performance
  - Mixed performance
  - Developmental phase
- The verdict is driven by **aggregate shot quality**, not just individual mistakes

### 🗺️ Shot Map Visualization
- Wagon-wheel style shot map using SVG
- Directional shot representation for spatial understanding
- Helps identify scoring zones and shot intent

---

## 🛠️ Tech Stack

- **HTML5** – structure and layout  
- **CSS3** – custom dark UI, grid layout, responsive cards  
- **Vanilla JavaScript** – shot classification logic, aggregation, and visualization  
- **SVG** – shot map rendering  
- **GitHub Pages** – deployment  

No external libraries are used, keeping the project lightweight and easy to extend.

---

## 📂 Project Structure

