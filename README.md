# Hi, I'm Igor 👋

### GIS / UAV Data Processing | Photogrammetry & 3D Reconstruction | Python / PyQGIS | Software QA

I work with **GIS, UAV data processing, photogrammetry, point clouds and spatial-data workflows**. I turn raw geospatial data into clear analytical and 3D outputs.

My current work focuses on:

- UAV image QA and dataset preparation
- photogrammetric processing with WebODM
- 3D reconstruction and point-cloud analysis
- DSM / DTM / nDSM workflows
- QGIS and PyQGIS automation
- spatial-data validation and databases
- practical Software QA and manual testing

I also bring **7 years of professional experience with DJI UAV systems**, including diagnostics, repairs, troubleshooting and warranty-related assessment.

I am currently open to full-time GIS / UAV data-processing / QA roles. Alongside my job search, I am developing DroneCube Analytics and researching industry needs and potential future B2B partnerships.**.

---

## 🚀 Featured Project — UAV Photogrammetry & 3D Reconstruction

### [Grodków Water Tower — UAV Photogrammetry & 3D Reconstruction](https://github.com/IgorH-GIS/grodkow-water-tower-photogrammetry)

A 3D photogrammetry case study focused on **image QA, capture geometry, reconstruction quality, model comparison and final presentation**.

The project compares three reconstruction strategies:

- **Model A — Sunny:** 442 QA-approved images
- **Model B — Overcast:** 283 QA-approved images
- **Model C — Combined Curated:** 403 selected images

The workflow included:

- EXIF and image QA
- manual KEEP / REJECT review
- capture-geometry analysis
- WebODM 3D reconstruction
- point-cloud inspection in CloudCompare
- ICP registration and Cloud-to-Cloud comparison
- texture and completeness checks
- Blender cleanup and presentation
- final 3D animations

### Key result

The **Overcast dataset** gave the best balance of reconstruction completeness, texture consistency and processing time.

Model C produced the densest point cloud, but it took much longer to process and did not clearly improve the final result.

[▶ Watch the final animations →](https://github.com/IgorH-GIS/grodkow-water-tower-photogrammetry#15-final-presentation-and-animations)

[View the full Grodków project →](https://github.com/IgorH-GIS/grodkow-water-tower-photogrammetry)

---

## 🛰 Featured Projects — UAV Photogrammetry & GIS

### [Shitan TW — UAV Photogrammetry Processing & QA](https://github.com/IgorH-GIS/shitan-tw-uav-photogrammetry)

A 493-image UAV dataset covering about 52 ha, processed in WebODM and reviewed in QGIS.

The workflow included:

- image and metadata QA
- WebODM processing
- orthophoto, DSM and DTM review
- dense point-cloud QA
- textured 3D reconstruction
- comparison of two processing runs
- final QGIS reporting

### Key result

Two processing setups produced similar mapping outputs, while the Full 3D run also generated a textured model and a ~66 million point cloud.

[View the full Shitan TW project →](https://github.com/IgorH-GIS/shitan-tw-uav-photogrammetry)

---

### [Sunderland UAV Photogrammetry](https://github.com/IgorH-GIS/sunderland-uav-photogrammetry)

An end-to-end UAV photogrammetry and GIS workflow covering:

- automated and manual image QA
- WebODM processing
- orthophoto generation
- DSM / DTM validation and refinement
- 0.25 m nDSM generation
- relative-height analysis
- dense point-cloud QA in CloudCompare
- nadir vs nadir + oblique 3D comparison
- final QGIS map outputs
- technical reporting

### Key result

Adding oblique images improved façade reconstruction and made the 3D model more complete than the nadir-only version.

[View the full Sunderland project →](https://github.com/IgorH-GIS/sunderland-uav-photogrammetry)

---

## 🧪 Featured Project — GIS Automation + Software QA

### [Automated LoD1 Generation — QGIS / PyQGIS](https://github.com/IgorH-GIS/Automated-LoD1-Generation-QGIS)

A PyQGIS workflow that extracts roof and ground elevations from DSM / DTM data and creates structured LoD1 building information.

I later used the same project as a practical Software QA case study involving:

- requirements analysis
- test planning
- positive and negative testing
- controlled test data
- defect reporting
- Jira bug lifecycle
- regression and retesting
- SQL / SQLite / GeoPackage validation
- independent spatial checks in QGIS

### QA milestone

| Metric | Result |
|---|---:|
| Designed test cases | 21 |
| Formally executed | 5 |
| Confirmed defects | 3 |
| Fixed and successfully retested | 3 |
| Current corrective build | v1.2 |

[View the LoD1 / QA project →](https://github.com/IgorH-GIS/Automated-LoD1-Generation-QGIS)

---

### [WebODM Processing Monitor](https://github.com/IgorH-GIS/webodm-processing-monitor)

A lightweight Python/Tkinter desktop utility I use to monitor long-running
WebODM tasks and receive ntfy completion notifications.

The project includes practical manual verification during development and a
small `unittest` suite covering selected application behaviour.

[View the WebODM Processing Monitor →](https://github.com/IgorH-GIS/webodm-processing-monitor)

---

## 💼 What I Can Help With

I can help with:

- UAV image QA and dataset preparation
- photogrammetric processing from supplied drone imagery
- orthomosaic and elevation-model processing
- 3D reconstruction
- point-cloud inspection and cleanup
- LiDAR / terrain-model workflows
- GIS data validation and restructuring
- QGIS / PyQGIS workflow automation
- spatial-data analysis and technical deliverables

My focus is mainly on **data processing and analysis rather than providing drone flight services**.

---

## 🗺️ Selected GIS / UAV Projects

### [LiDAR DTM Automation](https://github.com/IgorH-GIS/LiDAR-DTM-Automation)
Point-cloud processing with **PDAL, CloudCompare and PyQGIS** to classify ground points and generate Digital Terrain Models.

### [Cemetery Spatial Restructuring](https://github.com/IgorH-GIS/cemetery-spatial-restructuring)
QGIS / GeoPackage / PostGIS workflow for cleaning inconsistent spatial records and building a structured geospatial database.

### [Drone Solar Analytics](https://github.com/IgorH-GIS/drone-solar-analytics)
Automated extraction of rooftop **slope and aspect statistics** from UAV-derived surface models.

### [QGIS Automated Slope Analysis](https://github.com/IgorH-GIS/QGIS-Automated-Slope-Analysis)
PyQGIS workflow for automated terrain-slope calculations from elevation data.

### [Construction Draw Report](https://github.com/IgorH-GIS/Construction_Draw_Report)
PyQGIS workflow for extracting polygon areas and generating structured CSV construction reports.

### [Manual Web & API Testing Mini Case](https://github.com/IgorH-GIS/manual-web-api-testing-mini-case)
Junior QA portfolio project covering manual web testing, Chrome DevTools, responsive testing and REST API checks with Postman.

---

## 🛠️ Tech Stack

### GIS & Spatial Data
- QGIS
- PyQGIS
- GeoPackage
- PostGIS
- GDAL
- Rasterio
- SQL / SQLite

### UAV / Photogrammetry / 3D
- WebODM
- CloudCompare
- PDAL
- DSM / DTM / nDSM
- orthomosaic workflows
- point-cloud processing
- 3D reconstruction
- Blender

### Python & Workflow Automation
- Python
- NumPy
- Pandas
- PyQGIS scripting
- geospatial data validation
- repeatable GIS processing workflows

### Software QA
- Manual testing
- Test-case design
- Requirements analysis
- Functional and negative testing
- Regression / retesting
- Jira
- DBeaver
- SQL validation
- Postman — fundamentals
- DevTools — fundamentals
- Git / GitHub

---

## 💼 Professional Background

Before focusing on GIS and geospatial data processing, I spent approximately **7 years working professionally with DJI UAV systems**.

My work involved:

- technical diagnostics
- drone repairs and fault isolation
- systematic troubleshooting
- warranty assessment
- technical documentation
- hardware and software troubleshooting

This experience developed a structured diagnostic approach that I now apply to **GIS workflows, UAV datasets and Software QA**.

---

## 🎯 Current Goals

I am currently open to full-time opportunities in:

- GIS / Geospatial Analysis
- UAV / Drone Data Processing
- Photogrammetry / 3D Reconstruction
- GIS Automation
- Junior Software QA / Manual Testing
- GIS + QA hybrid roles

I am particularly interested in **Wrocław-based, hybrid and remote opportunities**.

Through DroneCube Analytics, I am exploring future opportunities in UAV data processing, GIS, quality assurance and white-label collaboration with drone operators, surveyors and geospatial teams.

---

## 📫 Contact

**Location:** Wrocław, Poland  
**LinkedIn:** [linkedin.com/in/igor-hajducki](https://www.linkedin.com/in/igor-hajducki/)  
**Upwork:** [upwork.com/freelancers/~01c3ddc80ce17ffc21](https://www.upwork.com/freelancers/~01c3ddc80ce17ffc21)  
**GitHub:** [github.com/IgorH-GIS](https://github.com/IgorH-GIS)
