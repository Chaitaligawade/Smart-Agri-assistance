# 🌱 Smart Agri Assistance

Smart Agri Assistance is an **AI-powered agriculture support platform** designed to help farmers make better decisions related to crops, fertilizers, and agricultural markets.

The project combines **Machine Learning, data-driven recommendations, and modern web technologies** to provide useful agricultural assistance through an easy-to-use interface.

## 🚀 Features

* 🌾 **Crop Recommendation**

  * Recommends suitable crops based on agricultural and environmental parameters.
  * Uses Machine Learning for prediction.

* 🧪 **Fertilizer Recommendation**

  * Suggests suitable fertilizers based on:

    * Crop
    * Nitrogen (N)
    * Phosphorus (P)
    * Potassium (K)
    * Temperature
    * Humidity
    * Soil moisture
    * Soil type

* 🤖 **Machine Learning**

  * Trained ML models are used to generate agricultural recommendations.
  * Random Forest is used for classification-based prediction.

* 📊 **Data-Driven Agriculture**

  * Uses soil and environmental parameters to support farming decisions.

* 💻 **Interactive Web Application**

  * Built with Streamlit for a simple and accessible user interface.

* 🔗 **Future Blockchain Integration**

  * Planned integration of blockchain technology for transparent agricultural transactions.
  * Potential connection between farmers, FPOs, traders and exporters.
  * Smart contracts can be used to automate payment and transaction processes.

## 🏗️ Project Architecture

```text
                    ┌─────────────────────┐
                    │       Farmer        │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │   Streamlit Web UI  │
                    └──────────┬──────────┘
                               │
                 ┌─────────────┴─────────────┐
                 ▼                           ▼
        ┌────────────────┐          ┌────────────────┐
        │ Crop Prediction│          │    Fertilizer  │
        │       ML       │          │ Recommendation │
        └───────┬────────┘          └───────┬────────┘
                │                           │
                └────────────┬──────────────┘
                             ▼
                    ┌─────────────────┐
                    │ Agricultural    │
                    │ Recommendation  │
                    └─────────────────┘
                             │
                             ▼
                    Future Blockchain
                       Integration
                             │
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
             FPO           Trader         Exporter
```

## 🛠️ Technologies Used

### Programming Language

* Python

### Machine Learning

* Scikit-learn
* Pandas
* NumPy
* Joblib

### Web Application

* Streamlit

### Data Visualization

* Matplotlib

### Development Tools

* VS Code
* Git
* GitHub

### Planned Technologies

* Blockchain
* Ethereum
* Solidity
* Smart Contracts
* IPFS

## 📁 Project Structure

```text
Smart-Agri-assistance/
│
├── app.py
│
├── pages/
│   ├── ...
│
├── models/
│   ├── best_random_forest.pkl
│   ├── crop_encoder.pkl
│   ├── fert_encoder.pkl
│   └── soil_encoder.pkl
│
├── data/
│   └── ...
│
├── requirements.txt
│
└── README.md
```

> The exact files may vary as the project continues to develop.

## 🧠 Machine Learning Model

The project uses a **Random Forest classification model** for agricultural recommendations.

Example input parameters include:

```text
Crop
N
P
K
Temperature
Humidity
Moisture
Soil Type
```

The model processes these parameters and generates a suitable recommendation.

### Why Random Forest?

Random Forest is useful for this application because it:

* Handles nonlinear relationships well
* Works with multiple input features
* Is relatively robust to noise
* Provides good classification performance
* Can handle interactions between agricultural parameters

## 📊 Dataset

The project uses agricultural data containing parameters such as:

| Feature     | Description               |
| ----------- | ------------------------- |
| Crop        | Type of crop              |
| N           | Nitrogen level            |
| P           | Phosphorus level          |
| K           | Potassium level           |
| Temperature | Environmental temperature |
| Humidity    | Environmental humidity    |
| Moisture    | Soil moisture             |
| Soil Type   | Type of soil              |
| Fertilizer  | Recommended fertilizer    |

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/Chaitaligawade/Smart-Agri-assistance.git
```

### 2. Navigate to the project

```bash
cd Smart-Agri-assistance
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the virtual environment

#### Windows

```powershell
venv\Scripts\activate
```

#### Linux / macOS

```bash
source venv/bin/activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

## ▶️ Run the Application

Start the Streamlit application using:

```bash
streamlit run app.py
```

The application will open in your browser.

## 🔮 Future Scope

The project can be further developed into a complete **Smart Agriculture Ecosystem**.

### Planned improvements

* 🌦️ Real-time weather integration
* 🌱 Soil and IoT sensor integration
* 📈 Crop price prediction
* 🛒 Direct farmer-to-buyer marketplace
* 🏢 FPO integration
* 🌍 Exporter connectivity
* 🔗 Blockchain-based transaction tracking
* 📜 Smart contracts for automated payments
* 📦 Supply-chain tracking
* 🗺️ Location-based agricultural recommendations
* 📱 Mobile application
* 🗣️ Multilingual and voice-based farmer assistance

## 🎯 Project Objective

The main objective of Smart Agri Assistance is to use **Artificial Intelligence and emerging technologies to support farmers in making data-driven agricultural decisions**.

The long-term vision is to connect:

```text
Farmer
   ↓
FPO
   ↓
Trader
   ↓
Processor
   ↓
Exporter
   ↓
Consumer
```

while improving **transparency, accessibility, decision-making and market connectivity**.

## 👨‍💻 Contributors

### Chaitali Gawade

* Project development
* Machine Learning
* Agriculture recommendation system

### Shivam Kabugade

* Development
* Machine Learning
* Blockchain integration
* Project architecture

## 📜 License

This project is intended for **educational and development purposes**.

---

⭐ If you find this project useful, consider giving the repository a star!
