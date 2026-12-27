# CURA: A Compassion-Driven Health Monitoring System for Elderly Clergy

<p align="center">
  <img src="banner.png" alt="CURA Banner" />
</p>


## ✨ About CURA

**CURA** is a Human-Centered Computing (HCC) initiative that integrates technology, ethics, and pastoral sensitivity to monitor and support the health of elderly clergy. Designed by a Catholic priest and data scientist, it captures not just physical metrics but also emotional and spiritual well-being, offering compassionate care through code.

---

## Status

CURA is a prototype. What works today is a Streamlit dashboard and an analysis notebook, both running on synthetic data. No real person's health data is used.

**In this repository**

- A dashboard showing each person's heart rate over time, mood frequency and spiritual reflections
- A notebook exploring heart rate, blood pressure, mood and activity
- An ethics whitepaper that sets out the design principles

**Planned**

- A cardiovascular risk model
- Voice journaling
- Large type and low-tech interfaces for older users

---

## 📊 Data (simulated)

[`data/cura_45_elderly_health_data.csv`](data/cura_45_elderly_health_data.csv) has 2,700 daily logs: 45 elderly clergy over 60 days. Each log records age, heart rate, blood pressure, mood, activity level, medication taken and a spiritual reflection.

---

## 🚀 Run it

```bash
git clone https://github.com/Temela/CURA.git
cd CURA
pip install -r requirements.txt
streamlit run app/CURA_app.py
```

---

## 📂 Project structure

```
CURA/
├── app/CURA_app.py
├── data/cura_45_elderly_health_data.csv
├── docs/CURA_HCC_Ethics_Whitepaper.md
├── notebooks/CURA_Health_Data_Analysis.ipynb
└── requirements.txt
```

---

## 🧑🏽‍⚖️ Ethical Considerations

- Designed to **respect aging populations**
- Avoids profiling or prediction of end-of-life risk
- Prioritizes **transparency**, **data dignity**, and **contextual care**
- Grounded in Catholic social teaching and HCC research

See full write-up: [`docs/CURA_HCC_Ethics_Whitepaper.md`](docs/CURA_HCC_Ethics_Whitepaper.md)

---

## 📚 Citation

If you're citing this project, please use:

> TChiemela, ND. (2025). *CURA: Compassionate Health Monitoring Platform for Elderly Clergy*. GitHub. https://github.com/Temela/CURA

---

## ✝️ About the Author

**Fr. ND**  
Catholic Priest • Data Scientist • Advocate for Human-Centered Technology  
Focused on AI for social good, healthcare ethics, and inclusive civic tech.  
[LinkedIn](https://www.linkedin.com/in/tchiemela) • [GitHub](https://github.com/Temela) • tchiemela@gmail.com

---

## 💡 Future Work

- Pilot deployment in religious healthcare settings  
- Expansion to multi-lingual, cross-cultural elderly monitoring  
- Academic publication on CURA in HCI/AI ethics journals

---

> “Use tech to reach the forgotten. Use code to amplify care. Use joy, always.” – Fr. ND
