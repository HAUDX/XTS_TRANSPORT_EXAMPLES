
# XTS_TRANSPORT_EXAMPLES: 
## The Execution Vault
## The Facades
## The Tickets

### Introduction to The Examples 
- Welcome to the deployment architecture. 
- The examples contained within this repository are not theoretical exercises.
- Most examples provided here are derived from a physical, production-ready machine currently operating in the field.
- Some examples are case studies from POC designs, which later were changed/adapted by users.
- The examples shall illustrate the multi layered approach when dealing with complex transport logic and asynchronous command issuing.
- All examples are built upon the same basic ctrl/state handshakes.
- All examples are ready to run in simulation.
- The *EXTERN* examples follow a 3 PLC setup to illustrate separation and command ownership.

This repository serves as the blueprint for translating the XTS_TRANSPORT_LAYER into physical mechatronic reality. 
- Architectural Philosophy: **The Diplomat Pattern**
  - All examples enforce a strict division between **[APPLICATION]** and **[XTS]** environments/folders.
  - **[XTS_DEMO_11_MC]** based on MoverController; this is the entry level example, ready to run, showcasing the base implementation all other examples use.
  - **[XTS_DEMO_12_MC]** based on MoverController; this is the entry level example that showcases the 2-PLC approach. This might be helpful if you intend to use the transport layer via a network or fieldbus.
  
- The architecture operates on the principle of strict namespace encapsulation. 
  - The core TcGVL (Global Variable List) files are treated as sovereign territory. 
  - No external logic is permitted to read or write to this territory directly.
  - Instead, communication requires a "diplomat"—a strictly defined Facade or Interface.
  - The lowest layers of the framework (ST_STATION_CTRL/STATE and ST_MOVER_CTRL/STATE) already possess this diplomatic core, 
    allowing external layers like C++ applications (any application that may use ADS) to plug into the system without ever risking cycle time violations (Exceed counter - online tab of the PLC task).
  - Any cyclic application may be connected via MAPPING procedures (fieldbus, EAP).
  - Any non-cyclic application may be connected via ADS.
  - Hybrid access possible
    - →  A middleware layer to organize access (switching between ADS and cyclic mapping) keeps the base layer unchanged
      - The most suitable examples would be the EXTERN examples, since they are fully separated and ready to use.

- The architecture relies on linked lists for information transport
  - Stations: the linked list is embedded in the base layer of the stations. A closer look you want to take? Read "02_XTS_TRANSPORT_LAYER_Stations.pdf".
  - Processes: the linked list is a prepared tool for you to use. A closer look is what you truly desire? Look inside the examples.
  - Examples for stations that handle the mover tickets based on handshake and movement; any example in here will show you.
  - Example for processes handling tickets for a range of stations on the process level: **[XTS_DEMO_EXTERN_RECTANGLE_169]**

## I. Encapsulation & Agnostic Routing
These examples illustrate how to command the physical track from an abstracted, agnostic IT or Process layer.
- **[XTS_DEMO_EXTERN_CONFIG_SIMULATION]**
  mid-size feasibility study that uses 4 transport primitives: DistributorByQueue(1 to 1), ProcessByQueue(1 to 1), DistributorByTicket(1 to m), ProcessByTicket(m to 1).
  3-PLC setup with configuration structures and startups, this way a fully configurable system of these 4 transport primitives can be run.
  If you leave enough room in the station datafield you can design systems that are capable of switching topology designs without compilation of the transport layers (ExternControl & XtsTransport)
  The separation into PLCs illustrates the separation and fractal design idea, putting it all into one or two PLCs might be helpful for you, from my experience, there is not a single setup that fits all.
- **[XTS_DEMO_EXTERN_RECTANGLE_144 / XTS_DEMO_EXTERN_RECTANGLE_169]:** A triple-PLC case study of sending sparse bitmasks (tickets) via a central message pipeline into the Instance-transport-primitives with 160 stations grouped into 17 Collectors and Instances and 144/169 movers. 
  This demo features example code in the top most layer, use it, misuse it, build from it. The tickets are serialized at the PLC border and added at the tail once the border is crossed.
  The station placement and bitmask handling show lot size 1 functionality is available.
  The mover nest mask may also be changed due to Lot 1 requirements.
  The demo consists of standstill and continuous processes based on the different handshake routes a StationProcess offers. 
  The continuous processes do not require any axis synchronisation, hence this hybrid, station-based approach for continuous work (e.g., scanners, cameras, cleaners). 
  The project uses a **triple-PLC approach (XtsTransport, ExternControl, TowerControl)**, with higher levels of abstraction for grouping stations, which is implemented in the ExternControl PLC.

- **[XTS_DEMO_EXTERN_RECTANGLE_196]:** A triple-PLC case study including Station masking for each process batch and Nest masking for ConfiguredStopCount stations within a process. The NestMask is equal for all substations in a process, this prevents geometric deadlock.
  The top layer is feeding station targets and nest targets via tickets. Deterministic same cycle delivery of the ticket. managing 19 processes.
  Lot 1 functionality for each batch that has to enter a process.
  This demo exists as benchmark for avg. execution times. The ExternControl and TowerControl PLCs run in a stable two digit µs time frame (14-30 µs). The static use of processor time can be checked by running all high density examples in this repository.

- **[XTS_DEMO_EXTERN_108]:** deprecated and removed as high speed / high density example.
  
- **[XTS_DEMO_EXTERN_SIMULATION]:** A triple-PLC case study demonstrating high-layer abstraction. PLC TowerControl commands ExternControl and XtsTransport PLCs via TwinCAT mapping. 
  Utilizes the ExternControl PLC with Instance-transport-primitives for rapid product flow analysis. I use this as a base for transport simulations, in order to estimate a desired output with different process layouts.
  The station mask for parallel stations may be changed after each mover lifecycle in the station.
  The mover nest mask may also be changed due to Lot 1 requirements.

- **[XTS_DEMO_EXTERN_STATION_PRIMES]:** A triple-PLC simulation study which handles processes consisting of a prime number station count. Pseudo random bitmask shredding in the mock-up class fb_DisposableHeros.
  This example shows that **working on demand and demanding work is syntactically the same** for the architecture.
  The station mask for parallel stations may be changed after each mover lifecycle in the station.
  The mover nest mask may also be changed due to Lot 1 requirements.


## II. High-Throughput Mechatronics
These examples contain the blueprints for building high throughput kinetic environments and managing multi-station handshakes.
- **[XTS_DEMO_SIMULATION]** - Only 3 m RailLength and a few stations with nests and parallel stations

- **[XTS_DEMO_GEAR_IN_POS_CA]:** Advanced Kinematic Synchronisation. Utilizes the ST_MOVER_CTRL / ST_MOVER_STATE. 
  Demonstrates a precise gear-in sequence for individual movers, actively verifying the SyncDistance of the MasterAxis before releasing the mover via the sovereign GVL_XTS.

## III. Foundational Handshakes & State Control 
The baseline examples for starting, stopping, and clearing a transport application safely.

- **[XTS_DEMO_11]:** Basic Station Handshakes. Demonstrates the basic MAIN_APP(PRG) procedures for track startup and station operation. 
  MAIN_APP(PRG) is used for running the handshakes in.
  Illustrates the strict sequential gating: waiting for MAIN.eInit = PROGRESS_DONE before any physical movement is permitted.
  Shows exact manual override procedures (bStart, bReset) for safely clearing groups and halting movement.
  This example is the template for all examples in the entire repository. Advanced components, such as Process Collectors (fb_ProcessCollector) and complex routing instances (fb_Instances), are built upon these exact same interfaces.

- **[XTS_DEMO_12]:** Basic Station Handshakes. Demonstrates the basic MAIN_APP(PRG) procedure in the second PLC (ExternControl) for track startup and station operation. 
  MAIN_APP(PRG) is used for running the handshakes in.
  Illustrates the strict sequential gating: waiting for MAIN.eInit = PROGRESS_DONE before any physical movement is permitted.
  Shows exact manual override procedures (bStart, bReset) for safely clearing groups and halting movement.
  Separation into 2-PLC solution enforces clear interfaces and prevents dirty hacks around facades and interfaces.
  This example is the template for all examples in the entire repository. Advanced components, such as Process Collectors (fb_ProcessCollector) and complex routing instances (fb_Instances), are built upon these exact same interfaces.


## IV. The Digital Twin & Observability
**Risk-reduction** through virtual commissioning.
All projects run in simulation and are prepared to be used as a **digital twin**.
- **[XTS_DEMO_EXTERN_SIMULATION]:** Automated Virtual Commissioning. Start simulating the transport systems before a single piece of iron is cut.
  Features fb_Simulation for grouping XTS Station ranges, allowing synced handling (e.g., process multiplication) and automated handshakes using TON timers to simulate process duration (dwell time).

- **[scope]:** The Diagnostic Ledger. Included TwinCAT Scope projects configured specifically for recording and validating the signals of Stations and Processes, 
  providing a chronological narrative of mechatronic behavior.


#### The Final Step:
- Institutional Transfer **[TR3056 Beckhoff Training]**
- The architecture is fully documented, but true internalized architecture requires dialogue. 
- **Join me in Nuremberg at the TR3056 training.**


