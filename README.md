# Clinical-Trial-Dashboard
This project uses **Power BI** to visualize and analyze **clinical trial data**. The dashboard monitors key metrics such as **patient recruitment**, **adherence**, **dropout risk**, and **site performance** using data from **urban clinical trials**.

## Features:
- **Overview**: KPIs like total patients, total sites, average adherence, and dropout risk.
- **Adherence & Compliance**: Visualizes medication adherence by site and identifies missed visits.
- **Dropout Risk**: Predicts high-risk patients using a trained machine learning model.
- **Site Performance**: Analyzes site data quality, target achievements, and performance across regions.

## Datasets:
- **Urban Clinical Trial Sites**: Information about trial sites, including location, target enrollment, and status of the request.
- **Patient-Level Data**: Includes details like medication adherence, risk score, and missed visits, linked to each site.

## Files:
- **Power BI File**: `Clinical_Trial_Dashboard.pbix`
- **Datasets**:
  - `expanded_clinical_trial_dataset.csv`: Site-level data for the clinical trial.
  - `patient_level_clinical_trial_dataset.csv`: Synthetic patient data used for analysis.
- **ML Model Script**: `notebook_EDA_and_ML.py` - Jupyter notebook for exploratory data analysis and dropout model training.
- **Prediction Scoring Script**: `model_score.py` - Python script to score new data using the trained model and integrate predictions into Power BI.

## Installation:
### Power BI Setup:
1. Clone the repository:  
   `git clone https://github.com/your-username/Clinical-Trial-Dashboard.git`
2. Open the `.pbix` file in **Power BI Desktop**.
3. Import the CSV datasets:
   - `expanded_clinical_trial_dataset.csv`
   - `patient_level_clinical_trial_dataset.csv`
4. Ensure all DAX measures and relationships are set up (see Power BI build instructions below).

### Machine Learning Setup:
1. Install **Python** and the necessary packages:  
   `pip install pandas numpy scikit-learn joblib`
2. Run `notebook_EDA_and_ML.py` to perform exploratory data analysis (EDA) and train the dropout prediction model.
3. Use the **model_score.py** to generate patient risk scores and integrate them into your Power BI dashboard.

## Power BI Build Instructions:
1. **Import Data**:  
   - **Get Data** → **CSV** → Import `expanded_clinical_trial_dataset.csv` and `patient_level_clinical_trial_dataset.csv`.
2. **Create Relationships**:  
   - Relate `SiteID` between the site and patient datasets.
3. **Create DAX Measures**:  
   - Copy and paste all the DAX measures from `dax_measures.txt` into Power BI's **Modeling → New Measure**.
4. **Build Visuals**:
   - Create **Card**, **Table**, **Line Chart**, and **Bar Chart** visuals as described in the dashboard plan.

## Contact:
- Created by Rida Aleem
- Email: [ridaaa23aleem@gmail.com]
  

## License:
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
