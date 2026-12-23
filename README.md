# InterCube-First-Showcase

<p align="center">
  <img src="docs/img/logo_banner.png" alt="InterCube logo" width="420">
</p>

<h1 align="center">InterCube</h1>

<p align="center">
  <strong>A cosy pixel-art companion who lives in a little room you decorate.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Godot-4-478CBF?logo=godotengine&logoColor=white" alt="Built with Godot 4">
  <img src="https://img.shields.io/badge/status-alpha%20%C2%B7%20first%20look-F5A742" alt="Status: alpha, first look">
  <img src="https://img.shields.io/badge/licence-to%20be%20decided-lightgrey" alt="Licence: to be decided">
</p>

<p align="center">
  <img src="docs/img/showcase_desk.jpg" alt="Concept image of InterCube on a desk, showing a pixel-art room on its screen" width="720">
</p>

<p align="center">
  <sub>Concept image. InterCube is at prototype stage, and this is the look it is aiming for.</sub>
</p>

> **First look.** This page shows InterCube as it stands today: an alpha of the software, and a hardware design that is still being prototyped. It is not a finished product, and nothing here is for sale yet.

## Table of contents

- [How to read the numbers](#how-to-read-the-numbers)
- [Part 1: Software](#part-1-software)
  - [What InterCube is](#what-intercube-is)
  - [Showcase video](#showcase-video)
  - [Feature tour](#feature-tour)
  - [How it is made](#how-it-is-made)
  - [Art, sound and credits](#art-sound-and-credits)
- [Part 2: Hardware](#part-2-hardware)
  - [Overview](#overview)
  - [Specification](#specification)
  - [Display](#display)
  - [Power and battery](#power-and-battery)
  - [Schematics and diagrams](#schematics-and-diagrams)
  - [Cost and manufacturing target](#cost-and-manufacturing-target)
  - [Known risks and open questions](#known-risks-and-open-questions)
- [Roadmap](#roadmap)
- [Credits and licences](#credits-and-licences)
- [Contact and contributing](#contact-and-contributing)

## How to read the numbers

Every figure on this page carries one of three labels.

| Label | What it means |
|---|---|
| `measured` | Tested on real hardware, with the test conditions stated next to it. |
| `target` | A goal the design is aiming for. It is not a result. |
| `planned` | A design choice or assumption that has not been built or tested yet. |

**Nothing on this page is `measured` yet.** Battery life, power draw and price are targets until the prototype has been tested and quoted.

---

## Part 1: Software

### What InterCube is

InterCube is a small companion game. A pixel-art friend lives in a room, follows the real clock through their day, and has a personality you choose.

You do not steer the companion around. You build and decorate their home, and then you watch them live in it.

![The room: the companion at home](docs/img/room.png)

### Showcase video

<!-- Maintainer note: for an inline player on GitHub, drag the MP4 into the GitHub web editor and paste the attachment URL it gives you on its own line here. -->

[![InterCube showcase video (animated preview)](docs/img/showcase_preview.gif)](docs/video/intercube_showcase.mp4)

If the preview does not load, [open the video file directly](docs/video/intercube_showcase.mp4).

The video shows the software only. Its shot-by-shot plan is in [docs/VIDEO_STORYBOARD.md](docs/VIDEO_STORYBOARD.md).

### Feature tour

| | Feature | What it does |
|---|---|---|
| <img src="docs/img/feature_creator.png" alt="Character creator" width="210"> | **Character creator** | Build your companion from layers: skin, eyes, hair and outfit, each with its own colours. A Surprise button rolls a random look. |
| <img src="docs/img/feature_clock.png" alt="Real-time clock and daily routine" width="210"> | **Real-time clock and routine** | The companion follows the real clock: waking, meals, play, rest and bedtime. A custom time mode lets you set the hour and speed the day up. |
| <img src="docs/img/feature_planner.png" alt="Top-down house planner" width="210"> | **House planner** | See the house from above and grow it one house section at a time. Add windows, make them longer, and slide them along a wall. |
| <img src="docs/img/feature_editor.png" alt="Furniture editor" width="210"> | **Furniture editor** | Drag furniture and it snaps to the floor grid, green where it fits and red where it does not. Rotate it, restyle it, or put it into storage. |
| <img src="docs/img/feature_personality.png" alt="Personality sliders" width="210"> | **Personality sliders** | Energy, Mood, Focus, Spirit, Appetite and Tidiness. They change what the companion chooses to do, how often, and in what mood. |
| <img src="docs/img/feature_themes.png" alt="Colour themes and starter rooms" width="210"> | **Colour themes and starter rooms** | Menu themes called Strawberry Milk, Marshmallow, Midnight Cocoa and Blueberry Soda. Start in a ready-made room such as the Cosy Bedroom, Gaming Den, Zen Room or Cyber Loft. |
| <img src="docs/img/feature_sound.png" alt="Sound and music settings" width="210"> | **Cosy music and sound effects** | A chiptune-style jingle on the opening logo, calm music in the room, and gentle sound effects. Sound and music have their own volume, plus a mute. |

### How it is made

InterCube is built in **Godot 4**, using Godot's Compatibility renderer.

It is designed to stay light, because it is meant for a small low-power board.

| Design choice | Status |
|---|---|
| Compatibility renderer, the lightest of Godot's renderers | In the current build |
| A small 4:3 pixel canvas, scaled up by whole numbers so pixels stay crisp | In the current build |
| A capped frame rate | In the current build |
| Dropping to a low frame rate when nothing is moving | `planned` |
| Download size, memory use and frame rate on the target board | To be measured |

**Customizing it.** InterCube is a regular Godot project. Furniture, starter rooms, colour themes, activities and personality settings are described as data, so they can be changed or extended in the Godot editor without rewriting the game. The pixel art is not part of this repository (see [Credits and licences](#credits-and-licences)), so you need your own copy of the art packs to build it.

### Art, sound and credits

I kept the art at 32×32 pixels on purpose. It gives InterCube a chunky retro feel, and it stays readable on a very small screen.

The sound follows the same idea. The effects are cheerful and soft, and the opening jingle nods to classic Nintendo handhelds, while the room music stays calm. InterCube is not affiliated with Nintendo.

**The pixel art is by [LimeZu](https://limezu.itch.io/).** Every piece of furniture, every wall and floor, and every part of the companion comes from LimeZu's *Modern Interiors* pack and its character generator.

> Thank you, LimeZu. InterCube would not look the way it does without your work.

---

## Part 2: Hardware

### Overview

InterCube is meant to run on its own small board with a small display, inside a shell you can carry around.

| Circuit board | 3D model |
|---|---|
| ![InterCube circuit board](docs/img/board.jpg) | ![Render of the InterCube 3D model](docs/img/model_render.png) |
| The circuit board InterCube is being prototyped on. | The shell, rendered from the 3D model. |

**A 3D model of the shell exists.** It is a compact, retro-TV-style case: a large screen opening framed by four corner guards, a low stand, vent slots on the top and back, and cut-outs on one side. The files are in [`hardware/3d/`](hardware/3d/), and GitHub can show the STL in its 3D viewer.

**Design goals**

| Goal | Status |
|---|---|
| Small and light, so you can carry it almost anywhere | `target` |
| Low power, with long battery life | `target` |
| Ready to connect to other InterCubes in the future | `planned` |
| Retail price of about 39 USD worldwide | `target` |

### Specification

There are two prototype directions. **Prototype B is the recommended direction.** Prototype A is the fallback.

Everything in this table is `planned`: it is the design specification, not a set of test results.

| Item | Prototype A (fallback) | **Prototype B (recommended)** |
|---|---|---|
| SoC | Allwinner H3, quad Cortex-A7 | Allwinner H618, quad Cortex-A53, Mali-G31 MP2 |
| GPU API | OpenGL ES 2.0 | OpenGL ES up to 3.2 |
| RAM | 1 GB DDR3, shared with the GPU | 1 GB LPDDR4 |
| Display link | HDMI, or SPI to a small TFT | MIPI DSI (support reported; lane count and pins unconfirmed) |
| Storage | microSD | microSD |
| USB | USB-C for power and data | USB-C for power and data |
| Software | Godot 3.6 GLES2 port | Existing Godot 4 Compatibility build |
| Status | `planned` | `planned` |

Prototype B is preferred for two reasons. It is meant to run the existing Godot 4 build without a port. It is also the only one of the two that could drive the candidate OLED panels, through MIPI DSI, once that link is confirmed.

### Display

The display is the least settled part of the design.

- **Candidate panels** (`planned`): round AMOLED modules, 1.43 to 1.5 inch, at 466×466.
- **Shape mismatch:** those panels are round, and the game uses a 4:3 canvas. The image would have to be letterboxed inside the circle.
- **Still unresolved:** a suitable small 4:3 OLED has not been found.
- **Prototype A cannot use these panels directly.** The H3 has no MIPI DSI display output, so it cannot drive a MIPI OLED. Its options are HDMI, or an SPI display suited to a low idle frame rate.

**OLED power and burn-in** (`planned`, design assumptions to be measured)

- An OLED saves power on mostly dark images.
- A mostly white image can use more power than an LCD. The crossover is expected at around 40–50% average brightness (`planned`: an assumption, to be measured).
- So the default on OLED will be a dark theme, with brightness capped.
- To reduce burn-in, the screen will dim after idle and static pixels will shift slowly.

### Power and battery

| Part | Detail | Status |
|---|---|---|
| Cell | 3.7 V, 2,500 mAh LiPo with a protection circuit (about 9.25 Wh nominal) | `planned` |
| Power path | USB-C input, LiPo charger, boost to 5 V, then 3.3 V and 1.2 V rails | `planned` |
| Battery life | To be measured | Days of use is a `target`, not a result |

**How the design aims for long battery life** (`target`)

- **Low frame-rate idle:** draw less often when nothing in the room is moving.
- **Screen dimming and sleep:** dim after a while, then sleep.
- **Wake on input:** a button press wakes it up.
- **RTC:** a real-time clock keeps the time while it sleeps, so the companion's day stays in step.

No power draw or runtime has been measured yet. Any figure will be published here with its test conditions once the prototype has been tested.

### Schematics and diagrams

These are simple block-level diagrams drawn from the specification above. They are `planned` designs, not production schematics.

**1. System block diagram**

![System block diagram for Prototype B](docs/hw_system_block.svg)

<details>
<summary>Text version (Mermaid)</summary>

```mermaid
flowchart LR
    RAM["RAM<br/>1 GB LPDDR4"] --- SOC
    SD["Storage<br/>microSD"] --- SOC
    RTC["RTC"] --- SOC
    SOC["SoC<br/>Allwinner H618<br/>quad Cortex-A53, Mali-G31 MP2"]
    SOC -- "MIPI DSI, lanes and pins unconfirmed" --> DISP["Display"]
    BTN["Buttons<br/>input and wake"] --> SOC
    SOC --> AUD["Audio<br/>output to be confirmed"]
    USB["USB-C<br/>power and data"] --> CHG["LiPo charger"]
    CHG --> BAT["LiPo cell<br/>3.7 V, 2,500 mAh, protected"]
    BAT --> PWR["Power rails<br/>5 V boost, then 3.3 V and 1.2 V"]
    PWR -- "power" --> SOC
    USB -. "data" .-> SOC
```

</details>

**2. Power tree**

![Power tree](docs/hw_power_tree.svg)

<details>
<summary>Text version (Mermaid)</summary>

```mermaid
flowchart LR
    USB["USB-C input"] --> CHG["LiPo charger"]
    CHG --> BAT["LiPo cell<br/>3.7 V, 2,500 mAh<br/>protection circuit"]
    BAT --> BOOST["Boost to 5 V"]
    BOOST --> R33["3.3 V rail"]
    BOOST --> R12["1.2 V rail"]
```

</details>

**3. Display interface**

![Display interface for both prototypes](docs/hw_display_interface.svg)

<details>
<summary>Text version (Mermaid)</summary>

```mermaid
flowchart LR
    subgraph B["Prototype B, recommended"]
        H618["Allwinner H618"] -- "MIPI DSI, support reported" --> OLED["Candidate round AMOLED<br/>1.43 to 1.5 inch, 466 x 466"]
        OLED --> FIT["4:3 canvas, letterboxed"]
    end
    subgraph A["Prototype A, fallback"]
        H3["Allwinner H3"] -- "HDMI" --> HDMI["HDMI display"]
        H3 -- "SPI" --> TFT["Small TFT"]
    end
```

</details>

**4. Board outline**

The board is roughly the size of an Orange Pi Zero 3. The exact size is to be confirmed: W ___ mm × H ___ mm.

![Board outline with indicative part placement](docs/hw_board_outline.svg)

<details>
<summary>Text version (ASCII)</summary>

```text
       <------------- W: to be confirmed ------------->
      +-------------------------------------------------+  ^
      | o         [ display link ]        [ battery ] o |  |
      |                                                 |  |
      | [USB-C]        [  SoC  ]       [ RAM ]          |  H: to be confirmed
      |                                                 |  |
      | o    [ microSD ]    [ audio ]    [ buttons ]  o |  |
      +-------------------------------------------------+  v

      Placement is indicative only. This is not a PCB layout.
```

</details>

**5. Future cube-to-cube link**

A placeholder concept. Nothing in it is built or tested.

![Concept for a future link between two InterCubes](docs/hw_cube_link.svg)

<details>
<summary>Text version (Mermaid)</summary>

```mermaid
flowchart LR
    A["InterCube A<br/>a companion and its room"] -. "link, transport to be decided" .- B["InterCube B<br/>a companion and its room"]
```

</details>

### Cost and manufacturing target

| Goal | Figure | Status |
|---|---|---|
| Retail price | About 39 USD, worldwide | `target` |
| First production run | 1,000 units | `target` |

No part of the cost has been quoted yet, so no breakdown is published.

<details>
<summary>Cost breakdown (placeholder)</summary>

| Line | Cost |
|---|---|
| SoC and RAM | To be quoted |
| Circuit board and assembly | To be quoted |
| Display | To be quoted |
| Battery and protection circuit | To be quoted |
| Charger and power parts | To be quoted |
| Buttons, audio and connectors | To be quoted |
| Shell | To be quoted |
| Packaging | To be quoted |
| Testing and certification | To be quoted |
| Shipping | To be quoted |

</details>

### Known risks and open questions

| Risk or open question | Why it matters | Plan |
|---|---|---|
| **SoC graphics support versus the engine version** | The H3 offers OpenGL ES 2.0 and cannot run the current Godot 4 build. | Use Prototype B, or port to Godot 3.6 GLES2 for Prototype A. |
| **Display interface** | The H3 has no DSI output for an OLED. On the H618, DSI support is reported, but the lane count and pins are unconfirmed. | Use the H618, or an SPI display suited to a low idle frame rate. Confirm the DSI details on the prototype. |
| **OLED shape** | The candidate OLEDs are round, and the art is 4:3. | Letterbox the image, or find a 4:3 panel. No suitable 4:3 OLED has been found yet. |
| **OLED power** | Bright themes cost more on an OLED than dark ones. | Default to a dark theme and cap brightness. |
| **Burn-in** | Static pixels can leave marks on an OLED. | Dim after idle and shift the image slowly. |
| **Battery life is unmeasured** | Every power figure so far is an estimate. | Measure on the prototype, then publish the results with test conditions. |
| **Price** | The 39 USD figure is a target with no quotes behind it yet. | Get quotes for the first run. |

---

## Roadmap

| Stage | What | Status |
|---|---|---|
| Now | Software alpha: the companion, the room, the editors and the themes shown above | In the current build |
| Next | Bring up the prototype board and measure power draw, battery life and performance | `planned` |
| Later | Cube-to-cube connectivity: InterCubes that can connect to each other | `planned` |

How two InterCubes will find each other, and what their companions will do together, is still to be designed.

## Credits and licences

| What | Who | Notes |
|---|---|---|
| Pixel art (furniture, rooms, characters) | [LimeZu](https://limezu.itch.io/) | *Modern Interiors*, including its character generator. Not included in this repository. |
| Game engine | [Godot Engine](https://godotengine.org/) | Free and open source, under the MIT licence. |
| Music and sound effects | Made for InterCube | No third-party audio. |
| Code | InterCube | Licence to be decided. |
| 3D model and hardware files | InterCube | Licence to be decided. |

**About LimeZu's art.** The licence on the [Modern Interiors page](https://limezu.itch.io/moderninteriors) for the complete version allows the pack to be edited and used in commercial and non-commercial projects. It does not allow the assets to be resold or distributed to others, edited or not, and it requires credit.

For that reason this repository contains screenshots and video only, and **no asset files**. To build or modify InterCube you need your own copy from LimeZu's page. This is a short summary, not legal advice; the terms on LimeZu's page are the ones that count.

## Contact and contributing

- **Contact:** to be added.
- **Contributing:** guidelines are to be added. Until then, please open an issue to share an idea or report a problem.
- **Updates:** star or watch the repository to follow the next steps.
