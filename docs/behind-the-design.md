# GEVOL – Behind the Design

To understand how GEVOL works, it helps to first understand the problem it was designed to solve. The problem was originally discovered not by reading technical documentation, but by listening to music.

GEVOL is a digital audio system controller designed around Genelec SAM monitors. It combines the selection of multiple digital audio sources, monitor volume control and different ways of controlling the system. While it also includes an integrated streamer, the streamer itself does not define the way GEVOL works.

This article describes the key design decisions as they stand today. The hardware described here is the GEVOL V3 device in daily use, while the software architecture is based on the refactored codebase. Developing the architecture has not required building a new device, but comprehensive validation of the refactored software in daily use is still ahead. The history of the project is covered in a separate article, [The Journey](the-journey.md).

## Design Philosophy

In a living room audio system, the requirements for sound quality and ease of use can sometimes conflict with each other. In my own system, for example, I could not retain the convenience of the streamer while moving volume control to the monitors. The aim with GEVOL has been to bring these two goals together without requiring the user to understand the technical implementation of the system in everyday use.

**One of the key principles is to keep the routing of the digital audio signal separate from the control of its playback. Another is to eliminate as many manual operations as possible by letting the system take care of things it can reliably do on its own.** Watching TV, for example, should not require changing settings on different devices or using several remote controls.

Simplicity in this context does not mean a lack of features. Rather, it means that the behavior of the system is predictable and that its internal components have clearly defined responsibilities. Flexibility comes from being able to replace individual components or integrate new technologies without having to redesign solutions that have already proven to work.

## Two Separate Paths

When designing an audio system, it is worth considering where in the signal chain the different signal processing functions should be performed. If digital signal processing and room correction take place in the device feeding the speakers, it also makes sense to handle volume control there. Examples include the CamillaDSP-based FusionDSP plugin for Volumio, miniDSP audio processors with Dirac Live room correction, and Trinnov AV processors designed for demanding multichannel systems.

The approach in Genelec's SAM system is different. Signal processing is distributed across the monitors and subwoofers, while the entire system is calibrated and controlled centrally using GLM. The benefits of this architecture become particularly apparent in large multichannel systems, where the frequency responses, levels and timing of multiple speakers and subwoofers can be managed as a whole. In a two-channel stereo system, the corresponding functions are relatively easy to implement in a centralized audio processor as well.

In Genelec SAM monitors, volume control is the last stage of digital signal processing before D/A conversion. The idea behind GEVOL is to make use of this feature and feed the monitors with the digital audio signal at its original level. Adjusting the listening volume therefore does not change the signal level before the monitors' own signal processing takes place.

It is a question of gain staging throughout the playback chain, not a question of whether digital attenuation can be implemented well elsewhere. The effects of attenuation depend on factors such as the dynamic range of the recording, the available bit depth, the implementation of signal processing and the listening conditions. Rather than trying to solve all these questions with a new audio processing algorithm, GEVOL makes use of the capabilities already available in the system and avoids unnecessary attenuation in the signal chain.

GEVOL's external digital inputs are routed through the AK4113 receiver chip. Routing the digital audio to the output takes place in the hardware, so the GEVOL control application does not need to read or process PCM samples. The software running on Linux is responsible for selecting the input and controlling the volume at which the monitors reproduce the signal. Volume and mute commands are sent over USB to the GLM adapter, which communicates with the monitors through a separate control network.

In addition to the external audio sources, GEVOL also has an integrated streamer. Volumio 3 runs on the same Raspberry Pi as the GEVOL control application. The HiFiBerry Digi2 Pro provides a digital S/PDIF output for the streamer, which is connected to a fourth digital input reserved for this purpose when the main PCB was designed. From GEVOL's point of view, the streamer is therefore just another audio source.

The GEVOL plugin I developed for Volumio forwards volume commands from streaming apps to GEVOL. The audio signal is deliberately not attenuated using ALSA's software volume control. The user can still adjust the volume from the familiar streaming app just as in a system where the streamer itself handles the attenuation.

```mermaid
flowchart TB
    SRC["Digital audio sources<br/>(External / integrated streamer)"]
    ROUTER["AK4113<br/>Audio routing"]
    OUT["Galvanically isolated outputs<br/>(AES/EBU · S/PDIF)"]
    SAM["Genelec SAM<br/>(DSP and volume control)"]

    UI["Control interfaces<br/>(Front panel · IR · HTTP · Volumio)"]
    CTRL["GEVOL<br/>Control application"]
    GLM["GLM adapter"]

    SRC --> ROUTER --> OUT -->|AES/EBU| SAM

    UI -.-> CTRL
    CTRL -.->|Input selection| ROUTER
    CTRL -.-> GLM
    GLM -.->|Monitor control| SAM

```

*GEVOL's digital audio path (solid arrows) and the separate control path (dashed arrows). The audio signal is routed in hardware, while the application is responsible for controlling the system.*

## Smart Control, Simple Operation

In everyday use, the user does not normally need to select an audio source at all. **It is enough to start using the device you want to listen to, whether it is the TV, an external player (Blu-ray/CD) or GEVOL's integrated streamer.** GEVOL detects active audio sources and automatically selects the one with the highest priority. When that source is no longer active, the system switches to the next active source. If needed, the user can change the input priority order or select a source manually.

The fact that the receiver is locked to a digital audio signal does not necessarily mean that the source is playing audio. A source may continue to transmit a valid S/PDIF signal even when nothing is playing. For this reason, GEVOL monitors transitions in the receiver's decoded audio data signal and uses their activity to determine whether there is something to listen to on the input. This makes automatic source selection possible even when the audio source does not stop transmitting the digital signal.

The same way of thinking applies to power management. When there is no longer an active audio source, the digital output signal can be disabled. The monitors no longer receive a continuous stream of digital silence, allowing their own standby function (ISS) to take care of power saving. The monitors can also be put into standby or woken up separately through GLM.

The volume setting is shown on the front panel on a scale from 0 to 99, corresponding to attenuation from −99 to 0 dB in 1 dB steps. The number on the display represents the volume setting of the system, not a measurement of the sound pressure level at the listening position. What matters is that the setting can be checked and adjusted before playback even starts.

In addition to the rotary control on the front panel, the system can be controlled with an IR remote using learned commands, from a web interface or through the HTTP API. With the integrated streamer, volume commands from streaming apps follow the same control model. Regardless of how the system is controlled, the aim is for it to behave in the same way and for all user interfaces to show consistent information about its state.

## Hardware Architecture

The GEVOL V3 hardware is based on a Raspberry Pi 3B+, a main PCB and a separate front-panel PCB, both of which I designed myself. The Raspberry Pi offered a ready-made Linux network stack, USB support and the necessary peripheral interfaces. These make it possible to integrate external systems and run a streamer on the same platform without having to implement a separate microcontroller-based networking solution.

The main PCB contains the digital audio receiving and routing circuitry built around the AK4113, the inputs and output stages, and the power supply circuitry. The monitors can be connected directly via AES/EBU without requiring an external impedance-matching transformer in the signal path. The board also includes an S/PDIF output and a provision for connecting the integrated streamer's digital output.

Both digital audio outputs, AES/EBU and S/PDIF, are galvanically isolated. This helps prevent ground loops through the audio connections and reduces interference caused by differences in ground potential between devices.

Having a dedicated front-panel PCB made the mechanical integration of the electronics more straightforward. The display, rotary control, buttons, IR receiver and indicator LEDs are all located on the front panel, and the two boards are connected by a single flat cable. This has made the device easier to assemble and allows the physical implementation of the front panel to be developed independently of the main PCB.

<p align="center">
  <img src="../assets/photos/v3/gevol-v3-final-assembly-inside.jpg" width="800">
  <br/>
  <em>The internal layout of GEVOL V3, with the main PCB and a separate front-panel PCB designed to fit the aluminum enclosure.</em>
</p>

The PCBs were designed using EasyEDA and manufactured by JLCPCB. Custom-machined front and rear panels for an off-the-shelf aluminum enclosure define the physical layout of the boards and connectors. The hardware is therefore not just a collection of interconnected modules; the electronics and mechanical parts were designed to fit together.

Key specifications of the current hardware:

| Feature | Implementation |
| --- | --- |
| Supported platform | Raspberry Pi 3B+ |
| External digital inputs | 2 × coaxial S/PDIF, 1 × optical S/PDIF |
| Internal digital input | S/PDIF, reserved for the streamer |
| Digital outputs | AES/EBU and S/PDIF |
| Audio format | PCM, up to 24-bit / 192 kHz |
| Validated sample rates | 44.1 / 48 / 88.2 / 96 / 176.4 / 192 kHz |
| Monitor control | Genelec GLM USB adapter |
| Local user interface | Graphical TFT display, rotary control, buttons and IR |
| Integrated streamer | Volumio 3, HiFiBerry Digi2 Pro |

## Software Architecture

The most important boundary in the GEVOL software architecture is not between the user interface and the rest of the application, but between the rules that govern the behavior of the system (*policy*) and the mechanisms used to implement them (*mechanism*). The idea is that changing the hardware or the user interface does not in itself change the way the system behaves.

The application core owns the runtime state of the system. This includes, for example, the selected source, the automatic input selection mode, input activity, volume and mute settings. Other components do not change these independently. Instead, system events are handled centrally by a single control loop.

An event is used to communicate an observation or a request for an action initiated by the user. For example, detecting activity on a digital input is not yet a decision to switch to that input. The control loop uses the current information about the inputs and their priorities to decide which source should be selected. Only then does it ask the device driver to carry out the selection in the hardware.

Thanks to this separation of responsibilities, the rules for automatic input selection can be defined and tested without the actual digital audio receiver chip. Likewise, the receiver could later be replaced with a different implementation without having to implement these rules again.

The user interfaces follow the same principle. The front panel translates the movement of the rotary control into a request for a change, but the actual volume setting and the rules related to it are the responsibility of the application core. Once it receives the updated system state, the front panel can present the new volume level in its own way. The web interface uses the same state and presents it in its own format.

```mermaid
flowchart TB
    UI["Front panel and HTTP API"]
    SVC["Services<br/>IR, S/PDIF and other observations"]
    EQ["Event queue"]
    CORE["Application core<br/>Central control loop,<br/>runtime state and application logic"]
    DRV["Device drivers and platform-specific implementations"]
    HW["Physical hardware"]

    UI -->|Action requests| EQ
    SVC -->|Observations and events| EQ
    EQ --> CORE
    CORE -->|State updates| UI
    CORE -->|Service scheduling and control| SVC
    CORE -->|Device control through interfaces| DRV
    SVC -->|Hardware status queries| DRV
    DRV <--> HW
```

*The conceptual structure of the software architecture. The application core is responsible for the state and behavior of the system, while the services, user interfaces and device drivers each have their own clearly defined responsibilities.*

The scheduling of recurring service tasks has also been centralized. The application running in Linux user space does not require response times in the microsecond range, as the digital audio signal is routed independently of the application. What matters instead is that events are handled consistently and that the order of state changes is easy to understand.

This kind of structure makes the behavior of the system easier to follow. Rather than looking for possible problems in the dependencies between parallel threads or user interfaces, the first thing to look at is what events enter the system and what state changes they cause.

## Designed to Last

For a long time, one of my goals in embedded systems development has been to make the application as independent of the target hardware as possible. If the application logic can be developed and tested on a desktop computer, there is no need to have the physical device available, compile the software on the target or transfer a new software version to it for every change.

In the refactored GEVOL software, the hardware-specific implementations are selected when the application is assembled. The interfaces used by the application core and services remain the same whether they are backed by real hardware or simulated implementations. In my development environment, the application can be run on either Windows or Linux. The TFT display, for example, can be replaced by an SDL-based display, and changes in digital input status can be generated by a simulated receiver. The application logic and event handling are the same as on the target hardware.

Host simulation does not, of course, replace validation on the actual hardware. Electrical characteristics, physical bus timing and all possible interactions with external devices cannot be verified in a simulated environment. The architecture does, however, allow the entire application logic to be developed and tested without the physical target hardware.

Development has also been sped up by using virtualized cross-compilation environments. The software can be compiled for different target platforms on a more powerful computer, and the actual hardware implementation can then be tested separately. The next logical step is to extend the host environment with automated system-level tests, allowing the system's application logic and interfaces to be tested in a repeatable manner.

Future hardware choices are no longer tied as closely to individual components. For example, using a platform with a native S/PDIF output could eliminate the need for a separate audio HAT. I have already evaluated this possibility on the Libre Computer AML-S905X-CC (Le Potato) board, but it still needs to be integrated into GEVOL and validated. It is also an interesting option from a component cost perspective, as an entire single-board computer (SBC) can be bought for the price of the HiFiBerry Digi2 Pro board alone. Using newer and more powerful Raspberry Pi models is not necessarily justified either, given GEVOL's relatively modest computing requirements.

Another interesting possibility is a front panel running on its own microcontroller, forwarding action requests to the application and receiving system state information in return. This would allow the front-panel technology and user interface to be developed independently of the main hardware platform.

A further direction I find technically interesting would be to implement digital audio reception, routing and transmission using an FPGA. This would allow me to design the functions currently handled by a dedicated audio receiver chip myself and reduce the dependency on specialized components made for a particular purpose. Although such a solution would not necessarily be cheaper in terms of component costs, it would provide much more freedom for further hardware development and an opportunity to deepen my understanding of digital audio and FPGA design.

One feature that could further improve the usability of the system would be to integrate a Bluetooth headphone output into GEVOL. When the headphones connect, the system would automatically switch to headphone listening and put the monitors into standby. Automatic audio source selection would continue to work as normal. When the headphones are switched off, the system would return to normal operation without any additional action from the user. **The user's actions themselves indicate what they want to do, and it is the system's job to take care of the rest.**

Throughout the development of GEVOL, I have tried to keep the technical solutions as simple as the system requirements allow. Part of what makes the system long-lasting is that its key design decisions are not tied to a particular physical display, user interface, PCB or hardware platform. If any of these changes, the idea is not to start the design all over again.

In the end, however, the success of GEVOL is measured by how it works in everyday use. A well-designed system does not force the user to think about the technology behind it, but lets them focus on what the system was built for in the first place.

---

*This article is based on my own design experience and the project's technical documentation. AI was used in drafting and editing the article and in translating it into English.*
