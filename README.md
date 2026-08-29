# City Scenery - OpenGL Project

This repository contains an interactive, animated 2D "City Scenery" built using OpenGL and C++ for the CSE422: Computer Graphics Lab at Daffodil International University[cite: 1]. It demonstrates the practical implementation of fundamental rendering algorithms and matrix transformations[cite: 1].

## Core Features
* A dynamic city landscape featuring a gradient sky, mountains, buildings, trees, and a reflective water body[cite: 1].
* Real-time user interaction to toggle environmental states and move objects[cite: 1].
* Layered scene rendering that combines solid geometry with alpha blending for realistic water tints and glowing lights[cite: 1].
* Continuous looped animations driven by OpenGL timer functions to simulate natural motion[cite: 1].

## Algorithms & Transformations
| Concept | Scene Application |
| :--- | :--- |
| **DDA Algorithm** | Used to render sun rays, building windows, and animated dashed lines for water flow[cite: 1]. |
| **Bresenham's Algorithm** | Applied for efficient, crisp outlines on buildings, road lines, and the car body[cite: 1]. |
| **Midpoint Circle Algorithm** | Utilized for drawing the sun, moon, street lamps, and car wheels, utilizing scan-line filling for solid bodies[cite: 1]. |
| **Translation** | Moves the user-controlled car along the horizontal axis[cite: 1]. |
| **Rotation** | Spins the car's wheels synchronously with the translation movement[cite: 1]. |
| **Scaling** | Creates a soft, continuous pulsating effect for the celestial bodies[cite: 1]. |
| **Shearing** | Applies a wind-driven swaying motion to the tree foliage[cite: 1]. |
| **Reflection** | Mirrors the entire city landscape upside down across the water surface[cite: 1]. |

## Controls
* **Right / Left Arrow Keys:** Move the car forward and backward across the screen.
* **D Key:** Switch to Day mode.
* **N Key:** Switch to Night mode.

## Development Tools
* **Language:** C++[cite: 1].
* **Graphics API:** OpenGL / FreeGLUT[cite: 1].
* **Environment:** Code::Blocks / Visual Studio[cite: 1].

## Project Team
| Name | Student ID |
| :--- | :--- |
| Pijus Saha (Team Leader) | 221-15-5809[cite: 1] |
| MD. Zulfikar Alam | 221-15-6003[cite: 1] |
| Arnob Dutta Pollob | 221-15-5972[cite: 1] |
| Sumaiya Akter | 221-15-5052[cite: 1] |
| Raduan Md. Fojle Rabbi | 221-15-5447[cite: 1] |

## Report Link : https://github.com/Pijus-Saha/Computer-Graphics_Projects_With_Glut/blob/main/CG_Project_Report.pdf
