# Serial Sensor Readings (Sensor Calibration Tool)

> A PyQt5 desktop tool that reads `SENSOR:value` lines from a microcontroller over a serial port, shows the latest value of each sensor with a timestamp, and saves every sensor's history to its own CSV file, used to log readings while calibrating the KumulusOne machine's sensors.

## What it does

- Lists the serial ports `/dev/ttyACM0`, `/dev/ttyACM1`, … that open at 9600 baud, in a drop-down.
- **Start** opens the selected port in a `QThread`, so the window stays responsive while it reads.
- Each line `SENSOR:value` updates (or creates) a row with the sensor name, its latest value and the time it arrived. A Qt signal carries each line from the worker thread to the UI.
- **Stop | Save** stops the thread and writes one `<SENSOR>.csv` per sensor, with `values` and `time` columns, to the current folder. Sample output: `packages/TT1.csv` … `TT4.csv`.

The window title is "Kumulus Sensor Calibrating". The input format matches the sensor report of [FreeRtos_STM_Application](https://github.com/RmidaAlaa/FreeRtos_STM_Application) (`TT1:24.00`, `WL:3.71`, …).

## Architecture

```mermaid
flowchart LR
    MCU["Microcontroller<br/>prints SENSOR:value lines"] -- "USB serial, 9600 baud" --> SC["SerialCom<br/>packages/serialCom.py"]
    subgraph APP["PyQt5 app (src/main2.py)"]
        SC --> TH["Reader QThread<br/>split ':' · append to dict"]
        TH -- "changeLabelText signal" --> UI["Main window<br/>sensor · value · date rows"]
        TH -- "on stop" --> CSV[("One CSV per sensor<br/>values, time")]
    end
    USER(("User")) -- "Start / Stop | Save" --> UI
```

### Acquisition states

```mermaid
stateDiagram-v2
    [*] --> Idle: window opens, ports listed
    Idle --> Reading: Start (port selected)
    Reading --> Reading: line received → update row, store value
    Reading --> Saving: Stop | Save (checked after the next line)
    Saving --> Idle: write SENSOR.csv files
    Idle --> Idle: Stop | Save before Start → "Start first"
```

## Tech stack

- Python 3, PyQt5 (window built in Qt Designer: `design/design.ui`)
- pyserial
- pandas (CSV export)

## Build and run

Requirements: Linux (ports are looked up as `/dev/ttyACM*`), Python 3.7+, a board that prints `SENSOR:value` lines at 9600 baud.

```bash
git clone https://github.com/RmidaAlaa/Serial_Sensor_Readings.git
cd Serial_Sensor_Readings
pip install pyqt5 pyqtgraph pyserial pandas
cd src
python main2.py
```

`src/main2.py` is the version with the Start and Stop buttons wired. `src/main3.py` is an unfinished refactor that loads the generated `design/design.py` but does not connect the buttons yet.

## Limitations

- The stop request is checked after each received line, so saving happens once the next line arrives.
- `pyqtgraph` is imported, but the live plot is commented out; there is no chart yet.
- `tests/serialCommunicationTest.py` expects exactly one port and a port named `COM3`, which cannot both hold on Linux; treat it as a hardware smoke test.

## Project structure

```
├── src/
│   ├── main2.py              # Working app: port list, reader thread, Start / Stop | Save
│   ├── main3.py              # Refactor in progress (uses design/design.py)
│   ├── setup.py              # Matplotlib live-plot experiment (serial → animated chart)
│   ├── *.spec                # PyInstaller build specs
│   └── tracage.py, HighLow-format.py, test-code.py   # PyQt practice scripts
├── packages/
│   ├── serialCom.py          # Port discovery and line reading
│   ├── saveData.py           # Console-only logger (saves CSVs on Ctrl+C)
│   └── TT*.csv               # Sample recordings
├── design/                   # Qt Designer .ui files and generated Python
└── tests/
    └── serialCommunicationTest.py
```

## Author

**Ala Rmida** – [GitHub](https://github.com/RmidaAlaa)
