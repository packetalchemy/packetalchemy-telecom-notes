# IMS Registration and VoLTE Call Flow

## 📡 Overview

VoLTE is not a circuit call carried over LTE. Voice is a SIP session
over the packet core, anchored in the **IMS (IP Multimedia
Subsystem)**. Before any call, the UE must get an IMS PDN connection
and **register** with IMS so the network knows where to reach it.
Most "VoLTE not working" faults live in one of those two steps.

---

## 🧩 Building Blocks

- **IMS APN bearer** — PDN connection (usually APN `ims`), default
  bearer **QCI 5** for SIP signalling; P-CSCF addresses arrive in
  PCO, or via DHCP/DNS.
- **P-CSCF** — the UE's first SIP hop; enforces signalling security
  and reserves media QoS via the PCRF over **Rx**.
- **I-CSCF / S-CSCF** — I-CSCF routes registration to an S-CSCF
  assigned via HSS over **Cx**; S-CSCF holds the registration,
  applies iFC triggers, and routes calls.
- **HSS** — IMS subscription: IMPI/IMPU identities, AKA credentials,
  service profile with initial filter criteria.
- **TAS / MMTEL AS** — supplementary services (barring, forwarding,
  CLIR) over **ISC**.

---

## 🔄 Registration, Then a Call

1. **IMS PDN + P-CSCF discovery** — UE activates the IMS APN, gets
   an IP address, QCI 5 bearer, and P-CSCF address(es) in PCO.
2. **First REGISTER** — SIP REGISTER via P-CSCF to I-CSCF, which asks
   the HSS (Diameter **UAR/UAA** on Cx) which S-CSCF to use.
3. **AKA challenge** — S-CSCF fetches authentication vectors
   (**MAR/MAA**) and replies **401 Unauthorized** with RAND/AUTN.
   The UE re-REGISTERs with the AKA response; IPsec security
   associations (Gm) protect UE ↔ P-CSCF signalling from here on.
4. **Registration completes** — S-CSCF stores the binding, downloads
   the profile (**SAR/SAA**), returns **200 OK** with Service-Route
   and Path, and third-party-registers the UE at the TAS over ISC.
5. **Call setup** — INVITE with SDP offer: P-CSCF → S-CSCF → TAS →
   terminating side. The P-CSCF sends a Diameter **AAR** on Rx; the
   PCRF binds the AF session to the Gx session and triggers a
   **dedicated QCI 1 bearer** for voice via PGW → SGW → eNB.
6. **Preconditions** — **183 Session Progress**, PRACK, and UPDATE
   confirm QoS is reserved before 180 Ringing, then 200 OK / ACK.
   RTP (AMR-WB or EVS) flows on QCI 1; BYE releases both.

---

## ⚠️ Common Issues

- No IMS bearer or empty PCO: data works, UE never registers — check
  APN provisioning and P-CSCF delivery first.
- Repeated 401 loops: AKA synchronisation failure (SQN mismatch) or
  wrong IMPI format.
- 403 on REGISTER: identity not provisioned in HSS, or roaming
  policy rejects the registration.
- INVITE fails, registration fine: Rx AAR cannot bind to a Gx
  session — IP or APN mismatch with the IMS PDN connection.
- Connected, no audio: QCI 1 bearer up but media blocked (NAT,
  firewall pinhole, wrong SDP address/port).
- Re-registration storms: short expiry or IPsec SA lifetime mismatch.

---

## 🔌 Related Interfaces

- Gm (UE ↔ P-CSCF) — SIP, IPsec protected
- Mw (CSCF ↔ CSCF) — SIP routing inside IMS
- Cx/Dx (CSCF ↔ HSS) — Diameter UAR, MAR, SAR
- Rx (P-CSCF ↔ PCRF) — media QoS authorization
- Gx (PGW ↔ PCRF) — PCC rules creating the QCI 1 bearer
- ISC (S-CSCF ↔ TAS) — service control

---

## 🧠 PacketAlchemy Note

Debug VoLTE in order: IMS bearer, P-CSCF discovery, registration,
then call. An unregistered UE cannot receive calls, and a call
without its QCI 1 bearer is best-effort data with a SIP header.
Find the first step that breaks — the rest is only symptoms.

---

## 👤 Author

PacketAlchemy  
Telecom Engineering Notes | IMS | VoLTE | SIP | Cx | Rx | QCI 1
