```mermaid
graph TD
    %% --- STYLE DEFINITIONS ---
    classDef firmwareStyle fill:#f57c00,stroke:#e65100,stroke-width:3px,color:#fff;
    classDef physicsStyle fill:#1565c0,stroke:#0d47a1,stroke-width:3px,color:#fff;
    classDef bridgeStyle fill:#2e7d32,stroke:#1b5e20,stroke-width:3px,color:#fff;
    
    %% --- PROCESS 1: THE BRAIN ---
    subgraph P1 ["PROCESS A: Firmware Execution"]
        SITL["ArduPilot SITL<br/>(Binary Executable)"]:::firmwareStyle
    end

    %% --- PROCESS 2: THE BODY ---
    subgraph P2 ["PROCESS B: Physics Simulation"]
        direction TB
        Plugin["ardupilot_gazebo<br/>(.so Shared Object Plugin)"]:::bridgeStyle
        Gazebo["Gazebo Harmonic<br/>(Physics Engine)"]:::physicsStyle
    end

    %% --- DATA FLOW: NETWORK (UDP) ---
    %% Step 1: ArduPilot sends commands and WAITS (Lockstep)
    SITL == "<b>1. UDP / Localhost</b><br/>Send PWM & Wait<br/>(Lockstep Trigger)" ==> Plugin

    %% Step 4: Plugin sends sensor data back, releasing the lock
    Plugin == "<b>4. UDP / Localhost</b><br/>Send IMU/GPS Data<br/>(Step Complete)" ==> SITL

    %% --- DATA FLOW: DIRECT MEMORY (C++ API) ---
    %% Step 2: Plugin applies forces inside Gazebo
    Plugin -- "<b>2. Direct API Call (Zero Copy)</b><br/>Apply Forces & Torques" --> Gazebo

    %% Step 3: Gazebo calculates physics
    Gazebo -- "<b>3. Direct API Call (Zero Copy)</b><br/>Return State (Pos/Vel/Accel)" --> Plugin
```
