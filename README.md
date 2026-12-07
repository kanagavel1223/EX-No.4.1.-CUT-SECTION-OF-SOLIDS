# EX No.4.1. CUT SECTION OF SOLIDS
## DATE:

## AIM
To create the solid model from given drawing and section the solid model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3.16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
### Step 1: Initial 2D Sketch and Base Geometry

Start a new sketch on the XY plane. Draw the main circles and bolt-hole circles using these dimensions:

- Center circle: 50.00 mm diameter, with a 20.00 mm inner bore.
- Left circle: 30.00 mm diameter, with a 15.00 mm inner hole.
- Right circle: concentric circles matching the left-side configuration.
- Place the left and right circle centers 35.00 mm from the origin.
- Set the vertical construction line to a 50.00 mm total span (25.00 mm from the center).

![Dimensioned base sketch](assets/screenshots/page-02-image-01.png)

### Step 2: Applying Tangent Constraints

Use the Tangent constraint to connect the outer perimeters of the left and central/right circles. This creates smooth transitions for the oblong flange contour.

![Applying a tangent constraint](assets/screenshots/page-02-image-02.png)

### Step 3: Mirror Function

Choose **Create > Mirror**. Select the top tangent line and side curves, then choose the central vertical axis as the mirror line to create the matching lower profile.

![Mirroring the sketch profile](assets/screenshots/page-03-image-01.png)

### Step 4: Base Extrusion

Finish the sketch, select the closed flange profile, and use **Extrude (E)** to create the base plate. The reference uses a thickness of 10.00 mm.

![Extruding the flange base](assets/screenshots/page-04-image-01.png)

### Step 5: Central Cylinder Extrusion

Select the top face of the central boss profile and extrude upward to create the cylindrical tower.

![Creating the central cylinder](assets/screenshots/page-05-image-01.png)

![Central cylinder model](assets/screenshots/page-05-image-02.png)

### Step 6: Inner Hole Sketch and Cut Extrusion

Create a sketch on the target face, draw the inner circle, then use an Extrude cut to make the through-hole.

![Creating the inner hole](assets/screenshots/page-06-image-01.png)

### Step 7: Section Analysis and Verification

Use the section analysis tools to inspect internal cuts, hole depths, and wall thicknesses across the central plane. Verify that the counterbores and through-holes align with the sketch dimensions.

![Section analysis of the solid](assets/screenshots/page-07-image-01.png)

### Step 8: Creating the 2D Drawing and Dimensioning

Choose **File > New Drawing > From Design**, select the modeled component, and place the standard orthographic views on the drawing sheet. Use the Dimension tool to add the necessary linear, radial, and diameter dimensions.

## INPUT:
![image](https://user-images.githubusercontent.com/113594316/198825351-b514a4e7-06af-4ee0-8197-e8267749f8a8.png)

## RESULT:
The completed drawing shows the dimensioned orthographic views and an isometric view of the solid.

![Completed dimensioned drawing](assets/screenshots/page-08-image-01.png)

## OUTPUT:
Thus, the sectioning of the solid experiment has been completed successfully.

