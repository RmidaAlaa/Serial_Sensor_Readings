# Serial Sensor Readings

A PyQt5 desktop application that reads sensor values from a microcontroller over a serial port, shows them live, and saves the readings to CSV files.

## Features

- Detects connected boards automatically (`/dev/ttyACM*`)
- Reads data in a background thread so the interface stays responsive
- Shows the latest values in real time
- Plots readings with pyqtgraph
- Saves each sensor's readings with timestamps to its own CSV file when acquisition stops

## Data Format

The board must send one reading per line, in the format:

```
<sensor_name>:<value>
```

Example: `TT1:22`. When you stop the acquisition, each sensor is saved as `<sensor_name>.csv` with `values` and `time` columns (see the samples in `packages/`).

## Tech Stack

- Python 3
- PyQt5 (interface designed in Qt Designer)
- pyqtgraph
- pyserial
- pandas

## Project Structure

```
├── src/
│   ├── main3.py              # Main application
│   └── ...                   # Earlier versions and plotting tests
├── packages/
│   ├── serialCom.py          # Serial port detection and reading
│   ├── saveData.py           # Data saving helper
│   └── TT*.csv               # Sample recorded data
├── design/                   # Qt Designer files (.ui) and generated Python
├── data/                     # Logo and images
└── tests/
    └── serialCommunicationTest.py
```

## Getting Started

### Requirements
- Python 3.7+
- Linux (serial ports are detected as `/dev/ttyACM*`)
- A board that sends readings at **9600 baud**

### Installation

```bash
git clone https://github.com/RmidaAlaa/Serial_Sensor_Readings.git
cd Serial_Sensor_Readings
pip install pyqt5 pyqtgraph pyserial pandas
```

### Run

```bash
cd src
python main3.py
```

### Tests

```bash
cd tests
pytest serialCommunicationTest.py
```

The tests need a board connected.

## Author

**Ala Rmida** – [GitHub](https://github.com/RmidaAlaa)
