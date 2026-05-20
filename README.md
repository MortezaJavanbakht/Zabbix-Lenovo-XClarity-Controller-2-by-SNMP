# Zabbix Template: Lenovo XClarity Controller 2 by SNMP

A Zabbix template for monitoring the health of Lenovo servers equipped with **XClarity Controller 2 (XCC2)** via SNMP.

## Overview

This template collects hardware health data directly from the XCC2 management controller using SNMP polling and traps. It uses low-level discovery (LLD) to automatically detect server components such as CPUs, fans, disks, memory modules, and power supplies — without any manual per-server configuration.

**Zabbix Version:** 7.0+
**Protocol:** SNMPv2c / SNMPv3
**Template Groups:** `Lenovo` / `Templates/Server hardware`

---

## Features

### Monitored Components

| Component | Collected Metrics |
|---|---|
| **System** | Health state, description, name, location, contact, uptime (hardware & network), object ID |
| **CPU** | Status, model (per CPU via LLD) |
| **Memory (DIMM)** | Health status, part number, size (per DIMM via LLD) |
| **Disk Drives** | State, health status, remaining life (%), capacity, manufacturer, part number (per disk via LLD) |
| **Fans** | Speed (RPM) (per fan via LLD) |
| **Power Supplies** | Health status, part number (per PSU via LLD) |
| **Temperature Sensors** | Current value, state, upper warning/critical thresholds (per sensor via LLD) |
| **Network** | ICMP ping, packet loss, response time, SNMP agent availability |

### Dashboards & Graphs

The template includes pre-built graphs for:
- **Temperature** — per-sensor temperature values
- **Disk State** — disk health status overview
- **Power Supply State** — PSU health overview
- **Fan Speed** — fan RPM over time
- **Fan State** — fan health status
- **Memory State** — DIMM health overview

---

## Triggers

### System-Level Triggers

| Trigger | Severity |
|---|---|
| System Health: Non-Recoverable | 🔴 Disaster |
| System Health: Critical | 🔴 High |
| System Health: Warning | 🟡 Warning |
| Unavailable by ICMP ping | 🔴 High |
| No SNMP data collection | 🟡 Warning |
| High ICMP ping loss | 🟡 Warning |
| High ICMP response time | 🟡 Warning |
| System name changed | ℹ️ Info |

### Component-Level Triggers (via LLD)

| Trigger | Severity |
|---|---|
| CPU not in normal status | 🔴 High |
| Memory not in normal status | 🔴 High |
| Disk health status not normal | 🔴 High |
| Disk state not online | 🔴 High |
| Disk remaining life < critical threshold | 🔴 High |
| Disk remaining life < warning threshold | 🟡 Warning |
| PSU not in normal status | 🔴 High |
| Fan speed above threshold | 🟡 Warning |
| Temperature above critical threshold | 🔴 High |
| Temperature above warning threshold | 🟡 Warning |
| Temperature state not Normal | 🟡 Warning |

---

## Macros

The following macros can be customized per host or at the template level:

| Macro | Default Value | Description |
|---|---|---|
| `{$DISK_REMAINING_CRITICAL}` | `20` | Disk remaining life critical threshold (%) |
| `{$DISK_REMAINING_WARNING}` | `40` | Disk remaining life warning threshold (%) |
| `{$ICMP_LOSS_WARN}` | `20` | ICMP packet loss warning threshold (%) |
| `{$ICMP_RESPONSE_TIME_WARN}` | `0.15` | ICMP response time warning threshold (seconds) |
| `{$SNMP.TIMEOUT}` | `5m` | SNMP timeout interval |

---

## Setup

### Prerequisites

- Zabbix Server/Proxy **7.0** or later
- SNMP enabled on the XCC2 management interface
- Network access from Zabbix to the XCC2 management IP (UDP/161)

### Installation

1. Download `Lenovo-XCC2.yaml`
2. In Zabbix, go to **Configuration → Templates → Import**
3. Select the file and import it
4. Add your Lenovo server as a host in Zabbix
5. Link the template **"Lenovo XClarity Controller 2 by SNMP"** to the host
6. Set the host interface to **SNMP** with the XCC2 management IP
7. Configure the SNMP community string (or SNMPv3 credentials) on the host

### Enabling SNMP on XCC2

1. Log in to the XCC2 web interface
2. Go to **BMC Configuration → Network → SNMP**
3. Enable SNMP and set your community string
4. Optionally configure SNMP trap destination to point to your Zabbix server

---

## Supported Hardware

Any Lenovo ThinkSystem or ThinkAgile server with **XClarity Controller 2**, including (but not limited to):

- ThinkSystem SR series (SR630, SR650, SR670, SR850, SR860, SR950, ...)
- ThinkSystem ST series
- ThinkAgile series

---

## License

MIT License — free to use, modify, and distribute.

---

## Contributing

Pull requests and issue reports are welcome. If you have tested this template on additional Lenovo server models, feel free to open a PR to expand the supported hardware list.
