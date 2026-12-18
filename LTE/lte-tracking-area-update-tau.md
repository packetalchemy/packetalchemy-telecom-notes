# LTE Tracking Area Update (TAU): Keeping the MME's Map Current

## 📡 Overview

An idle LTE UE does not tell the network about every cell it
crosses. Instead, the **MME** gives it a **TAI list** — a set of
Tracking Areas (each identified by a TAI: MCC + MNC + TAC) where
it may move freely. Only when the UE camps on a cell whose TAI is
outside that list, or when its periodic timer expires, does it run
a **Tracking Area Update (TAU)** over S1-MME. TAU is how the MME
keeps its location map fresh enough to page the UE, without
paying signaling for every cell reselection.

---

## 🧩 When TAU Triggers

- **TAI not in list** — the UE reselects a cell in a Tracking
  Area outside its assigned TAI list (normal TAU).
- **Periodic timer T3412** — expires while the UE stays idle;
  the UE performs a periodic TAU so the MME knows it is still
  alive and reachable. The MME sets the T3412 value in Attach
  Accept / TAU Accept.
- **Return to coverage** — the UE regains E-UTRAN coverage after
  being out of service, or returns from GERAN/UTRAN (inter-RAT
  TAU, where the MME may need context from the old SGSN).
- **Bearer / capability changes** — e.g. the UE needs to signal
  new radio capabilities or request bearer resource changes
  (TAU with the "active" flag, which also re-establishes the
  S1 bearer path for pending uplink data).

---

## 🔄 How the Procedure Works

1. **TAU Request** — the UE sends a NAS Tracking Area Update
   Request (with its GUTI, last visited TAI, and update type)
   inside an RRC connection; the eNB forwards it to the MME in
   an S1AP Initial UE Message.
2. **Context retrieval** — if the GUTI points to a different
   MME, the new MME fetches the UE context from the old MME
   (GTPv2-C Context Request/Response on S10), or from the SGSN
   for inter-RAT moves (S3).
3. **Authentication / security** — the MME may run EPS AKA and
   NAS security mode control if keys or algorithms need refresh.
4. **Location update** — if the MME changed, it sends Diameter
   Update-Location-Request (ULR) on S6a; the HSS answers (ULA)
   with subscription data and cancels the old MME's registration
   (CLR/CLA). Same-MME TAU skips this step.
5. **Bearer path update** — if the SGW changes, the MME sends
   GTPv2-C Modify Bearer Request on S11 so the SGW/PGW update
   downlink tunnel endpoints; otherwise the bearers stay as-is.
6. **TAU Accept** — the MME replies with a new GUTI (if
   reallocated) and a fresh TAI list; the UE confirms with TAU
   Complete when a new GUTI was assigned. The RRC/S1 connection
   is then released and the UE returns to idle.

---

## ⚠️ Common Issues

- **TAI list too small** — UEs on a Tracking Area border ping-pong
  between lists, generating constant TAU signaling ("TAU storm"
  at cell edges, highways, and rail lines).
- **TAI list too large** — paging must be sent to every eNB in
  every TA of the list, wasting radio resources and delaying
  mobile-terminated calls and SMS.
- **T3412 mismatch** — if T3412 is longer than the MME's implicit
  detach timer (T3412 + margin, typically +4 minutes), the MME
  detaches a UE that still thinks it is registered; paging fails
  silently until the next periodic TAU.
- **Context not found** — the old MME/SGSN does not recognize the
  GUTI/P-TMSI; the new MME must fall back to a full Attach with
  identity request and authentication.
- **TAU Reject causes** — e.g. #9 "UE identity cannot be derived"
  or #10 "implicitly detached" force the UE to re-attach; #15
  "no suitable cells in tracking area" bars it from that TA.

---

## 🔌 Related Interfaces

- S1-MME (eNB ↔ MME) — S1AP Initial UE Message, NAS transport
- S10 (MME ↔ MME) — GTPv2-C context transfer on MME change
- S3 (MME ↔ SGSN) — inter-RAT context transfer
- S6a (MME ↔ HSS) — Diameter ULR/ULA, CLR/CLA on MME change
- S11 (MME ↔ SGW) — GTPv2-C Modify Bearer if the SGW changes
- NAS (UE ↔ MME) — TAU Request/Accept/Complete/Reject, T3412

---

## 🧠 PacketAlchemy Note

TAU design is a signaling-versus-paging trade-off. Small TAI
lists page cheaply but update often; large lists update rarely
but page everywhere. When you see TAU spikes or paging failures,
check the TAI list design and the T3412 / implicit-detach timer
pair before blaming the radio.

---

## 👤 Author

PacketAlchemy  
Telecom Engineering Notes | LTE | EPC | MME | TAU | NAS | S1-MME | Idle Mode
