# MEngProjectElectronics

## Overview
Repo for the robotics electronics for my fourth year group project. The board controls the digits of the grasper for a robot designed to autonomously remove returned items from parcels, without damaging the packaging or contents. 

<p align="center">
  <img src="doc/MEng_PCB_Front.png" width="500"/>
  <br/>
  <em>Altium 3D view of PCB - Front</em>
</p>

<p align="center">
  <img src="doc/MEng_PCB_Back.png" width="500"/>
  <br/>
  <em>Altium 3D view of PCB - Back</em>
</p>

## Description
The "finger" PCB design uses the STM32G491 (see CubeMX pin assignments). The PCB itself uses a four-layer stackup with dedicated ground and power planes for better current distribution and cleaner return paths. Single-sided assembly and signal traces limited to the top and bottom layers allows for the use of basic reflow tools and easier modification to the boards if needed. All traces and passives are sized accordingly based on their estimated power dissipation, which is mandatory for the power rails and current sensing. Test points are also present as exposed pads for assembly validation. Power is delivered via an external 12 V line, which is stepped down to 5 V using a MCP16311T buck-converter IC. The 5 V line powers the CAN bus and is then brought to 3.3 V by an AP2127K LDO to power the on-board logic. This allows the board to operate on the same power source (8-24 V) as the robotic arm while providing a clean power rail efficiently (rather than settling the low efficiency of an LDO or the switching noise of a DC-DC converter). Additionally, the analogue voltage reference used by the microcontroller for current sensing features additional decoupling and filtering circuitry to suppress noise from motor transients on the 3.3 V line. The design includes a USB 2.0 interface and SWD for test and debugging. The final iteration comes to be 58 mm X 58 mm with M2 mounting holes on each corner. Seen on the left are connectors for the power rail, CAN bus and motor leads. J1-J4 from the bottom to right are the encoder connectors followed by a USB-C port for connectivity. 

<p align="center">
  <img src="doc/CubeMX_Pin_Assignment.png" width="500"/>
  <br/>
  <em>CubeMX pin and timer assignments</em>
</p>
