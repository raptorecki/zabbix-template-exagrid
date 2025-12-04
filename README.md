# Zabbix Template for ExaGrid (SNMP)

This is a comprehensive Zabbix template for monitoring **ExaGrid Backup Storage** appliances. It leverages the proprietary `EXAGRID-MIB` for backup-specific logic and standard `HOST-RESOURCES-MIB` / `IF-MIB` for OS-level health monitoring.

## Features

### 1. ExaGrid Specific Metrics
* [cite_start]**Landing Space:** Configured, Available, and Percentage Used[cite: 210, 211].
* [cite_start]**Retention Space:** Configured, Available, Used by Primary Shares, Used by Replicas, and Pending Purge[cite: 212, 213, 214, 215, 217].
* [cite_start]**Deduplication:** Deduplication Ratio, Pending Deduplication Queue size (GB), and Pending Deduplication Age[cite: 220, 221, 222].
* [cite_start]**Replication:** Pending Replication Queue size (GB) and Pending Replication Age[cite: 223, 224].
* [cite_start]**Performance:** Read Rate, Write Rate, and Deduplication Rate (converted to Bps)[cite: 226, 227].
* [cite_start]**Health:** Global System Alarm State (Normal, Warning, Error)[cite: 225].

### 2. OS & Hardware Metrics (Auto-Discovery)
* [cite_start]**File Systems:** Auto-discovery of internal partitions (e.g., `/`, `/var`, `/home`) to detect OS-level capacity issues before they crash the management interface[cite: 9].
* **Memory:** Auto-discovery and monitoring of:
    * [cite_start]**Physical Memory** (Used/Total/%)[cite: 9].
    * [cite_start]**Swap Space** (Used/Total/%) – Critical for detecting memory pressure[cite: 9].
    * [cite_start]**Cache & Buffers** – For detailed performance analysis[cite: 9].
* [cite_start]**CPU:** Auto-discovery of all CPU cores with individual load monitoring[cite: 12].
* [cite_start]**Network:** Auto-discovery of network interfaces via `IF-MIB`[cite: 2].
    * **Traffic:** Incoming/Outgoing traffic (Bits/sec).
    * **Errors:** Incoming/Outgoing errors.
    * [cite_start]**Status:** Operational vs Administrative status (detects "Cable Unplugged" vs "Admin Down")[cite: 3].
    * [cite_start]**Configuration:** Interface Speed and MTU (Jumbo Frame detection)[cite: 2].
* [cite_start]**System:** Uptime, Hostname, Location, Contact, and Firmware Version (extracted via Regex)[cite: 1].

## Requirements

1.  **Zabbix Version:** 6.0 or newer (Template uses `UUIDv4` strict format).
2.  **SNMP:** SNMPv2c must be enabled on the ExaGrid appliance.
3.  **Community String:** Ensure the macro `{$SNMP_COMMUNITY}` matches your device configuration.

## Macros & Thresholds

| Macro | Default | Description |
| :--- | :--- | :--- |
| `{$SNMP_COMMUNITY}` | public | SNMP Community String. |
| `{$EXAGRID.LANDING.WARN}` | 75 | Warning threshold (%) for Landing Space usage. |
| `{$EXAGRID.LANDING.CRIT}` | 90 | Critical threshold (%) for Landing Space usage. |
| `{$EXAGRID.RETENTION.WARN}` | 75 | Warning threshold (%) for Retention Space usage. |
| `{$EXAGRID.RETENTION.CRIT}` | 90 | Critical threshold (%) for Retention Space usage. |
| `{$EXAGRID.CPU.UTIL.WARN}` | 70 | Warning threshold (%) for per-core CPU load. |
| `{$EXAGRID.CPU.UTIL.CRIT}` | 95 | Critical threshold (%) for per-core CPU load. |
| `{$EXAGRID.MEMORY.UTIL.WARN}` | 70 | Warning threshold (%) for Physical Memory utilization. |
| `{$EXAGRID.PENDING.DEDUP.THRESHOLD}` | 1000 | Alert if pending deduplication queue exceeds this size (GB). |
| `{$EXAGRID.PENDING.REPLICATION.THRESHOLD}` | 1000 | Alert if pending replication queue exceeds this size (GB). |

## Triggers (Alerts)

### Availability & Health
* [cite_start]**ExaGrid System Status:** Triggers if the device reports a `Warning` or `Error` state[cite: 225].
* [cite_start]**Interface Down (Oper) but Up (Admin):** Alerts if a port is administratively enabled but physically down (e.g., cable unplugged)[cite: 3].

### Capacity
* [cite_start]**Landing Space Usage:** High (>75%) and Critical (>90%) alerts[cite: 211].
* [cite_start]**Retention Space Usage:** High (>75%) and Critical (>90%) alerts[cite: 213].
* [cite_start]**OS Filesystem Critical:** Alerts if any internal partition (`/`, `/var`, etc.) exceeds 90% usage[cite: 10].

### Performance
* [cite_start]**High Swap Usage:** Critical alert if Swap usage > 50% (Indicates severe resource starvation)[cite: 9].
* **High Memory Usage:** Warning if Physical Memory usage > 70%.
* **High CPU Load:** Warning if any core > 70%, Critical if > 95%.
* [cite_start]**Deduplication Queue:** Warning if pending data > 1000 GB[cite: 222].
* [cite_start]**Replication Queue:** Warning if pending data > 1000 GB[cite: 224].

## Installation

1.  Download the `zabbix-template-exagrid-snmp.yaml` file.
2.  Log in to your Zabbix Frontend.
3.  Go to **Configuration** > **Templates**.
4.  Click **Import** in the top right corner.
5.  Select the YAML file and click **Import**.
6.  Create a new **Host** for your ExaGrid appliance.
    * Add an **SNMP Interface** (Port 161).
    * Set the **SNMP Community** macro (`{$SNMP_COMMUNITY}`).
7.  Link the template `Template ExaGrid SNMP` to the host.
8.  Wait for discovery rules to run (up to 1 hour, or manually execute "Execute now" on discovery rules).
