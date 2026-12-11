# LTE QoS and Bearer Management: QCI, ARP, and Dedicated Bearers

## 📡 Overview

In LTE, QoS is enforced per **EPS bearer** — a logical pipe between
the UE and the PGW with a defined treatment. Every PDN connection
has exactly one **default bearer** (non-GBR, best effort) and can
have zero or more **dedicated bearers**, each carrying traffic that
needs different treatment, e.g. voice.

One idea: the bearer is the unit of QoS in EPC. Same PDN, same IP —
but a voice packet and a download travel on different bearers, with
different guarantees.

---

## 🧩 Building Blocks

- **QCI (QoS Class Identifier)** — 1..9 (standardized), defines
  resource type (GBR or non-GBR), priority level, packet delay
  budget, and packet error loss rate.
- **ARP (Allocation and Retention Priority)** — priority for
  admission control: can this bearer pre-empt others, and can it be
  pre-empted when resources run out?
- **GBR / MBR** — per-GBR-bearer guaranteed and maximum bit rates,
  enforced by the PGW and the eNodeB scheduler.
- **APN-AMBR** — aggregate maximum bit rate across all non-GBR
  bearers of one APN; enforced in the PGW.
- **UE-AMBR** — aggregate cap across all non-GBR bearers of the UE;
  enforced in the eNodeB.
- **TFT (Traffic Flow Template)** — packet filters (IP 5-tuple,
  DSCP, ports) that decide which bearer an uplink/downlink packet
  belongs to. Downlink TFT lives in the PGW; uplink TFT is sent to
  the UE in NAS signalling.

---

## 🔄 How a Dedicated Bearer Is Born

1. **PCRF decides** — over Gx, the PCRF sends a PCC rule to the
   PGW/PCEF: service data flow filters, QCI, ARP, GBR/MBR.
2. **PGW binds the flow** — the PGW creates a dedicated bearer
   context with a TFT and sends a Create Bearer Request over S5/S8
   to the SGW, then to the MME.
3. **MME signals the UE** — an E-RAB Setup / Activate Dedicated EPS
   Bearer Context Request (NAS) carries the TFT, QCI, and ARP to
   the UE and the eNodeB over S1.
4. **eNodeB admits** — the scheduler checks ARP and available
   resources; a GBR bearer reserves capacity, a non-GBR bearer
   shares what is left.
5. **Traffic splits** — the PGW classifies downlink packets against
   the TFT; the UE classifies uplink packets the same way.

A dedicated bearer can also be **network-triggered** (AF via Rx to
the PCRF, e.g. IMS voice) or **UE-requested** (Bearer Resource
Modification Request, e.g. a video app asking for better QoS).

---

## 📊 Key QCI Values

- **1** — GBR, conversational voice (100 ms, 10⁻²)
- **2** — GBR, conversational video (150 ms)
- **3** — GBR, real-time gaming (50 ms)
- **4** — GBR, buffered video streaming (300 ms)
- **5** — non-GBR, IMS signalling (100 ms)
- **6** — non-GBR, voice/video interactive gaming (300 ms)
- **7** — non-GBR, interactive gaming (100 ms)
- **8/9** — non-GBR, buffered video / TCP best effort (300 ms)

QCI 5 is the classic trap: IMS signalling is the highest-priority
non-GBR class, but it is still non-GBR — under congestion it can be
starved if ARP lets data bearers pre-empt it.

---

## ⚠️ Common Issues

- Voice works but calls drop at busy hours: the QCI 1 GBR bearer
  is rejected at admission — ARP too low, or the eNodeB has no
  reserved capacity left.
- Data is slow even with good radio: APN-AMBR or UE-AMBR caps the
  non-GBR bearers, not the radio link.
- One app is slow, the rest fine: its traffic never matches the
  dedicated bearer's TFT, so it rides the default bearer (QCI 9).
- Dedicated bearer activation fails: the UE rejects the TFT — a
  filter the UE cannot parse, or a duplicate filter already in use.
- Everything works except after handover: the target eNodeB
  re-admits bearers by ARP, and low-priority GBR bearers may be
  downgraded or dropped at the X2/S1 handover.

---

## 🔌 Related Interfaces

- Gx (PGW/PCEF ↔ PCRF) — PCC rules with QCI, ARP, GBR/MBR
- Rx (PCRF ↔ AF/IMS) — application-triggered QoS requests
- S5/S8 (SGW ↔ PGW), S11 (MME ↔ SGW) — bearer creation signalling
- S1-MME / S1-U (MME/eNodeB) — E-RAB setup and bearer context to UE
- S6a (MME ↔ HSS) — subscribed APN-AMBR and default QCI/ARP

---

## 🧠 PacketAlchemy Note

QoS bugs rarely live in the QCI value itself.

They live in the **chain** — the PCRF's rule, the PGW's TFT, the
MME's signalling, the eNodeB's admission. One broken link and the
QCI on paper means nothing on the air.

---

## 👤 Author

PacketAlchemy  
Telecom Engineering Notes | LTE | EPC | QoS | QCI | ARP | EPS Bearer | PCRF
