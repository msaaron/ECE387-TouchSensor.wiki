# Project Overview
For this project, I interfaced with a TTP223B capacitive touch sensor board. I use interrupts to detect when the module was tapped. While the pre-assembled board does much of the heavy lifting for us, we still need to be able to react quickly to inputs. There are many ways to go about setting up ISRs, and there are many confusing tutorials available online. I have gone the route I believe to be the clearest and most concise to achieve this with the AVR C library. In this project, when the board is tapped, the internal LED on the Arduino board illuminates. This code provides a starting point for many future projects involving the touch sensor.

<img src="https://raw.githubusercontent.com/msaaron/ECE387-TouchSensor/main/docs/TTP223B.jpg" height="300" alt="TTP223B">

## Components
* ATmega328P
* TTP223 Capacitive Touch Sensor Board

## Demo
[View the demo on YouTube](https://youtu.be/fGiyODrwqqg).

## Wiring
| Arduino (ATmega328P) | TTP223B            |
|----------------------|--------------------|
| `5V`                 | `5V`               |
| `GND`                | `GND`              |
| Pin 2 (PD2)          | `SIG`              |
| Pin 13 (PB5)         | N/A (internal LED) |

## File Structure
* `docs/` contains documentation and images
* `src/` contains source code for program

## Compilation
Run the provided `compile_script.py` in the `src` directory to compile the program and upload it to your board.