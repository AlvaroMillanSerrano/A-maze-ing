*This project has been created as part of the 42 curriculum by amillan-, vslyunko*

# A-MAZE-ING

---

## Description

A-maze-ing is a maze generation project that creates random mazes based on user-defined parameters or a specific seed.

### Algorithm chosen
The algorithm chosen was backtracking, due to the fact that it ensures  each maze is solvable while maintaining randomness and variability in every call of the function.

### Reusable
The backtrack\.py can be recycled, due to the fact that contains a class with the methods to generate and show functional mazes 

### Team and Roles
Both of us worked on different objetives and distributed all the tasks properly, For example amillan created the bactracking algorithm and vslyunko coded all the parsing

We didn't have a real planning, we distributed tasks and developed them over time.

there are some parts of the code that have repetition which could share a function and make the code cleaner. For the rest is fine, the code works fine and the backtracking works well.

---

## Instructions

### Setup & Usage

This project uses a virtual environment to keep dependencies isolated. (Optional)

### Create and activate the environment

You can generate and use venv, which is a safe and controlled enviroment, in order to keep 
your computer free of Python libraries.

```bash
python3 -m venv maze_env
source maze_env/bin/activate
```
Check is it's activated:
```bash
which python
```

### config file structure
This is the structure of the config:
&nbsp;&nbsp;WIDTH=int
&nbsp;&nbsp;HEIGHT=int
&nbsp;&nbsp;ENTRY=int,int
&nbsp;&nbsp;EXIT=int,int
&nbsp;&nbsp;OUTPUT_FILE=str.txt
&nbsp;&nbsp;PERFECT=Boolean
&nbsp;&nbsp;SEED=int
Example:
&nbsp;&nbsp;WIDTH=20
&nbsp;&nbsp;HEIGHT=15
&nbsp;&nbsp;ENTRY=0,0
&nbsp;&nbsp;EXIT=19,14
&nbsp;&nbsp;OUTPUT_FILE=output_maze.txt
&nbsp;&nbsp;PERFECT=False
&nbsp;&nbsp;SEED=42

### Useful Makefile commands
Installs the project dependencies
```bash
make install
```
Runs the project with debugger
```bash
make debug
```
Removes cache files
```bash
make clean
```
Runs flake8 + mypy with flags
```bash
make lint
```
Runs lints in strict mode
```bash
make lint-strict
```
Runs the project with config.txt
```bash
make run
```
Can be used as an alternative to make run if the user wants to choose the file's name
```bash
python3 a_maze_ing.py {file name}
```

### Generator usage

You can use the maze generator directly from Python:

```python
from backtrack import Generator

maze_info = {
	"WIDTH": 10,
	"HEIGHT": 8,
	"ENTRY": (0, 0),
	"EXIT": (9, 7),
	"OUTPUT_FILE": "output_maze.txt",
	"PERFECT": True,
	"SEED": 42,
}

maze = Generator(maze_info)
maze.generate_maze(maze_info["SEED"])
maze.path_exit()
```

To use custom parameters, change the configuration values before creating the generator. For example, you can set a different size or seed:

```python
maze_info["WIDTH"] = 20
maze_info["HEIGHT"] = 15
maze_info["SEED"] = 1234
```

After generation, the maze structure is available in `maze.cells`, and the solution path is available in `maze.path`. You can also render the maze with `maze.render_ascii(show_path=True, maze_color=False)` or `maze.render_ansi(show_path=True, maze_color=False)`. The output file is created with `create_file(maze)`.

---

## Resources

We used pages and forums such as W3Schools, GeeksforGeeks, the python documentation
in order to understand functions that helped us to process data through the project

AI was used to understand concepts such as backtracking, with the aim or replicating
its behaviour

In addition, some peers helped us to start and fix some problems from the project.
Thank you so much.
