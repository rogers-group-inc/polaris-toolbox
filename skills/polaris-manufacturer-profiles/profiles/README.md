# Manufacturer profiles in this toolbox

Each file is a Polaris profile file (`polaris.manufacturer-profile`, version 1): what
**Export** on a profile downloads, and what **Import…** or `scripts/apply-profile.py` reads.
No MIB text is included — a vendor's MIB is the vendor's copyright. Each file names the
modules it needs; download them from the vendor.

A `_toolbox` block says how far each profile can be trusted. Polaris ignores it on import,
and `apply-profile.py` removes it first.

| `_toolbox.status` | Means |
|---|---|
| `tested` | exported from an install where it collects, on the hardware in `testedOn` |
| `shipped-seed` | the profile Polaris itself seeds on a fresh install |
| `polaris-definition` | built from the vendor mapping Polaris ships in its source; not exported from a working install |
| `untested` | written from the MIB alone; never walked against real hardware |

## The profiles

| Manufacturer | Status | Covers | MIBs to upload (under the same manufacturer) |
|---|---|---|---|
| [APC](APC.manufacturer-profile.json) | tested (UPS) / untested (PDU) | UPS model (`upsBasicIdentModel`, on device type `power`). Eight UPS widgets scoped `UPS\|Symmetra\|Galaxy`: battery capacity, run time remaining, battery temperature and output load gauges; output status, battery status, replace indicator and last transfer cause states. Eighteen rack-PDU widgets (`rPDU2*`) scoped `^(AP8\|APDU)`, first run on an AP8870 2026-11-11: device power, apparent power, power factor, energy; L1 / L2 current and power and bank 1-3 current (row-suffixed symbols such as `rPDU2PhaseStatusPower.2` — need Polaris from 2026-11-11, as does `hundredths_to_units`); input voltage; device / phase / bank load and power-supply states; per-outlet power and outlet on/off only on the families that have them (`^(AP89\|APDU)` / `^(AP86\|AP89\|APDU)`) | PowerNet-MIB |
| [Cisco](Cisco.manufacturer-profile.json) | tested | CPU (`cpmCPUTotal5secRev`, averaged), memory pools (`ciscoMemoryPoolUsed` + `Free`, summed); also applies to `cisco\|ios-?xe\|nx-?os`. The same rows Polaris seeds | none — Polaris ships CISCO-SMI, CISCO-PROCESS-MIB and CISCO-MEMORY-POOL-MIB on a fresh install (an upgraded install uploads them) |
| [Citrix](Citrix.manufacturer-profile.json) | untested | NetScaler / Citrix ADC. CPU (`resCpuUsage`), memory (`resMemUsage`) and model (`sysHardwareVersionDesc`); no serial row (VPX appliances can share one serial); also applies to `citrix\|netscaler`. Fifteen widgets, GSLB virtual servers in their own table. **Virtual Servers** is a table with history (Polaris from 2026-12): one row per virtual server with its state, address, health, connections, requests/s and traffic in / out over time, and the firewall VIP that publishes it. Set its *Down by design when the name matches* field to your redirect virtual servers' naming (they are DOWN on purpose) so they are not shown as problems. The rest: HA node health, HA role, HA peer and HA config sync states (switch on for HA nodes only); virtual server state (per row, named by `vsvrFullName`) and health %; certificate expiry (alarm at 30 days, per certificate); disk space (alarm at 90 %, per disk) and disk used %; CPU per core. Traffic: client connections, server connections and SSL sessions as line charts. (The four per-virtual-server tables were removed 2026-12-03: the Virtual Servers table carries those figures, and the `*Rate` columns they read are text the appliance sends, which read as a constant 48.) No Storage or Hardware Sensors row — see the file's note | NS-ROOT-MIB (from the appliance: Configuration → System → SNMP → Downloads). It imports IPV6-TC and INET-ADDRESS-MIB for types only; upload them as generic MIBs if the upload reports them missing |
| [Fortinet](Fortinet.manufacturer-profile.json) | tested | FortiGate CPU / memory, and the hardware-sensor table on models matching `201G` only; FortiSwitch CPU / memory / flash / model identity; FortiAP CPU / memory / temperature / wireless stations — each family as a device-type default AND a model-pattern row | FORTINET-CORE-MIB (the others import it), FORTINET-FORTIGATE-MIB, FORTINET-FORTISWITCH-MIB, FORTINET-FORTIAP-MIB |

The Fortinet file reads temperature only on FortiGates whose model matches `201G`. To cover
other FortiGates, widen that override's `modelPattern`, or move the sensor table to a
device-type row (`firewall`).

## Adding one

1. Build it on a lab or production install and check every row reads **READY** and the
   device's tabs fill.
2. Export it with the provenance recorded:
   `python3 scripts/export-profiles.py --out skills/polaris-manufacturer-profiles/profiles --manufacturer <Name> --tested-on "<model>, <firmware>"`
3. Read the file before committing: it must name no hostname, address, credential or person
   (an HTTP widget's credential travels by NAME — rename it to something generic).
4. Add its row to the table above, with the modules it needs.
