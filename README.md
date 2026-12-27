# International ART — Unity VR Prototype

An experimental virtual reality experience developed by Team 3 at Kunstacademie Haarlem during an XR development project. International ART explores how interactive environments, digital art and immersive technology can be combined in a standalone VR application.

## Demo

- **Gameplay / VR walkthrough:** [Watch the video](VIDEO_URL)
- **Android APK:** [Download the VR build](APK_RELEASE_URL)
- **Technical documentation:** [Technical Design Document](./Technical%20Design%20Document%20-%20ART.pdf)

## Project Overview

The prototype connects several independent art experiences through a central interactive hub. It uses modular scene architecture to provide a coherent experience while balancing performance and VR comfort on standalone headsets.

| Experience | Description |
| --- | --- |
| Hub | Central environment connecting the different interactive experiences. |
| LiDAR | Particle-based exploration and visualization experience. |
| Into the Painter's Mind | Immersive artistic environment featuring atmospheric effects and dynamic sand gusts. |
| Color Occlusion | Interactive sculpture with switchable visual states and animated rotating elements. |

## Technical Highlights

- **Modular scene architecture:** a persistent MAIN scene provides shared functionality, while individual experiences remain decoupled.
- **Asynchronous additive scene loading:** trigger volumes manage experience-specific scene loading and unloading, reducing abrupt transitions.
- **Scene lifecycle management:** a central scene manager tracks loaded scenes to prevent duplicate loading and repeated object instantiation.
- **VR interaction:** controller-based interactions, trigger volumes and interactive sculpture controls.
- **Real-time visual effects:** particle systems, animated transitions and dynamic environmental effects.
- **VR performance and comfort:** designed with a target above 70 FPS and reduced motion-induced discomfort in mind.

## Tech Stack

| Technology | Purpose |
| --- | --- |
| Unity 6 LTS (6000.0.66f2) | Game engine and real-time XR development |
| C# | Scene management, interaction logic and gameplay scripting |
| OpenXR | VR setup and headset tracking |
| XR Simple Interactable | Controller-based object interaction |
| Unity Particle System | Visual effects and particle-based experiences |
| Meta Quest 2 / Quest 3 | Tested standalone VR targets |

## Architecture

```mermaid
flowchart TD
    MAIN["Persistent MAIN scene"] --> SM["Central scene manager"]
    HUB["Hub and trigger volumes"] --> SM
    SM --> LIDAR["LiDAR experience"]
    SM --> ITPM["Into the Painter's Mind"]
    SM --> COE["Color Occlusion experience"]
```

The architecture supports additive asynchronous loading for relevant experiences. Individual interactions remain experience-specific, while shared systems are accessible from the MAIN scene.

## Running the Prototype

1. Download the APK from the release link above.
2. Sideload it onto a compatible Meta Quest 2 or Quest 3 headset using an authorized installation method.
3. Launch the application and use standard VR controllers to explore the experiences.

The prototype supports seated and room-scale use. Hand tracking is not currently supported.

## Engineering Challenges and Limitations

- Balancing real-time visual effects with standalone VR hardware constraints.
- Maintaining continuity between environments without disorienting the user.
- Preventing duplicate scene loading and preserving shared system references.
- The LiDAR experience is currently limited to approximately 25,000 particles before the frame rate begins to fall below the 70 FPS target.

## Team

Developed collaboratively by Team 3:

- Adriaan Pronk
- María Meseguer
- Nicolò Bruno
- Riley Boekestijn
- Yaiza Etman

The technical highlights above describe the team's implementation as documented in the Technical Design Document.

## Repository Status

This repository is a portfolio showcase of the developed prototype. The original Unity source project is currently unavailable. The demonstration video, compiled APK and technical documentation are intended to provide evidence of the project and its technical design.

Third-party assets and packages used in the original project remain subject to their respective licenses.
