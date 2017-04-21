# Idea

The OpenCLGA model is designed to be distributed. Considering the computing performance among CPU/GPU devices vary inevitably, furthermore, the best result of each generation from different devices differ a lot.
It's possible to collect the top N x M(worker devices) chromosomes from all workers, sort them, and pick best N chromosomes from these elites and then update them back to all workers for the next iteration. By doing so, we're able to speed up the convergence process among all workers.

# Simple Diagram
<img src="https://docs.google.com/drawings/d/1n3reeooxUy2JKH0ZrcKLw4NzaHF4MwHw0-n-zJQG_Yw/pub?w=550&amp;h=148">

# Dive into the code
...