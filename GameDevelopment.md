# Game Development

## Introduction

### Purpose

### References

## Core game loop

```rust
    let fps = 30;
    let frame_duration = std::time::Duration::from_millis(1000 / fps);

    // GAME LOOP
    loop {
        let frame_start_time = now();
        // RENDER THE SCREEN
        // GET INPUTS (local and remote)
        // Update world
        // If finished show end screen
        // SLEEP to hit the right fram-rat
        frame_end_time = now();
        thread::sleep(frame_duration-(frame_end_time-frame_start_time));
    }
```

## Rendering

- Rendering in layers
  - map
  - static stuff?
  - moving stuff?
  - player
  - kills etc game info?

  ## Maze generation

  - buc15 - [Mazes for Programmers](https://pragprog.com/titles/jbmaze/mazes-for-programmers/)

  - Perfect mazes - where every cell can reach every other cell by exactly one path.
    - These mazes have no loops, or paths that intersect themselves; buc15,p5.
- braid maze - These are characterized by few (if any) dead ends, and passages forming loops, buc15,p5.
  - Chapter 9, Braiding and Weaving Your Mazes, on page 129
- Labyrinth - Some even use the word labyrinth to refer to a particular kind of maze, a single passage that never branches but winds in a convoluted path from start to finish, buc15,p5.
  - Technically called unicursal mazes, buc15,p5
- maze’s texture - Texture is a general term that refers to the style of the passages of a maze, such as how long they tend to be and which direction they tend to go,buc15,p10.
  - Your first impression of a maze is often strongly influenced by the maze’s texture, buc15,p10.
- run of cells - cells in a row that we just visited, buc15,p13.

Algorithms

- Binary tree
  - top and right row will be fully connectec
- Sidewinder - buc15, p12
  - top row will be fully connected.
  - south to north travel will by trivial, because there will always be a way up, buc15, p15