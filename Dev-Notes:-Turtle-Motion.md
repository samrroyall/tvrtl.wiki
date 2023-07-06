1. The turtle's movement will be modeled by a chaotic dynamic system that incorporates brownian motion.
1. There will be a function that takes in the input of the coordinates of the snakes and cabbages.
1. This function will then create a dynamical system to describe how the turtle moves
1. At each iteration $t$, a random variable $z_x(t)$ and $z_y(t)$ will be added to the coordinates of the turtle, adding a brownian element
1. The motion function should also exhibit behavior where it repels from the origin
1. After the grid of turtle positions has been created, we will pass that as input to a b-spline function that will create a continuous b-spline of the turtles movement.
1. This animated spline will be displayed to the players of the game. 

1. Motion Equations assuming no cabbages or snakes; $\alpha, \beta, \rho, \tau$ being initialized randomly from $\mathcal{N}(0,1)$:

$$
\begin{cases}
x(0) = 0 \\
y(0) = 0 \\
\dot{x} = \alpha x + \rho\\
\dot{y} = \beta y + \tau
\end{cases}
$$

At each time interval $t_n$, $\dot{x}$ and $\dot{y}$ are calculated and multiplied by some small $\Delta$. Brownian variables $a , b$ are generated from $\mathcal{N}(0,0.1)$. 

We then update as such:

$$
\begin{cases}
x(t_{n+1})=x(t_n)+\Delta \dot{x}(t_n)\\
y(t_{n+1})=y(t_n)+\Delta \dot{y}(t_n)
\end{cases}
$$

Programatically this will look like:
```python
import numpy as np
from np import random

# initialize variables
time = arrange(0,100,1)
x = []
y = []
x[0] = 0
y[0] = 0
delta = 0.1
alpha, beta, rho, tau = np.random.normal(0,1,4)

# increment with time
for (t in time):
    a, b = np.random.normal(0,0.1,2)
    x[n+1] = x[n] + delta * (alpha * x[n] + rho) + a
    y[n+1] = y[n] + delta * (beta * x[n] + tau) + b
```