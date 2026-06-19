# Automated Production Line

This repository contains the control code, test sketches, electrical schematic, and system photos for the Automated Production Line project.

This project was reorganized from the original `DesignOne` course repository and expanded with additional files for the electrical wiring design and real system images.

## Repository Structure

- `ESP32_Master/` - main controller sketch
- `ESP32_MasterRTOS/` - RTOS-based master controller sketch
- `ESP32_Slave/` - secondary controller sketch
- `ESP32_SlaveRTOS/` - RTOS-based secondary controller sketch
- `Testing/` - hardware and subsystem test sketches
- `docs/` - final project documentation
- `assets/electrical/` - electrical wiring schematic
- `assets/images/` - project photos

## Added Project Assets

- Final documentation: `docs/automated-production-line-documentation.pdf`
- Electrical schematic: `assets/electrical/automated-production-line-electrical-wiring.fzz`
- System photos:
  - `assets/images/system-front-view.jpeg`
  - `assets/images/system-gantry-view.jpeg`
  - `assets/images/system-side-view.jpeg`
  - `assets/images/system-top-view-1.jpeg`
  - `assets/images/system-top-view-2.jpeg`

## Hardware Overview

- 2x ESP32 microcontrollers
- 2x stepper motors for X and Y motion
- 1x DC motor for Z-axis motion with encoder
- 1x pneumatic cylinder with relay control
- IR, laser, and limit sensors
- vacuum pump and relay-controlled outputs
- I2C LCD display

## Project Photos

![Front view](assets/images/system-front-view.jpeg)

![Gantry view](assets/images/system-gantry-view.jpeg)

![Side view](assets/images/system-side-view.jpeg)

## Notes

- The original downloaded repository content is preserved in this project folder.
- The previous README was kept as `README.original.md` for reference.
