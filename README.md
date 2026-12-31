<h1 align="center">Hi, I’m Kaan Yiğit Ertem 👋</h1>

<p align="center">
  <strong>Software &amp; Data Engineering · Geospatial Analytics · Machine Learning</strong><br>
  Berlin, Germany · M.Sc. student at TU Berlin
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/kaan-yigit-ertem/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&amp;labelColor=132742" alt="Connect on LinkedIn"></a>
  <a href="https://github.com/Kaan-ye?tab=repositories"><img src="https://img.shields.io/badge/GitHub-Repositories-13776E?style=for-the-badge&amp;logo=github&amp;logoColor=white&amp;labelColor=132742" alt="View GitHub repositories"></a>
</p>

<p align="center">
  <a href="#technical-toolbox">Skills</a> ·
  <a href="#selected-projects">Projects</a> ·
  <a href="#professional-experience">Work</a> ·
  <a href="#education">Education</a> ·
  <a href="#geophysics-research">Research</a>
</p>

## About Me

I’m a **geophysical engineer** studying **Geodesy and Geoinformation Science at TU Berlin**. At **HERE Technologies**, I built tools to compare matching algorithms and investigate why they produced different results on the same data.

I build algorithms from scratch and use visualizations to explain how they work. My projects range from detecting microearthquakes in seismic signals to finding similar vectors and mapping street networks across cities.

## Technical Toolbox

**💻 Programming & Web Development**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![MATLAB](https://img.shields.io/badge/MATLAB-A7471B?style=flat-square)
![HTML5](https://img.shields.io/badge/HTML5-C54022?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-663399?style=flat-square&logo=css&logoColor=white)  
<sub>I use Python and SQL to process data, then build interactive reports with TypeScript.</sub>

**📊 Data Science & Machine Learning**

![NumPy](https://img.shields.io/badge/NumPy-174C69?style=flat-square&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-34216A?style=flat-square&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F59B23?style=flat-square&logo=scikitlearn&logoColor=black)
![Matplotlib](https://img.shields.io/badge/Matplotlib-15658A?style=flat-square)
![Jupyter](https://img.shields.io/badge/Jupyter-B74712?style=flat-square&logo=jupyter&logoColor=white)  
<sub>I compare regression models against simple baselines and visualize high-dimensional data with PCA.</sub>

**🌍 Geospatial Engineering & GIS**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169A1?style=flat-square&logo=postgresql&logoColor=white)
![PostGIS](https://img.shields.io/badge/PostGIS-19677C?style=flat-square)
![QGIS](https://img.shields.io/badge/QGIS-507C28?style=flat-square&logo=qgis&logoColor=white)
![ArcGIS](https://img.shields.io/badge/ArcGIS-136AA4?style=flat-square)
![OSMnx](https://img.shields.io/badge/OSMnx-21744E?style=flat-square)
![NetworkX](https://img.shields.io/badge/NetworkX-405890?style=flat-square)
![Leaflet](https://img.shields.io/badge/Leaflet-20813D?style=flat-square&logo=leaflet&logoColor=white)
![Folium](https://img.shields.io/badge/Folium-497E2F?style=flat-square&logo=folium&logoColor=white)  
<sub>I query spatial data, analyze street networks and visualize routes on interactive maps.</sub>

**📷 Computer Vision & Image Processing**

![OpenCV](https://img.shields.io/badge/OpenCV-5341D3?style=flat-square&logo=opencv&logoColor=white)
![scikit-image](https://img.shields.io/badge/scikit--image-217891?style=flat-square)
![NumPy](https://img.shields.io/badge/NumPy-174C69?style=flat-square&logo=numpy&logoColor=white)  
<sub>I match features across images and use camera geometry to reconstruct 3D points.</sub>

**⚙️ Engineering Tools & Workflows**

![Git](https://img.shields.io/badge/Git-D54729?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-242932?style=flat-square&logo=github&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-1767C9?style=flat-square&logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-126BC1?style=flat-square&logo=docker&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-007F73?style=flat-square&logo=fastapi&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-177599?style=flat-square&logo=pytest&logoColor=white)  
<sub>I work with pull requests, code reviews, automated tests and continuous integration.</sub>

## Selected Projects

### Urban Network Explorer

**How often does a street junction offer four or more connections?**

I compared street networks across Istanbul, Berlin and Amsterdam using OpenStreetMap data, OSMnx and NetworkX. In Berlin, the Mitte and Charlottenburg samples each contained **721 nodes**. I counted how many had at least four distinct neighbors.

| Berlin study area | Nodes with 4+ neighbors | Share of all nodes |
| :--- | ---: | ---: |
| Mitte | 200 of 721 | 27.7% |
| Charlottenburg | 315 of 721 | 43.7% |

In the Charlottenburg sample, **315 nodes** met that threshold, compared with **200** in Mitte.

<sub>Street data © <a href="https://www.openstreetmap.org/copyright">OpenStreetMap contributors</a> · Each neighboring node counts once, regardless of travel direction.</sub>

### Featured Repositories

**[Vector Search from Scratch ↗](https://github.com/Kaan-ye/vector-search-from-scratch)** &nbsp; `Python` `Similarity search` `Benchmarks`

I built a Python library that finds the closest matches to a query vector. The repository includes runnable examples, tests and benchmarks.

**[Machine Learning Regression Lab ↗](https://github.com/Kaan-ye/ml-regression-lab)** &nbsp; `Python` `scikit-learn` `Jupyter`

I implemented gradient descent from scratch and compared a mean baseline, linear regression, Ridge, Lasso, trees and boosting on California Housing. Every model uses the same data splits and evaluation metrics.

**[Data Structures & Algorithms ↗](https://github.com/Kaan-ye/Data-Structure-and-Algorirthms-in-Python-Java-and-C-)** &nbsp; `Python` `Java` `C++`

I solve the same problems in three languages so readers can compare implementations side by side.

<details>
<summary><strong>More projects in web GIS, routing and computer vision</strong></summary>

- **Road Hazard Mapping & Analysis** — Built a map view that updates hazard counts by severity as the user pans or zooms. The application uses Leaflet, FastAPI and PostGIS.
- **DSA Atlas** — Created interactive visualizations of graph traversal and route selection.
- **Photogrammetric Computer Vision** — Matched image features and used camera geometry to reconstruct 3D points by triangulation.

</details>

## Professional Experience

### HERE Technologies
**Working Student · Software & Data Engineering** · Berlin, Germany

- Compared Python and Java implementations of matching algorithms and defined KPIs to measure data quality.
- Queried spatial data with SQL and PostGIS to investigate discrepancies between algorithm outputs.
- Created interactive HTML reports with TypeScript, JavaScript and CSS, and presented findings to senior engineers every two weeks.
- Collaborated with engineers through Git pull requests, code reviews and continuous integration.

### General Directorate of Highways · Republic of Türkiye
**Summer Intern** · Trabzon, Türkiye · On-site · July 2023

- Conducted civil engineering laboratory experiments and processed the results.
- Used GIS to manage, analyze and visualize spatial data for infrastructure projects.
- Integrated GIS risk assessment tools to support infrastructure monitoring and evaluate natural hazards.

### GFZ Potsdam · German Research Centre for Geosciences
**Engineering Intern** · Potsdam, Germany · 2022

- Used Python and MATLAB to process seismic recordings and analyze the signals.

## Education

### Technische Universität Berlin
**M.Sc. in Geodesy and Geoinformation Science** · September 2024 – 2027 (expected)

- **Geodata science and GIS** — Processing spatial datasets, analyzing geographic patterns and building GIS applications.
- **Machine learning and deep learning** — Applying computational models to data analysis, including geospatial problems.
- **Computer vision and photogrammetry** — Digital image processing, object recognition and 3D reconstruction from multiple views.
- **Geoinformatics and geodatabases** — Managing geospatial information and writing spatial database queries.

### Istanbul Technical University
**Bachelor’s degree in Geophysics and Seismology** · 2018 – 2023

🏅 **Istanbul Technical University Dean’s List** · September 2023

My studies combined scientific computing and signal processing with GIS, spatial analysis and geophysical modeling. I used these methods to interpret seismic measurements and characterize subsurface conditions.

## Geophysics Research

<details>
<summary><strong>Microearthquake Detection in Geothermal Systems</strong> · Internship project · 2022</summary>

*July – September 2022*

- Cleaned and preprocessed seismic recordings from Türkiye’s Disaster and Emergency Management Authority (AFAD) in MATLAB.
- Built a Python detector that flags possible microearthquakes by comparing short-term and long-term signal averages (STA/LTA).
- Produced geological maps covering **200 km²** of the study area.

</details>

<details>
<summary><strong>Soil Classification at Bahçeköy Nursery, Istanbul</strong> · Team capstone · 2022–2023</summary>

*September 2022 – June 2023*

Our team combined seismic and electrical field measurements to classify soils and assess subsurface conditions for potential site development.

- We used multichannel analysis of surface waves (MASW), seismic refraction, horizontal-to-vertical (H/V) spectral ratios and electrical resistivity tomography (ERT).
- We processed signals in Python and interpreted a geological map, a seismic section, a 2D electrical resistivity model and a 1D shear-wave velocity profile.

</details>

<details>
<summary><strong>Induced Seismicity in Geothermal Systems</strong> · Student research · 2022–2023</summary>

*September 2022 – June 2023*

I modeled daily changes in subsurface temperature during fluid injection with Ansys Workbench. I compared temperature and permeability changes across different porous media to study the conditions associated with induced seismicity.

</details>

## Languages

🇹🇷 **Turkish** · Native &nbsp;&nbsp; 🇬🇧 **English** · Fluent &nbsp;&nbsp; 🇩🇪 **German** · B1, working toward B2

---

<p align="center">
  <strong>Interested in spatial data, computer vision or search algorithms?</strong><br>
  <a href="https://www.linkedin.com/in/kaan-yigit-ertem/">Let’s connect on LinkedIn</a> ·
  <a href="https://github.com/Kaan-ye?tab=repositories">Browse all repositories</a>
</p>
