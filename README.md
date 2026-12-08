# EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

## DATE: 08-12-26

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## COMMANDS USED:
### Align: 
The Align tool allows you to align, distribute or organize selected elements, annotations, tags and text along the axis you specify. Furthermore, the Arrange feature will automatically neatly place your tags around the current view.
The Align plug-in for Autodesk® Revit® can help to save time while producing complex drawings with large sets of annotation.
Just select a few elements and the Align tool will sort them for you.

### Derive:
Insert design elements such as Components, Bodies, Sketches, Work geometry, Flat patterns or parameters from another design.
The inserted elements update with changes to the original design

### Move: Moves the selected face, body, sketch, or construction geometry a specified distance or angle.
Select the objects to modify then specify the distance or angle. Use set pivot to reposition the manipulator

## PROCEDURE:

1.Open Fusion 360, click New Design, and save it as "Robotic Gripper" (units: mm).

2.Base plate sketch: click Create Sketch on the Front plane. Draw the outline with Line: bottom 22, slants 20 and 18.85, sides 30.3, top 15.98. Press D to add the dimensions until the lines turn black (fully constrained).

3.Draw the Ø17 circle (13 from the right side) and six Ø3 circles for the holes. Add the free-form slot with Fit Point Spline. Click Finish Sketch.

4.Press  (Extrude) and pull the profile 3 mm, cutting out the holes and slot.

<img width="252" height="270" alt="image" src="https://github.com/user-attachments/assets/e10ab249-7dff-42a4-b91f-0a2f0655f882" />

5.Gear: click Utilities > Add-Ins > Scripts and Add-Ins, run the SpurGear sample, and enter module 1.125, 24 teeth, 20°, thickness 3, bore Ø3.

<img width="481" height="72" alt="image" src="https://github.com/user-attachments/assets/ec2b2f72-5b70-4b96-8835-61527142a0d1" />

<img width="176" height="155" alt="image" src="https://github.com/user-attachments/assets/8c1194c3-6492-4f12-a6da-35db0122fa93" />

6.Click Create Sketch on the gear's face and draw the arm with Slot > Center to Center Slot, 31 mm long and 8 mm wide. Extrude it 3 mm as Join, then cut a Ø3 hole at the arm end.

7.Link: click Create Sketch on a new plane. Draw two Ø7 circles 31 mm apart and join them with a 3 mm wide bar. Extrude it 3 mm, then add the Ø3 holes with another cut-extrude.

<img width="243" height="397" alt="image" src="https://github.com/user-attachments/assets/f42277d4-b396-4f2b-9a39-f2b9d99759d6" />

8.Clamp sketch: draw a Center to Center Slot 22 mm apart with Ø10 ends and Ø3 holes.

9.Add the slanted arm with Line: it starts 1.95 mm left of the right hole at 157.65°, and runs 34.39 mm to the tip. Extrude it 3 mm.

10.Click Modify > Fillet and add the small fillets (0.1 mm on the gear root, about 1 mm where the link bar meets the bosses).

11.Assemble: right-click the base plate and choose Ground. Copy the gear, link and clamp so you have two of each, then place them as in your isometric picture.

12.Click Assemble > Joint, set the type to Revolute, and pin the gears and clamps to the plate, then the links to the gear arms and clamps.

13.Click Assemble > Motion Link to tie the two gear joints together at 1:1, reversed, then right-click a gear joint and choose Drive Joints to test it.

<img width="320" height="607" alt="image" src="https://github.com/user-attachments/assets/f729bc1d-59a1-442f-abb0-8b4abaf64375" />

14.Drawing: click File > New Drawing > From Design, choose ISO and mm, and place the front and isometric views. Press D for dimensions, fill in the title block, then click Export PDF.

<img width="503" height="301" alt="image" src="https://github.com/user-attachments/assets/8fa57b66-8d9c-4950-a87d-11e4a9cde4da" />

<img width="500" height="518" alt="image" src="https://github.com/user-attachments/assets/e39a3d42-3f4e-431a-96e9-c14665720bd8" />


## OUTPUT:

<img width="495" height="335" alt="image" src="https://github.com/user-attachments/assets/3e1831cc-8ab5-4066-8480-51e23818fe6f" />

<img width="438" height="426" alt="image" src="https://github.com/user-attachments/assets/78b89515-350c-403f-aecb-84899d6208c2" />



## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
