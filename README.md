# EX No.4.2. CUT SECTION OF SOLIDS
## DATE:30-11-2026

## AIM: 
To create the solid model from given drawing and section the solid model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
1. Open new file and then select sketch icon.
Launch Autodesk Fusion 360 and sign in with your Education License. Click File > New Design to open
a blank workspace. In the Solid tab of the toolbar, click Create Sketch (the dotted rectangle with a
green "+"). This puts the software in sketch mode, where the 2D profile is drawn

<img width="358" height="443" alt="image" src="https://github.com/user-attachments/assets/675eb61f-fdef-46af-ac1d-3890d00ac2ad" />
<img width="490" height="434" alt="image" src="https://github.com/user-attachments/assets/27b59765-643e-427f-9b4f-2114088db5ba" />

2. Select the plane for sketching.
After clicking the sketch icon, Fusion asks you to choose a plane. Select the Front plane (XY), or the
Right plane shown in the ViewCube, so the profile is drawn upright. The vertical line on this plane
becomes the axis of revolution for the glass. Keep the origin at the bottom of the profile so the
dimensions are easy to apply.

3. Use sketching features (line, circle, arc, rectangle, polygon, etc.,) to draw the given sketch
Open the Create dropdown in the sketch toolbar and draw the half cross-section of the glass shown in
the INPUT drawing:--
Use the Line tool (shortcut L) for the straight vertical stem and the horizontal base line.
Use the Arc tool (three-point or centre-point arc) for the curved bowl. The outer curve has radius
R2.261 and the inner curve has radius R2.113, so the wall is 0.148 thick.
Close the profile at the rim and at the base so it forms one closed region.
<img width="620" height="150" alt="image" src="https://github.com/user-attachments/assets/7b0deca7-d74e-4df3-88f0-2a41e940fc9b" />

<img width="1268" height="773" alt="WhatsApp Image 2026-11-30 at 6 20 01 PM" src="https://github.com/user-attachments/assets/b4c56748-f9b7-489f-941a-a4f04757bff0" />
4. Use sketch modifying features (cut, trim, mirror, move, etc.,) to edit the sketch.
Open the Modify dropdown to clean up the drawing:----
Trim (T) removes extra line segments and overlapping parts where the arcs and lines cross.
Offset (O) creates the inner wall parallel to the outer wall at a fixed thickness.
Fillet rounds sharp corners, such as where the stem meets the base.
Move/Copy (M) repositions any element that is out of place.
Extend or Break fixes lines that are too short or need splitting.

5. Use inspect feature to measure the dimensions of sketch.
Click Inspect > Measure (shortcut I) and select the edges or points you want to check. Compare the
readings with the drawing: overall height 3.520, stem height 1.501, base width 1.366, base thickness
0.148, wall thickness 0.148, vertical offset 1.986 and horizontal offset 0.721. If a reading is wrong, fix it
with Sketch Dimension (D) before moving on.

6. After finishing the sketch use finish sketch option to finalize the sketch.
Click the green tick Finish Sketch at the right end of the toolbar. This locks the sketch and exits sketch
mode. The closed profile is now available as a selectable region for creating a 3D feature.

7. Use extrude option to convert 3D model from sketch
Go to Create > Extrude (shortcut E), select the sketch profile, and give a distance. Extrude pushes a
2D profile in a straight line, so it suits prismatic parts such as a plate or block. It is mainly used here to
understand how a 2D sketch becomes a solid, or for any flat or straight portions of the model.
<img width="675" height="530" alt="image" src="https://github.com/user-attachments/assets/9b8ae806-be4f-40ec-8e4b-e73e9b6f518d" />

8. Use revolve option to convert 2D to 3D.
Go to Create > Revolve. Select the closed profile and, for Axis, pick the vertical centre line of the
drawing. Set the angle to 360° and click OK. The half cross-section spins around the axis and forms the
complete hollow wine glass (bowl, stem and base) in one step. Revolve is the right choice for this part
because the glass is symmetric around its centre axis

## INPUT:

![image](https://user-images.githubusercontent.com/113594316/199409656-c021c100-857a-4ae4-9752-9ae59465c9c2.png)

## OUTPUT:
<img width="1268" height="773" alt="WhatsApp Image 2026-11-30 at 6 20 01 PM" src="https://github.com/user-attachments/assets/223b65e8-bb4a-4bba-b1a9-206b1d76f3e9" />


## RESULT:
Thus, the cut section for solid model is created.


