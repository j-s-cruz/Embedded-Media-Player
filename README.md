# Embedded Media Center (ARM Cortex-M3)

A media center written in **C** for the **Keil MCB1700** board (NXP LPC1768, ARM Cortex-M3). You control it with the joystick, and it has three features:
- a **photo gallery**
- a **USB audio player** with volume set by the potentiometer
- a **Sokoban puzzle game** I designed and built from scratch

📄 [Read the full report (PDF)](COE_718_Final_Project.pdf)

<p align="center">
  <img src="images/main-menu.jpg" alt="MCB1700 board showing the Media Center main menu on its LCD" height="360">
  &nbsp;
  <img src="images/sokoban-level1.jpg" alt="Sokoban level 1 drawn on the board's 320x240 LCD" height="360">
  <br>
  <em>Main menu on the MCB1700 board (left) and Sokoban level 1 (right)</em>
</p>

## Features

**Main menu**
- Move between the three features with the joystick (the current option is highlighted) and press SELECT to open one.
- A different LED lights up for each feature that's running.

**Photo gallery**
- Flip through 120×120 bitmap images with the joystick. The game reuses these images to save memory.

**USB audio player**
- The board shows up on a Windows PC as a USB speaker and plays audio from it.
- Turn the potentiometer to change the volume. The board reads it through the ADC.
- Built on Keil's USBAudio example, which uses DMA for the audio stream.

**Sokoban game**
- Two levels on a 12×16 grid of 20×20 tiles that fills the 320×240 LCD.
- Levels are stored as 2D arrays in `game.h`, so a new level is just a new array.
- The game blocks four types of illegal move: pushing into a rock, pushing two boulders, pushing into a filled hole, and walking into a hole. Each one shows an on-screen message and lights its own LED (LEDs 3–6).
- Has a start screen, a level-up screen and a win screen, and SELECT resets the board if you get stuck.

## How the game works

| Function | What it does |
|----------|--------------|
| `initBoard()` | Copies the current level's array from `game.h` into the board and places the player |
| `movePlayer(dx, dy)` | Checks the target tile and the tile behind it, then moves the player, pushes a boulder or rejects the move |
| `printBoard()` | Draws each tile on the LCD as a 20×20 bitmap |
| `checkWin()` | Scans the board for empty holes; when none are left, the level is complete |

## Tech stack

C · ARM Cortex-M3 (NXP LPC1768) · Keil µVision · MCB1700 peripherals: GLCD over SPI, joystick, LEDs, ADC/potentiometer, USB audio class

## Project structure

| File | Purpose |
|------|---------|
| `usbdmain.c` | Entry point and main menu |
| `photos.c` | Photo gallery |
| `MP3.c` | USB audio player screen and controls |
| `game.c`, `game.h` | Sokoban logic and level layouts |
| `charizard.c`, `greninja.c`, … | Bitmap images for the gallery and game tiles |
| `usbaudio.uvprojx` | Keil µVision project file |

## Build and run

1. Open `usbaudio.uvprojx` in Keil µVision.
2. Build the project and flash it to an MCB1700 board.
3. For audio, connect the board's USB port to a Windows PC. It shows up as a speaker.

---
Built by Stanley Cruz as the final project for COE 718 (Embedded Systems Design) at Toronto Metropolitan University.
