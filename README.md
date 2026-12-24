# RTL Design of SPI Slave in Verilog HDL

## Overview

This project implements an **8-bit SPI Slave using Verilog HDL** at the RTL level.

The SPI Slave supports all four standard SPI modes:

- Mode 0 → CPOL = 0, CPHA = 0
- Mode 1 → CPOL = 0, CPHA = 1
- Mode 2 → CPOL = 1, CPHA = 0
- Mode 3 → CPOL = 1, CPHA = 1

The design supports **MSB-first, full-duplex SPI communication** using MOSI and MISO.

---

## 1. System Architecture

The following diagram illustrates the overall SPI Slave architecture, including input synchronization, clock edge detection, mode selection, and data transmission and reception.

```mermaid
flowchart TD
    A[SPI Master] -->|SCLK, CS, MOSI| B[SPI Slave RTL]

    B --> C[Input Synchronization]
    C --> D[SCLK Edge Detection]
    D --> E[CPOL / CPHA Mode Selection]
    E --> F[Sampling and Shifting Control]

    F --> G[RX Shift Register]
    F --> H[TX Shift Register]

    G --> I[Bit Counter]
    I --> J[rx_data]
    I --> K[rx_valid]

    H --> L[MISO]
    L -->|Serial Data| A

    classDef master fill:#dbeafe,stroke:#2563eb,color:#111827
    classDef control fill:#fef3c7,stroke:#d97706,color:#111827
    classDef registers fill:#dcfce7,stroke:#16a34a,color:#111827
    classDef output fill:#f3e8ff,stroke:#9333ea,color:#111827

    class A master
    class B,C,D,E,F control
    class G,H,I registers
    class J,K,L output
```

## 2. What We Made

We designed an SPI Slave module that:

- Receives serial data through **MOSI**.
- Transmits serial data through **MISO**.
- Uses **CPOL and CPHA** to select the SPI mode.
- Synchronizes external **SCLK, CS and MOSI** signals.
- Detects rising and falling edges of SCLK.
- Uses **RX and TX shift registers** for data transfer.
- Uses a **bit counter** to count the received bits.
- Generates `rx_valid` when an 8-bit data word is received.

---

## 3. How It Works

### 3.1 SPI Transaction Starts

The SPI Master pulls `CS` LOW to select the slave.

The slave detects this transition and:

- Captures CPOL and CPHA.
- Clears the RX shift register.
- Loads `tx_data` into the TX shift register.
- Resets the bit counter.

### 3.2 Synchronization

Since `SCLK`, `CS`, and `MOSI` are external signals, they are synchronized with the internal `clk`.

```mermaid
flowchart TD
    A[External SPI Signals]

    A --> B[SCLK]
    A --> C[CS]
    A --> D[MOSI]

    B --> E[SCLK Synchronizer]
    C --> F[CS Synchronizer]
    D --> G[MOSI Synchronizer]

    E --> H[Internal Clock Domain]
    F --> H
    G --> H

    H --> I[Edge Detection and SPI Control]
```

Synchronization helps reduce metastability risks when external SPI signals enter the internal clock domain.

### 3.3 SCLK Edge Detection

The design detects both transitions of the SPI clock:

- Rising Edge: `0 → 1`
- Falling Edge: `1 → 0`

The correct edge for sampling and shifting is selected according to CPOL and CPHA.

```mermaid
flowchart TD
    A[Synchronized SCLK] --> B[Edge Detection]

    B --> C{Clock Transition}

    C -->|0 to 1| D[Rising Edge]
    C -->|1 to 0| E[Falling Edge]

    D --> F[CPOL / CPHA Selection]
    E --> F

    F --> G[Determine Sampling Edge]
    F --> H[Determine Shifting Edge]

    G --> I[Sample MOSI]
    H --> J[Shift TX Data]
```

### 3.4 Data Reception

Data received from MOSI is shifted into the RX shift register.

```mermaid
flowchart LR
    A[MOSI] --> B[RX Shift Register]
    B --> C[Bit Counter]
    C --> D{8 Bits Received?}

    D -->|Yes| E[Update rx_data]
    E --> F[Assert rx_valid]

    D -->|No| B
```

After 8 bits are received, `rx_valid` is asserted to indicate that a complete data word has been received.

### 3.5 Data Transmission

The `tx_data` is the data that the SPI Slave needs to send to the master.

First, `tx_data` is loaded into the TX shift register. The data is then sent one bit at a time through MISO.

```mermaid
flowchart LR
    A[tx_data] --> B[TX Shift Register]
    B --> C[MSB First]
    C --> D[MISO]
    D --> E[SPI Master]
```

The data is transmitted **MSB first**, meaning the most significant bit (D7) is sent first.

---

## 4. SPI Modes

The SPI mode is selected using CPOL and CPHA.

| Mode | CPOL | CPHA | SCLK Idle |
|------|------|------|-----------|
| 0 | 0 | 0 | LOW |
| 1 | 0 | 1 | LOW |
| 2 | 1 | 0 | HIGH |
| 3 | 1 | 1 | HIGH |

The four modes determine the clock polarity and the clock edge on which data is sampled.

---

## 5. Verification

We created four testbenches, one for each SPI mode.

Each testbench:

- Generates the system clock and reset.
- Sets the required CPOL and CPHA values.
- Generates the CS and SPI clock signals.
- Sends 8-bit data through MOSI.
- Provides `tx_data` for transmission.
- Checks the received and transmitted signals.

### Verification Flow

```mermaid
flowchart TD
    A[Start Simulation] --> B[Generate System Clock and Reset]
    B --> C[Configure CPOL and CPHA]
    C --> D[Assert CS LOW]
    D --> E[Generate SPI Clock]
    E --> F[Transmit MOSI Data]
    F --> G[Capture MISO Data]
    G --> H[Check rx_data and rx_valid]

    H --> I{Expected Results Match?}

    I -->|Yes| J[Test Passed]
    I -->|No| K[Debug Waveform]

    J --> L[Generate VCD Waveform]
    K --> L
```

### Important Signals Observed

| Signal | Description |
|---|---|
| `SCLK` | SPI serial clock |
| `CS` | Chip Select |
| `MOSI` | Master Out Slave In |
| `MISO` | Master In Slave Out |
| `rx_data` | Received 8-bit data |
| `rx_valid` | Indicates complete data reception |
| `tx_data` | Data provided for transmission |

The testbenches also generate VCD waveforms to observe SPI signal transitions and verify the RTL behavior.

---

## 6. Tools Used

| Tool | Purpose |
|---|---|
| Verilog HDL | RTL design |
| Icarus Verilog | Simulation |
| EDA Playground | Online simulation environment |
| EPWave | Waveform viewing and analysis |
| GitHub | Source code and documentation |

---

## 7. Project Structure

```text
RTL-Design-of-SPI-Slave-in-Verilog-HDL/
│
├── rtl/
│   └── spi_slave.v
│
├── tb/
│   ├── tb_spi_slave_mode0.v
│   ├── tb_spi_slave_mode1.v
│   ├── tb_spi_slave_mode2.v
│   └── tb_spi_slave_mode3.v
│
└── README.md
```

---

## 8. Simulation Results

The following screenshots show the simulation and waveform observations for the SPI Slave design.

### Mode 0 – CPOL = 0, CPHA = 0

![SPI Mode 0 Simulation](https://private-user-images.githubusercontent.com/184912119/643735188-ff4f1ebe-33b2-4275-9907-e8ab79812ecc.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJnaXRodWIiLCJhdWQiOiJyYXcuZ2l0aHVidXNlcmNvbnRlbnQuY29tIiwia2V5Ijoia2V5NSIsImV4cCI6MTc5ODA3NTU1MSwibmJmIjoxNzk4MDc1MjUxLCJwYXRoIjoiLzE4NDkxMjExOS82NDM3MzUxODgtZmY0ZjFlYmUtMzNiMi00Mjc1LTk5MDctZThhYjc5ODEyZWNjLnBuZyJ9)

### Mode 1 – CPOL = 0, CPHA = 1

![SPI Mode 1 Simulation](https://private-user-images.githubusercontent.com/184912119/643736034-cd355293-ae4e-42e7-aace-1c3a49ef5738.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0eXAiOiJKV1QiLCJhdWQiOiJyYXcuZ2l0aHVidXNlcmNvbnRlbnQuY29tIiwia2V5Ijoia2V5NSIsImV4cCI6MTc5ODA3NTU1MSwibmJmIjoxNzk4MDc1MjUxLCJwYXRoIjoiLzE4NDkxMjExOS82NDM3MzYwMzQtY2QzNTUyOTMtYWU0ZS00MmU3LWFhY2UtMWMzYTQ5ZWY1NzM4LnBuZyJ9)

### Mode 2 – CPOL = 1, CPHA = 0

![SPI Mode 2 Simulation](https://private-user-images.githubusercontent.com/184912119/643737653-cf59ca91-5eac-49c6-ab5e-b5f5610cb412.png?jwt=eyJ0eXAiOiJKV1QiLCJhdWQiOiJyYXcuZ2l0aHVidXNlcmNvbnRlbnQuY29tIiwia2V5Ijoia2V5NSIsImV4cCI6MTc5ODA3NTU1MSwibmJmIjoxNzk4MDc1MjUxLCJwYXRoIjoiLzE4NDkxMjExOS82NDM3NzY1My1jZjU5Y2E5MS01ZWFjLTQ5YzYtYWI1ZS1iNWY1NjEwY2I0MTIucG5nIn0)

### Mode 3 – CPOL = 1, CPHA = 1

![SPI Mode 3 Simulation](https://private-user-images.githubusercontent.com/184912119/643738065-6378cfd9-78ce-46d8-9829-ccaad0f9fe5e.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJnaXRodWIiLCJhdWQiOiJyYXcuZ2l0aHVidXNlcmNvbnRlbnQuY29tIiwia2V5Ijoia2V5NSIsImV4cCI6MTc5ODA3NTU1MSwibmJmIjoxNzk4MDc1MjUxLCJwYXRoIjoiLzE4NDkxMjExOS82NDM3ODA2NS02Mzc4Y2ZkOS03OGNlLTQ2ZDgtOTgyOS1jY2FhZDBmOWVmNWUucG5nIn0)

---

## 9. Contributors

This project is developed collaboratively by:

- [**Arunima Chakraborty**](https://github.com/Arunima2304)
- [**Asmita Bhattacharya**](https://github.com/andromeda_006)
- [**Ddristi Biswas**](https://github.com/ddristi)
- [**Disha Sharma**](https://github.com/disha-1004)
- [**Arushi Amit Shesh**](https://github.com/)
- [**Dalai Ramya**](https://github.com/Ramya-428)
- [**Badavathu Pooja Naik**](https://github.com/Pooja-Naik7799)

Thanks to everyone for their contributions to this project! ❤️

<img width="1840" height="1012" alt="Screenshot 2026-08-31 235019" src="https://github.com/user-attachments/assets/ff4f1ebe-33b2-4275-9907-e8ab79812ecc" />
<img width="1814" height="914" alt="image" src="https://github.com/user-attachments/assets/cd355293-ae4e-42e7-aace-1c3a49ef5738" />
<img width="1857" height="924" alt="image" src="https://github.com/user-attachments/assets/cf59ca91-5eac-49c6-ab5e-b5f5610cb412" />
<img width="1828" height="925" alt="image" src="https://github.com/user-attachments/assets/6378cfd9-78ce-46d8-9829-ccaad0f9fe5e" />
