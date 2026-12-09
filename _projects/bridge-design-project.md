---
layout: project
title: Bridge Design Project
description: Class Project for Statics and Mechanics of Solids
technologies:
  - MATLAB
  - Python
featured: false   # change to true to always show this project on your home page
image: /assets/images/function-graph.png
imagealt: Line plot titled "Analysis of Standard Functions" showing sin(x), cos(x) and 0.1*tan(x) for x from 0 to 10
---

> 📄 **Example page.** Replace all of it with your own project. The Latin text below is
> filler, here to show what a finished page looks like.

As part of a class project, I have been asked to design a truss bridge which can support a given load approximation of foot traffic and meet certain span, height, and safety constraints. Furthermore, I have been given the freedom to choose the proper material and beam to meet the required specifications.

This is how I solved the problem:

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(0, 10, 500)
plt.plot(x, np.sin(x), label="sin(x)")
plt.plot(x, np.cos(x), label="cos(x)")
plt.legend()
```

More post text here.


