# Factory I/O Distribution Belt

[![Version](https://img.shields.io/github/v/tag/SyafiqAdam-03/FactoryIO-Distribution-Belt?label=version&color=0e8a16)](https://github.com/SyafiqAdam-03/FactoryIO-Distribution-Belt/tags)
[![PLC](https://img.shields.io/badge/PLC-S7--1200-005B9F)](#)
[![TIA Portal](https://img.shields.io/badge/TIA%20Portal-V20-005B9F)](#)
[![Factory I/O](https://img.shields.io/badge/Factory%20I%2FO-2.4.3-orange)](#)

A simulated distribution belt plant controlled by a Siemens S7-1200 PLC and supervised through a View of Things web interface. The scene, the ladder program and the web page were built for the **BBN 32005 System Integration Designing** individual assignment at Universiti Tun Hussein Onn Malaysia.

The plant moves packages from three loading stations onto a 6 m main belt and counts them at the end of the line. It supports manual jog, automatic batch running, fault detection with acknowledgment, and local or web control.

![Distribution belt scene](Docs/Factory%2001.png)

---

## 🎬 Demo

A demonstration video and a project poster are planned for **v1.1**. Until then, the screenshots below and the report PDF show the plant in operation.

---

## ⚙️ How It Works

1. **Power-up:** the power selector energises the panel and the plant enters stand-by. The stack light shows red when off, yellow in stand-by and green while running.
2. **Manual mode:** with Auto mode off, the main belt jogs left or right while the JOG button is held.
3. **Automatic mode:** with Auto mode on, START runs the plant. Packages are transferred from the station belts to the main belt and counted by the end-of-line sensors.
4. **Batch control:** the operator sets a batch size from 1 to 30. When the received count reaches the set value, the run stops and the system waits for acknowledgment.
5. **Fault handling:** if a package blocks R SENS 1 for 10 s in Auto mode while the batch is incomplete, the alarm is activated and the plant stops. Acknowledging the fault clears it.
6. **Web control:** the View of Things page can take control from the local panel, start and stop the plant, select Auto mode, acknowledge faults and display live counters.

---

## 🖥️ Visualization

The Homepage shows the main station status (OFFLINE, STAND-BY, RUNNING), the status of SUB 1, SUB 2 and SUB 3, the item received and returned values, the batch size and the per-station item counts. Buttons provide START, STOP, AUTO and ACKNOWLEDGE, and a slider sets the batch size.

![View of Things interface](Docs/VoTPanel.png)

---

## 🔌 I/O Table

### Inputs

| Address | Tag | Description |
| :--- | :--- | :--- |
| `%I0.0` | POWER OFF | Power off pushbutton |
| `%I0.1` | POWER ON | Power on pushbutton |
| `%I0.2` | Emergency Stop | Normally closed; TRUE means healthy |
| `%I0.3` | AUTO B | Auto/manual mode button |
| `%I0.4` | JOG L B | Jog the main belt in the negative direction |
| `%I0.5` | JOG R B | Jog the main belt in the positive direction |
| `%I0.6` | STATION L B | Manual button for the left station belt |
| `%I0.7` | STATION M B | Manual button for the middle station belt |
| `%I1.0` | STATION R B | Manual button for the right station belt |
| `%I1.1` | STATION B B | Barrier station button; also used to acknowledge |
| `%I1.2` | R SENS 1 | End-of-line sensor for package counting |
| `%I1.3` | D SENS 1 | Detection sensor at the left station |
| `%I1.4` | D SENS 2 | Detection sensor at the middle station |
| `%I1.5` | D SENS 3 | Detection sensor at the right station |
| `%I1.6` | START B | Start pushbutton |
| `%I1.7` | AB | Acknowledge batch button |
| `%I2.0` | R SENS 2 | Second end-of-line sensor |

### Outputs

| Address | Tag | Description |
| :--- | :--- | :--- |
| `%Q0.0` | S L R | Stack light, red |
| `%Q0.1` | S L Y | Stack light, yellow |
| `%Q0.2` | S L G | Stack light, green |
| `%Q0.3` | ALARM | Alarm siren |
| `%Q0.4` | AUTO L | Auto mode lamp |
| `%Q0.5` | BELT 6M + | Main belt forward |
| `%Q0.6` | BELT 6M - | Main belt reverse |
| `%Q0.7` | BELT 2M1 + | Left station belt forward |
| `%Q1.0` | BELT 2M2 + | Middle station belt forward |
| `%Q1.1` | BELT 2M3 + | Right station belt forward |
| `%Q1.2` | BELT 2M1 - | Declared, not used in the logic |
| `%Q1.3` | BELT 2M2 - | Declared, not used in the logic |
| `%Q1.4` | BELT 2M3 - | Declared, not used in the logic |
| `%Q1.5` | STATION L L | Left station lamp |
| `%Q1.6` | STATION M L | Middle station lamp |
| `%Q1.7` | STATION R L | Right station lamp |
| `%Q2.0` | STATION B L | Barrier station acknowledge lamp |
| `%Q2.1` | Superior L | Blinks when the web has control |
| `%Q2.2` | Ack L | Acknowledge lamp |
| `%Q2.3` | STR L | Ready-to-start lamp |
| `%QW100` | Counter Panel 1 | R SENS 1 count |
| `%QW102` | Counter Panel 2 | R SENS 2 count |

---

## 🧠 Control Logic

| Function | Logic |
| :--- | :--- |
| POWER | M2 AND Emergency Stop healthy AND no web stop |
| Stack light | Green = M2 AND M14; yellow = M2 AND NOT M14; red = M1 |
| Power timers | 1 s on-delay to set POWER, 1 s to clear it |
| Run latch | Set by START or the web start; reset by a fault or batch complete |
| Fault | R SENS 1 active for 10 s in Auto mode while the batch is incomplete |
| Batch complete | Both end-of-line counters complete; a 2 s timer ends the run |
| Web control | Superior lamp blinks at 1 Hz while WebData.Controller is TRUE |

---

## 🧰 Requirements

- **TIA Portal V20** (the project archive is `Assignment SEM5_2.0.zap20`)
- **S7-PLCSIM** (or a physical S7-1200)
- **Factory I/O 2.4.3**

---

## ▶️ Open and Run

1. Clone or download this repository as a ZIP file.
2. In TIA Portal, choose **Project → Retrieve** and open `Assignment SEM5_2.0.zap20`.
3. Compile the PLC program and start **S7-PLCSIM**.
4. Open `Assignment SEM5.factoryio` in Factory I/O.
5. In **Drivers**, select **Siemens S7-1200/1500** and connect it to the PLC in S7-PLCSIM.
6. Press **Play** in Factory I/O and use the control panel or the View of Things page.

---

## 📁 Repository Layout

| Path | Contents |
| :--- | :--- |
| `Assignment SEM5.factoryio` | Factory I/O scene |
| `Assignment SEM5_2.0.zap20` | TIA Portal V20 project archive |
| `BBN 32005 Individual Assignment Report (final).pdf` | Final report |
| `Docs/` | Scene, control panel and web interface screenshots |
| `CHANGELOG.md` | Release history |

The Word source of the report is not included in this repository.

---

## 🗺️ Versioning

The current release is **v1.0.0**, which contains the Factory I/O scene, the TIA Portal project, the View of Things interface, the report and the screenshots.

**v1.1** will add a demonstration video and a project poster. Releases are tagged `vMAJOR.MINOR.PATCH`; the history is in [CHANGELOG.md](CHANGELOG.md).

---

## 👤 Author

**Muhamad Syafiq Adam Bin Shamsul Azuan**  
BBN 32005 System Integration Designing, Universiti Tun Hussein Onn Malaysia
