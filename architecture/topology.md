```mermaid
graph TD
    %% --- STYLE DEFINITIONS (HIGH CONTRAST) ---
    %% Flight Controller (Orange -> Darker Orange for contrast)
    classDef cubeStyle fill:#f57c00,stroke:#e65100,stroke-width:3px,color:#fff;
    
    %% Mission Computer (Blue -> Darker Blue)
    classDef jetsonStyle fill:#1565c0,stroke:#0d47a1,stroke-width:3px,color:#fff;
    
    %% Radio Electronics (Green -> Dark Green)
    classDef radioStyle fill:#2e7d32,stroke:#1b5e20,stroke-width:2px,color:#fff;
    
    %% Antennas (Purple -> Deep Purple)
    classDef antennaStyle fill:#7b1fa2,stroke:#4a148c,stroke-width:2px,color:#fff;
    
    %% NEW: IT/Laptop (Dark Slate Grey instead of White)
    classDef laptopStyle fill:#546e7a,stroke:#263238,stroke-width:3px,color:#fff;
    
    %% CHANGED: Peripherals (Was Light Grey -> Now Teal for visibility)
    classDef periStyle fill:#00acc1,stroke:#006064,stroke-width:2px,color:#fff;
    
    %% Adapter (Pink/Purple dashed)
    classDef adapterStyle fill:#f8bbd0,stroke:#c2185b,stroke-width:2px,stroke-dasharray: 5 5,color:#000;


    %% --- GROUND STATION BLOCK ---
    subgraph GCS ["GROUND STATION (GCS)"]
        TX16S["RadioMaster TX16S MKII"]:::radioStyle
        Laptop["GCS Laptop<br/>(Mission Planner)"]:::laptopStyle
        Skydroid["Skydroid UVC Receiver"]:::radioStyle
        Ant_RX["Foxeer Lollipop RX"]:::antennaStyle
        Adapter(SMA-F to RP-SMA-M Adapter):::adapterStyle
    end

    %% --- AIR UNIT BLOCK ---
    subgraph AIR ["TILTROTOR AIR UNIT"]
        Cube["Cube Orange+"]:::cubeStyle
        Jetson["Jetson Orin Nano"]:::jetsonStyle
        Here4["Here 4 GNSS"]:::periStyle
        Airspeed["Matek DLVR Airspeed"]:::periStyle
        RP4TD["RP4TD Receiver"]:::radioStyle
        Gimbal["Gimbal Camera"]:::periStyle
        FPV_Cam["Foxeer T-Rex"]:::periStyle
        VTX["Rush Tank Solo"]:::radioStyle
        Ant_TX["Foxeer Lollipop TX"]:::antennaStyle
    end

    %% --- CONTROL PATH LINKS ---
    %% Control link via ExpressLRS
    TX16S -.-> |"RF Link<br/>2.4GHz ELRS"| RP4TD
    RP4TD --> |"4-wire Cable<br/>CRSF Protocol"| Cube

    %% --- DATA & NAVIGATION LINKS ---
    %% Dual DroneCAN nodes for navigation
    Here4 <--> |"4-wire Cable<br/>DroneCAN Protocol"| Cube
    Airspeed <--> |"4-wire Cable<br/>DroneCAN Protocol"| Cube
    
    %% High-speed telemetry and vision
    Jetson <--> |"3-wire Cable<br/>MAVLink 2.0"| Cube
    Gimbal <--> |"Ethernet Cable<br/>RTSP Stream"| Jetson
    
    %% --- VIDEO PATH (PILOT FPV) ---
    %% Analog low-latency flight video via UVC
    FPV_Cam --> |"3-wire Cable<br/>Analog Video"| VTX
    VTX --- |"SMA Connector<br/>RF Signal"| Ant_TX
    Ant_TX -.-> |"RF Link<br/>5.8GHz Signal"| Ant_RX
    Ant_RX --- |"SMA Connector"| Adapter
    Adapter --- |"RP-SMA Connector"| Skydroid
    Skydroid --> |"USB Cable<br/>UVC Class Stream"| Laptop

    %% --- TELEMETRY & SECONDARY VIDEO ---
    %% Long-range digital data link
    Jetson -.-> |"WiFi-LTE Link<br/>MAVLink & Video"| Laptop
```
