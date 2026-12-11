Levis Kitonge
GeoAI Engineer · MSc Engineering Artificial Intelligence, Carnegie Mellon University Africa

Kigali, Rwanda / Nairobi, Kenya • LinkedIn • GitHub • Email

About Me

I am a GeoAI engineer and researcher who turns satellite imagery into evidence for conservation, climate adaptation and urban planning. I hold a BSc in Geospatial Engineering from the University of Nairobi and am pursuing an MSc in Engineering Artificial Intelligence at Carnegie Mellon University Africa.

I build end-to-end workflows: extracting and cloud-masking imagery in Google Earth Engine, training and validating models with scikit-learn, and deploying results as APIs and interactive maps with FastAPI, Streamlit and QGIS.

Featured Projects
1. Eastern Mau Forest Tree-Cover Loss Detection (2025)

Can Sentinel-2 detect 2025 tree-cover loss in Kenya's Eastern Mau Forest, so conservation teams know where to verify first?

Data: 5,000 ground cells with Sentinel-2 change features (NDVI, NDMI, NIR and SWIR2 change, Dec 2024 vs Dec 2025), Cloud Score+ masking, a Dynamic World tree mask and Hansen reference loss labels.
Modelling: Compared Decision Stump, RBF SVM, Random Forest and Logistic Regression using three-fold geographic cross-validation, so that results are tested on areas the model has not seen.
Results: F1 of 0.68 and ROC-AUC of 0.82 on a spatially held-out test set (2,042 cells). Limitations such as class imbalance and missed loss cells are documented openly.
Deployment: A FastAPI prediction service with input validation, an interactive Streamlit map, automated tests (pytest) and a reproducible uv environment.
Tech Stack: Python Google Earth Engine Sentinel-2 scikit-learn FastAPI Streamlit pytest
2. Mombasa Land Cover Classification (2026)

Automated land-cover mapping of Urban, Water and Vegetation zones from Sentinel-2.

Built an automated pipeline with the Google Earth Engine Python API to source, cloud-mask and extract multispectral Sentinel-2 imagery, processing 200MB+ of raster data into Pandas DataFrames.
Trained a Random Forest classifier (scikit-learn) on balanced spectral features, reaching 89% overall accuracy.
Deployed the classified map as an interactive open-source web app using QGIS, OpenLayers and GitHub Pages.
Tech Stack: Python Google Earth Engine Pandas scikit-learn QGIS OpenLayers
3. AI-Driven Urban Heat Island Mapping

Final-year research project: ten years of urban heat and vegetation change, 2014–2024.

Mapped land surface temperature (LST), NDVI and NDBI dynamics from Landsat imagery with ML models in Google Earth Engine and Python.
Built interactive dashboards that show heat-risk zones, to guide urban greening strategies.
🎤 Presented at the Institution of Surveyors of Kenya (ISK) Annual Conference (2025) and the ICPAC Greater Horn of Africa Climate Outlook Forum (GHACOF).
Tech Stack: Python Google Earth Engine Landsat Random Forest Dashboards
4. Spaceborne AI: Near Real-Time Land-Use Monitoring (STAR VISION)

Team lead in the STAR VISION Spaceborne AI Competition.

Improved land-use monitoring efficiency by 40% by deploying an AI workflow that combines satellite imagery with predictive ML models.
Led a 5-member team to a top-3 finish, which earned one team member an international exchange opportunity in China.
Tech Stack: Python Satellite Imagery, Classification Models Automated Workflows
💼 Experience
Data Science Intern | CodeAlpha (Remote)

2025 – 2026

Built 4 end-to-end machine learning models (classification and regression) on sales and pricing datasets in Python, covering EDA, feature engineering and model evaluation.
Spatial Programming Tutor | Geospatial Department, University of Nairobi

2024 – 2025

Designed a hands-on curriculum and ran R workshops on spatial statistics and raster processing using real-world GIS datasets.
🌍 Leadership
Founder, IEEE Geoscience and Remote Sensing Society (GRSS) Student Branch Chapter, University of Nairobi. Grew the chapter to 30+ members and connected geospatial students with industry professionals through networking and hands-on skills development.
🛠️ Technical Skills
Languages & Tools

Show Image Show Image Show Image Show Image

Machine Learning & Data Science

Show Image Show Image Show Image Show Image

Geospatial & Remote Sensing

Show Image Show Image Show Image Show Image Show Image Show Image

Deployment & Visualisation

Show Image Show Image Show Image Show Image Show Image Show Image

🎓 Education
MSc Engineering Artificial Intelligence, Carnegie Mellon University Africa, Kigali (2026 – 2028)
BSc Geospatial Engineering, University of Nairobi (2020 – 2025)
📜 Certifications
Spatial Data Science, Esri
Data Science with Python, Sankhyana Consultancy Services
R for Data Science, Super Data Science Team
Geospatial Data Science using R, Udemy
Introduction to AI, LinkedIn Learning
MLOps Concepts and MLflow, DataCamp
