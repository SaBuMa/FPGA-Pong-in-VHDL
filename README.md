# FPGA Pong in VHDL

![VHDL](https://img.shields.io/badge/VHDL-6E4C9F)
![Quartus II](https://img.shields.io/badge/Quartus%20II-13.1-0071C5?logo=intel&logoColor=white)
![ModelSim](https://img.shields.io/badge/ModelSim-simulation-2E7D32)
![Board](https://img.shields.io/badge/Board-DE0%20(Cyclone%20III)-0071C5)

Pong for two players, made entirely of hardware on an FPGA. **There is no processor and no software:** the circuits read the controllers, move the ball, keep the score and calculate every pixel of the VGA picture.

<p align="center">
  <img src="images/board.jpg" alt="DE0 board with four wooden controllers" width="620"/>
</p>
<p align="center"><b><a href="https://www.youtube.com/watch?v=QU5xgUfo6AI">▶ Watch it on YouTube</a></b> (in Spanish)</p>

## The Game

Two players move their paddles up and down to return the ball, which bounces on the walls. The part of the paddle that touches the ball decides its direction: up, straight or down.

| Green field | Black field |
|:---:|:---:|
| <img src="images/screen-green.jpg" alt="The game with a green field" width="410"/> | <img src="images/screen-black.jpg" alt="The game with a black field" width="410"/> |

Pong was released by Atari in 1972. An earlier tennis game, *Tennis for Two*, was shown in 1958 on an oscilloscope.

## The Hardware

| Part | Used for |
|---|---|
| [Terasic DE0](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=183&No=364&PartNo=1#contents) board, with a Cyclone III FPGA (discontinued) | The whole game |
| VGA monitor, 640 × 480 | The picture |
| Four [DFRobot push buttons](https://www.dfrobot.com/product-73.html) on wooden cases | Up and down for each player |
| Two of the board's 7-segment displays | The score |

| The board | A button | A controller |
|:---:|:---:|:---:|
| <img src="images/de0.png" alt="Terasic DE0 board" width="270"/> | <img src="images/button.jpg" alt="DFRobot push button" width="270"/> | <img src="images/controller.jpg" alt="Button mounted on a wooden case" width="270"/> |

## How It Works

<p align="center">
  <img src="images/block-diagram.png" alt="Block diagram of the game"/>
</p>
<p align="center"><i>Block diagram from the design stage. In the final code, the control is distributed among the modules. <a href="docs/block-diagram-original-spanish.pdf">Original in Spanish (PDF)</a></i></p>

The code goes from basic circuits to more complex ones. This is a good order to read it:

| | Files in [`vhdl`](vhdl) | What they do |
|:---:|---|---|
| 1 | [`sspuntaje`](vhdl/sspuntaje.vhd) | Decoder for the 7-segment displays |
| 2 | [`mydff_P1`](vhdl/mydff_P1.vhd), [`mydff_P2`](vhdl/mydff_P2.vhd) | Registers with the position of each paddle |
| 3 | [`puntajeP1`](vhdl/puntajeP1.vhd), [`puntajeP2`](vhdl/puntajeP2.vhd) | Score counters |
| 4 | [`timerDebounce`](vhdl/timerDebounce.vhd), [`timerTres`](vhdl/timerTres.vhd) and their `J2` copies | Timers to debounce the buttons |
| 5 | [`H_counter`](vhdl/H_counter.vhd), [`V_counter`](vhdl/V_counter.vhd) | VGA timing |
| 6 | [`PixelX_counter`](vhdl/PixelX_counter.vhd), [`PixelY_counter`](vhdl/PixelY_counter.vhd), [`Vel_counter`](vhdl/Vel_counter.vhd) | Position and speed of the ball |
| 7 | [`posicion_J1`](vhdl/posicion_J1.vhd), [`posicion_J2`](vhdl/posicion_J2.vhd) | Movement and limits of the paddles |
| 8 | [`paleta_J1_ctrl`](vhdl/paleta_J1_ctrl.vhd), [`paleta_J1_ctrl_down`](vhdl/paleta_J1_ctrl_down.vhd), [`paleta_J2_ctrl`](vhdl/paleta_J2_ctrl.vhd), [`paleta_J2_ctrl_down`](vhdl/paleta_J2_ctrl_down.vhd) | State machine of each button |
| 9 | [`vga_ctrl`](vhdl/vga_ctrl.vhd) | Decides what is drawn at each pixel |
| 10 | [`bolita_ctrl`](vhdl/bolita_ctrl.vhd) | State machine of the ball: movement, bounces and goals |
| 11 | [`vga`](vhdl/vga.vhd) | Top level: connects everything |

[`pll25`](vhdl/pll25.vhd) is the clock generator created by Quartus (25 MHz for the VGA), and [`vga_tb`](vhdl/vga_tb.vhd) is the simulation testbench.

<details>
<summary><b>The Spanish names in the code</b></summary>

| In the code | Meaning |
|---|---|
| `bolita` | Ball |
| `paleta` | Paddle |
| `puntaje` | Score |
| `posicion` | Position |
| `Vel` (velocidad) | Speed |
| `J1`, `J2` (jugador) | Player 1, player 2 |
| `ejuego` | Game enable (start) |
| `estado_actual`, `siguiente_estado` | Current state, next state |

</details>

### The state machine of the ball

Each direction is a state. The ball waits in `s1` between steps, and its position decides the next state.

| State | Action |
|:---:|---|
| `s0` | Center the ball and wait for the start |
| `s1` | Wait for the next step, then check paddles, walls and goals |
| `s2`, `s4` | Move left, move right |
| `s3`, `s5` | Move right and up, right and down |
| `s6`, `s7` | Move left and up, left and down |
| `s8` | Point |
| `s9`, `s10` | Hit on the paddle of player 1, of player 2 |

## Open the Project

1. Open [`vhdl/vga.qpf`](vhdl/vga.qpf) with **Quartus II 13.1**, the last version for Cyclone III. The pins are already assigned.
2. Correct the first known issue below, and run **Processing → Start Compilation**.
3. Load the `.sof` file with the **Programmer**.

| Control | On the board |
|---|---|
| Reset | SW0 |
| Start | SW9 |
| Buttons | Expansion headers: PIN_AB16 and PIN_AA16 (player 1), PIN_AA20 and PIN_AB20 (player 2) |

## Known Issues

- **Compilation:** in the uploaded `bolita_ctrl.vhd`, the port `V_on` is commented out but still used. Removing the two dashes at the start of its line should solve it.
- **Speed:** the ball doesn't get steadily faster, because `Vel_counter` waits for an exact value and can jump over it. Only the hits of player 1 count.
- **Corners:** if player 2 misses a ball that arrives exactly at a corner, the ball leaves the screen and no point is given.
- **Score:** player 1 wins with 9 points and player 2 with 10, and the score returns to zero at once.

## Authors

**Andrea Gutiérrez** and **Santiago Burgos**, 2021. FPGA Design course, Pontificia Universidad Javeriana.

[![GitHub](https://img.shields.io/badge/GitHub-SaBuMa-181717?logo=github)](https://github.com/SaBuMa)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-santiagoburgosm-0A66C2?logo=linkedin)](https://www.linkedin.com/in/santiagoburgosm)
