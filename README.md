
# Elastic Band Planner
TEST VERSION!    

A Python implementation of the original approach (Quinlan and Khatib, 1993, ICRA).  

<img src="figs/eband_moving_obstacle.gif" width="480" />

**Features**        
- Take global path as input and continuously update it by calling `instance.deform_eband()`.      
- Included animation with a dynamic obstacle.
- Approximated the C-space with a circular bubble (same $x$ and $y$ ranges, no ranges for $\theta$).

**TODO**        
- Implement 3D bubbles for the non-holonomic configuration $[x, \,, y\,, \theta]$. 
- Simulate robot's motion and perform navigation in a setup environment.

**Prerequisites**       
Python basic libraries: `numpy`, `matplotlib`, `pathlib`. 

**How to run**      
Just run the script `test_eband.py`:
```bash
python3 test_eband.py 
```