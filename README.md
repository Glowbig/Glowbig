# Adrián Estrada Ríos

**Mechatronics & Software Engineer** | Industrial Automation & Control | IoT & Embedded Systems | Industry 4.0 | AI-Driven Solutions

I connect machinery, electronics, data, and enterprise systems. My work goes from the plant floor (PLCs, drives, ESP32 terminals) to the software that runs on top of it (APIs, databases, web platforms).

Medellín, Colombia · [LinkedIn](https://www.linkedin.com/in/adrianestradarios)

## Selected work

| Project | Problem | Solution | Result |
|---|---|---|---|
| **Enterprise ERP Platform** | Seven business areas worked on fragmented legacy systems | Centralized, modular web platform, built as sole developer | In production, used by about 20 employees (30% of the company) |
| **Industrial IoT Terminal** | No real-time data on machine production or downtime | ESP32 terminal connected to a Delta HMI over Modbus RTU/RS-485, with OTA updates | Production, downtime, and causes recorded in real time, with automatic TEEP and alerts |
| **Database Modernization** | Data spread across Microsoft Access and MySQL | 125+ migration scripts to SQL Server, each with its own rollback | Migrated without stopping operations |
| **Industrial Automation & Control** | Presses with disabled electronic functions and obsolete parts | Electronics recovery, PLC and drive diagnostics, 3D-printed spare parts | Machine functions restored and print quality controlled at high speed |
| **Kolcha** (personal) | Personal transactions scattered across bank SMS and email | Android app that uses AI to interpret and categorize them into a COP and USD budget | Working product with its own admin panel |
| **claude-setup** (personal) | AI development environments are hard to reproduce safely | Installer for agents, rules, and MCP servers, with secret protection and security scanning | Same environment, rebuilt on another machine |

The code behind these projects is private: the first four belong to my employer, and the personal ones are not public yet.

## IoT terminal at a glance

```mermaid
flowchart TD
    M[Bag-sealing machine] --> T[ESP32 terminal: C++ and FreeRTOS]
    H[Delta HMI] <-->|Modbus RTU| T
    T -->|HTTP| S[Server]
    S --> K[TEEP per machine]
    K --> A[Alerts and shift summary]
```

Records stay on the terminal until the server confirms receipt, and firmware is updated remotely (OTA).

## Tools

- **Embedded and IoT:** C++, ESP32, FreeRTOS, PlatformIO, Arduino, Modbus RTU, RS-485, OTA
- **Automation and control:** Siemens S7-200 and TIA Portal, Delta HMI (DOPSoft), ARADEX drives
- **Software:** Python, FastAPI, React, TypeScript, Electron, React Native, REST APIs
- **Data:** SQL Server, MySQL, PostgreSQL/Supabase, Microsoft Access
- **Quality:** pytest, Playwright, Git
- **Applied AI:** Claude Code, Model Context Protocol (MCP), AI agents, Claude and Gemini APIs

## How I build

I develop software with AI assistance and own the parts that decide whether it works: requirements, architecture, business rules, validation, testing, and deployment. The ERP platform has more than 300 automated test files.

## Get in touch

I am looking for roles where industrial automation, software, and applied AI solve operational problems. The best way to reach me is a message on [LinkedIn](https://www.linkedin.com/in/adrianestradarios).
