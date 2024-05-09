### How Flippers Work

Flippers are fundamental components of a pinball machine, playing a crucial role in gameplay control and strategy. They are mechanical devices designed to launch or propel the pinball across the playfield by striking it with a rapidly moving paddle or arm. Here's how they work:

1. **Mechanical Construction:** Flippers typically consist of a few main parts: a bat-shaped paddle or arm, a pivot point or hinge, and a coil-driven mechanism known as a solenoid. The flipper's paddle is attached to a pivot point, allowing it to swing up and down like a see-saw. When activated, the solenoid rapidly pulls the flipper's paddle towards it, causing the flipper to rotate upwards and strike the pinball.

2. **Electrical Control:** The activation of flippers is controlled electronically, usually through a microcontroller such as an Arduino or dedicated pinball machine controller. When a player presses the flipper button, a signal is sent to the microcontroller, which in turn triggers the activation of the solenoid. The solenoid quickly pulls the flipper's paddle, creating the necessary force to propel the pinball.

3. **Timing and Precision:** Timing is crucial in flipper operation. Players must precisely time their flipper button presses to strike the pinball at the right moment, aiming to achieve specific objectives such as hitting targets, activating bonuses, or preventing the pinball from draining through the outlanes. Skilled players develop strategies for maximizing the effectiveness of flipper shots and controlling the ball's trajectory on the playfield.

4. **Gameplay Dynamics:** Flippers significantly influence the flow and pace of pinball gameplay. They introduce an element of skill and dexterity, requiring players to quickly react to the ball's movement and make split-second decisions. Well-designed flipper layouts provide players with a variety of shot opportunities, encouraging strategic play and rewarding precise flipper control.

In summary, flippers are essential components of pinball machines that enable players to interact with the game's mechanics and influence the trajectory of the pinball. Through a combination of mechanical design, electrical control, and player skill, flippers contribute to the dynamic and engaging gameplay experience that defines pinball.

---

### Design Components

- **Arduino Uno R3 Microcontroller:** Controls solenoid activation.

  <p align="center">
    <img src="https://github.com/marguerites20/PinballFlippers/assets/93600413/1215d82b-bd52-40de-bd79-804f74fced10" alt="Arduino Uno R3" width="300">
  </p>

- **Solenoid:** Propels the flipper to hit the pinball.

  <p align="center">
    <img src="https://github.com/marguerites20/PinballFlippers/assets/93600413/019d67f1-9092-4eba-95e9-ec704205ad3c" alt="Solenoid" width="300">
  </p>

- **Flipper Mechanism:** Includes flipper arm and attachment for solenoid.

  <p align="center">
    <img src="https://github.com/marguerites20/PinballFlippers/assets/93600413/b2d79c66-e5f0-4ce1-86d3-0b2581148b6e" alt="Flipper Mechanism" width="300">
  </p>

  <p align="center">
    <img src="https://github.com/marguerites20/PinballFlippers/assets/93600413/94f66b83-b782-4a52-b5e7-92d38ef57733" alt="Flipper Mechanism" width="300">
  </p>

### Electrical Components

- **Resistors:**
  - 220 Ohm resistor
  - 10 kOhm resistor

- **Pushbuttons:**
  - 1 pushbutton

- **Diodes:**
  - IN4001 diode

- **Transistors:**
  - TIP102 transistor (NPN)

- **Other Components:**
  - 5V solenoid
  - 12V 2A power supply AC adapter
  - Arduino Uno R3
  - USB cable
  - 12 wires

### Images of Electrical Components

<p align="center">
  <img src="https://github.com/marguerites20/PinballFlippers/assets/93600413/f8fd72b9-875a-4177-a07e-08b254a34c0f" alt="Resistors" width="300">
  <img src="https://github.com/marguerites20/PinballFlippers/assets/93600413/078a7d80-72ce-435c-b55d-ebada2a67ad1" alt="Pushbutton" width="300">
  <img src="https://github.com/marguerites20/PinballFlippers/assets/93600413/307fced0-d55b-411d-bcd4-494adc5ffb1d" alt="Diode" width="300">
  <img src="https://github.com/marguerites20/PinballFlippers/assets/93600413/307e8d8c-6aa0-4e2a-99d1-480dd30d0621" alt="Transistor" width="300">
  <img src="https://github.com/marguerites20/PinballFlippers/assets/93600413/6ea4e126-b2dd-4345-bb9e-8e8618f377ec" alt="Power Supply" width="300">
  <img src="https://github.com/marguerites20/PinballFlippers/assets/93600413/81a0c825-cf14-45d3-9444-9ed80a58196b" alt="Arduino Uno" width="300">
  <img src="https://github.com/marguerites20/PinballFlippers/assets/93600413/d7149e7e-2d23-4650-ac42-9e366b81264d" alt="Solenoid" width="300">
</p>


### Solenoids: Operation and Functionality

Solenoids are electromechanical devices that convert electrical energy into linear motion. They consist of a coil of wire wound around a core, typically made of iron, which becomes magnetized when current flows through the coil. This magnetic field creates a force that moves the plunger or armature connected to the core.

When current is applied to the solenoid coil, the resulting magnetic field attracts the plunger into the coil, causing it to move in the direction of the magnetic field. This movement is utilized in various applications, including pinball flippers, where the solenoid's rapid action propels the flipper arm to strike the pinball.

### Diode Across the Solenoid

In electrical circuits containing solenoids, a diode is often placed across the solenoid coil in a reverse-biased configuration. This diode, known as a flyback or freewheeling diode, serves to protect the circuit from voltage spikes generated when the solenoid is switched off.

When the solenoid is energized and then de-energized, the collapsing magnetic field induces a voltage spike in the coil. Without a diode, this spike can damage other components in the circuit. However, the diode provides a path for the current generated by the collapsing magnetic field to circulate harmlessly, protecting the circuit from damage.

---

### Execution

1. **Hardware Construction**
   - Integrated a pushbutton into the flipper mechanism withonline guidance.
                     + Here are some links that gave inspiration for the final design:

- [Control a Solenoid With an Arduino](https://www.youtube.com/watch?v=nwVRMU9grSI)
- [Arduino Lesson - Solenoid Control](https://www.youtube.com/watch?v=Yh3TLXihUps)
- [Let's Make Pinball](https://www.youtube.com/watch?v=P0dR5N7xC5c)


   - **Innovative Approach:** Brainstormed ideas and custom-designed a mounting mechanism.
   - **Custom Fabrication:** Utilized 3D modeling for integration and protection.

2. **Electrical Wiring**
   - Upgraded to a 12V power supply AC adapter for sufficient solenoid power.
   - **Problem Identification:** 5V from Arduino was insufficient for solenoid force.
   - **Solution Implementation:** Integrated 12V power supply with proper voltage regulation.

  <p align="center">
    <img src="https://github.com/marguerites20/PinballFlippers/assets/93600413/2b34c144-57f2-4196-a0fd-8187c2f8719f" alt="Electrical Components" width="300">
  </p>


3. **Software Integration**
   - Updated Arduino code for pushbutton and solenoid coordination.
   - **Optimization and Testing:** Ensured compatibility with hardware changes.


  <p align="center">
    <img src="https://github.com/marguerites20/PinballFlippers/assets/93600413/0d9b36bb-a96c-4bc1-a150-445eaa06b8d0" width="300">
  </p>


4. **Testing and Validation**
   - Comprehensive testing for functionality and reliability.
   - **Success and Satisfaction:** 12V power supply enhanced performance, resolving initial limitations.

### Flipper Images

- **Cardboard Flippers**

  <p align="center">
    <img src="https://github.com/marguerites20/PinballFlippers/assets/93600413/b40f934e-f3a4-49ce-b355-7b885a23351c" alt="Cardboard Flippers" width="400">
  </p>

- **Flipper Schematic**

  <p align="center">
    <img src="https://github.com/marguerites20/PinballFlippers/assets/93600413/7532541b-634c-48eb-9fb6-0b6fb0192745" alt="Flipper Setup" width="400">
  </p>

- **Flipper Implementation**
  - These images show the implementation of the flipper mechanisms into the final pinball machine.

<div align="center">
    <div style="display: inline-block; margin-right: 20px;">
        <img src="https://github.com/marguerites20/PinballFlippers/assets/93600413/f769c887-e702-4863-82c6-351fa51fa742" alt="Screenshot 1" width="400">
    </div>
    <div style="display: inline-block;">
        <img src="https://github.com/marguerites20/PinballFlippers/assets/93600413/593c3717-71d0-4cf3-91f6-e0c58c6c9879" alt="Screenshot 2" width="400">
    </div>
</div>

<p align="center">
    <img src="https://github.com/marguerites20/PinballFlippers/assets/93600413/0f53f681-06d0-4d9f-84ed-7ff21b7a1168" alt="Screenshot 3" width="400">
</p>


---

### 3D Modeling with Autodesk Fusion 360

3D modeling was used to make a casing for the solenoid, which is meant to fix the solenoid in place while it activates and pulls the flipper mechanism. Keeping the solenoid stationary was an important part of the design. The casing also creates space underneath the game field to protect the solenoid mechanism. 

The 3D model of the solenoid casing was created using Autodesk Fusion 360, a computer-aided design (CAD) software. Fusion 360 offers a comprehensive set of modeling, simulation, and rendering tools, making it ideal for designing complex mechanical parts.

Various features, such as dimensions, shapes, and assembly constraints, were defined using Fusion 360's intuitive interface in the design process. 

Once the 3D model was finalized, it was exported in a .stl file format for fabrication, enabling the creation of physical prototypes using 3D printing. 

- **Solenoid Casing - CAD**

  <p align="center">
    <img src="https://github.com/marguerites20/PinballFlippers/assets/93600413/c8c1e1c3-a089-4e7c-81a5-6e2ab9d73efa" alt="Solenoid Casing" width="400">
  </p>

### 3D Printing with Original Prusa Mini

The physical prototypes of the flipper assembly were created using the Original Prusa Mini 3D printer. The Prusa Mini is a compact and reliable 3D printer known for its ease of use and high-quality prints. Its open-source design and robust community support make it a popular choice among hobbyists and professionals alike.

With its intuitive interface and automatic calibration features, the Prusa Mini ensured consistent and precise printing of the flipper components. Its heated print bed and filament sensor further enhanced the printing process, resulting in durable and accurate prototypes ready for testing and integration into the pinball machine.

<p align="center">
  <img src="https://github.com/marguerites20/PinballFlippers/assets/93600413/9b1d999d-6ed4-42cd-a32c-e08dd151ded2" alt="Screenshot 2024-05-02 at 10 48 32 AM" width="400">
  <img src="https://github.com/marguerites20/PinballFlippers/assets/93600413/1392c8e8-9065-4a9a-886f-e1177ed7cb4d" alt="Screenshot 2024-05-02 at 10 48 44 AM" width="400">
  <img src="https://github.com/marguerites20/PinballFlippers/assets/93600413/7251a1c3-7096-49f0-a66a-d31fbfc8e785" alt="3D Model" width="400">
</p>

---

### Flipper Demos

SOLENOID: Watch the solenoid in action [here](https://youtube.com/shorts/xeH0o7qEMbc?feature=share).

TESTING: Watch testing of the flipper [here](https://www.youtube.com/shorts/vBTeoLElw1M).

IMPLEMENTATION: Watch some game testing [here](https://youtube.com/shorts/q-0z74U-QQc?feature=share).

FINAL GAME: Watch the final product [here](https://www.youtube.com/shorts/SJ58VDPdG3Y).

---

### Cost of the Project
This section provides a breakdown of the project's expenses, detailing the cost of various components and materials used in the construction of the pinball machine.

| Component                 | Quantity | Unit Cost (USD) | Total Cost (USD) |
|---------------------------|----------|------------------|------------------|
| Arduino Uno R3            | 2        | $25              | $50              |
| Solenoid                  | 2        | $9               | $18              |
| 12V 2A Power Supply       | 2        | $6               | $12              |
| USB Cable                 | 1        | $0               | $0               |
| 220 ohm Resistor          | 2        | $0.10            | $0.20            |
| 10 kOhm Resistor          | 2        | $0.10            | $0.20            |
| Pushbutton                | 2        | $2               | $4               |
| Diode (IN4001)            | 2        | $0.20            | $0.40            |
| Transistor (TIP102)       | 2        | $1               | $2               |
| 12 Wires                  | 2        | $5               | $10              |
| Cardboard                 |          | $0               | $0               |
| 3D Printing               |          | $0               | $0               |
| **Total Cost**            |          |                  | **$96.80**       |

### Hours and Time Spent
Here, you'll find a summary of the time invested in different project-related tasks, including design planning, research, assembly, coding, testing, and documentation.

| Task                              | Hours Spent |
|-----------------------------------|-------------|
| Design Planning                   | 3           |
| Research                          | 6           |
| Component Procurement             | 1           |
| Circuit Assembly                  | 1           |
| Mechanical Assembly               | 2           |
| Coding and Programming            | 0.5         |
| Testing and Troubleshooting       | 10           |
| Documentation and Reporting       | 4           |
| **Total Hours Spent**             | **27.5**    |


