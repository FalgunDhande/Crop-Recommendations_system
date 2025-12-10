# Crop Recommendation System (Final Year Project)

This project is a **Crop Recommendation Web Application** built with **Machine Learning** and **Flask**.  
It suggests the most suitable crop based on soil nutrients and environmental conditions such as:

- Nitrogen (N)
- Phosphorus (P)
- Potassium (K)
- Temperature
- Humidity
- pH
- Rainfall

The project includes a complete web UI with multiple pages (Home, Explore, Weather, Contact, and Prediction form) and a trained ML model.

---

## Project Structure

```text
crop recommendation/
├── app/
│   ├── main.py              # Flask application (run this file)
│   ├── init.py
│   ├── static/
│   │   ├── css/
│   │   ├── javascript/
│   │   └── images
│   └── templates/
│       ├── index.html       # Landing page with navigation
│       ├── p.html           # Crop prediction form
│       ├── explore.html     # Model & dataset info
│       ├── weather.html     # Weather-based helper page
│       └── contact.html     # Contact page
├── data/                    # Dataset(s)
├── model.pkl                # Trained ML model
├── scaler.pkl               # Fitted scaler for input features
├── train_model.py           # Script used to train the model
└── requirements.txt
```

---

## How to Run Locally

### 1. Create and activate a virtual environment (recommended)

```bash
cd "crop recommendation"

# Windows
python -m venv venv
venv\Scripts\activate

# macOS / Linux
python -m venv venv
source venv/bin/activate
```

### 2. Install dependencies

If `requirements.txt` works on your system:

```bash
pip install -r requirements.txt
```

If there is any issue with `requirements.txt`, you can install the core dependencies manually:

```bash
pip install flask pandas scikit-learn numpy
```

### 3. Run the Flask app

From inside the `crop recommendation` folder:

```bash
python app/main.py
```

The app will start on:

```text
http://127.0.0.1:5000/
```

Open this link in your browser.

---

## Main Pages & Features

- **Home (`/`)**
  - Modern landing page with navigation bar.
  - Quick access buttons to crop recommendation, explore page, weather, and contact.

- **Crop Recommendation Form (`/predict` – GET)**
  - Form to enter N, P, K, temperature, humidity, pH, and rainfall.
  - Submits data to the backend and returns the **recommended crop**.

- **Model Exploration (`/explore`)**
  - Explains dataset, features, and ML model used.
  - Useful for viva / presentation.

- **Weather Helper (`/weather`)**
  - Simple page with weather-themed UI for presentation/demo.

- **Contact (`/contact`)**
  - Basic contact information or team details.

---

## API Endpoint (for integration)

You can also call the prediction endpoint directly (useful for integration with other systems):

- **URL:** `/predict`
- **Method:** `POST`
- **Body (JSON):**

```json
{
  "N": 90,
  "P": 42,
  "K": 43,
  "temperature": 22.5,
  "humidity": 80.3,
  "ph": 6.5,
  "rainfall": 200.4
}
```

- **Response:**

```json
{
  "crop": "rice"
}
```

---

## Notes for Submission / Viva

- You can explain:
  - How data is preprocessed using a scaler (`scaler.pkl`).
  - Which ML algorithm you used (check `train_model.py`).
  - Why the selected features (N, P, K, temperature, humidity, pH, rainfall) are important.
- The UI is structured like a **real website** with:
  - A responsive navigation bar.
  - Separate informative pages.
  - A clean prediction form for demo.

Feel free to customize text content (team names, descriptions, contact info) inside the HTML templates for your college and guide.
