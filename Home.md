# MARVL-ROV: Modular Adaptable Research Vehicle Loadout for the BlueROV2 Documentation 

This is the Wiki for the MARVL-ROV project, a project by Multi-Agent Robotics Vision and Learning (MARVL) Lab under Dr. Malika Meghjani, Singapore University of Technology and Design (SUTD). The goal of this project is to make an open source design for an upgraded BlueROV2 underwater robot with AI edge computing capabilities using the NVIDIA Jetson Orin NX computer and available Blue Robotics components.

This Wiki is a living document which will be updated from time to time.

[[/images/Slide13.PNG|MARVL-ROV]]

## Paper Info

The paper associated with this project is currently being submitted to OCEANS 2025 Brest. If you use our work or benefit from it please consider citing us. Additionally, please see the Licensing section below.

- Prasetyo, M. B., Hoo, J. J., Tan, Y. X., & Meghjani, M. (2025). MARVL-ROV: Modular Adaptable Research Vehicle Loadout for the BlueROV2. OCEANS.

```tex
@inproceedings{marvlrov2025,
  title={MARVL-ROV: Modular Adaptable Research Vehicle Loadout for the BlueROV2},
  author={Prasetyo, Marcel Bartholomeus and Hoo, Jun Jie and Tan, Yu Xiang and Meghjani, Malika},
  year={2025},
  organization={OCEANS}
}
```

## Licensing

The source code is released under the GPL3 license, while this documentation is released under the CC BY-SA 4.0 license. Please see [License](License) for complete information.

## Basic Info 

### MARVL-ROV Capabilities & Limitations 

#### (Capabilities) 

- Perception with 2 Cameras 
  - Blue Robotics Low-Light USB Camera 
  - Intel RealSense Depth Camera D435i (Stereo) 
    - Depth sensor & IMU readings 
- Tethered Control, controlled by a joystick controller 
- Tetherless Control; Waypoint Navigation 

#### (Known Limitations) 

- Activation of autonomous control is based on elapsed time during the control loop 

## Instructions

* Assembly
  * Fabrication
    * 3D Printed Parts
      * [Thruster Guards](https://github.com/marcelprasetyo/MARVL-ROV/wiki/Thruster-Guards)
    * [Laser cut parts](https://github.com/marcelprasetyo/MARVL-ROV/wiki/Laser-cut-parts)
  * [Power System Assembly](https://github.com/marcelprasetyo/MARVL-ROV/wiki/Power-System-Assembly)
  * [Networking Assembly & Tether](https://github.com/marcelprasetyo/MARVL-ROV/wiki/Networking-Assembly-&-Tether)
  * [Sensor Assembly](https://github.com/marcelprasetyo/MARVL-ROV/wiki/Sensor-Assembly)
  * [Computing System Assembly](https://github.com/marcelprasetyo/MARVL-ROV/wiki/Computing-System-Assembly)
  * [Enclosure Assembly Vision Module](https://github.com/marcelprasetyo/MARVL-ROV/wiki/Enclosure-Assembly-Vision-Module)
  * [Final Assembly BlueROV2 Heavy & Payload Skid](https://github.com/marcelprasetyo/MARVL-ROV/wiki/Final-Assembly-BlueROV2-Heavy-&-Payload-Skid)

* [Operation Manual](https://github.com/marcelprasetyo/MARVL-ROV/wiki/Operation-Manual)

* [Appendix](https://github.com/marcelprasetyo/MARVL-ROV/wiki/Appendix)

## Acknowledgement

This project is supported by A*STAR under its RIE2020 Advanced Manufacturing and Engineering (AME) Industry Alignment Fund (Grant No. A20H8a0241), the Ministry of Education, Singapore, under its SUTD Kickstarter Initiative (Proposal number: SKI 2021 05 07) and Google South & Southeast Asia Research Awards (2024).

Additionally, we are thankful for the [LoCO-AUV project](https://github.com/LoCO-AUV/loco_config/wiki) for inspiring this project.
