# Restore a Factory-Reset Hirschmann Switch by Cloning a Peer's Config

A Hirschmann industrial rail switch (RSP series, HiOS) was **factory reset by mistake**, and its configuration was gone. An **identical switch** on the same network was still working. This guide rebuilds the lost config from the peer's XML file, changing **only** the values that must be unique, so the restored switch causes **zero conflicts**.

## The idea
```mermaid
flowchart LR
    A[Working peer<br/>SW-A] -- export XML --> B[Peer config file]
    B -- change only<br/>unique values --> C[New config<br/>for SW-B]
    C -- import --> D[Reset switch<br/>SW-B restored]
```

## Example used in this guide
| | Working peer (SW-A) | Reset switch (SW-B) |
|---|---|---|
| Model / firmware | Same model, same HiOS version | Same model, same HiOS version |
| System name | `SW-A <TAG-01>` | `SW-B <TAG-02>` |
| Management IP | `10.10.38.71/24` | `10.10.38.72/24` |

Replace them with your own values.

---

## ⚠️ Before you start
- Both switches must be the **same model** and the **same firmware version**. If not, update the firmware first.
- Find SW-B's **original IP and name** from your IP register / network diagram. **Never guess**: a duplicate IP breaks the network.
- Work in a maintenance window. Industrial networks (PRP, Modbus, IEC 61850) control real equipment.
- **Never edit the peer switch.** Only read / export from it.

---

## Step 1: Export the peer's configuration
On **SW-A** (web interface):
1. **Basic Settings → Load/Save**
2. Save the running config to your PC as **XML**, e.g. `running-config-SW-A.xml`
3. Keep an untouched backup copy

> If the exported file is **encrypted** (one long unreadable block), disable config encryption on the peer temporarily, or export from a trusted admin session. You need a **readable** XML.

## Step 2: Understand what the peer has
Read the XML and note the main areas (to confirm it really is the right template):
| Area | Typical items |
|---|---|
| Identity | sysName, sysContact, sysLocation |
| Management | IP, prefix, gateway, management VLAN |
| Time | SNTP servers, time zone offset |
| Ports | Speed / duplex, fiber vs copper, VLAN membership |
| Redundancy | RSTP / PRP / HSR settings |
| Industrial protocols | Modbus TCP, IEC 61850 MMS, PROFINET, EtherNet/IP |
| Security | Users, SNMPv3, SSH, HTTPS, Telnet off |
| Discovery | LLDP, HiDiscovery |

## Step 3: Change ONLY the unique values
| Parameter | Where in XML (search for) | Change |
|---|---|---|
| **System name** | `sysName` | `SW-A <TAG-01>` → `SW-B <TAG-02>` |
| **Management IP** | `hm2NetLocalIPAddr` | `.71` → `.72` (⚠️ may be stored in **hex**) |
| **LLDP management address** | `lldpConfigManAddr` / `lldpLocManAddr` | `.71` → `.72` |
| **IEC 61850 Technical Key** | `TechnicalKey` | `<TAG-01>` → `<TAG-02>` (⚠️ may be hex) |

### IPs in hex
Many HiOS values are stored as hex bytes:
| IP | Hex |
|---|---|
| `10.10.38.71` | `0A 0A 26 47` |
| `10.10.38.72` | `0A 0A 26 48` |
> Each number → 2-digit hex: `38 = 26`, `71 = 47`, `72 = 48`.

### Leave everything else identical
VLANs, RSTP / PRP, SNTP, port settings, Modbus, SNMPv3, SSH, users, time zone: **no changes**.

### About the checksum footer
The file ends with a `<Checksum type="SHA1" …/>`. The switch may:
- **accept** the file and recalculate the checksum on save, **or**
- **reject** the file because the content changed

If it's rejected, see Troubleshooting.

Save as `running-config-SW-B-NEW.xml`.

## Step 4: Reach the reset switch
After a factory reset, the switch has **no configured IP**.
| Method | How |
|---|---|
| **HiDiscovery** (recommended) | Run Hirschmann's HiDiscovery tool on a PC in the same network → find the switch by **MAC address** → assign a temporary IP |
| Factory default access | Use the default IP / credentials from the device label / manual |
| Serial console | V.24 / USB console port + terminal software |

> The **V.24 port is serial**, not Ethernet. You can't ping through it.

Change the default password as soon as you log in.

## Step 5: Import the new config
On **SW-B** (web interface):
1. **Basic Settings → Load/Save**
2. Load `running-config-SW-B-NEW.xml` from the PC
3. Apply / confirm → **save to non-volatile memory**
4. Reboot if prompted

> After the import, SW-B moves to its **final IP** (`.72`). Reconnect your PC to that subnet.

## Step 6: Verify
| # | Check | Expected |
|---|---|---|
| 1 | `ping 10.10.38.72` | Replies |
| 2 | Web login on `.72` | Works with the expected credentials |
| 3 | sysName | `SW-B <TAG-02>` |
| 4 | Port status | Same links up as before the reset |
| 5 | Redundancy (RSTP / PRP) | No topology errors / loops |
| 6 | SNTP | Time synced |
| 7 | LLDP from neighbors | Shows SW-B with `.72` |
| 8 | Connected equipment (SCADA / IEDs) | Communicating normally |
| 9 | `ping 10.10.38.71` | SW-A still fine; **no IP conflict** |

## Step 7: Back up both switches
Export **both** configs and store them safely, with version + date. Next time it's a 2-minute restore.

---

## Troubleshooting
| Symptom | Cause | Fix |
|---|---|---|
| No ping after reset | No IP yet / wrong subnet | Use **HiDiscovery** to find it by MAC |
| Import rejected | Checksum / format check | Import the peer file **unchanged**, then change the 4 values in the web UI / CLI and save |
| Import rejected (version) | Different firmware | Match the firmware first |
| IP conflict alarm | Wrong IP chosen | Confirm from the IP register; fix the IP |
| Redundancy alarms | Port roles / PRP settings changed | Compare port + PRP settings with the peer |
| Can't log in after import | Users copied from the peer | Use the peer's admin credentials, then change them |

---

## Lessons from the field
- **Clone, don't rebuild.** Copying a proven config is faster and safer than configuring from scratch.
- **Change the minimum.** Only identity values differ between twin switches.
- **Watch for hex.** IPs and keys are often stored in hex in HiOS XML.
- **Restrict who can access switch management.** A "copy software" attempt by a user caused this outage.
- **Keep config backups of every switch.** It turns an outage into a 2-minute fix.

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)
