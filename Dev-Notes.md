# Design

## High-Level

### Overall Game Flow

- Game will have two phases, the "buy" phase and simulation phase
- During the buy phase, players will be able to buy snake(s) and cabbage(s).
- A snake repels the turtle for a period of time, a cabbage attracts the turtle; both's effectiveness is proportional to the proximity of the turtle
- During the buy phase a player has no other information than what they have bought and placed, and the starting position of the turtle
- After the buy phase, the locations of the other players' snakes and cabbages are revealed.
- The game phase will then commence, where the turtle randomly meanders, influenced by the cabbages and snakes placed in the grid.
- The game ends when the turtle crosses a side of the polygonal arena, and the player on that side has to pay the rest of the room their ante.

## Technical
 
### Turtle Motion

- The turtle's movement will be modeled by a chaotic dynamic system that incorporates brownian motion.
- There will be a function that takes in the input of the coordinates of the snakes and cabbages.
- This function will then create a dynamical system to describe how the turtle moves
- At each iteration $t$, a random variable $z_x(t)$ and $z_y(t)$ will be added to the coordinates of the turtle, adding a brownian element
- The motion function should also exhibit behavior where it repels from the origin
- After the grid of turtle positions has been created, we will pass that as input to a b-spline function that will create a continuous b-spline of the turtles movement.
- This animated spline will be displayed to the players of the game. 
- Motion Equations assuming no cabbages or snakes; $\alpha, \beta, \rho, \tau$ being initialized randomly from $\mathcal{N}(0,1)$:

$$
\begin{cases}
x(0) = 0 \\
y(0) = 0 \\
\dot{x} = \alpha x + \rho\\
\dot{y} = \beta y + \tau
\end{cases}
$$

- At each time interval $t_n$, $\dot{x}$ and $\dot{y}$ are calculated and multiplied by some small $\Delta$. Brownian variables $a , b$ are generated from $\mathcal{N}(0,0.1)$.
- We then update as such:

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

# Debugging

## Setup

### Mac/Ruby Issues

When attempting to run the React Native app locally on a Mac, you may encounter a message like `Your Ruby version is a.b.c, but your Gemfile specified d.e.f`. If this is the case, follow the steps below.

```bash
brew update
brew install ruby-build
brew install rbenv

rbenv install d.e.f
rbenv global d.e.f
```

Next, run `echo $SHELL`. If the response is `/bin/zsh`, use the path `~/.zshrc` for `RC_PATH` below. If the response is `/bin/bash`, use the path `~/.bashrc` for `<RC_PATH>` below.

```bash
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> RC_PATH
echo 'eval "$(rbenv init -)"' >> RC_PATH
source RC_PATH
```