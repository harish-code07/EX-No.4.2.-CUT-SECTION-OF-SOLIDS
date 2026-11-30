# EX No.4.2. CUT SECTION OF SOLIDS
## DATE: 28.11.26

## AIM: 
To create the solid model from given drawing and section the solid model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
Step 1: Create Sketch and draw the stem line
Click Create Sketch and pick the front plane (XY). Use Line to draw a vertical line from the origin along the Y axis, and use Sketch Dimension (press D) to set its length to 1.501. The Y axis will be the axis for the revolve.
<img width="567" height="460" alt="Screenshot 2026-11-29 210120" src="https://github.com/user-attachments/assets/63ad5194-4abb-48df-a7b8-dcd85039e0d4" />


Step 2: Draw the bowl with Circle
Use Center Diameter Circle to draw a Ø2.113 circle above the line with its centre on the vertical axis. Add Constrain > Tangent so that the circle touches the top end of the 1.501 line.
<img width="685" height="671" alt="Screenshot 2026-11-29 210301" src="https://github.com/user-attachments/assets/659006d1-51eb-48d1-9f62-2eec64614330" />


Step 3: Add the bowl wall with Offset and the foot base line
Use Offset (press O) with a distance of 0.148 to create the outer circle, so the bowl wall is 0.148 thick. Then use Line to draw a horizontal base line 1.366 long from the origin to the left.
<img width="591" height="586" alt="Screenshot 2026-11-29 210340" src="https://github.com/user-attachments/assets/46a0a29c-8f8d-4112-8673-6f8da980135e" />


Step 4: Draw the stem and foot with Line and Sketch Dimension
Use Line to draw the stem line 0.123 to the left of the axis, running from the bowl down to the base. Draw the tapered foot line from the left end of the base line up to the stem, 0.148 above the base. Press D for Sketch Dimension to lock 0.123, 0.148 and 1.366.
<img width="707" height="578" alt="Screenshot 2026-11-29 210410" src="https://github.com/user-attachments/assets/855ee810-4c51-4f9a-a537-efa35474a109" />


Step 5: Clean up with Trim
Use Trim (press T) to remove the leftover parts of the circles and lines, keeping only the lower-left quarter of the bowl wall from the stem up to the rim at the height of the circle centre. Close the 0.148 rim with a Line. The profile must be one fully closed shape, with every line joined and none left dangling.
<img width="591" height="697" alt="Screenshot 2026-11-29 210457" src="https://github.com/user-attachments/assets/52a20af2-2279-4fb1-9e40-7768a4509b97" />


Step 6: Spin it with Revolve
Click Finish Sketch, then use Revolve. Select the closed profile, choose the vertical axis line as the Axis, set the angle to 360° and pick New Body.
<img width="1072" height="732" alt="Screenshot 2026-11-29 210511" src="https://github.com/user-attachments/assets/a9406381-8cda-465b-8b4b-1b40deead185" />


## INPUT:

![image](https://user-images.githubusercontent.com/113594316/199409656-c021c100-857a-4ae4-9752-9ae59465c9c2.png)

## OUTPUT:
<img width="1182" height="837" alt="image" src="https://github.com/user-attachments/assets/fc111c88-02fa-429c-a585-28de1de3dc71" />



## RESULT:
Thus, the cut section for solid model is created.


