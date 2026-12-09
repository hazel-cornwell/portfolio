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

Design Choice 1 Analysis + Conclusions:

	1) Configuration
		a. Design set-up, decisions, and assumptions
		b. Requirements:
			i. Rigid
			i. Constructed from straight members connected by idealized pin joints.
			i. Symmetrical about the centerline of the bridge

Parameter table:
<img width="1372" height="976" alt="image" src="https://github.com/user-attachments/assets/d16c478b-bc35-49e3-8c79-0fa143b2a5c2" />
	
From these requirements, assume that each truss (one on each side of the bridge) supports 1/2 of the load. 
We will calculate the loads on one side of the bridge, and so design for a truss under 15kN total load.
Spread across a 12 m span, the distributed load is 1.25 kN/m.
	
Inspiration for this design is a Warren Truss for the following reasons:
	1. Material economy: One of the goals for this design is to be lightweight, and minimize the material used, which is one of the strengths of a Warren Truss. In my comparisons, this is one criteria where it surpasses other common designs, such as the Pratt Truss, which requires more material
	2. Efficient load distribution: The repeating triangle pattern effectively distributes both compression and tension forces across its members
		
But what should the Warren Truss look like?

<img width="413" height="379" alt="Truss Calculations" src="https://github.com/user-attachments/assets/755abf73-9ce4-4441-852a-8e5b03e344d2" />

It reasons that trusses with greater loads will need to have greater cross-sections, adding to the weight of the design. To balance a design with lighter loads and a design with fewer supports (in order to create the lightest possible final product), I choose truss 2, with 5 triangular sections, and a height of 3 meters, because it experiences the lowest maximum compressive force, and uses less material than the 7-triangle design.

Design Choice 2 Analysis + Conclusions:

Next comes deciding what material to make the bridge out of. I based this decision on two sources:
1. What is most commonly used in real structures
2. Material properties

Both of these choices led me to the conclusion that steel, specifically cold-rolled steel is an excellent candidate. Based on my research, it is easy to source, and has incredibly high ultimate and yield strengths. One downside is that it is also very dense, however, it is not as dense as some other options and, because of its strength, we will be able to choose a smaller cross-section to balance its density.

<img width="296" height="356" alt="material strengths" src="https://github.com/user-attachments/assets/15b4b70c-57f5-4dd0-a06c-ce8f3109fd9b" />

resource 1: https://www.engineeringcivil.com/materials-used-in-bridge-construction.html

Design Choice 3 Analysis + Conclusion:

The cross-section which I have chosen for this design is W310 x 39. 

I began my decision by 

<img width="574" height="689" alt="Screenshot 2026-12-09 at 12-30-10 Cornell Store Statics and Mechanics of Materials" src="https://github.com/user-attachments/assets/6d41066e-fa28-4554-8cd0-cc6084f761f4" />


Reflection:
If given more time to explore this project, I would want to look into mixing beam cross-sections. Because the loading mode and value is different for different beams, I could further maximize the design (by minimizing cost/weight) through choosing the lightest possible cross-sections for each individual member.


