# Experiment 6.1: Fusion 360 Mechanical Assembly

## AIM

To design the parts of a mechanical component and assemble them using a bottom-up approach in orthographic view.

## REQUIREMENTS

1. Autodesk Fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics with 2 GB or more recommended)
4. Download speed of 2.5 Mbps or faster; upload speed of 500 Kbps or faster

## PROCEDURE

1. In **Document Settings**, switch the design type from **Part Design** to **Hybrid Design** to organize the work into components.
 <img width="376" height="207" alt="image_01" src="https://github.com/user-attachments/assets/336c6109-0164-4153-84af-6d99ed3ec913" />
<img width="316" height="168" alt="image_02" src="https://github.com/user-attachments/assets/81bb0947-4e8d-4a4b-8c38-fa7166ace0d8" />

3. Create a sketch on the XY plane and outline an octagonal base. Set the top horizontal edge to 15.98 mm, bottom edge to 22.00 mm, side vertical edges to 30.30 mm, top slanted edges to 18.85 mm, and bottom slanted edges to 20.00 mm. Set the top and bottom vertical offsets to 14.10 mm and 17.60 mm.
4. Add six circles, each 3.00 mm in diameter. Position the top pair 2.75 mm from the vertical centreline and 14.00 mm down from the top edge; the middle pair 7.00 mm inward from the sides and 10.30 mm below the upper corners; and the bottom pair 5.00 mm above the bottom edge. Add a 17.00 mm diameter circle with its centre 13.00 mm from the right vertical edge.
 <img width="625" height="752" alt="image_03" src="https://github.com/user-attachments/assets/8e318f5f-2106-4ec4-87ed-f5beefa16f5c" />

6. Extrude the base by 3 mm as a **New Component**, name it **Base**, and apply a red appearance.
 <img width="550" height="440" alt="image_04" src="https://github.com/user-attachments/assets/0f4edc00-656a-430c-ac0f-0536e63ce29e" />

8. Hide Base. Open **Utilities → Add-Ins → Scripts**, run the Spur Gear script, and enter: Gear Module 1.125 mm, Gear Thickness 3 mm, Root Fillet Radius 0.1 mm, and Hole Diameter 3 mm.
<img width="302" height="150" alt="image_05" src="https://github.com/user-attachments/assets/84aa16e5-9204-494d-b7a0-d90bc597af95" />
<img width="272" height="291" alt="image_06" src="https://github.com/user-attachments/assets/20ce5b00-de9a-4396-9738-e19fd9f4579f" />

10. Sketch on the spur gear face. Draw a centre-to-centre slot with an overall length of 31 mm and 8 mm diameter end circles, then add a 3 mm diameter circle at the other end.
    <img width="313" height="488" alt="image_07" src="https://github.com/user-attachments/assets/cefaf50b-5082-48b5-b513-7290ad26a738" />

12. Finish the sketch and extrude the profile by 3 mm using **Join**. Apply a green appearance to the gear.
<img width="262" height="452" alt="image_08" src="https://github.com/user-attachments/assets/8f00ff4d-40a7-43e4-80de-286faf39ea4e" />

14. Use **Move/Copy** to rotate the gear by 90° so it lies flat on the XY plane.
 <img width="281" height="225" alt="image_09" src="https://github.com/user-attachments/assets/c609687c-3c2d-4362-b05d-a143f4232b41" />

16. Hide the active components and sketch a rod profile with a 3 mm inner diameter, 7 mm outer diameter, and total length of 31 mm.
  <img width="912" height="307" alt="image_10" src="https://github.com/user-attachments/assets/019e782b-43eb-4b8e-a406-ad4b05331efe" />

18.  Extrude it by 3 mm as a **New Component** and apply a blue appearance.
 <img width="255" height="173" alt="image_11" src="https://github.com/user-attachments/assets/bd6a6e09-43cd-449a-b005-fdf4ad90fb60" />

20. Hide the rod, create a new sketch, and draw the clamp profile using the required dimensions. 
 <img width="857" height="532" alt="image_12" src="https://github.com/user-attachments/assets/fcf779d5-8296-4de3-b003-91d68fd5ae86" />
Finish the sketch and apply a yellow appearance to the clamp.
<img width="518" height="282" alt="image_13" src="https://github.com/user-attachments/assets/227c71d4-418f-43e8-b9c2-3df9f9d6129f" />

22. Duplicate each component except Base by copying and pasting it in the browser tree.
 <img width="702" height="365" alt="image_14" src="https://github.com/user-attachments/assets/786ffe14-481b-447c-ab8a-c5f184ed90cb" />

24. Go to **Assemble → Joint** and connect each component to Base. Set the joint type to **Revolute** to allow rotational movement.
<img width="258" height="456" alt="image_15" src="https://github.com/user-attachments/assets/761a420a-32be-4974-b056-6632a20c31fc" />

## SKETCHES AND OUTPUT
<img width="605" height="475" alt="image_16" src="https://github.com/user-attachments/assets/87d39098-d3b8-44ea-8fbf-2358ef920eee" />

<img width="905" height="645" alt="image_17" src="https://github.com/user-attachments/assets/57a22d16-d37f-4fb3-8e62-8ffff6b2e70e" />

<img width="960" height="255" alt="image_18" src="https://github.com/user-attachments/assets/bb5a8903-99d3-43d5-9cf9-c69584e4cc17" />


## RESULT

The mechanical parts were designed and assembled using a bottom-up approach in orthographic view.

