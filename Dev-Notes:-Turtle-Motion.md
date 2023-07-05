1. The turtle's movement will be modeled by a chaotic dynamic system that incorporates brownian motion.
1. There will be a function that takes in the input of the coordinates of the snakes and cabbages.
1. This function will then create a dynamical system to describe how the turtle moves
1. At each iteration $t$, a random variable $z_x(t)$ and $z_y(t)$ will be added to the coordinates of the turtle, adding a brownian element
1. The motion function should also exhibit behavior where it repels from the origin
1. After the grid of turtle positions has been created, we will pass that as input to a b-spline function that will create a continuous b-spline of the turtles movement.
1. This animated spline will be displayed to the players of the game. 