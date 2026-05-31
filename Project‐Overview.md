# Project Overview: Universal Hardware Controller (STM32MP157F-DK2)

## 🎯 1. Project Goals and Motivation
The objective of this project is to build a unified hardware controller using an asymmetric multiprocessing (AMP) architecture. The system will aggregate low-level device control, expose local and cloud connectivity, and feature a rich on-board user interface.

graph TD
    %% Nodes Configuration
    Cloud["☁️ Cloud IoT Infrastructure<br>(AWS/Azure Core / RAUC OTA Deployer)"]
    
    subgraph Board ["STMicroelectronics STM32MP157F-DK2 Discovery Board"]
        direction TB
        
        subgraph A7 ["Cortex-A7 Hybrid Core (OpenSTLinux)"]
            UI["📺 Local Framebuffer UI<br>(Qt / TouchGFX)"]
            WS["🌐 WebSockets Engine<br>(Mobile App Gateway)"]
            OTA["🔒 Deployment Service<br>(RAUC Client)"]
        end

        subgraph M4 ["Cortex-M4 Coprocessor (Bare-Metal / FreeRTOS)"]
            Drivers["🔌 Low-Level Hardware Drivers"]
            Sensors["🎛️ Sensor Data Aggregation"]
            Actuators["⚙️ Real-Time Actuator Logic"]
        end

        %% IPC Channel
        A7 <===> |"Inter-Processor Link (OpenAMP / RPMSG)"| M4
    end

    Mobile["📱 Mobile Application<br>(Low-Latency System Controller)"]

    %% External Interface Mappings
    Cloud <===> |"Secure MQTT / HTTPS"| OTA
    Mobile <===> |"Wi-Fi / Bluetooth"| WS

    %% Styling Elements
    style Cloud fill:#f5f5f5,stroke:#333,stroke-width:2px;
    style Board fill:#ffffff,stroke:#007acc,stroke-width:2px;
    style A7 fill:#e1f5fe,stroke:#0288d1,stroke-width:1px;
    style M4 fill:#efebe9,stroke:#5d4037,stroke-width:1px;
    style Mobile fill:#f1f8e9,stroke:#558b2f,stroke-width:2px;
