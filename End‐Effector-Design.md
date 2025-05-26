<details open>
  <summary><strong>Summary and Scope</strong></summary>

## Summary
This page documents the custom 3D-printed end-effector for holding drawing tools (pens, markers) and providing dampening during drawing.

## Scope

- Exploded view of printed parts and spring dampener  
- Assembly instructions (friction fit + optional screws)  
- Mounting to the UR3e head  
- Inserting and securing drawing utensils

***
  
</details>

<details>
  <summary><strong>Subsystem Architecture</strong></summary>

## Subsystem Architecture
The end-effector is composed of two 3D-printed parts plus off-the-shelf hardware:

- **Lower Block:** cylindrical base that has four extrusions that seat the steel compression spring and mount to the UR3e using M6 bolts.  
- **Dampener & Marker Mount:** incorporates matching extrusions to friction fit the spring-loaded lower block and includes two angled tubular mounts for Sharpie Mini or similar pens/pencils.  
- **Hardware:** steel compression spring (Ø14 × 25.4 × 1.4 mm), M6 × 20 mm bolts, M3 × 10 mm  

This simplified two-piece design provides friction-fit spring dampening and easy insertion or removal of drawing tools via the integrated marker mounts.

***

</details>

<details>
  <summary><strong>Assembly Instructions</strong></summary>

## Assembly Instructions
1. **Insert Spring:** place the steel spring into the cavity of the dampening block.  
2. **Sandwich Parts:** align dampening block between lower mount and top cap; press until friction locks in.  
3. **Install screw (optional):** thread into side of marker holder for extra grip.  
4. **Mount on Robot:** bolt lower mount to UR3 flange using four M6 screws.  
![base](https://github.com/user-attachments/assets/45713bef-410c-4585-b4a9-1ebdbf46a189)
![top](https://github.com/user-attachments/assets/abe52c21-d08c-4069-8945-48c21c52224b)

***

</details>

<details>
  <summary><strong>Marker Insertion</strong></summary>

## Marker Insertion
- Push marker tip-first into the holder until it sits at the correct drawing height.  
- Adjust screw side clamp to secure marker firmly. 

***
 
</details>

<details>
  <summary><strong>Hardware</strong></summary>

## Hardware Sources
For convenience, hardware components are available at Bunnings Warehouse:
* [M6 × 20 mm Flange Bolts & Nuts (10-pack)](https://www.bunnings.com.au/pinnacle-m6-x-20mm-black-ruspert-round-head-bolts-and-nuts-10-pack_p0257707)
* [Compression Spring Ø14 × 25.4 × 1.4 mm (2-pack)](https://www.bunnings.com.au/century-spring-corp-14-x-25-4-x-1-4mm-compression-spring-2-pack_p0487905) (need 4 springs)
* [Sharpie Mini Permanent Markers Assorted 4 Pack](https://www.officeworks.com.au/shop/officeworks/p/sharpie-mini-permanent-markers-assorted-4-pack-sa35113)

***

</details>

<details>

<summary><strong>Subsystem Tests</strong></summary>

## Subsystem Tests

**Below is a test plan for the custom 3D-printed end-effector subsystem. Users can run these tests to verify functionality.**

<details>

<summary>Test 1:</summary>

**Test 1: Material Strength**  
* **Requirement Being Tested:** The custom end-effector should not break, crack or flex too much when in use or attached to the robot's head  
* **Assumptions:** The custom end-effector will be 3D printed using PLA plastic and will be attached using bolts  
* **Procedure:**
1. Ensure that the end-effector is securely attached to the head of the robot  
1. Ensure the markers/drawing tools are inserted and attached properly  
1. Pull and bend the marker holders  
1. Squeeze and apply pressure to the marker holders  
1. Observe the flex within the marker holders and check for cracks or breaks  
* **Pass Criteria:**
  - The end-effector stays attached to the robot’s head  
  - No piece breaks of the end-effector  
  - There are no cracks within the end-effector  
* **Fail Criteria:**
  - There is deformation within the end-effector  
  - There are significant cracks/damage to the end-effector  
  - The end-effector does not stay attached to the head of the robot  
* **Required Resources:**
  - Custom 3D printed end-effector  
  - UR3 robot  

***

</details>

<details>

<summary>Test 2:</summary>

**Test 2: Marker Contact With Page**  
* **Requirement Being Tested:** When a marker is attached to the end-effector, it is able to make contact with a piece of paper without obstruction  
* **Assumptions:** The trajectory of the robot plans and ends at the right height for the marker to make contact with the paper  
* **Procedure:**
1. Ensure that the marker is secure within the end-effector  
1. Plan a trajectory to reach the paper and draw a straight line  
1. Observe the marker making contact with the paper, and observe the paper after  
1. Optional: Record the drawing to closely observe the contact with the paper  
* **Pass Criteria:**
  - The marker remains within the end-effector  
  - There is a straight, continuous line left on the paper  
  - There is no wobble when the marker is in contact with the paper  
* **Fail Criteria:**
  - The marker does not make contact with the paper  
  - The line left behind is not continuous and leaves gaps  
  - There is a wobble within the marker when in contact with the page  
* **Required Resources:**
  - UR3  
  - Trajectory Planning Code (MoveIt Library)  

***

</details>

<details>

<summary>Test 3:</summary>

**Test 3: Marker Securely Attached**  
* **Requirement Being Tested:** The marker is securely attached to the end-effector and will not come loose during operation  
* **Assumptions:**  
  - The end-effector is securely attached to the robot’s head  
  - The marker has been attached to the end-effector as intended  
* **Procedure:**
1. Insert the marker into the marker holder and secure it  
1. Manually apply pressure to the marker to emulate drawing  
1. Check if the marker moves or slides whilst in the holder  
* **Pass Criteria:**
  - The marker does not move whilst being manually affected  
  - The marker stays within the holder  
* **Fail Criteria:**
  - The marker is loose and can be manipulated whilst in the holder  
  - The marker can be removed from the holder without excessive force  
* **Required Resources:**
  - UR3  
  - Marker (Sharpie)  
  - Custom end-effector  

***

</details>

<details>

<summary>Test 4:</summary>

**Test 4: End-Effector Dampening**  
* **Requirement Being Tested:** The end-effector can absorb small vibrations and overextensions from the robot's movements  
* **Assumptions:** The end-effector includes some sort of dampening element (foam pad, spring)  
* **Procedure:**
1. Attach the end-effector to the robot  
1. Secure a marker in the end-effector  
1. Manually move the marker to assess the damping applied  
1. Plan a trajectory that deliberately moves up and down over the paper with slight movements  
1. Observe how effective the dampening of the end-effector is  
* **Pass Criteria:**
  - There is damping present when manually moved  
  - There is a smooth line left on the paper when the planned trajectory is complete  
* **Fail Criteria:**
  - Inconsistent lines appear on the paper after the trajectory is done  
  - There is no vertical movement or dampening when manually moved by hand  
  - There is damage to the end-effector due to a lack of damping  
* **Required Resources:**
  - UR3  
  - Marker  

***

</details>

<details>

<summary>Test 5:</summary>

**Test 5: Different Drawing Utensils Compatibility**  
* **Requirement Being Tested:** The custom end-effector can support varying sizes of marks and drawing utensils, such as pencils or pens  
* **Assumptions:** The different drawing utensils are of similar length; they can vary in thickness but not drastically (up to 4 mm diameter difference)  
* **Procedure:**
1. Insert and secure a standard Sharpie marker into the end-effector  
1. Remove the marker and insert a different kind/brand of marker  
1. Remove the marker and insert and secure a pen  
* **Pass Criteria:**
  - All drawing utensils can securely fit within the end-effector  
  - All drawing utensils stay within the end-effector and do not fall out on their own  
* **Fail Criteria:**
  - Only the Sharpie can fit securely within the end-effector  
  - Other drawing utensils fall out of the end-effector without intervention  
* **Required Resources:**
  - UR3  
  - Multiple drawing utensils  

</details>

</details>


