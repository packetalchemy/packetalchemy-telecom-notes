# SMS over NAS in 5G: The SMSF

## 📡 Overview

5G SA has no circuit-switched domain and no MSC, yet SMS still has
to work — for banking OTPs, roaming welcome messages, and every
legacy service that assumes a phone number can receive a text.
3GPP's answer is **SMS over NAS**: the short message travels inside
5GMM NAS signalling between the UE and the AMF, and a dedicated
network function, the **SMSF (SMS Function)**, bridges that NAS
transport to the legacy SMS world of the SMS-SC.

No PDU session, no IMS registration, no IP address is needed. If
the UE is registered with the AMF, it can send and receive SMS.

---

## 🧩 Key Building Blocks

- **SMSF** — the 5GC function that terminates SMS over NAS. It
  activates/deactivates the SMS service per UE, relays MO and MT
  messages, and interworks with the SMS-SC using MAP/Diameter
  toward the legacy SMS-GMSC/IWMSC.
- **AMF** — a transparent relay. It carries the SMS payload inside
  UL/DL NAS Transport messages and forwards it to the SMSF; it
  never reads the message content.
- **UDM** — holds the SMS subscription data (SMS subscribed, MO SMS
  barring) and records which SMSF currently serves the UE, so MT
  messages can be routed.
- **N20** — AMF ↔ SMSF, carrying the Nsmsf_SMService operations.
- **N21** — SMSF ↔ UDM, for subscription data and SMSF registration.

---

## 🔄 How It Works

1. **Activation** — during registration the UE indicates SMS over
   NAS support. The AMF selects an SMSF and invokes
   Nsmsf_SMService_Activate; the SMSF fetches SMS subscription data
   from the UDM and registers itself there as the serving SMSF.
2. **MO SMS** — the UE sends a UL NAS Transport with payload
   container type "SMS". The AMF forwards it via
   Nsmsf_SMService_UplinkSMS, the SMSF passes it to the SMS-SC,
   and the delivery report returns the same way (RP-ACK inside a
   DL NAS Transport).
3. **MT SMS** — the SMS-SC routes the message to the SMSF recorded
   in the UDM. The SMSF calls Nsmsf_SMService_DownlinkSMS on the
   AMF, which pages the UE first if it is in CM-IDLE, then delivers
   the message in a DL NAS Transport.
4. **Memory available** — if the UE reported memory capacity
   exceeded, it later notifies via NAS; the SMSF informs the SMS-SC
   so queued messages are retried.
5. **Roaming** — the SMSF always sits in the home PLMN; the visited
   AMF relays NAS payloads home over N20, so SMS follows the
   subscriber without any visited SMS infrastructure.

---

## ⚠️ Common Issues

- UE never indicated SMS support at registration, so no SMSF was
  activated — data works, SMS silently does not.
- SMS subscription missing or MO SMS barred in the UDM: activation
  succeeds but every MO message is rejected by the SMSF.
- Stale SMSF registration in the UDM after re-registration: MT
  messages route to an SMSF that no longer serves the UE.
- Paging failure for a CM-IDLE UE: the MT message waits at the
  SMSF/AMF until the UE next registers or becomes reachable.
- SMS-SC interworking mismatch (MAP vs Diameter profile) between
  SMSF and SMS-GMSC: MO works, MT delivery reports never return.

---

## 🔌 Related Interfaces

- N1 (UE ↔ AMF) — NAS transport carrying the SMS payload container
- N20 (AMF ↔ SMSF) — Nsmsf_SMService activate, uplink/downlink SMS
- N21 (SMSF ↔ UDM) — SMS subscription data, SMSF registration
- SGd (MME ↔ SMS-SC) — the LTE equivalent this design replaces

---

## 🧠 PacketAlchemy Note

When a 5G SA subscriber has data but no SMS, do not start at the
SMS-SC. Check the chain in order: did the UE indicate SMS support,
did the AMF activate an SMSF, and does the UDM point at that SMSF?
Most "SMS is broken in 5G" cases break at one of those three links.

---

## 👤 Author

PacketAlchemy  
Telecom Engineering Notes | 5G Core | SMS over NAS | SMSF | N20 | AMF
