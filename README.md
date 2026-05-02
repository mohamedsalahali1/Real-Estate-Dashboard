# 📌 EuroEstates Intelligence Dashboard  
**European Real Estate Market Analytics – FP20 Challenge 36**

---

# 📖 Overview
EuroEstates Intelligence Dashboard is a Power BI project that analyzes **5,000+ European property listings across 10 EU markets** to extract actionable real estate insights.

The goal is to transform raw listings into **investment intelligence**, helping investors understand:
- Where property prices are highest
- What drives value (location, amenities, energy rating)
- Which markets offer hidden opportunities

---

# 🎯 Objectives
- Compare property prices across EU countries  
- Analyze impact of amenities on pricing  
- Identify high-value property types and locations  
- Detect investment opportunities (high yield / low competition markets)  
- Evaluate rental returns vs sale prices  
- Understand market behavior (DOM, demand, supply gaps)  

---

# 📊 Dataset Description
- **5,000 properties**
- **10 EU countries** (DE, FR, NL, IT, ES, PL, BE, AT, CZ, PT)

### Key Fields:
- Price (Sale / Rent)
- Price per sqm
- Property type (Apartment, Villa, Office, etc.)
- Location (Country, City)
- Amenities (Gym, Pool, Parking, Elevator)
- Energy Rating (A–G)
- Days on Market (DOM)

---

# 🧹 Data Cleaning
- Handled missing values (furnishing, numeric fields)
- Standardized country codes and categorical values  
- Converted listing dates to proper Date format  
- Created derived features:
  - Property Age  
  - DOM Status (Fast / Moderate / Slow / Stale)  
  - Amenity Flag  
- Removed duplicates and validated data integrity  

---

# 🏗️ Data Modeling
Built a **Star Schema Model**:

- **Fact Table:** Properties (prices, DOM, sqm, etc.)
- **Dimensions:**
  - Location (country, city)
  - Date (time analysis)
  - Amenities (gym, pool, elevator)

✔ Enables fast performance  
✔ Supports scalable analysis  
✔ Simplifies DAX calculations  
<img width="1777" height="804" alt="image" src="https://github.com/user-attachments/assets/f1f371a2-aa22-49c9-9550-5aa73454d97a" />

---

# 📈 KPIs
- Total Properties: **5,000**
- Avg Sale Price: **€1.05M**
- Avg Price per sqm: **€3,660**
- Avg Days on Market: **171 days**
- Rental Yield: **~4.0% – 4.7% (residential)**
- Parking Coverage: **81%**
- Elevator Coverage: **52%**

---

# 🔍 Key Insights
- 🇳🇱 Netherlands & 🇫🇷 France lead in highest price per sqm (~€4K/sqm)
- Amenities increase property value by up to **+133%**
- Retail properties show extreme uplift (**+866% with amenities**)  
- Warehouses have the weakest yield (**~2.5%**)  
- Belgium is a **high-value, low-supply market**
- Properties without amenities stay significantly longer on the market  

---

# 💡 Key Findings
- Market prices vary by **up to 3x across Europe**
- Amenities are a major pricing driver (not just location)
- Commercial assets dominate high-value segment
- Eastern Europe offers highest rental yield opportunities
- Energy efficiency strongly correlates with pricing

---

# 🚀 Recommendations

### For Investors:
- Focus: NL, FR, DE (stable capital markets)
- High Yield: PL, CZ, ES (6–8% returns)
- Value-Add: IT, AT (huge amenity premium potential)
- Avoid: Warehouses (low yield)

### For Agencies:
- Promote amenity-rich listings
- Reduce stale listings via pricing optimization
- Target Belgium for supply-constrained opportunities

---

# 🖥️ Dashboard Preview
📊 Includes 3 main pages:
- Portfolio Overview

<img width="1579" height="947" alt="1" src="https://github.com/user-attachments/assets/d569f051-c53c-4362-a45d-0ab5aa14493e" />


- Pricing Analysis

<img width="1581" height="953" alt="2" src="https://github.com/user-attachments/assets/975bda64-3da0-4690-b128-5ffc6cf53305" />

  
- Property Details Explorer

<img width="1773" height="899" alt="3" src="https://github.com/user-attachments/assets/432c2edb-2646-4542-b367-47e5b48eecb0" />


---

# 🛠️ Tools Used
- Power BI (Dashboard & Visuals)
- Power Query (Data Cleaning)
- DAX (KPIs & Measures)
- Excel / CSV (Data Source)
- Star Schema Data Modeling

---


---

# 🧠 Final Note
This project is not just about charts —  
it’s about turning raw real estate data into **investment intelligence** that reveals hidden market opportunities across Europe.
