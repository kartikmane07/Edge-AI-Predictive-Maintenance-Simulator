# Edge-AI Predictive Maintenance Simulator for Industrial Motors

## 📌 Overview
This project is a simulator designed to model the behavior of industrial motors. It generates synthetic data for healthy and faulty operating conditions. The core objective is to deploy a lightweight machine learning model for on-device (Edge) inference to detect anomalies and predict motor faults on resource-constrained hardware.

## 🚀 Features
*   **Data Generation:** Simulates normal and faulty motor operating data (e.g., vibration, temperature, current).
*   **Edge AI Inference:** Implements a lightweight ML model (e.g., Random Forest, TinyML, or a simple Neural Network) optimized for low-power devices.
*   **Anomaly Detection:** Detects deviations from normal behavior to predict impending motor failure.
*   **Reproducibility:** Complete code and workflow are documented for easy setup and testing.

## 🛠️ Tech Stack
*   **Language:** Python (for simulation and model training)
*   **Machine Learning:** Scikit-learn / TensorFlow Lite / Edge Impulse *(Choose whichever you actually used)*
*   **Libraries:** NumPy, Pandas, Matplotlib

## 📂 Project Structure
*   `data/` - Contains the generated synthetic dataset (CSV files).
*   `src/` - Source code for data generation and model training.
*   `models/` - The trained, lightweight model files (e.g., `.tflite` or `.pkl`).
*   `inference/` - Code to run the model on resource-constrained hardware.

## 👨‍💻 Author
**Kartik Gajanan Mane**
*   [LinkedIn](https://linkedin.com/in/kartikgajananmane)
*   [GitHub](https://github.com/kartikmane07)
