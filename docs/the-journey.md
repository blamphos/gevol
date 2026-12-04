# GEVOL – The Journey

## It All Started with Listening

*Is it possible to build a system that reproduces sound with the same uncompromising quality as in a studio, but is still easy for everyone in the family to use?* This question came from a setup that was already quite close to achieving both.

In the spring of 2016, I had the opportunity to audition a pair of Genelec 8351A SAM monitors at home over a weekend. After connecting the monitors to my setup, the first thing I noticed was the overwhelming bass, which seemed to obscure everything else. I suspected that this was due to the proximity of the rear wall and the position of one of the monitors in a corner. With my previous floorstanding speakers, it had been easy to adjust the distance from the rear wall for more critical listening. Now the monitors were placed at either end of a wide TV stand, so I no longer had the same freedom. The monitors came with everything needed for room calibration: the GLM adapter (Genelec Loudspeaker Manager), a measurement microphone and the cables. I installed the GLM software on my laptop and performed my first room calibration. The change in sound was quite dramatic, to say the least. The calibration substantially reduced the low-frequency peaks caused by room modes, allowing the monitors to perform much closer to the way they had originally been designed to. I could now hear for myself what I had read in various reviews of the 8351A: well-made recordings sounded even better, and small details were effortless to pick out. I also gained a much better understanding of what monitors are meant to do as tools for audio professionals. Another pleasant surprise was that, despite the precise sound reproduction, I could listen without experiencing listening fatigue. The decision to buy a pair was made quite quickly, even though it was a fairly substantial investment. These were *the* speakers.

<p align="center">
  <img src="../assets/photos/system/glm-room-calibration.jpg" width="800">
  <br/>
  <em>An example of GLM room correction in a typical living room, showing the measured response (red), correction filter (blue) and corrected response (green) of a Genelec 8351A monitor.</em>
</p>

I had deliberately kept the listening setup as simple as possible. A Bluesound Node 2 streamer fed a digital signal to the monitors through an impedance-matching transformer, and the volume could be adjusted either from the Bluesound app or directly through Spotify Connect. In terms of usability, this was exactly what I wanted from a high-quality hi-fi system. Within a week of placing the order, I had my own pair of 8351A monitors at home and continued exploring the speakers and the finer points of room correction. I was very happy with my purchase, as I could now genuinely concentrate on just listening to music. Over time, however, I began to notice more and more often that at lower listening levels the bass seemed to lose too much of its weight and definition. Especially in the background sound of movies, the dynamics were no longer quite the same.

This made me think more closely about where in the signal chain the volume was being adjusted. I tried setting the digital output of the Node to a fixed level and moved the volume control to GLM. The difference was surprisingly large. At the same listening levels, the bass sounded much clearer, and the sound had its familiar sense of authority and ease again. After switching back and forth between the two modes a few times, it became clear to me that adjusting the volume through GLM gave better results at moderate listening levels. After that, I no longer wanted to go back to controlling the volume from the streamer. At the time, I did not yet have a complete technical explanation for what I had heard, but I suspected it had something to do with gain staging. It made me interested in gaining a deeper understanding of the digital audio chain and the factors affecting it. Over the years, this developed into a long-term subject of investigation of its own, which I have called *The Level Quest*.

Later on, I came across Genelec's own publications on gain staging, among others, which supported the approach I had taken. Since then, I have been trying to understand how the mastering of a recording, digital attenuation, signal processing, the characteristics of the speakers and the acoustics of the listening room together determine how much of the information in the original recording can actually be heard in a typical living room. Although I am still working towards a more complete understanding of this question, a practical solution had been found quite early on. This brought with it another problem: *how could I retain the usability of the streamer when the volume was no longer controlled by the streamer itself?*

<p align="center">
  <img src="../assets/photos/system/original-listening-setup.jpg" width="800">
  <br/>
  <em>The original listening setup in 2016, with a pair of Genelec 8351A monitors and a Bluesound Node 2 streamer.</em>
</p>

It was already possible to adjust the volume through GLM without a computer or the GLM software, as Genelec offered both a wired volume controller and a wireless remote control. What I found to be a major drawback, however, was that without a computer there was no way to see or check where the volume had last been set. With the output of the streamer now fixed, the previous volume setting of the monitors directly determined how loud the sound would be when playback started. Unfortunately, this led to a few rather unpleasant surprises along the way when the monitors suddenly started blasting at a very high volume. Being able to see the current volume level and adjust it before starting playback thus became a requirement for both usability and safety. It also had to be easy for any family member using the system.

Towards the end of 2017, I decided to tackle the following not-so-trivial problem: *Could I keep the volume control in the monitors, use our familiar TV remote to control the entire system and see the volume setting at a glance?*

## V1 — A Knob the Software Could Turn

The first major breakthrough came in early 2018 when I took a closer look at Genelec's wired volume controller. Using a multimeter, I found that electrically it was just an ordinary three-terminal analog potentiometer. Turning the knob simply changed the voltage seen by the GLM adapter, as the potentiometer acted as a voltage divider connected to an STM32 microcontroller inside the adapter. If the adapter expected a potentiometer, I could replace it with a digitally controlled one and essentially trick the adapter into thinking that someone had turned the knob. This was the first step towards controlling the GLM volume with an external device.

<p align="center">
  <img src="../assets/photos/v1/gevol-v1-potentiometer-study.jpg" width="400">
  <br/>
  <em>Pinout of the GLM adapter's 3.5 mm connector and measured potentiometer voltages at different GLM attenuation levels.</em>
</p>

The next step was to find out whether the control would work over the full range. I decided to use an MCP4161 potentiometer, whose wiper position could be set by an LPC1768 microcontroller over SPI. On the test bench, I recorded the gain reported by the GLM software alongside the corresponding wiper setting. The measurements showed that although the response was highly repeatable, it was not linear across the usable range, which in this setup extended from roughly −95 dB to 0 dB. Based on the measured response, I created a calibration that compensated for this nonlinearity, allowing the volume to be adjusted in approximately 1 dB steps. This was quite sufficient for my purposes.

<p align="center">
  <img src="../assets/photos/v1/gevol-v1-digital-potentiometer-linearity.jpg" width="600">
  <br/>
  <em>Measured relationship between the MCP4161 digital potentiometer's wiper code and GLM-reported gain, used to calibrate the volume control in GEVOL V1.</em>
</p>

An old Topfield set-top box already had three things I needed for my prototype: an enclosure, a four-digit 7-segment display and an IR receiver. There was no public documentation for the protocol used by the original display panel's 8052 controller, and I did not want to spend unnecessary time reverse engineering it. Instead, I removed the controller from the circuit board and built an adapter in its place. This allowed the LPC1768 microcontroller to drive the existing 7-segment display and sample the signal from the IR receiver. There was also enough room in the enclosure for the GLM adapter and the circuit board I had built around the LPC1768.

The Topfield thus found its way back onto the TV stand, but this time in a completely different role. This was the beginning of a system of its own, which I named GEVOL (GEnius VOLume), partly inspired by the Genelec name (GENius ELECtronics).

GEVOL's firmware had two tasks with quite different timing requirements. The IR pulses from the remote had to be sampled and the display refreshed at regular intervals. The IR commands had to be decoded and the volume setting updated as the commands arrived. I initially tried implementing these functions in separate threads under a real-time operating system, but synchronizing the threads added complexity without much practical benefit. In a simpler implementation, timers took care of the precise timing of the sampling and display refresh. The rest of the firmware was built around a single main loop that decoded the received IR commands, adjusted the digital potentiometer and updated the volume reading on the display.

During the summer of 2018, the experiment on the test bench eventually turned into a working device that I could use from the sofa. The TV remote now controlled the volume of the monitors through the GLM adapter, and I could see the current volume setting on the display. The digital audio still went straight from the streamer to the speakers, preserving the full dynamic range of the original signal.

<p align="center">
  <img src="../assets/photos/v1/gevol-v1-front-and-inside.jpg" width="800">
  <br/>
  <em>GEVOL V1 in June 2018 — the repurposed Topfield enclosure housing the original GLM adapter, LPC1768-based electronics and the working volume display.</em>
</p>

## V2 — How Do You Know When a Source Is Playing?

The next challenge was switching between digital audio sources. Going from listening to music to watching TV, for example, involved unnecessary fiddling far too often because the automatic input selection of the streamer did not always work the way I wanted it to. This made everyday use more difficult, especially for the rest of the family. I wanted GEVOL to act as a smart audio hub that would automatically select an input when playback started on one of the sources. The prototype of the next version could already switch S/PDIF inputs under microcontroller control, but I still had to figure out *when* the automatic switching should take place.

I started investigating this with an AK4118-based receiver board that had three digital inputs. After a few modifications, I was able to connect the board to the microcontroller over I²C. I could now read status information from the receiver, such as the signal lock status, sample rate and format. This looked promising at first, until I came across a fundamental problem: a source could continue sending valid S/PDIF frames even after playback had stopped. The receiver would remain locked even though the audio data contained nothing but digital silence. The lock status of the receiver alone was therefore not enough to identify an active audio source. GEVOL could have kept a silent input selected even when playback had started on another source.

<p align="center">
  <img src="../assets/photos/v2/gevol-v2-spdif-decoder-study.jpg" width="800">
  <br/>
  <em>Early handwritten design notes for the V2 digital audio routing system, exploring the S/PDIF signal paths and hardware control interfaces.</em>
</p>

The solution was to monitor transitions in the decoded serial audio signal from the receiver. By counting these transitions over a short period of time, the firmware could distinguish continuous digital silence from an active audio signal. In the final V2, an AK4113-based board took care of detection and status information, while a separate switching board routed the signal. Automatic input selection was now based on input activity and a defined order of priority. The system always selected the active source with the highest priority and switched to the next active source when the first one fell silent. I could still select the input manually whenever I wanted to.

The device could now switch inputs on its own, but I also needed to see which input it had selected. Whereas V1 only displayed the volume, the graphical TFT display of the new version allowed me to show the selected source alongside the volume and implement a separate view for input selection. Pressing or turning the rotary control could mean one thing in normal use and another when selecting an input. I modeled these situations using a state machine, so that the software could interpret the user's actions according to which view was active.

Both the input signal detection and the user controls were now generating events. A change in the signal and a selection made by the user on the front panel could occur almost simultaneously. Event handling and decision-making were centralized in one part of the software, where the user's selections took priority over automatic input selection. The display was then updated to reflect the new state of the system, showing the result of that decision.

The aluminum-cased V2 was completed in the spring of 2019 and replaced the V1 prototype built into the Topfield enclosure, which had served flawlessly in daily use for just under a year. In addition to controlling the volume of the monitors, GEVOL now took care of automatic source selection and gave the user more information about the state of the system.

<p align="center">
  <img src="../assets/photos/v2/gevol-v2-internal-layout.jpg" width="800">
  <br/>
  <em>Inside GEVOL V2 — a modular hardware implementation combining off-the-shelf boards with hand-built circuitry and point-to-point wiring.</em>
</p>

<p align="center">
  <img src="../assets/photos/v2/gevol-v2-final.jpg" width="800">
  <br/>
  <em>The completed GEVOL V2 in 2019, featuring an aluminum enclosure and a graphical TFT display showing the selected source, signal status and volume level.</em>
</p>

## V3 — From a Device to a Platform

They say that being too satisfied with something is the enemy of progress. I started thinking about other ways of controlling the device besides the front panel and the remote. My first experiments with networking on V2 showed that it was possible to control the device from a web browser, for example. Extending the networking capabilities would, however, have added considerable complexity to the existing microcontroller-based implementation. A Linux-based Raspberry Pi, on the other hand, offered a ready-made network stack, support for USB devices and the possibility of running streaming software alongside GEVOL. The question was mainly how to make use of these possibilities while keeping the familiar behavior of the device.

In the microcontroller-based implementation, sampling the state of the buttons, for example, was based on the precise timing provided by a hardware timer. An application running in Linux user space did not have the same timing guarantees. Instead of continuously sampling the state of the buttons, I made use of the input events provided by Linux, while keeping the decision-making of the system centralized in the application's main loop. Network and device operations could take place in separate threads that passed events to the main loop. Commands coming from a button on the front panel and those coming from a web browser could thus be handled in the same way by the application.

The experiments with modified receiver modules had shown me what I needed from the electronics for the digital inputs. In V3, I integrated the circuitry around the AK4113 into a main PCB that I designed myself and had manufactured by JLCPCB. Much to my annoyance, the Raspberry Pi could not communicate with the receiver chip on the first revision of the board because I had overlooked the hardware configuration of its control interface mode. With a small wire fix, I was able to set the chip to I²C mode and continue development with the same PCB. In the next revision of the board, the AES/EBU output was also integrated into the main PCB, and the display and user controls were placed on a dedicated front panel PCB.

<p align="center">
  <img src="../assets/photos/v3/gevol-v3-main-pcb-v1.0-with-aes-board.jpg" width="800">
  <br/>
  <em>The first revision of the custom GEVOL V3 main PCB mounted on a Raspberry Pi, still using a separate hand-built AES/EBU output board.</em>
</p>

The enclosure also became part of the design. I learned to use 3D CAD so that I could position the circuit boards, align the connectors on the rear panel and work out how to recess the display before the aluminum panels were machined. 

<p align="center">
  <img src="../assets/photos/v3/gevol-v3-enclosure-3d-design.jpg" width="800">
  <br/>
  <em>Early 3D CAD models of the GEVOL V3 enclosure, used to plan the mechanical integration of the electronics, display, controls and rear-panel connectors.</em>
</p>

Bringing the first V3 device into use, however, introduced some new challenges. Under certain conditions, touching the enclosure would cause an ESD disturbance that reset the AK4113. The device would then no longer recognize a digital signal until it was restarted. Fortunately, the root cause was found fairly quickly, and improving the grounding between the electronics and the enclosure eliminated the problem. The biggest design mistake on the hardware side, however, was that the copper trace carrying the 5 V supply to the Raspberry Pi on the main PCB was too narrow. This caused a voltage drop as the current consumption increased. Fixing this required soldering an additional power wire to the PCB in parallel with the original trace.

<p align="center">
  <img src="../assets/photos/v3/gevol-v3-final-assembly-inside.jpg" width="800">
  <br/>
  <em>The revised GEVOL V3 hardware, with a fully integrated main PCB and a dedicated front-panel PCB designed to fit the aluminum enclosure.</em>
</p>

The digital potentiometer had solved the original problem of volume control. With USB available, however, there was now an opportunity to see whether GEVOL could communicate directly with the GLM adapter. I monitored the traffic between Genelec's own software and the adapter to understand how they communicated with each other. Based on the protocol I had worked out, I implemented the control of the GLM adapter as a separate software component. GEVOL could now send volume and mute commands directly through the adapter. I could also control the standby and wake-up of the monitors. The monitors could now be controlled in the same way regardless of whether a command came from the front panel, the IR remote or the web interface.

Working out the GLM USB control protocol was one of the most significant breakthroughs in the development of V3. The limitations of the digital potentiometer were gone, and the entire volume range was now available in precise 0.5 dB steps. I nevertheless decided to continue using 1 dB steps in practice, while retaining the possibility of configuring the step size in the device settings if needed.

The last major step, taken later on, was to bring streaming functionality into GEVOL itself. I had already taken this possibility into account when designing the V3 main PCB by reserving an additional S/PDIF input for an internal audio source. I implemented the streaming functionality by integrating the GEVOL software into the Volumio 3 environment. The GEVOL plugin I developed for Volumio redirected volume commands to GLM instead of attenuating the audio signal through ALSA's software volume control. This gave me back a feature I had liked in my original Bluesound setup: I could once again adjust the volume directly from the streaming app, but the actual volume adjustment now took place in the monitors.

<p align="center">
  <img src="../assets/photos/v3/gevol-v3-final-assembly-with-spdif-hat.jpg" width="800">
  <br/>
  <em>GEVOL V3 with an S/PDIF audio HAT, routing the integrated streamer's digital output back to GEVOL's input circuitry.</em>
</p>

The first V3 device was completed in early 2021, replacing V2, which had served well for almost two years. That very same device is still in daily use as I write this, more than five years later. It has been very reliable, and the few occasions on which I have had to restart the device due to a problem have been related to Volumio OS. One of the strengths of the software architecture has been that over the years I have been able to extend the functionality of the device gradually without having to make changes to its electronics.

During 2021 and 2022, I also built a small number of additional units and sold them to fellow Genelec enthusiasts. However, with the COVID-19 pandemic and the resulting component shortages, the project took a somewhat lower priority for a while.

<p align="center">
  <img src="../assets/photos/v3/gevol-v3-rear-panel-final.jpg" width="800">
  <br/>
  <em>The rear panel of the completed GEVOL V3, showing the digital audio and system interfaces.</em>
</p>

<p align="center">
  <img src="../assets/photos/v3/gevol-v3-final.jpg" width="800">
  <br/>
  <em>The front panel of the completed GEVOL V3, featuring a graphical display, rotary control and illuminated status indicator.</em>
</p>

Although the original goals had now been achieved, development by no means ended there. Over the years, new ideas emerged about what GEVOL could become in the future and how its architecture could support those ideas.

## Built to Evolve

With V3 having proven to be a long-lasting and reliable solution, I gradually began thinking about the future of GEVOL from a slightly different perspective. Rather than adding new features, I became interested in how far I could develop the system without having to rebuild things that had already proven to work well.

This phase of development also marked the first time I used AI-assisted tools in the GEVOL project. They became a useful sparring partner for exploring architectural alternatives, reviewing design decisions and refining the implementation. Having designed and implemented the previous generations myself, I already had a thorough understanding of the system, which provided a solid foundation for making effective use of these tools.

By then, many ideas had matured, and it was time to look at the software architecture as a whole. The main objective of the refactoring was to clarify the responsibilities and scope of the components, as well as their ownership and dependencies. At the same time, this would improve the overall quality and maintainability of the software. The changes allowed me to define clear interfaces for the application core, making it possible to connect different user interfaces and hardware implementations to it in the future. This opens up possibilities for entirely new hardware configurations and development platforms.

The principle of centralized decision-making, which had worked well in earlier versions of the software, was further strengthened. In the revised architecture, a central control loop is responsible for managing the state of the system, while the other components report their observations or pass on requests for changes. The control loop applies the rules governing the system's behavior and forwards the updated state to the user interfaces. The decision on *when* to switch a source is made by the application. The device driver takes care of *how* to carry out the switch in hardware. The front panel follows the same division of responsibilities: for example, it translates the movement of the rotary encoder into a request for a change and displays the volume reported by the application.

One of the most significant structural changes concerned the state machine that had been introduced in V2. In the earlier implementation, event handling was partly tied to the active view of the user interface. In the revised architecture, the behavior of the state machine is instead based primarily on the internal operating mode of the application core. The role of the user interface is to pass events generated by user actions to the application and display the state information received from it.

With this change, the system logic is less dependent on the type of user interface used to control the device. The same application core can be used with different user interface implementations without having to implement the rules governing the system's behavior all over again.

```mermaid
flowchart LR
    UI[User Interfaces]
    INPUT[System Events]
    CORE[Application Core<br/>State, Logic & Policies]
    HW[Hardware Adapters]

    UI -->|User intent| CORE
    INPUT -->|Events| CORE
    CORE -->|State updates| UI
    CORE -->|Commands| HW
```

*Separation of application logic, user interfaces and hardware-specific implementations in the revised GEVOL architecture.*

Already during the development of V3, I had used a partially simulated environment to develop and test individual software components on Windows or Linux. Compiling the software and going through repeated development and testing cycles on the Raspberry Pi was quite slow, so using a host environment considerably sped up the development work.

As part of the architecture revision, I took the host simulation all the way. Hardware-specific components could now be replaced with simulated implementations without making any changes to the application core. This allowed me to develop and test the system logic and the user interface as a whole without the actual target hardware. With a display driver based on the SDL library, I could also work on the TFT display library, fonts and other graphics without a physical display. This was not a separate application built for simulation, but the same software with a different set of components.

In addition to the host simulation, I set up dedicated build nodes in a virtualized environment on a powerful desktop PC. This allowed me to cross-compile the software for different target platforms much faster than compiling it directly on the target hardware.

The revised architecture also offers some interesting possibilities for further hardware development. Using a platform with a native S/PDIF output, for example, would eliminate the need for a separate audio HAT (HiFiBerry Digi2 Pro). An independent microcontroller-based front panel would, in turn, allow me to use entirely new types of display modules and user interface technologies without significant changes to the application core.

The revised software has been tested on the existing V3 hardware, although the GLM control was not part of that particular test. More comprehensive validation in daily use is still ahead. Developing the architecture has not, however, required building a new generation of the device.

With the revised architecture, the development of GEVOL is no longer tied to individual hardware generations in quite the same way. The software and the physical device can be developed at different paces, and new technologies can be adopted without having to change the proven principles of how the system works. GEVOL can thus continue to evolve even as the technologies behind it change.

<p align="center">
  <img src="../assets/photos/v4/gevol-v4-design-draft.jpg" width="800">
  <br/>
  <em>A minimalist AI-assisted design concept for the next generation of GEVOL.</em>
</p>

## Back to the Living Room

Although GEVOL started as a hobby project, developing it has required persistence, focus and considered design decisions over the years. Much of the development work took place early in the morning or late at night, often after a full day at work. Sometimes finding a suitable solution involved a long period of investigation and experimentation, while at other times a seemingly difficult problem was solved fairly quickly by taking a systematic approach. Occasionally, the best thing I could do to move the project forward was to take a step back from it for a while.

Looking back, many of the key design decisions made during the project have proven to be sound. Keeping the digital audio signal unaltered, separating the signal and control paths and aiming for a simple but flexible architecture have been guiding principles throughout the different generations of the device.

Although the technical goals have guided the development from the beginning, the greatest personal reward has been the opportunity to broaden my skills and challenge myself in new and unfamiliar areas. What started as a fairly simple electronics experiment grew over the years into a project that combined electronics design, embedded systems, Linux, networking, software architecture and mechanical design. What I found particularly educational was learning how to make all these things work together.

There is a vast amount of information and ready-made solutions available for software development these days in the form of libraries and open-source projects. Quite often, however, a ready-made solution was missing some small detail or feature that was important for GEVOL. Early on in the project, I chose the somewhat more laborious path of designing and implementing the key solutions myself, as I could also learn more that way. Knowledge alone is of little use if you do not know how to apply it. I certainly do not claim to have reinvented everything, but by investigating and experimenting I found simpler ways to solve many problems that were better suited to this particular project.

Especially in embedded software development, one of my goals has also been reusability. The same functionality is often needed in other projects, particularly when working with similar development platforms. As part of this development work, I further developed my own hardware abstraction layer (HAL) library, with the aim of being able to use the same application code on different hardware platforms such as Raspberry Pi, ESP32 or STM32. This way, the development effort put into one project also benefits future projects.

The project also made it very clear to me how long the journey is from the first working prototype to a finished and refined device. You can produce a lot of code and get technical solutions working in a few evenings, but a proof of concept is only the starting point for actual product development. Turning GEVOL into a commercial product for a wider audience would introduce its own additional requirements, even though GEVOL is not really that far from it, especially in terms of functionality.

Now, when I listen to music in my living room, I hardly need to think about the technology that makes the system work. I can concentrate on what the whole project started with in the first place – listening to music and being able to use the system effortlessly.

The reward of the project has therefore been twofold: a reliable system for uncompromising sound reproduction, and the experience and understanding gained from building it, some of which I have also been able to apply in my professional life.

And to end with a classic cliché, I can honestly say that what mattered most was not just the finished device, but the journey I took to create it.

---

*This article is based on my original Finnish manuscript and project documentation, with AI-assisted editing and English translation.*
