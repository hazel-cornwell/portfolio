---
layout: project
title: Bridge Design Project
description: Class Project for Statics and Mechanics of Solids
technologies:
  - MATLAB
  - Python
featured: false   # change to true to always show this project on your home page
image: /assets/images/warren truss.jpg
imagealt: A warren truss in the wild
---

As part of a class project, I have been asked to design a truss bridge which can support a given load approximation of foot traffic and meet certain span, height, and safety constraints. Furthermore, I have been given the freedom to choose the proper material and beam to meet the required specifications.

Scenario description:\
	• Design a foot bridge which spans 12m and has a height between 2 and 3m\
	• The bridge must support a uniformly distributed pedestrian load equivalent to a 30 kN total vertical load\
	• The loading must be transferred symmetrically to the two longitudinal trusses.\
	• Include the self-weight of the truss members in your final design verification.
  
Design Freedoms:\
	• Proposing a suitable truss configuration.\
	• Selecting appropriate material, cross-sectional geometry and dimensions of each member.\
	• Verifying that the structure meets the required factor of safety.\
	• Minimizing the total weight of the structure while satisfying all design requirements

As I approach this problem, I have separated the design choices I can make into three sections:\
	Design Choice 1: Truss Configuration\
	Design Choice 2: Material\
	Design Choice 3: Beam Cross-Section

**Design Choice 1 Analysis + Conclusions:**

Requirements:
	i. Rigid (for pedestrian traffic)
	i. Constructed from straight members connected by idealized pin joints.
	i. Symmetrical about the centerline of the bridge

Parameter table:
<img width="1303" height="387" alt="image" src="https://github.com/user-attachments/assets/f8f08519-dd27-4766-8937-1ddb2f3fc851" />

	
From these requirements, assume that each truss (one on each side of the bridge) supports 1/2 of the load. We will calculate the loads on one side of the bridge, and so design for a truss under 15kN total load.
Spread across a 12 m span, the distributed load is 1.25 kN/m.
	
Inspiration for this design is a Warren Truss for the following reasons:
	1. Material economy: One of the goals for this design is to be lightweight, and minimize the material used, which is one of the strengths of a Warren Truss. In my comparisons, this is one criteria where it surpasses other common designs, such as the Pratt Truss, which requires more material
	2. Efficient load distribution: The repeating triangle pattern effectively distributes both compression and tension forces across its members
		
But what should the Warren Truss look like?

<img width="413" height="379" alt="Truss Calculations" src="https://github.com/user-attachments/assets/755abf73-9ce4-4441-852a-8e5b03e344d2" />

It reasons that trusses with greater loads will need to have greater cross-sections, adding to the weight of the design. To balance a design with lighter loads and a design with fewer supports (in order to create the lightest possible final product), I choose truss 2, with 5 triangular sections, and a height of 3 meters, because it experiences the lowest maximum compressive force, and uses less material than the 7-triangle design.

Comparison of material needed for each design:

<img width="257" height="155" alt="Screenshot 2026-12-10 180023" src="https://github.com/user-attachments/assets/59622d59-2458-4eae-b869-40f898335783" />


**Design Choice 2 Analysis + Conclusions:**

Next comes deciding what material to make the bridge out of. I based this decision on two sources:
1. What is most commonly used in real structures
2. Material properties

Both of these choices led me to the conclusion that steel, specifically structural steel is an excellent candidate. Based on my research, it is easy to source, and has incredibly high ultimate and yield strengths (https://www.engineeringcivil.com/materials-used-in-bridge-construction.html). One downside is that it is also very dense, meaning that the overall design will be heavier than if another material were to be used. However, it is not as dense as some other options and, because of its strength, we will be able to choose a smaller cross-section to balance its density.

<img width="296" height="356" alt="material strengths" src="https://github.com/user-attachments/assets/15b4b70c-57f5-4dd0-a06c-ce8f3109fd9b" />


**Design Choice 3 Analysis + Conclusion:**

The cross-section which I have chosen for this design is a box-beam, HSS50x50x3. 

I began my decision by first looking through the cross-sections which were given in the textbook. Using the equation for stress below, I sought to find a cross-section which could bear the maximum load (6.667kN) while still remaining well under allowable stress. 

<img width="254" height="41" alt="Screenshot 2026-12-10 175202" src="https://github.com/user-attachments/assets/e0c28c31-8c2d-4b04-9685-c7147bef878b" />

I began by looking through I-beams, as they're the shape which we've worked with most throughout this class. However, researching bridge design showed me that, while I-beams can very effectively resist bending stress, axial stress is my main concern for this bridge, which led me to look at other designs. If given more time, I might return to the I-beam as an option for the bottom chord of the bridge, which might be most prone to bending. Through research of different cross-section options, I cam to the conclusion that a box-beam, which is often favored in bridges, could be a strong contender for this project (information found on https://civiltutorials.com/beam-cross-section-types/#google_vignette). I compared it to two cross-sections which I found in the textbook appendices.

<img width="574" height="689" alt="Screenshot 2026-12-09 at 12-30-10 Cornell Store Statics and Mechanics of Materials" src="https://github.com/user-attachments/assets/6d41066e-fa28-4554-8cd0-cc6084f761f4" />

<img width="621" height="685" alt="Screenshot 2026-12-10 at 17-35-37 Cornell Store Statics and Mechanics of Materials" src="https://github.com/user-attachments/assets/46cdad20-4800-4f51-af98-da1d083ff2c6" />

<img width="613" height="691" alt="Screenshot 2026-12-10 at 17-34-54 Cornell Store Statics and Mechanics of Materials" src="https://github.com/user-attachments/assets/87bf94ed-6985-40f2-a2bd-ead52f00d9d0" />

<img width="634" height="682" alt="Screenshot 2026-12-10 at 17-36-08 Cornell Store Statics and Mechanics of Materials" src="https://github.com/user-attachments/assets/a4ed35fb-8344-4f42-9bb2-f8f4d1a9a227" />

From this information, I found three strong candidates:
1. L76x76x6.4
2. C130x10.4
3. HSS50x50x3

To compare them, I performed an analysis of their yield strength and buckling load:

<img width="380" height="312" alt="Screenshot 2026-12-10 183143" src="https://github.com/user-attachments/assets/9c6611c4-c08f-43c7-85e5-fac1da112dff" />

All three had similar safety factors against yield. However, the box beam is much less dense than the other options, at 4.43 kg/m^2 as opposed to the 5.25 for the channel, or 7.3 for the L-equal. The box beam became the clear choice for cross-section, finalizing the last aspect of the bridge I sought to test!

Final Design Verification:

<img width="288" height="305" alt="verification" src="https://github.com/user-attachments/assets/5132c523-b19c-49f2-96c2-e71fde6e95bd" />

Reflection:
If given more time to explore this project, I would want to look into mixing beam cross-sections. Because the loading mode and value is different for different beams, I could further maximize the design (by minimizing cost/weight) through choosing the lightest possible cross-sections for each individual member.


