# cub3d

<div align="center">
  <img src="https://img.shields.io/badge/Language-C-00599C?style=for-the-badge&logo=c&logoColor=white" alt="C" />
  <img src="https://img.shields.io/badge/Graphics-MiniLibX-FF6F00?style=for-the-badge" alt="MiniLibX" />
  <img src="https://img.shields.io/badge/School-42-000000?style=for-the-badge&logo=42&logoColor=white" alt="42 School" />
  <img src="https://img.shields.io/badge/Norminette-Passing-brightgreen?style=for-the-badge" alt="Norminette" />
</div>

<br />

**cub3d** is a 3D graphical game engine project from the **42 School** curriculum, inspired by the iconic 1992 game *Wolfenstein 3D*. Built in **C** using the **MiniLibX** library, it leverages **Raycasting** mathematics to render a dynamic, first-person 3D perspective inside a 2D grid-based maze.

---

## 🎯 Project Overview

The goal of `cub3d` is to explore raycasting principles, window management, event handling, and texture mapping without relying on modern 3D rendering APIs (like OpenGL or Vulkan). Given a `.cub` scene description file, the engine validates the map, parses wall textures and RGB floor/ceiling colors, and renders a smooth, interactive 3D world.

### ✨ Key Features

* **DDA Raycasting Engine:** Uses Digital Differential Analysis (DDA) to cast rays across the 2D map grid and calculate exact wall hit distances without fisheye distortion.
* **Directional Wall Texturing:** Renders distinct `.xpm` textures depending on the wall orientation (`NO`, `SO`, `WE`, `EA`).
* **Custom Scene Parsing (`.cub`):** Strict validation of map enclosure (flood-fill / boundary checks), player spawn orientation, texture file paths, and RGB color formatting.
* **Smooth Player Movement & Camera:** Supports simultaneous directional movement (`WASD`) and smooth horizontal camera rotation (`←` / `→`).
* **Bonus Features *(if implemented)*:** Wall collisions, interactive minimap, animated sprites, opening/closing doors, and mouse-controlled camera rotation.

---

## 🗺️ `.cub` Map Configuration Format

The program takes a single `.cub` file as an argument, defining textures, colors, and the enclosed map layout:

```text
NO ./textures/north_wall.xpm
SO ./textures/south_wall.xpm
WE ./textures/west_wall.xpm
EA ./textures/east_wall.xpm

F 220,100,0
C 225,30,0

111111111111
100000000001
10000N000001
100000000001
111111111111
```

* **`NO`, `SO`, `WE`, `EA`:** Paths to North, South, West, and East wall textures.
* **`F` & `C`:** Floor and Ceiling colors in `R,G,B` format ($0$ to $255$).
* **Map Characters:** `0` (empty space), `1` (wall), and `N`/`S`/`E`/`W` (player starting position and facing direction).

---

## 🛠️ Compilation & Usage

### 1. Prerequisites

Ensure the **MiniLibX** dependencies are installed on your system (for Linux/X11):

```bash
sudo apt-get update && sudo apt-get install -y gcc make xorg libxext-dev libbsd-dev
```

### 2. Build the Project

Clone the repository and compile using the `Makefile`:

```bash
git clone https://github.com/YOUR_USERNAME/cub3d.git
cd cub3d
make
```

*(If you implemented the bonus features, compile with `make bonus`)*

### 3. Run the Engine

Launch `cub3d` with a valid `.cub` map file:

```bash
./cub3D maps/subject_map.cub
```

---

## 🎮 Controls

| Key / Input | Action |
| :--- | :--- |
| **`W`** | Move forward |
| **`S`** | Move backward |
| **`A`** | Strafe left |
| **`D`** | Strafe right |
| **`←` (Left Arrow)** | Rotate camera left |
| **`→` (Right Arrow)** | Rotate camera right |
| **`Mouse` *(Bonus)*** | Rotate camera horizontally |
| **`E` / `Space` *(Bonus)*** | Open / Close doors |
| **`ESC`** / Window `✕` | Cleanly exit and free all allocated memory |

---

## 📂 Repository Structure

```text
cub3d/
├── Makefile
├── includes/
│   └── cub3d.h             # Structs, constants, and function prototypes
├── libft/                  # Custom C utility library & get_next_line
├── minilibx/               # 42 MiniLibX graphics library
├── maps/                   # Valid and invalid .cub test maps
├── textures/               # Wall and sprite .xpm texture assets
└── srcs/
    ├── main.c              # Entry point and MLX loop initialization
    ├── parsing/            # .cub file reading, texture/color & map validation
    ├── raycasting/         # DDA algorithm, wall projection, and texture mapping
    ├── movement/           # Keyboard/mouse hooks and collision detection
    └── utils/              # Memory cleanup and error handling
```

---

## 👤 Authors

* **GitHub:** [@blackcat018](https://github.com/blackcat018)
* **GitHub:** [@chaimaeZGH](https://github.com/chaimaeZGH)
* **42 Intra:** `moel-idr` **and** `czghoumi`

*Made with 🎮 at 42.*
