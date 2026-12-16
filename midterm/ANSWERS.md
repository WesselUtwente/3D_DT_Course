# Midterm Assignment – Answer Sheet

**Student name:** Wessel Dommerholt
**Date:** 16-12-2026

## Preparation: existing Digital Twins

### Example 1: _Estimation of Shadows Cast by Urban Features (Biljecki et al., 2015)_

**Link for access:** _https://doi.org/10.3390/ijgi4042842_

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | _To model shadows cast by buildings and urban features across sun positions in order to support urban planning, evaluate proposed building designs on neighboring sunlight access, assess solar potential, and study thermal comfort or solar envelopes._ |
| What questions can it answer? | _How much and where does a proposed or existing building cast shadows on surrounding buildings, streets, or open spaces at given times, and how does shading affect sunlight access or photovoltaic yield?_ |
| What is positive? | _3D city models allow shadow casting from building volumes and urban features to be simulated across sun positions, supporting both visual planning checks and quantitative solar/shadow assessments._ |
| What would you have done differently? | _Combine 3D building shadow models more closely with dynamic sun/time scenarios, surrounding vegetation/terrain detail, and clear decision thresholds for planning or energy applications._ |
| Who are the target audience and stakeholders? | _Urban planners, municipalities, architects/developers, solar/energy analysts, and neighboring property owners._ |
| How are outcomes measured? | _Through shaded ground area or volume, sunlight duration/access on neighboring facades or roofs, compliance with shadow rules/solar envelopes, and impacts on solar yield or thermal comfort._ |

### Example 2: _Estimation of the Propagation of Noise in an Urban Environment (Biljecki et al., 2015)_

**Link for access:** _https://doi.org/10.3390/ijgi4042842_

| Question | Answer |
| --- | --- |
| What is the goal of the Digital Twin? | _To model how sound and noise propagate through an urban environment in three dimensions—accounting for building obstacles and elevation differences—and support noise mitigation such as placing noise barriers or traffic planning._ |
| What questions can it answer? | _How do noise levels vary across locations and elevations around buildings and streets, which buildings or residents are exposed to high noise, and where can barriers reduce sound levels?_ |
| What is positive? | _3D city models capture obstacles and vertical elevation differences where sound levels vary at the same horizontal coordinates, and adding semantic attributes (such as object type or wall material) can improve simulations._ |
| What would you have done differently? | _Couple 3D acoustic propagation models more directly with up-to-date traffic/emission data and interactive mitigation scenarios to test barrier placements or speed/routing changes._ |
| Who are the target audience and stakeholders? | _Environmental and traffic planners, municipal authorities, acoustic engineers, and citizens exposed to urban noise._ |
| How are outcomes measured? | _By modeled sound/noise levels (e.g., dB across zones and elevations), alignment with environmental noise directives/thresholds, and reductions in noise exposure or affected buildings._ |

## 1. Decision Making

### 1.1 Your study case

**Study case:** _Assessment of suitability for solar panels and investment potential at both the individual roof level and the neighborhood level, within 3DBAG tile 9-896-740. The tile covers an area in the Westerbouwlanden neighborhood in Vriezenveen, the Netherlands. The prototype integrates 3D building geometry (roof surfaces at LoD 2.2), the surrounding topographical context, criteria for solar irradiance and orientation, and the energy context of the neighborhood. The results were validated against actual solar energy yield data from the student’s own residence (located within the selected 3DBAG tile) over the past year._

**What is your Digital Twin goal?**

_To support homeowners and a neighborhood energy coordinator in deciding whether investing in solar panels for a specific roof, and for the neighborhood as a whole within zone 9-896-740, makes sense from both a spatial and energy-related perspective; this involves estimating how many panels can fit on a roof surface, evaluating the roof's orientation relative to the sun and the impact of shading from the surrounding environment, and comparing the expected annual yield against a benchmark for actual local energy generation._

**What questions can your Digital Twin answer?**

- _How many standard solar panels (and how much peak capacity in kWp) can realistically fit on each individual roof face of a house and across all buildings in 3DBAG tile 9-896-740?_
- _How favorable is the orientation (azimuth and tilt angle) of each roof surface in relation to the sun, and to what extent do surrounding buildings or the terrain cast shadows on this surface during the day (while there is daylight)?_
- _Based on roof capacity, orientation, shading, and a realistic reference value for solar energy yield from the past year (kWh/kWp), is it worthwhile to install solar panels on a specific home or roof surface? And what is the total potential yield if suitable, south-facing roofs in the area were to be equipped with solar panels?_

**Who are your target audience and stakeholders?**

| Stakeholder | Who are they? | What would make them happy? | What do they demand from a Digital Twin? | Geoinformation literacy (low / medium / high) | Domain knowledge of the theme (low / medium / high) |
| --- | --- | --- | --- | --- | --- |
| _Homeowner (primary user)_ | _Owner of a house within tile 9-896-740 considering whether to invest in solar panels._ | _A clear, honest assessment per roof face (suitable vs. less suitable), estimated panel count and annual kWh yield, and clear caveats before requesting installer quotes._ | _Interactive 3D view of their own roof faces, simple suitability labels, shadow slider, and understandable yield numbers without GIS coding._ | _Low–Medium (used to web maps and visual 3D viewers, no GIS programming background)._ | _Low–Medium (knows household electricity use and basic solar concepts, needs clear guidance on roof orientation and shading)._ |
| _Neighborhood Energy Coordinator / Municipal Planner (Primary/Secondary)_ | _Local energy transition coordinator or municipal planner assessing collective solar potential in the neighborhood._ | _Seeing how individual roof suitability scales up to the entire tile 9-896-740 when south-oriented and suitable roofs are equipped with panels._ | _Toggle between single-roof view and neighborhood overview, aggregated capacity/yield indicators, and transparent data sources._ | _Medium (comfortable with spatial dashboards and neighborhood maps)._ | _Medium–High (familiar with neighborhood energy targets, solar adoption, and spatial constraints)._ |

**Summary of the user requirements: what are the expected outcomes and measurements?**

_Users expect an interactive 3D neighborhood scene covering 3DBAG tile 9-896-740 where they can inspect individual buildings and their distinct roof surfaces (My roof mode) as well as the wider neighborhood (Neighbourhood and Plan scenario modes). For each roof face, users want to see its orientation rating relative to the sun, the estimated number of solar panels that fit, potential shadow impacts over time, and estimated annual generation (kWh/year) grounded in real past-year local generation data—accompanied by transparent model limitations so users can make an informed preliminary investment decision._

**How will you measure these outcomes?**

In the Table below, a few SMART indicators are defined.

| Indicator name | Description | Unit of measurement | Frequency |
| --- | --- | --- | --- |
| _Usable Panel Capacity per Roof Face_ | _Estimated number of standard solar panels (~1.8–2.0 m², ~400–440 Wp each) and total peak power that fit on a roof face after applying a usable-area factor (~65% for pitched roofs, ~45% for flat roofs) for margins and obstacles._ | _Number of panels and kWp_ | _Per roof face & aggregated per building / tile 9-896-740_ |
| _Roof Orientation & Sun Suitability Score_ | _Classification of each roof face (Good / Moderate / Poor) based on azimuth relative to south (180°), roof tilt angle, and direct sun/shadow exposure at reference timestamps (March 21, June 21, December 21)._ | _Categorical score (Good / Moderate / Poor) & % direct sun hours_ | _Per roof face (evaluated across 3 seasonal reference dates)_ |
| _Estimated Annual Solar Yield & Investment Worthiness_ | _Estimated annual electricity production calculated from roof-face kWp, orientation/tilt factor, and past-year home reference yield (kWh/kWp), translated into a preliminary recommendation (Worth considering / Conditional / Not recommended)._ | _kWh/year (MWh/year for neighborhood) & decision class_ | _Annually (Baseline vs. South-oriented neighborhood scenario)_ |

## 2. Collection and Interactions

### 2.1 Data needs

The Table below explains which data is needed, whether it is available, and whether it is open source or proprietary.

| Data needed | Purpose in the Digital Twin | Available? (yes / no / partly) | Open source or proprietary | Source and link | How you will collect or access it |
| --- | --- | --- | --- | --- | --- |
| _3DBAG Tile 9-896-740 (LoD 2.2)_ | _Provide 3D building geometry with individual roof surfaces (area, tilt, azimuth, height) for every building in the AOI._ | _Yes._ | _Open source._ | _3DBAG (https://3dbag.nl/en/download?tid=9-896-740)_ | _Download different formats available from 3DBAG site._ |
| _Elevation & base/context layers (AHN)_ | _Provide terrain elevation, building/address context, and base map context_ | _Yes._ | _Open source._ | _AHN (https://basisdata.nl/hwh-ahn/AUX/bladwijzer/index.html?x=236639.5535&y=490581.41712&z=9&index=TOP)_ | _Number 28BZ2 is needed and that data will be collected_ |
| _Solar irradiance & yield reference (PVGIS)_ | _Provide reference solar irradiance and specific yield by tilt and orientation (with focus on south-facing surfaces)_ | _Yes._ | _Open source._ | _EU JRC PVGIS (https://re.jrc.ec.europa.eu/pvg_tools/en/)_ | _Query reference values for relevant roof tilts and orientations_ |
| _Neighborhood/wijk energy & solar statistics_ | _Provide neighborhood context on existing solar installations/capacity and energy indicators_ | _Yes._ | _Open source._ | _CBS (https://www.cbs.nl) & Regionale Klimaatmonitor (https://klimaatmonitor.databank.nl)_ | _To retrieve neighborhood/wijk figures as context_ |
| _Personal past year solar generation data_ | _Serve as a practical local reference benchmark (annual kWh per kWp) to ground and test yield assumptions_ | _Yes._ | _Personal/ privata data_ | _Personal home solar monitoring export of last year_ | _Process locally into an (if possible) anonymized benchmark value_ |

## 3. Process and Analysis

### 3.1 How can the data interact with each other?

_The 3DBAG LoD 2.2 dataset for tile 9-896-740 provides the core 3D geometry of individual roof surfaces, spatially aligned with AHN terrain data and PDOK BAG/BRT base layers to represent the actual 3D built environment. For each roof surface, geometric attributes—such as area, slope, and azimuth relative to south—are combined with PVGIS solar irradiance factors and calibrated against a benchmark for solar energy generation (kWh/kWp) derived from the past year. Finally, neighborhood-wide 3D shading analyses assess whether neighboring structures obstruct otherwise favorable south-facing roofs; this links investment advice at the individual building level to total energy generation at the neighborhood level (contextualized using statistics from CBS and the Climate Monitor)._

### 3.2 How can you process the data?

1. **Extract and inspect 3D roof faces:** _Load 3DBAG tile 9-896-740 (LoD 2.2) together with AHN terrain and PDOK BAG/BRT context layers into QGIS or ArcGIS Pro, and separate the individual roof surfaces per building._
2. **Compute roof orientation and panel capacity:** _Calculate each roof surface's area (m²), slope, and azimuth (0°–360°), classify its orientation relative to south (Good / Moderate / Poor), and estimate the number of solar panels and peak capacity (kWp) using standard panel dimensions (~1.9 m², ~420 Wp) and usable-area factors (~65% for pitched roofs, ~45% for flat roofs)._
3. **Evaluate shadow impact and annual yield:** _Perform 3D sun and shadow checks for key reference dates (March 21, June 21, and December 21) and estimate annual electricity yield (kWh/year) per roof face by combining PVGIS orientation/irradiance factors with an anonymized local generation benchmark (kWh/kWp) derived from the past year._
4. **Aggregate and publish:** _Aggregate the building-level results to the full neighborhood tile (9-896-740) to evaluate the "all suitable south-oriented roofs" scenario, and publish the processed 3D layers and indicators as an open web scene / OGC-compliant service (such as WMS/WFS or 3D Tiles) for interactive user exploration._

### 3.3 Flowchart

![Flowchart of the Digital Twin](figures/track-a/Flowchart.png)

_Note: The flowchart is created with the use of AI._

### 3.4 Methods and tools

| Step | Method | Tool | Why this choice? |
| --- | --- | --- | --- |
| _Prepare 3D roof faces_ | _Load 3DBAG tile 9-896-740 (LoD 2.2) with AHN and PDOK context; derive roof-face area, tilt, and azimuth relative to south_ | _QGIS & Blender_ | _Familiarity with programs gained through the completion of previous exercises_ |
| _Estimate panel capacity & yield_ | _Estimate panel count per roof face (using usable area factor and panel size), check shading, and estimate annual kWh using PVGIS and past-year home benchmark_ | _GIS attribute calculations & spreadsheet_ | _Clear, auditable, and easy to adjust under different south-orientation and shading assumptions._ |
| _Publish open service & 3D view_ | _Publish an open service/output (e.g., WMS/WFS, 3D Tiles, or published web scene) and an interactive 3D view supporting the investment decision question_ | _Web Scene or open service_ | _Aligns with open standards/services_ |

## 4. Insights

### 4.1 UI mockup

![UI mockup of the Digital Twin](figures/track-a/UI-mockup.png)

_Note: This figure is created with the use of AI._

### 4.2 User interaction and expected outcomes

**How does the user interact with the Digital Twin?**

_A homeowner or neighborhood energy planner explores the 3D buildings in 3DBAG tile 9-896-740, selects a building or individual roof face, and uses the date, time, and shadow controls to see how sun exposure and neighboring structures affect each roof face across the day and seasons. Switching between My Roof, Neighbourhood, and Plan Scenario lets the user compare single-roof suitability against neighborhood-wide solar potential under a south-oriented scenario._

**What are the expected outcomes?**

_The user gains a clear, spatially grounded overview of how many panels fit per roof face, how orientation and shading affect potential generation, and what a south-oriented scenario means for the neighborhood in tile 9-896-740, helping decide whether investing in solar panels is worth considering as a next step, while keeping model assumptions and limitations transparent._
