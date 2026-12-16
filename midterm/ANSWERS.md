# Midterm Assignment – Answer Sheet

**Student name:** Emmanuel Adu Boateng  
**Date:** 16 December 2026

## Preparation: existing Digital Twins

### Example 1: Helsinki 3D – Finland

**Link for access:** [Helsinki 3D](https://www.hel.fi/en/decision-making/information-on-helsinki/maps-and-geospatial-data/helsinki-3d) | [3D viewer](https://kartta.hel.fi/3d/)

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | Provide an evolving digital representation of Helsinki to support planning, analysis and public access to urban information. |
| What questions can it answer? | What are the dimensions and attributes of buildings? How might development change the cityscape? What is the estimated solar energy potential of buildings? |
| What is positive? | Open data, browser access, semantic building identifiers and multiple levels of detail make the model reusable. Its Cesium platform is particularly relevant to my project. |
| What would you have done differently? | For a park-scale application, I would prioritise vegetation, recreational facilities, pedestrian routes and simple scenario comparisons rather than detailed building geometry. |
| Who are the target audience and stakeholders? | Municipal planners, residents, researchers, housing companies and developers. |
| How are outcomes measured? | Examples of analytical outputs include surface area, distance, elevation differences and estimated solar radiation. These are measurable model outputs, not evidence of achieved policy impacts. |

### Example 2: Virtual Singapore – Singapore

**Link for access:** [GovTech project overview](https://www.tech.gov.sg/technews/5-things-to-know-about-virtual-singapore/)

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | Integrate a national 3D representation and spatial information to support planning, virtual experimentation and research. |
| What questions can it answer? | How could alternative infrastructure designs affect the urban environment? How can spatial and dynamic information support resource management and public service planning? |
| What is positive? | The combination of semantic 3D objects and dynamic information provides a basis for testing interventions before implementation. |
| What would you have done differently? | For Kumasi Children's Park, I would use a smaller, openly accessible prototype with a limited set of indicators, transparent assumptions and simple controls for community users. |
| Who are the target audience and stakeholders? | Government agencies, planners, researchers and other authorised users; project partners include NRF, SLA and GovTech. |
| How are outcomes measured? | Scenario-specific simulation results can be compared against baseline conditions. For environmental planning, suitable measures could include affected area and resource demand. |

## 1. Decision Making

### 1.1 Your study case

**Study case:** Development of a 3D Urban Digital Twin Prototype for the Revitalization and Sustainable Management of Kumasi Children's Park, Ashanti Region, Ghana.

The park is located in Amakom, Kumasi, and covers approximately 5.16 ha within an author-defined boundary (6.690565° N, 1.605064° W). Its historical recreational role, vegetation, safety concerns and ongoing redevelopment context make it suitable for a park-scale prototype. The project relates to SDG targets 11.3 and 11.7.

**What is your Digital Twin goal?**

Develop an interactive 3D prototype that supports assessment of baseline park conditions and comparison with a hypothetical redevelopment scenario, balancing recreation, pedestrian access, physical security infrastructure and vegetation conservation.

**What questions can your Digital Twin answer?**

- How could Kumasi Children's Park be rejuvenated to provide better recreational amenities, pedestrian facilities and safety features while preserving vegetation?
- How do canopy coverage, green-space area and facility distribution differ between scenarios?
- Which mapped facilities are connected to entrances through pedestrian paths?
- Where are mapped walls, gates and identifiable lights, and what condition information is available for assets?

**Who are your target audience and stakeholders?**

| Stakeholder | Who are they? | What would make them happy? | What do they demand from a Digital Twin? | Geoinformation literacy (low / medium / high) | Domain knowledge of the theme (low / medium / high) |
| --- | --- | --- | --- | --- | --- |
| KMA urban planners (primary) | Municipal planning professionals | Evidence for balanced redevelopment | Scenario comparison, spatial indicators and feature queries | High – planning and GIS tasks | High – urban planning |
| Park management authority | Staff responsible for park assets | Clear maintenance priorities | Asset location, condition and observation dates | Medium – operational maps | High – park operations |
| Otumfuo Osei Tutu II Foundation | Redevelopment stakeholder | Clear communication of design alternatives | Accessible 3D scenarios and facility summaries | Medium – assumed variable technical experience | High – redevelopment context |
| Local community | Residents, parents and caregivers | Accessible, inclusive recreational spaces | Simple visualisation, scenario controls and optional feedback | Low – no specialist GIS required | Medium – lived experience of the area |


**Summary of the user requirements: what are the expected outcomes and measurements?**

Users need a clear representation of the park, comparable vegetation and recreation indicators, mapped access routes and security infrastructure, and dated asset information where available. The prototype will support evaluation of design alternatives rather than claim measured improvements in actual safety or wellbeing.

**How will you measure these outcomes?**

| Indicator name | Description | Unit of measurement | Frequency |
| --- | --- | --- | --- |
| Canopy coverage | Union of mapped canopy polygons within the park, divided by park area | m² and % | Baseline and proposed scenario; after relevant updates |
| Green-space coverage | Mapped green-space area within the boundary, divided by park area | m² and % | Both scenarios |
| Recreational facilities | Count mapped facilities by type and scenario | Number | Both scenarios |
| Entrance count | Count mapped entrance points | Number | Both scenarios |
| Pedestrian path length | Sum mapped path lengths within the park | m | Both scenarios |
| Connected facilities | Count facilities linked to an entrance by the mapped path network | Number and % of mapped facilities | Both scenarios |
| Physical security infrastructure | Measure mapped wall length and count gates and identifiable lights | m and number | Both scenarios; after updates |
| Asset condition | Summarise recorded condition categories and observation dates; unknown values remain unknown | Count by condition and date | Baseline and controlled update |

## 2. Collection and Interactions

### 2.1 Data needs

| Data needed | Purpose in the Digital Twin | Available? (yes / no / partly) | Open source or proprietary | Source and link | How you will collect or access it |
| --- | --- | --- | --- | --- | --- |
| Park boundary (KML) | Analysis extent | Yes | Author-defined; original source terms apply | Existing KML | Import into QGIS |
| Google Earth screenshot | Visual reference | Yes | Proprietary | [Google Earth](https://earth.google.com/) | Existing screenshot; not for unrestricted redistribution |
| Buildings and roads | Baseline geometry | Partly | ODbL | [OpenStreetMap](https://www.openstreetmap.org/), [Overpass](https://overpass-turbo.eu/) | Check and supplement existing extract |
| Copernicus DEM GLO-30 | General terrain | No | Freely accessible under product terms | [Copernicus Data Space](https://dataspace.copernicus.eu/) | Download and clip |
| Permitted georeferenced imagery | Feature identification and digitisation | No | Licence to be confirmed | Provider to be identified | Acquire suitable imagery and check terms |
| Vegetation and canopy | Vegetation indicators and 3D trees | No | Research-generated, subject to input terms | Permitted imagery | Digitise polygons and identifiable tree points |
| Paths, walls, entrances and facilities | Access, recreation and security inventory | Partly | Subject to source terms | Open data and local knowledge | Digitise and validate where possible |
| Building and tree heights | Simplified 3D geometry | No | Documented modelling assumptions | No measured heights available | Assign representative estimates, label uncertainty |
| Proposed park design | Alternative scenario | No | Research-generated; third-party asset terms apply | QGIS and Blender | Create hypothetical design |
| Dated asset records | Periodic monitoring | No | Research-generated; privacy and source terms apply | Observations or simulated records | Record condition and date; label simulated data |


## 3. Process and Analysis

### 3.1 How can the data interact with each other?

The park boundary defines the analysis extent. Building footprints, roads, vegetation, pathways and facilities will be aligned in a common projected CRS and linked to attributes through stable asset IDs. Terrain will provide general elevation context. Baseline and proposed features will be distinguished by scenario attributes. Spatial indicators will be calculated consistently for both scenarios. GeoServer will provide vector features and thematic maps, while geographically positioned Blender assets will be combined with these layers in CesiumJS.

![Proposed architecture](figures/architecture.png)

### 3.2 How can you process the data?

Data will be acquired, checked for licensing and completeness, projected to WGS 84 / UTM Zone 30N (EPSG:32630), clipped and validated. QGIS and Python will support digitisation and indicator calculations. GeoPackage will store spatial features and attributes. Buildings will use LoD1-inspired extrusions with documented height assumptions; vegetation and park facilities will use simplified models. Blender assets will be exported as glTF/GLB. GeoServer will provide WFS 2.0 and WMS, with GeoJSON in WGS 84 geographic coordinates for browser integration. An HTTP server will host the viewer and assets. A controlled, clearly labelled simulated update will demonstrate periodic monitoring.

![Conceptual level of detail, not actual park geometry](figures/lod.png)

### 3.3 Flowchart

![Flowchart of the Digital Twin](figures/flowchart.png)

### 3.4 Methods and tools

| Step | Method | Tool | Why this choice? |
| --- | --- | --- | --- |
| Acquisition | Download open data and check licences | Overpass API, Copernicus | Accessible spatial inputs |
| Preparation | Reproject, clip, digitise and validate | QGIS, GeoPandas, GDAL | Open-source spatial processing |
| Storage | Store spatial layers and asset attributes | GeoPackage | Portable and appropriate for park scale |
| Analysis | Calculate and compare indicators | QGIS and Python | Consistent, reproducible measurements |
| 3D modelling | Extrude footprints and create simplified assets | Blender | Flexible modelling and glTF/GLB export |
| Publishing | Provide feature and map services | GeoServer | OGC WFS 2.0 and WMS interoperability |
| Deployment | Serve viewer and assets | HTTP server | Local operation if public hosting is unavailable |
| Visualisation | Interactive scene, queries and scenario controls | CesiumJS | Open-source browser-based 3D visualisation |
| Evaluation | Test functions, indicator consistency and controlled updates | QGIS, browser and service tests | Verify prototype functionality |

## 4. Insights

### 4.1 UI mockup

![UI mockup of the Digital Twin](figures/ui-mockup.png)

### 4.2 User interaction and expected outcomes

**How does the user interact with the Digital Twin?**

Users navigate the 3D park scene, toggle thematic layers, select features to inspect attributes, switch between baseline and proposed scenarios and review indicator summaries.

**What are the expected outcomes?**

Municipal planners will be able to compare redevelopment alternatives using vegetation, access and recreation indicators. Park managers will be able to inspect mapped assets and available condition records. Community members will be able to explore proposed interventions without specialist GIS skills. These are intended prototype capabilities, not verified impacts or evidence of stakeholder adoption.

## Additional project planning

| Period | Planned activity |
| --- | --- |
| 21–27 Nov 2026 | Conceptualisation and literature review |
| 28 Nov–4 Dec | Study area, users and data exploration |
| 5–11 Dec | Preliminary data, indicators and architecture |
| 12–16 Dec | Midterm report, figures and exercises |
| 17–23 Dec | Additional data and GeoServer configuration |
| 24–30 Dec | Digitisation, validation and baseline indicators |
| 31 Dec–6 Jan 2027 | Baseline and proposed 3D models |
| 7–13 Jan | Scenario comparison, services and interface |
| 14–22 Jan | Integration, testing and presentation |
| 23–29 Jan | Refinement, final report, video and repository |


## References

Biljecki, F., Ledoux, H., & Stoter, J. (2016). An Improved LOD Specification for 3D building models. Computers, Environment and Urban Systems, 59, 25–37. ISSN 0198-9715, https://doi.org/10.1016/j.compenvurbsys.2016.04.005.

Biljecki, F., Stoter, J., Ledoux, H., Zlatanova, S., & Çöltekin, A. (2015). Applications of 3D City Models: State of the Art Review. ISPRS International Journal of Geo-Information, 4(4), 2842-2889. https://doi.org/10.3390/ijgi4042842

Cárdenas-León, I., Nourian, P., Koeva, M., & Pfeffer, K. (2026a). Where to begin with digital twins of cities? Backward-chaining of critical metrics for the inter-sectoral analysis of water, heating, and housing impacts Analysis. Computers, Environment and Urban Systems, 131, 102512. https://doi.org/10.1016/j.compenvurbsys.2026.102512.

Mensah, C. A. (2014). Is Kumasi still a garden city? Land use analysis for the period 1980-2010. Journal of Environment and Ecology, 5(2), 89-107. http://dx.doi.org/10.5296/jee.v5i2.5968

Narh, S.N., Takyi, S.A., Asibey, M.O., & Amponsah, O. (2020). Garden city without parks: An assessment of the availability and condition of parks in Kumasi. Urban Forestry & Urban Greening, 55, 126819. https://doi.org/10.1016/j.ufug.2020.126819.

Obeng, J. (2024, December 6). Otumfuo Osei Tutu II Foundation Breaks Ground for Kumasi Children’s Park Upgrade Project. MyJoyOnline. https://www.myjoyonline.com/otumfuo-osei-tutu-ii-foundation-cuts-sod-for-kumasi-childrens-park-redevelopment/

United Nations. (2015). Transforming our world: The 2030 Agenda for Sustainable Development (A/RES/70/1). un.org

City of Helsinki. Helsinki 3D. https://www.hel.fi/en/decision-making/information-on-helsinki/maps-and-geospatial-data/helsinki-3d

GovTech Singapore. 5 things to know about Virtual Singapore. https://www.tech.gov.sg/technews/5-things-to-know-about-virtual-singapore/
