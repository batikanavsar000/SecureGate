# SecureGate: Dual-DMC8 Access Control and Intrusion Alarm

CEN303 Microprocessors and Microcontrollers, Final Project

SecureGate is a password door lock with an intrusion alarm, built with two DMC8 microcomputers in the DEEDS simulator. All code is written in DMC8 Assembly.

- **DMC8-A (Panel)** reads the user's digits and shows the result.
- **DMC8-B (Guard)** stores the password, checks it, counts tries and controls the door and the alarm.

## Techniques used

| Technique | Where |
| --- | --- |
| Polling | A polls the ENTER button (press and release) |
| Bidirectional handshake | Every digit goes from A to B with STB/ACK. The ACK byte also carries the OK/ERR result |
| Interrupt | FORCE button -> NOT gate -> B's Int pin. The ISR at 0038h turns on the alarm and returns to the main program |

## Features

- 4-digit password stored in ROM (`DB 2,0,2,6`)
- B always takes all 4 digits before answering, so the code cannot be found one digit at a time
- 3 tries shown on the TRIES display
- Lockout after 3 wrong codes: ALARM on, then back to 3 tries
- Forced-door alarm that can interrupt the system at any moment, even in the middle of a code entry

## Files

```
SecureGate/
├── hardware/
│   └── SecureGate.pbs      Deeds-DcS circuit (both DMC8s and all peripherals)
├── asm/
│   ├── A_Panel.mc8         DMC8-A source code (Deeds-McE project)
│   └── B_Guard.mc8         DMC8-B source code (Deeds-McE project)
├── report/
│   └── SecureGate_Report.pdf
└── README.md
```

## How to run

1. Install DEEDS from https://www.digitalelectronicsdeeds.com (we used version 3.30.412, Windows).
2. Open `hardware/SecureGate.pbs` in **Deeds-DcS**.
3. Right-click the **left** DMC8 -> **Load Microcomputer Project** -> `asm/A_Panel.mc8`.
4. Right-click the **right** DMC8 -> **Load Microcomputer Project** -> `asm/B_Guard.mc8`.
5. Start the simulation and move the animation clock slider to **25 kHz**.
6. Pick a digit on **DIGIT**, then hold **ENTER** for about half a second. Repeat for 4 digits.
7. The password is **2-0-2-6**.
8. Press **FORCE** at any time to test the forced-door alarm.

To edit the code, open the `.mc8` file in **Deeds-McE**, assemble with Ctrl+F9, save, and load it again into the DMC8 in Deeds-DcS.

## What to expect

| Action | Result |
| --- | --- |
| Enter 2-0-2-6 | OK and DOOR LEDs on, DOOR turns off after ~3 s, TRIES = 3 |
| Enter a wrong code | ERR LED on, TRIES goes down by 1 |
| 3 wrong codes in a row | TRIES = 0, ALARM on for ~3 s, then TRIES = 3 |
| Press FORCE | ALARM on for ~3 s, then the system continues where it was |

## Port map

**DMC8-A (Panel)**

| Port | Bits | Signal |
| --- | --- | --- |
| IA (00h) | 0-3 / 7 | DIGIT / ENTER |
| IC (02h) | 0 / 1 / 2 | ACK / OK / ERR from B |
| OA (00h) | 0 / 1 | OK LED / ERR LED |
| OC (02h) | 0 | STB to B |
| OD (03h) | 0-3 | DATA to B |

**DMC8-B (Guard)**

| Port | Bits | Signal |
| --- | --- | --- |
| IA (00h) | 0-3 | DATA from A |
| IB (01h) | 0 | STB from A |
| OB (01h) | 0 / 1 / 2 | ACK / OK / ERR to A |
| OC (02h) | 0 / 1 | DOOR LED / ALARM LED |
| OD (03h) | 0-3 | TRIES display |
| Int | - | FORCE button through a NOT gate |

## Reference

G. Donzellini, A. M. Garavagno, L. Oneto, *Introduction to Microprocessor-Based Systems Design*, Springer, 2022. Chapter 4 (handshake, polling and interrupt examples).

## Group members

| Name | Student ID |
| --- | --- |
| Batıkan Avşar | 23040102031 |
| Ahmet Demir | 23040102028 |
| Mehmet Ali Yılmaz | 24040102008 |
| Yiğit Cihan | 23040102042 |
| Yiğit Taner | 23040102044 |
