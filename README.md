# Underground Wire Fault Detecting Robotic Car

A low-cost prototype robotic car that travels along the path of a buried cable and **stops automatically where the cable is cut**, so the fault can be located without digging up long stretches of ground.

> Hackathon project | Team: `<add team name>` | Members: `<add names>` | College: `<add college>`

## Problem Statement
Underground electrical and communication cables are hard to inspect. When a cable breaks, workers often dig up long stretches of road or ground to find the fault. This wastes time, money and labour, causes public inconvenience and delays power restoration.

## Objective
- Detect a break in a buried cable from above ground.
- Stop automatically at the fault location so the spot can be marked and dug precisely.
- Use cheap, easily available components (transistors, LED, LDR, relay, steel wire).

## Main Principle
**Electromagnetic (inductive) detection of a live wire: signal present means the wire is intact, signal absent means it is cut.**

A pulsing current in the underground wire creates a changing magnetic field. A steel wire probe above the ground picks it up by electromagnetic induction. When the wire is cut, the field disappears beyond the break and the car stops.

## How It Works
1. Signal injection: a 555 timer generates a low-frequency pulse that is passed through the underground wire.
2. Sensing: the steel wire probe, a few millimetres above the ground, picks up the changing field by inductive coupling.
3. Amplification: a transistor amplifies the weak pickup and drives an LED that blinks in step with the signal.
4. Detection: an LDR inside a dark tube with the LED sees the pulses. A capacitor passes only changes, and a diode plus filter capacitor converts them into a DC level.
5. Control: the DC level switches a transistor that holds the relay coil on, and the relay powers the motors.
6. Fault stop: if the wire is cut, the pulses stop, the DC level drops, the relay releases and the car stops over the fault.

### Block Diagram
```mermaid
flowchart LR
    A[555 Timer<br/>test signal] --> B[Underground wire]
    B --> C[Steel wire probe]
    C --> D[Transistor amplifier]
    D --> E[Blinking LED]
    E --> F[LDR in dark tube]
    F --> G[Transistor + filter]
    G --> H[Relay module]
    H --> I[DC motors]
```
**Signal present:** LED blinks, relay ON, car moves. **Wire cut:** no signal, LED stops, relay OFF, car stops.

## Prototype Photos

<p align="center">
  <img src="images/prototype-front-view.jpg" width="45%" alt="Front view of the robotic car with the two steel wire probes">
  <img src="images/prototype-side-view.jpg" width="50%" alt="Side view showing the chassis, motors, relay and sensing board">
</p>
<p align="center"><em>Left: front view with the two steel wire probes reaching the ground. Right: side view showing the wheels, relay module and sensing board.</em></p>

<p align="center">
  <img src="images/prototype-top-view.jpg" width="45%" alt="Top view of the prototype">
  <img src="images/prototype-overhead-view.jpg" width="45%" alt="Overhead view of the prototype">
</p>
<p align="center"><em>Top and overhead views: wooden two-layer chassis, relay module, light sensor module, sensing board and 9V battery connectors.</em></p>

### Sensing Circuit Close-up
<p align="center">
  <img src="images/sensing-circuit-closeup.jpg" width="60%" alt="Close-up of the perfboard with transistors, LEDs and resistors">
</p>
<p align="center"><em>Perfboard with BC547 transistors, resistors and red LEDs, with the steel wire probes soldered to the board. The blue module above it is the light sensor module.</em></p>

### Circuit Diagram
<p align="center">
  <img src="images/circuit-diagram.jpg" width="60%" alt="Circuit diagram with three BC547 transistors, resistors and a battery">
</p>
<p align="center"><em>Circuit diagram of the transistor stage: three BC547 transistors, resistors and a battery.</em></p>

## Components
| Component | Qty | Purpose |
|---|---|---|
| Steel wire probe | 1 | Senses the field of the live underground wire |
| NPN transistors (BC547 / 2N2222) | 2-3 | Amplify signal, drive LED and relay |
| LED | 1 | Blinks while the signal is present |
| LDR | 1 | Detects whether the LED is blinking |
| Relay module (5V / 12V) | 1 | Switches motor power on and off |
| 555 timer IC | 1 | Generates the pulsing test signal |
| Diode 1N4007 | 1-2 | Relay flyback protection, signal rectifier |
| Resistors and capacitors | Assorted | Biasing, coupling and filtering |
| DC gear motors + chassis | 2 + 1 | Move the car |
| Battery pack | 1-2 | Power (motors on a separate supply if possible) |
| Black tube / enclosure | 1 | Keeps ambient light away from the LDR |

## Suggested Circuit Values (starting points, tune on your breadboard)
| Stage | Details |
|---|---|
| 555 astable (test signal) | R1 = 1k ohm, R2 = 68k ohm, C = 4.7 uF  gives about 2 Hz  (f = 1.44 / ((R1 + 2 x R2) x C)) |
| LED stage | LED with 330 ohm series resistor, driven by a BC547 |
| LDR coupling | About 10 uF capacitor in series, so only changes in light pass |
| Hold-on filter | Diode (1N4007 or signal diode) into a 100 uF capacitor with a bleed resistor (about 100k ohm) |
| Relay driver | BC547 with 1k ohm base resistor, 1N4007 flyback diode across the coil |
| Motor wiring | Through the relay NORMALLY-OPEN contact; motors on a separate supply or well-filtered |

## Design Considerations
- Detect blinking, not brightness: a series capacitor lets only changes through, so a steadily lit LED is also treated as a fault.
- Slow sensor: LDRs respond in tens of milliseconds, so the blink rate is kept low.
- Shielding: the LED and LDR sit in a black tube to avoid false readings from sunlight.
- Probe distance: keep the probe close to the ground and parallel to the buried wire; pickup drops quickly with distance.
- Safe failure: the motor runs through the relay's normally-open contact, so any loss of power also stops the car.
- Noise control: separate or well-filtered supplies for motors and sensing circuit prevent false triggers.
- Tuning tip: pickup by induction is very weak at only a few Hz. If the probe signal is too small, send a higher-frequency carrier (a few kHz) through the wire and switch it on and off at the slow blink rate, or use a copper pickup coil.

## How to Build
1. Build the 555 astable on a breadboard and check with an LED that it pulses at a few Hz.
2. Connect its output through the underground test wire (a long insulated wire laid on or just below the surface).
3. Build the probe stage: steel wire (or copper coil) to the base of the first transistor, which drives the LED.
4. Place the LED and LDR facing each other inside the black tube.
5. Build the LDR stage: coupling capacitor, diode, filter capacitor, then the transistor that drives the relay (with flyback diode).
6. Wire the motors through the relay normally-open contact and mount everything on the chassis.
7. Test with the wire intact (car moves), then cut or disconnect the wire (LED stops and the car stops).

## Troubleshooting
| Problem | What to check |
|---|---|
| LED never blinks | Probe too far or signal too weak. Lower the probe, add an amplifier stage, use a copper coil or a higher-frequency carrier. |
| Car never moves | Check relay coil driver, base resistor, filter capacitor charge and the supply voltage. |
| Car does not stop at the cut | Ambient light or noise is reaching the LDR. Improve the tube shielding and add a bleed resistor on the filter capacitor. |
| Random stopping | Motor noise. Use a separate battery for the motors and add decoupling capacitors. |
| Relay chatters | Add more filter capacitance or a small hysteresis; check for a loose connection. |

## Advantages
- Very low cost, built from common parts.
- No digging needed to locate a fault.
- Simple to build, explain and repair.
- Fully automatic stop at the fault point.
- Low-voltage test signal, safe to demonstrate.

## Limitations
- Prototype scale: short range and shallow wires.
- Steel probe gives a weak signal.
- Ambient light and electrical noise can affect the LDR if unshielded.
- Detects open-circuit (cut) faults only.

## Applications
- Power distribution and street lighting cables.
- Telephone and communication cable lines.
- Campus, industrial and railway underground wiring.
- Training and demonstration in electronics and robotics labs.

## Future Scope
- Copper pickup coil for better range and accuracy.
- Microcontroller (Arduino/ESP32) with buzzer, display and GPS to log the fault location.
- Direct electronic signal detector instead of LED and LDR for faster response.
- Mark-dropping system (paint or flag) at the fault point.
- Wireless alerts to a phone and autonomous line following.

## Viva / Judge Q&A
<details><summary><b>Why use an LED and LDR? Couldn't the transistor drive the relay directly?</b></summary>

It could, and a commercial design would. The LED-LDR pair gives electrical isolation between the sensing stage and the control stage, makes detection visible during a demo, and uses cheap parts we already had.

</details>

<details><summary><b>How does the steel wire detect a wire that is underground?</b></summary>

The buried wire carries a pulsing current, which creates a changing magnetic field. The steel probe above the ground picks this up by electromagnetic induction. If the wire is cut, no current flows past the break, so no signal is induced.

</details>

<details><summary><b>Why a pulsing signal and not plain DC?</b></summary>

Induction needs a changing field. Steady DC gives a steady field, which induces nothing in a stationary probe.

</details>

<details><summary><b>What if the LED stays on when the wire is cut?</b></summary>

We detect blinking, not brightness. A capacitor passes only changes in light, so a steady LED (on or off) produces no output and the relay releases.

</details>

<details><summary><b>Why is the blink rate low?</b></summary>

An LDR responds in about 20 to 100 ms. Faster blinking blurs into steady light, so the rate is kept around 1 to 5 Hz.

</details>

<details><summary><b>Will sunlight or room light disturb the LDR?</b></summary>

It can, so the LED and LDR sit together in a black tube. The circuit also reacts to changes at the blink frequency, not to steady ambient light.

</details>

<details><summary><b>How deep can the car detect a wire?</b></summary>

Only shallow wires (a few millimetres to a couple of centimetres of cover). Pickup falls off quickly with distance. A copper coil and better amplifier would improve range.

</details>

<details><summary><b>Why steel and not copper for the probe?</b></summary>

Steel was available and works for a basic demo. A coil of enameled copper wire gives a much stronger signal and is part of our future scope.

</details>

<details><summary><b>What faults can the system detect?</b></summary>

Open-circuit faults only (cut or broken wire). It cannot detect insulation damage, earth faults or short circuits.

</details>

<details><summary><b>Does the car follow the wire by itself?</b></summary>

In the current prototype it moves along the cable path and stops at the fault. Automatic line following with extra sensors or a microcontroller is planned.

</details>

<details><summary><b>Why is a relay used?</b></summary>

Motors need more current than a transistor or sensor should supply. The relay lets a small signal switch the motor circuit, and it is wired through the normally-open contact so loss of power also stops the car (safe failure mode).

</details>

<details><summary><b>Why a flyback diode across the relay?</b></summary>

When the coil switches off it produces a high-voltage spike that can damage the transistor. The 1N4007 gives that current a safe path.

</details>

<details><summary><b>Is it safe? What voltage is in the underground wire?</b></summary>

Only a low-voltage test signal from a 555 timer is used, so it is safe to demonstrate. A real system would inject the signal into a de-energised cable, never expose people to mains voltage.

</details>

<details><summary><b>How is this different from existing cable fault locators?</b></summary>

Professional tools such as time domain reflectometry measure the distance to a fault by timing a reflected pulse. They are accurate but expensive. Ours is a low-cost proof of concept that stops on the fault.

</details>

<details><summary><b>What are the limitations?</b></summary>

Short range and shallow depth, a weak steel probe, sensitivity to noise and light, and detection of complete breaks only. Each has a planned improvement.

</details>

<details><summary><b>How would you improve it for real-world use?</b></summary>

Use a tuned copper pickup coil, a microcontroller (Arduino or ESP32) for signal processing, GPS to log the fault position, a paint or flag marker, and phone alerts.

</details>

<details><summary><b>What is the cost of the prototype?</b></summary>

[Add your actual bill of materials total here.] It is low because it uses only common components.

</details>

## Repository Structure
```
.
|-- README.md                  (this file)
|-- docs/
|   `-- Project_Report.pdf     (full project report)
|-- images/
|   |-- prototype-front-view.jpg
|   |-- prototype-side-view.jpg
|   |-- prototype-top-view.jpg
|   |-- prototype-overhead-view.jpg
|   |-- sensing-circuit-closeup.jpg
|   `-- circuit-diagram.jpg
`-- video/                     (demo video or link)
```

## Demo
Prototype photos are in the **Prototype Photos** section above. Add a demo video link here.

## License
MIT License (add a LICENSE file) or choose your own.
