# Victron Custom ESS Stack
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](#license)  
*A collection of tools, integrations, scripts, and logs for reproducy my my Victron ESS setup.*

This repository documents and provides the components used to rebuild my **Victron ESS** environment, including:

- Integration of **Tasmota-based smart meters** with the **Cerbo GX** using MQTT
- A **dbus-mqtt-grid** service to emulate a grid meter with an ESP32 Device with Tasmota
- Communication logs and analysis for **Pytes batteries** over CAN.
- ESS / MultiPlus II tuning and configuration notes.
- Reproducible setups, scripts, and firmware configurations.

---

## ✨ Features

### 🔌 Custom MQTT Smart Meter Integration (Cerbo GX)
A self-contained `dbus-mqtt-grid` service that:

- Reads real-time metrics from a **Tasmota smart meter** via MQTT
- Publishes virtual grid readings to **dbus**
- Allows Victron ESS to work with **non-Victron power meters**
- Includes embedded libraries so no system dependencies are required

### 🔋 Pytes CAN Logging
The `pytes/` folder contains:

- Raw CAN logs captured during communication with Pytes batteries via candump -L vecan1
- Useful for decoding manufacturer frames
- Helps diagnose charge/discharge limits, SOC behavior, and anomalies
- This will be extended with newer captures in future

### ⚡ ESS / MultiPlus II (MP2) Reference
The `mk2/` directory includes (or will include):

- MultiPlus II ESS parameters
- Grid interaction tuning
- Notes on MK2 tools and configuration
- Backup/restore commands and examples

### 📡 Tasmota Smart Meter Scripts
Inside `tasmota/`:

- A complete Tasmota configuration dump `.dmp`
- Script used for metering and MQTT publishing
- Tested configuration for seamless integration with Cerbo GX

---

## 🚀 Installation (Cerbo GX)

### 1. Upload the service
```bash
scp -r cerbo/dbus-mqtt-grid root@<cerbo-ip>:/data/etc/
2. Install
chmod +x install.sh
./install.sh
```

This registers the service, installs dependencies, and enables supervision via sv.

3. Configure MQTT

Edit the MQTT connection parameters in config.ini:

```bash
[mqtt]
host = <MQTT_BROKER_IP_OR_HOSTNAME>
port = 1883
topic = tele/tasmota/SENSOR
```


📘 Usage

After installation, a new dbus service appears:

```bash
com.victronenergy.grid.mqtt
```
