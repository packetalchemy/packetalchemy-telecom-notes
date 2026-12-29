# EN-DC (NSA Option 3x): NR Anchored on LTE

## 📡 Overview

**EN-DC (E-UTRA–NR Dual Connectivity)** is the Non-Standalone (NSA)
5G architecture: the UE connects to an LTE **eNB as Master Node
(MN)** and an NR **gNB as Secondary Node (SN)** at the same time,
while the core stays **EPC** — no 5GC involved. Control plane
(NAS, S1-MME) runs only through the eNB to the MME; the gNB has no
direct MME connection in NSA. NR is added purely as extra radio
capacity for user data. In **Option 3x**, the most widely deployed
variant, the S1-U bearer from the SGW terminates at the **gNB**,
which splits traffic between its own NR leg and the eNB leg.

---

## 🧩 Bearer Types

- **MCG bearer** — carried only on LTE (eNB), S1-U terminates at
  the eNB. Used e.g. for the IMS voice bearer in many deployments.
- **SCG bearer** — carried only on NR (gNB), S1-U terminates at
  the gNB (this is Option 3a behaviour for that bearer).
- **Split bearer** — PDCP sits in one node and sends PDUs over
  both LTE and NR legs. In Option 3x PDCP is in the gNB, and the
  LTE leg is fed over **X2-U** from gNB to eNB. Option 3 puts PDCP
  in the eNB instead; Option 3a has no split at all.

---

## 🔄 How NR Gets Added

1. **Capability + subscription gate** — the UE reports MR-DC
   capability (supported LTE+NR band combinations); the MME checks
   the HSS subscription for permission to use dual connectivity
   with NR and signals the allowance to the eNB over S1.
2. **Measurement** — the eNB configures NR measurements; the UE
   reports an NR neighbour crossing the **B1 event** threshold.
3. **Secondary Node Addition** — the eNB sends an X2AP **SgNB
   Addition Request**; the gNB admits bearers and returns the NR
   RRC configuration inside a container.
4. **RRC reconfiguration** — the eNB forwards the NR config to the
   UE in an LTE RRC Connection Reconfiguration; the UE syncs to
   the NR **PSCell** and confirms.
5. **Path switch (3x)** — for split/SCG bearers the eNB asks the
   MME (S1AP E-RAB Modification Indication) to move the S1-U
   endpoint from eNB to gNB; the SGW updates its downlink tunnel.
6. **Release / change** — when NR coverage fades, the eNB releases
   the SN (SgNB Release) and bearers fall back to LTE-only; the
   S1-U path switches back to the eNB.

---

## ⚠️ Common Issues

- NR never added despite coverage: DCNR permission missing in the
  subscription, or the UE's band combination does not include the
  deployed LTE+NR pair.
- SgNB Addition rejected: X2 transport problems, gNB admission
  control, or security key (S-KgNB) derivation mismatch.
- Split bearer slower than NR alone: the X2-U link between gNB and
  eNB is the bottleneck — in 3x every LTE-leg byte crosses X2, and
  X2 latency breaks PDCP reordering.
- Throughput collapse at cell edge: B1 threshold too optimistic,
  so NR is added on a weak PSCell and PDCP waits on the slow leg.
- Voice bearer on split bearer: jitter from two unequal legs —
  many operators pin QCI 1 to an MCG bearer for this reason.
- SN failure loops: repeated addition/release (ping-pong) when
  hysteresis and time-to-trigger are poorly tuned.

---

## 🔌 Related Interfaces

- S1-MME (eNB ↔ MME) — NAS, E-RAB setup/modification, DCNR signal
- S1-U (SGW ↔ eNB/gNB) — GTP-U; endpoint moves to the gNB in 3x
- X2-C (eNB ↔ gNB) — X2AP: SgNB addition, release, SN change
- X2-U (eNB ↔ gNB) — GTP-U forwarding for the split-bearer leg,
  plus DL data delivery status for flow control
- S11 (MME ↔ SGW) — bearer modification when the S1-U path moves

---

## 🧠 PacketAlchemy Note

EN-DC is a radio trick with a core-network shadow: the EPC sees an
ordinary EPS bearer, but the S1-U endpoint quietly moves to a gNB,
and the real split point is PDCP in that gNB. When NSA throughput
disappoints, do not start at the SGW — check whether the bearer is
MCG, SCG, or split, where PDCP sits, and whether X2-U capacity and
latency can carry the LTE leg.

---

## 👤 Author

PacketAlchemy  
Telecom Engineering Notes | 5G NSA | EN-DC | EPC | X2 | S1-U | Dual Connectivity
