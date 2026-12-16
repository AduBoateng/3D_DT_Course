# Exercises – Answer Sheet

### LIST OF EXERCISES

**Student name:** Emmanuel Adu Boateng
**Date:** 16 December 2026

The exercises count for 5% of the final grade (results 2% + reflection 3%). Completing the other track as well gives a bonus of +2%.

## How to fill in this sheet

1. Choose **one** track and tick it below.
2. For each exercise in your track, give:
   - **Result:** one or two screenshots, an output file or a link that shows the exercise works.
   - **Reflection:** about half a page that answers the three questions.
3. Put your screenshots and output files in [`figures/track-a/`](figures/track-a/) or [`figures/track-b/`](figures/track-b/) and link or embed them with relative paths, e.g. `![Exercise 1](figures/track-a/ex1_result.png)`.
4. For the bonus, also fill in the section of the other track. Delete the section of a track you did not do.

## Chosen track

- [x] **Track A – no programming:** the 5 initial exercises
- [ ] **Track B – advanced (programming needed):** cross-domain digital twin and sensor data integration
- [ ] **Bonus:** I completed both tracks

---

## Track A – no programming

### Exercise A1: Visualizing existing data

**Result**

![Exercise A1 result](figures/track-a/a1_result.png)

**Reflection**

- **What did you do?**
  I collected elevation data from AHN, processed it in TerreSculptor and exported it in GeoTIFF format. I then combined the terrain with 3DBAG building data in Blender using the Wavefront OBJ format.
- **What did you struggle with, and how did you solve it?**
  I encountered no significant difficulties during this exercise.
- **How useful is it for your own digital twin? Will you use it in your final?**
  This exercise helped me understand how existing elevation and building data can form the basis of a 3D city model. I intend to apply this approach when developing the terrain and building representations for my digital twin.

### Exercise A2: QGIS to Blender

**Result**

![Exercise A2 result](figures/track-a/a2_result.png)
**Reflection**

- **What did you do?**
  I created a feature in QGIS, exported it as a shapefile and imported it into Blender for further manipulation.
- **What did you struggle with, and how did you solve it?**
  I encountered no significant difficulties during this exercise.
- **How useful is it for your own digital twin? Will you use it in your final?**
  I learned how GIS features can be transferred to 3D modelling software. For my final project, I will manage the park’s spatial layers in QGIS using GeoPackage.

### Exercise A3: 3D building in Blender

**Result**

![Exercise A3 result](figures/track-a/a3_result.png)

**Reflection**

- **What did you do?**
  I used Blender’s basic modelling tools to create a building on the University of Twente campus, apply materials and review the resulting model.
- **What did you struggle with, and how did you solve it?**
  I experienced difficulties extruding the building, modelling its windows and applying materials. With assistance from a colleague, I overcame these challenges and completed the exercise.
- **How useful is it for your own digital twin? Will you use it in your final?**
  The skills acquired will help me develop simplified LoD1-inspired representations of buildings and small structures in my final project.

### Exercise A4: OSM to 3D model

**Result**

![Exercise A4 result](figures/track-a/a4_result.png)

**Reflection**

- **What did you do?**
  I imported OpenStreetMap data into QGIS, filtered the road features, exported them as a shapefile and imported them into Blender for editing.
- **What did you struggle with, and how did you solve it?**
  I encountered no significant difficulties during this exercise.
- **How useful is it for your own digital twin? Will you use it in your final?**
  This exercise helped me understand how OSM features can become elements of a 3D scene. I will apply this technique to roads around the park. Building height information is unavailable for my project, which limits the detail of building representations.

### Exercise A5: Twinmotion

**Result**

![Watch Exercise A5 – Twinmotion Video](figures/track-a/a5_result.png)

**Reflection**

- **What did you do?**
  I imported the terrain, road network, existing structures and my modelled building into Twinmotion to create a scene and produce a video.
- **What did you struggle with, and how did you solve it?**
  My main challenge was aligning structures with the terrain because they had been prepared using different software. Manual alignment in Twinmotion did not resolve the problem, so I returned to Blender, aligned the structures and exported the scene again.
- **How useful is it for your own digital twin? Will you use it in your final?**
  The exercise highlighted the importance of consistent spatial positioning when combining outputs from different software. In my final project, I will use a common origin point throughout the modelling process.

## Overall reflection

The Track A exercises improved my understanding of spatial data acquisition, preparation and 3D modelling. The most valuable lesson was the importance of data interoperability when integrating outputs from different software into a single project.
