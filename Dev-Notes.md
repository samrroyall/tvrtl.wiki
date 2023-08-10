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

#### Normalization
The above process outputs a set of coordinates $\{ (x_1,y_1), \dots, (x_{100},y_{100}) \}$. Ideally we would want to guarantee that the turtle's path touches the polygon. The easiest way to do this is by normalizing by a factor that assures that the max distance from the origin the turtle travels will touch or traverse the edge of the polygon. 

Let $r$ be the radius of the circle inscribing the polygon. Clearly if $||(x_i,y_i)|| = r$ for some point $(x_i,y_i)$ then we have at least touched the polygon perimeter. 

To guarantee this, after the points are generated, we can find the point $(x_k,y_k)$ such that $||(x_k,y_k)|| = \max_{i \in (1,100)}||(x_i,y_i)||$ (if there are multiple points, we can choose the first). Then, if we denote $||(x_k,y_k)|| = n$, then we can multiple every $(x_i,y_i)$ pairwise by a scaling factor of $\frac{r}{n}$.

It is easy to show that $\max_{i \in (1,100)}||(x_i',y_i')|| = r$, where $(x_i',y_i')$ denote the scaled coordinates of $(x_i,y_i)$.

# Guides

## React Native

### Setup

Follow the instructions [here](https://reactnative.dev/docs/next/environment-setup). If you have issues regarding Ruby on Mac, see the **Debugging > Mac/Ruby Issues** section below.

## GitHub

### Issues & Pull Requests

When a new change needs to be made to the repository, an Issue should be created. When creating an issue...
1. Add a title and description
2. Set the Assignee(s)
3. Choose label(s)
    a. feature - a feature to be added
    b. bug - a bug to be be fixed
    c. style - style enhancements to be made
    d. refactor - code to be refactored
    e. documentation - documentation to be added or changed
    f. question - a general question
4. Add the Issue to a milestone

After the issue is created, and once it is time to address the issue in the code, create a branch from the issue in the **Development** section of the issue. Ensure that you click *Change branch source* and set it to the `development` branch. If your issue is going to be addressed in an already existing branch, simply link the issue to that branch in the **Development** section of the issue.

Once an issue is created, create a Trello card with the same title as the issue. Once this is done, go to the card page and under the **Power-Ups** section, use **GitHub > Attach Issue...** to attach your issue.

When making commits that address a certain issue, format the commit message like `#<ISSUE_NUMBER> :: <MESSAGE>`. For example, a commit that fixes the bug mentioned in Issue #4 should read, `#4 :: Fixes some bug`. (Note: all commits must be signed. See the **Debugging > Setup > Git Commit Signing Issues** section below if you have any issues.)

Once all commits have been made, create a pull request from your issue branch into `development`. Someone in the repository will need to approve your pull request before it can be merged. All comments must be address prior to merging as well, and prior approvals will be removed automatically when subsequent commits are made addressing comments.

Once this is done, use **GitHub > Attach Pull Request...** in the **Power-Ups** section of your Trello card to attach your pull request.

# Debugging

### Git Commit Signing Issues

To configure your Git client to sign commits by default for a local repository, in Git versions 2.0.0 and above, run `git config commit.gpgsign true`. To sign all commits by default in any local repository on your computer, run `git config --global commit.gpgsign true`.

To store your GPG key passphrase so you don't have to enter it every time you sign a commit, we recommend using the following tools:
- For Mac users, the [GPG Suite](https://gpgtools.org/) allows you to store your GPG key passphrase in the Mac OS Keychain.
- For Windows users, the [Gpg4win](https://www.gpg4win.org/) integrates with other Windows tools.

To tell Git about your GPG key, use the `gpg --list-secret-keys --keyid-format=long` command, and then from the list of keys, copy the long form version of the GPG key ID you would like to use. In the following, case we would use `3AA5C34371567BD2`.

```bash
$ gpg --list-secret-keys --keyid-format=long
/Users/hubot/.gnupg/secring.gpg
------------------------------------
sec   4096R/3AA5C34371567BD2 2016-03-10 [expires: 2017-03-10]
uid                          Hubot <hubot@example.com>
ssb   4096R/4BB6D45482678BE3 2016-03-10

```

Once you have the GPG key ID, run `git config --global user.signingkey <GPG_KEY_ID>`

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