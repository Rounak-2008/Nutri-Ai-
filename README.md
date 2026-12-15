# NutriAI Estimator

An AI-powered web application that delivers instant nutritional breakdowns from meal photos or text descriptions, complete with customizable serving sizes and downloadable PDF nutrition reports.

## Features

- **Multimodal Food Recognition:** Upload a food image (drag-and-drop or file picker, `.jpg`, `.jpeg`, `.png`, `.gif`) or describe your meal in plain text.
- **Gemini 2.0 Flash Integration:** Converts uploaded images to base64 and queries Google's Gemini API to identify dishes and estimate detailed nutritional values.
- **Custom Serving Sizes:** Scale estimates by grams (`g`), ounces (`oz`), cups (`cup`), or pieces (`piece`).
- **Indian & Everyday Dish Support:** Includes quick presets for common dishes alongside free-form descriptions.
- **Exportable PDF Nutrition Reports:** Generates formatted A4 PDF reports with your meal image, nutrition tables, and charts using `jsPDF`, `jsPDF-AutoTable`, and `Chart.js`.
- **Interactive UI:** 3-step analysis progress tracker, dark/light theme toggle, image preview, and quick photography tips.

## Tech Stack

- **Frontend:** HTML, CSS, Vanilla JavaScript (ES Modules)
- **AI / Vision:** Google Gemini 2.0 Flash API
- **Reporting & Charts:** jsPDF, jsPDF-AutoTable, Chart.js
- **Icons & Fonts:** Font Awesome 6, Google Fonts (Roboto, Open Sans)

## Project Structure

```text
Nutri-Ai-/
├── index.html          # Main application UI
├── final.html          # Alternate/finalized HTML view
├── core.js             # Gemini API integration, image base64 encoding & nutrition logic
├── script.js           # UI interactions, drag-and-drop upload, theme toggle & workflow
├── pdf-generator.js    # A4 PDF nutrition report generator with charts & tables
├── styles.css          # Main styling and dark/light themes
└── styles-dish.css     # Additional dish display styles
```

## Setup & Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Rounak-2008/Nutri-Ai-.git
   cd Nutri-Ai-
   ```

2. **Configure your Gemini API key (Optional)**
   - **In-Browser (Recommended):** Click the **API Key** button in the top-right header to store your Google AI Studio Gemini key locally in `localStorage`.
   - **Offline Mode:** Leave the key blank to use the built-in calibrated local nutrition estimator immediately with zero external API calls.

3. **Run a local web server**
   Because the app uses ES Modules (`type="module"`), serve it over HTTP rather than opening `index.html` directly via `file://`:
   ```bash
   # Using Python
   python3 -m http.server 8000
   ```
   *(Or use VS Code's **Live Server** extension.)*

4. **Open in your browser**
   Visit `http://localhost:8000`.

## How to Use

1. **Upload or Describe:** Drag and drop a clear photo of your meal, or type a description (e.g., *"Chicken salad sandwich on whole wheat bread"*).
2. **Set Serving Size (Optional):** Enter the portion amount and unit (`g`, `oz`, `cup`, or `piece`). Defaults to `100g` if left blank.
3. **Analyze:** Click **Analyze My Food** to view the nutritional breakdown.
4. **Download Report:** Export the results as a formatted PDF nutrition report.
