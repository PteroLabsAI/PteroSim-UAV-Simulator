<h1 align="center">
  PteroSim
</h1>

<p align="center">
  <b>UAV Simulation platform</b><br>
  <sub>PX4, ArduPilot & Betaflight SITL · Programmable API · Multi-vehicle support</sub>
</p>

<p align="center">
  <a href="https://github.com/PteroLabsAI/PteroSim-UAV-Simulator/releases">
    <img src="https://img.shields.io/github/v/release/PteroLabsAI/PteroSim-UAV-Simulator?style=for-the-badge&color=blue" alt="Release">
  </a>
  <a href="https://pterosimdocs.readthedocs.io/en/latest/">
    <img src="https://img.shields.io/badge/Docs-Read%20the%20Docs-8CA1AF?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Documentation">
  </a>
  <a href="#license">
    <img src="https://img.shields.io/badge/license-Proprietary-orange?style=for-the-badge" alt="License">
  </a>
  <a href="https://www.youtube.com/@PteroLabsAI">
    <img src="https://img.shields.io/badge/YouTube-Demos-red?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube">
  </a>
  <a href="https://www.linkedin.com/company/pterolabs">
    <img src="https://img.shields.io/badge/LinkedIn-PteroLabs-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
  </a>
</p>


<p align="center">
  <a href="https://www.youtube.com/watch?v=4QMwmZL_3O4">Watch Demo</a> ·
  <a href="https://www.youtube.com/watch?v=21jje4Qebvk">Build Your Own Drone</a> ·
  <a href="https://pterolabs.ai">Website</a> ·
  <a href="https://github.com/PteroLabsAI/PteroSim-UAV-Simulator/releases">Download</a> ·
  <a href="#getting-started">Getting Started</a> ·
  <a href="mailto:info@pterolabs.ai">Contact</a>
</p>

---

<p align="center">
  <img src="pictures/hero.jpg" alt="PteroSim beside QGroundControl during a survey flight" width="100%"><br>
  <sub>eXplora, a VTOL tailsitter, on an ArduPilot survey below the Matterhorn, with the same flight live in QGroundControl.</sub>
</p>

## About

PteroSim is a UAV simulation platform for drone development, testing, and research.

## Features

- 6-DOF flight dynamics, up to 10x real-time with a Pro license
- Wind and turbulence modeling with an Edu or Pro license
- PX4, ArduPilot and Betaflight SITL
- Manual flight with a gamepad or the keyboard, through the built-in ArduPilot
- First-person view with an on-screen display on the F450, the x500 and the Sector D5
- IMU, GPS, barometer, airspeed, temperature, rangefinder, camera, depth camera
- Ropes, winches, grippers, net guns and parachutes
- Aircraft that carry another aircraft and release it in flight, with an Edu or Pro license
- Your own Unreal levels and Niagara effects
- Your own aircraft: JSBSim XML, edited by hand or in the built-in vehicle editor
- Programmatic gRPC API; several drones at once with an Edu or Pro license
- [Python SDK](https://github.com/PteroLabsAI/PteroSimScripts#install-the-pterosim-package), shipped in the release

## Vehicles

More than 20 aircraft ship with the release, among them an x500, an F450, a Cessna 172 and a standard VTOL.

<p align="center">
  <img src="pictures/swarm.jpg" alt="Eighteen x500 quadcopters over the mountains at sunset" width="49%">
  <img src="pictures/bushranger.jpg" alt="Three BushRangers, VTOL drones built by The Eye Above, in formation against the sky" width="49%">
  <img src="pictures/omnicopter.jpg" alt="Omnicopter, a cube with eight reversible propellers" width="49%">
  <img src="pictures/x15.jpg" alt="X-15 rocket plane" width="49%">
  <img src="pictures/orca.jpg" alt="Orca, an unmanned helicopter without a tail rotor" width="49%">
  <img src="pictures/ingenuity.jpg" alt="Ingenuity, the coaxial Mars helicopter" width="49%">
</p>

Most aircraft in the release fly with both PX4 and ArduPilot. Orca, Ingenuity, BushRanger, Stork and the Sector D5 have no PX4 profile. The F450 and the Sector D5 also fly with Betaflight. The Zeppelin NT has no autopilot and is flown by a script.

## Add your own aircraft

The aircraft are not compiled into the simulator. Each one, except BushRanger, is a folder of JSBSim XML and glTF meshes, shipped loose in [`PteroSim/PteroSimAircrafts/`](https://github.com/PteroLabsAI/PteroSimAircrafts) inside the release. Place one, right-click it in the Outliner, choose **Duplicate**, and edit the copy into your own. You can do this on any license tier, Free included.

The video builds a 3DR Iris in the vehicle editor and flies it, without code. [Your Own Aircraft](https://pterosimdocs.readthedocs.io/en/latest/own_aircraft.html) in the docs goes through the same drone step by step.

<p align="center">
  <a href="https://www.youtube.com/watch?v=21jje4Qebvk"><img src="pictures/tutorial.jpg" alt="Video: build your own drone in PteroSim" width="70%"></a>
</p>

## Add your own level

A level of your own is a map made in Unreal Engine 5.8 and packed with the [PteroSim Level Kit](https://github.com/PteroLabsAI/PteroSimLevelKit). It appears in the Level list beside the built-in ones. This works on every license tier, Free included. A level loads only in the release and on the operating system it was made for, so run the kit again after an update.

[Your Own Level](https://pterosimdocs.readthedocs.io/en/latest/own_level.html) in the docs goes from an empty map to a flight over it, with a small airfield as the example.

## Getting Started
Download the latest release for your platform from [GitHub Releases](https://github.com/PteroLabsAI/PteroSim-UAV-Simulator/releases), extract, and launch PteroSim. It needs an internet connection while it runs. See the [documentation](https://pterosimdocs.readthedocs.io/en/latest/) for setup guides and API reference.


## System Requirements

| | Minimum | Recommended |
|---|---------|-------------|
| **OS** | Windows 10 64-bit / Ubuntu 22.04 | Windows 11 / Ubuntu 24.04 |
| **CPU** | Quad-core, 2.5 GHz | 6+ cores, 3.0+ GHz |
| **RAM** | 8 GB | 16 GB |
| **GPU** | GTX 770 / RX 570 | RTX 2070+ / RX 5700+ |
| **Storage** | 5 GB | 10 GB SSD |

## Documentation

Full documentation at [pterosimdocs.readthedocs.io](https://pterosimdocs.readthedocs.io/en/latest/).

- [Getting Started](https://pterosimdocs.readthedocs.io/en/latest/getting_started.html)
- [First Steps](https://pterosimdocs.readthedocs.io/en/latest/first_steps.html)
- [SITL Simulation with PX4](https://pterosimdocs.readthedocs.io/en/latest/sitl_simulation_px4.html)
- [SITL Simulation with ArduPilot](https://pterosimdocs.readthedocs.io/en/latest/sitl_simulation_ardupilot.html)
- [SITL Simulation with Betaflight](https://pterosimdocs.readthedocs.io/en/latest/sitl_simulation_betaflight.html)
- [Your Own Aircraft](https://pterosimdocs.readthedocs.io/en/latest/own_aircraft.html)
- [Your Own Level](https://pterosimdocs.readthedocs.io/en/latest/own_level.html)
- [Python API Reference](https://pterosimdocs.readthedocs.io/en/latest/python_api.html)

## API Examples

Example scripts and clients live in [PteroSimScripts](https://github.com/PteroLabsAI/PteroSimScripts): environment setup, installing the `pterosim` package, and running your first script against a live simulator.

See the [Python API reference](https://pterosimdocs.readthedocs.io/en/latest/python_api.html) for the full API surface.

## License

PteroSim is proprietary software by [PteroLabs AI](https://pterolabs.ai).  
Free for non-commercial, personal, and academic use. See [LICENSE](LICENSE) for details.

## Third-party software

Flight dynamics are computed by [JSBSim](https://github.com/JSBSim-Team/jsbsim) (LGPL-2.1), shipped as a separate shared library. Source code including PteroLabs AI's modifications: [PteroLabsAI/jsbsim](https://github.com/PteroLabsAI/jsbsim).

Manual flight runs on [ArduPilot](https://ardupilot.org) (GPL-3.0), shipped as separate executables that PteroSim starts as programs of their own. Source code, with the script that builds them: [PteroLabsAI/ardupilot](https://github.com/PteroLabsAI/ardupilot/tree/pterolabs/4.7.3).

Camera video streams are encoded by [FFmpeg](https://ffmpeg.org) (LGPL-3.0), shipped as a separate executable built without any GPL component, from the FFmpeg release/8.1 branch with the [BtbN/FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds) toolchain. It carries the [OpenH264](https://github.com/cisco/openh264) codec, Copyright (c) 2013 Cisco Systems, Inc. (BSD 2-Clause). `ffmpeg -version` prints the configuration the shipped binary was built with.

Full license texts, the build configuration, and the notices for every library linked into that executable: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

The X-15 model is based on [North American X-15 Plane](https://sketchfab.com/3d-models/north-american-x-15-plane-bf491206ba844282949734b48b938c53) by cmoreau ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)), modified. The sources of the other open models are in the credits and the NOTICE files of [PteroSimAircrafts](https://github.com/PteroLabsAI/PteroSimAircrafts#credits). The terrain in the title picture and under the X-15 is Google Photorealistic 3D Tiles, streamed through Cesium ion. The map in QGroundControl is Google satellite imagery.

If you use PteroSim in academic work, please also cite JSBSim: Berndt, J. S., Coconnier, B., De Marco, A., & McLeod, S. (2026). JSBSim, An Open Source Flight Dynamics Software Library. *Journal of Open Source Software*, 11(126), 11129. [doi:10.21105/joss.11129](https://doi.org/10.21105/joss.11129)

## Reporting Issues

Bugs and feature requests: [issue tracker](https://github.com/PteroLabsAI/PteroSim-UAV-Simulator/issues). Commercial support: [info@pterolabs.ai](mailto:info@pterolabs.ai).

---

<p align="center">
  <sub>&copy; 2026-2027 PteroLabs AI</sub>
</p>
