```mermaid
graph TD
    %% Define Styles for visual clarity
    classDef cubeStyle fill:#f90,stroke:#333,stroke-width:4px,font-weight:bold;
    classDef jetsonStyle fill:#2196f3,stroke:#0d47a1,stroke-width:2px,color:#fff;

    %% --- GROUND STATION BLOCK ---
    subgraph GCS ["GROUND STATION (GCS)"]
        TX16S["RadioMaster TX16S MKII"]
        Laptop["GCS Laptop<br/>(Mission Planner)"]
        VRX["RC832 Receiver"]
        Grabber["USB Video Grabber"]
        Ant_RX["Foxeer Lollipop RX"]
    end

    %% --- AIR UNIT BLOCK ---
    subgraph AIR ["TILTROTOR AIR UNIT"]
        Cube["Cube Orange+"]:::cubeStyle
        Jetson["Jetson Orin Nano"]:::jetsonStyle
        Here4["Here 4 GNSS"]
        Airspeed["Matek DLVR Airspeed"]
        RP4TD["RP4TD Receiver"]
        Gimbal["Gimbal Camera"]
        FPV_Cam["Foxeer T-Rex"]
        VTX["Rush Tank Solo"]
        Ant_TX["Foxeer Lollipop TX"]
    end

    %% --- CONTROL PATH LINKS ---
    %% English comment: Control link via ExpressLRS
    TX16S -.-> |"RF Link<br/>2.4GHz ELRS"| RP4TD
    RP4TD --> |"4-wire Cable<br/>CRSF Protocol"| Cube

    %% --- DATA & NAVIGATION LINKS ---
    %% English comment: Dual DroneCAN nodes for navigation
    Here4 <--> |"4-wire Cable<br/>DroneCAN Protocol"| Cube
    Airspeed <--> |"4-wire Cable<br/>DroneCAN Protocol"| Cube
    
    %% English comment: High-speed telemetry and vision
    Jetson <--> |"3-wire Cable<br/>MAVLink 2.0"| Cube
    Gimbal <--> |"Ethernet Cable<br/>RTSP Stream"| Jetson
    
    %% --- VIDEO PATH (PILOT FPV) ---
    %% English comment: Analog low-latency flight video
    FPV_Cam --> |"3-wire Cable<br/>Analog Video"| VTX
    VTX --- |"SMA Connector<br/>RF Signal"| Ant_TX
    Ant_TX -.-> |"RF Link<br/>5.8GHz Signal"| Ant_RX
    Ant_RX --- |"SMA Connector<br/>RF Signal"| VRX
    VRX --> |"AV Cable<br/>CVBS Signal"| Grabber
    Grabber --> |"USB Port<br/>UVC Class"| Laptop

    %% --- TELEMETRY & SECONDARY VIDEO ---
    %% English comment: Long-range digital data link
    Jetson -.-> |"WiFi-LTE Link<br/>MAVLink & Video"| Laptop
```
