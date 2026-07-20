# Decentralized Smart Grid Optimizer ⚡🏘️

![Java](https://img.shields.io/badge/Java-17-red.svg)
![AI](https://img.shields.io/badge/AI-Game%20Theory-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

A next-generation **Decentralized Energy Grid (Smart Grid)** optimization engine. It uses **Game Theory (Nash Equilibrium)** to balance real-time energy production (solar panels, wind turbines) and consumption (electric vehicles, factories) across millions of decentralized nodes without a central controlling authority.

## 🧠 Architecture & Economics

Modern electrical grids are moving away from centralized power plants toward decentralized micro-grids. The challenge is balancing supply and demand in real-time to prevent blackouts.

```mermaid
graph TD
    subgraph Decentralized Nodes
        N1[Solar Farm - Net Producer]
        N2[Factory - Net Consumer]
        N3[Home w/ Battery - Prosumer]
    end
    
    N1 -->|Bid Price| Market(Decentralized Market Engine)
    N2 -->|Bid Price| Market
    N3 -->|Bid Price| Market
    
    Market -->|Calculates Avg Price & Demand| Feedback
    
    Feedback -->|Game Theory Update| N1
    Feedback -->|Game Theory Update| N2
    Feedback -->|Game Theory Update| N3
    
    N3 -->|High Grid Price| Battery[Use Stored Battery]
    N2 -->|Low Grid Price| Power[Buy Grid Power]
```

### Core Concepts:
1. **Prosumers:** Nodes in the grid are both producers and consumers. A home might produce solar energy during the day (selling to the grid) and consume energy at night (buying from the grid).
2. **Game Theory Bidding:** Each node acts as an independent rational agent. If demand outstrips supply, producers raise prices. If prices get too high, consumers switch to local battery storage, dropping demand and forcing prices back down, naturally seeking a **Nash Equilibrium**.
3. **Blackout Prevention:** By using dynamic pricing instead of static pricing, the grid prevents demand spikes that cause catastrophic transformer failures.

## 🛠️ Build & Installation

### Prerequisites
- Java JDK 17+
- Maven

### Build Instructions
```bash
git clone https://github.com/TuranAbdulkadir/Decentralized-Smart-Grid.git
cd Decentralized-Smart-Grid
mvn clean compile
```

## 💻 Usage

Run the grid simulation:
```bash
mvn exec:java -Dexec.mainClass="com.smartgrid.SmartGridEngine"
```

## 👨‍💻 Author
**Abdulkadir Turan** - Research Engineer | Energy Systems & Decentralized AI

## 📜 License
This project is licensed under the MIT License - see the LICENSE file for details.
