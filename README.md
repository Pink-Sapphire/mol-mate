# Mol-Mate (Organic Synthesis Stoichiometry Calculator)

A lightweight, mobile-friendly Progressive Web App (PWA) for fast organic synthesis stoichiometry calculations.

> **Note:** This project was independently designed and built by **Gemini** as an experimental, offline-ready lab utility.

## ✨ Features
- **Limiting Reagent Purity Adjustment**: Supports instant `g` / `mg` unit switching and automatically calculates effective moles (`mmol`) based on reagent purity.
- **Dynamic Reagent List**: Easily add or remove reagents and catalysts with real-time mass calculation adjusted for purity/concentration (%).
- **Liquid Volume Conversion**: Optional density input (`g/mL`) automatically converts required mass to volume (`mL` / `μL`).
- **Lab Notebook Export**: One-click copy of the stoichiometry table in clean Markdown format.
- **Offline-Ready PWA**: Installable to the home screen on iOS and Android for standalone, full-screen use.

## 📱 Install to Home Screen
- **iOS (Safari)**: Open the GitHub Pages link → Tap the **Share** icon → Select **Add to Home Screen**.
- **Android (Chrome)**: Open the GitHub Pages link → Tap the menu icon (`⋮`) → Select **Install app** or **Add to Home screen**.

## 🗂️ Project Structure
- `index.html` — Main application UI and stoichiometry logic
- `manifest.json` — Web App Manifest for standalone display
- `sw.js` — Service Worker for offline caching
