# Diameter Rx: How IMS Asks the PCRF for Voice QoS

## 🔌 Overview

Rx is the Diameter interface between the Application Function (AF)
and the PCRF, defined in 3GPP TS 29.214. In a VoLTE network the AF
is the P-CSCF: it sees the SIP signalling and the SDP media
description, but it cannot touch bearers. The PCRF can — through
Gx it controls the PGW. Rx is how the P-CSCF tells the PCRF "this
subscriber is starting a voice call, these are the media flows,
give them guaranteed QoS".

Without Rx, a VoLTE call would run as best-effort data on the
default bearer (typically QCI 9) and compete with every download
on the phone. With Rx, the PCRF installs a PCC rule over Gx and
the PGW creates a dedicated bearer, normally QCI 1, reserved for
the voice media.

---

## 🧩 Main Procedures

### AAR / AAA — AA-Request / Answer
The P-CSCF sends an AAR when it learns the negotiated media, for
example from the SDP in a SIP INVITE or 183 Session Progress. It
carries the subscriber identity (Subscription-Id), the UE IP
address (Framed-IP-Address), an AF-Application-Identifier such as
IMS voice, and one Media-Component-Description per media stream:
media type (audio/video), codec data, requested bandwidth, and
Flow-Descriptions with the source/destination IP addresses and
ports of the RTP flow.

The PCRF authorizes the request against subscription and policy,
then answers with an AAA. The authorized QoS is pushed to the PGW
over Gx as a PCC rule, which triggers dedicated bearer creation
toward the SGW and MME.

### RAR / RAA — Re-Auth-Request / Answer
The PCRF uses RAR to notify the P-CSCF of events it subscribed to
with Specific-Action AVPs — for example loss of bearer, QoS
change, or the IP-CAN session being released. The P-CSCF can then
release the SIP dialog instead of leaving a call with no media
path.

### STR / STA — Session-Termination-Request / Answer
When the call ends (SIP BYE), the P-CSCF sends an STR. The PCRF
removes the PCC rules it installed for that AF session, and the
PGW deletes the dedicated bearer.

### ASR / ASA — Abort-Session-Request / Answer
The PCRF can abort the AF session, for example when the IP-CAN
session disappears. The P-CSCF tears down the associated SIP
dialog.

---

## 🔗 Session Binding: The Fragile Part

Rx only works if the PCRF can match the AF session to the right
IP-CAN (Gx) session. This binding uses the subscriber identity
and the UE IP address from the AAR. If the address the P-CSCF
sees does not match the address the PGW assigned — NAT in between,
an IPv6 prefix reported differently, a stale binding after
re-attach — the PCRF cannot find the session and rejects the AAR
with an "IP-CAN session not available" error. SIP may still
complete, but the call runs without its dedicated bearer.

Mid-call changes repeat the cycle: a re-INVITE that adds video or
changes codec produces a new AAR, and the PCRF updates the PCC
rules and bearer QoS to match.

---

## ⚠️ Common Issues

- AAR rejected, IP-CAN session not available: binding mismatch
  between the UE IP in the AAR and the Gx session at the PCRF.
- Call connects but sounds bad under load: Rx failed or was never
  sent, so voice stayed on the default bearer with no QCI 1.
- Dedicated bearer created but no media: Flow-Description ports
  or addresses do not match the actual RTP, so packets miss the
  bearer filters (TFT) and fall back to the default bearer.
- Bearer never released after BYE: STR missing or failed, leaving
  stale PCC rules and a dedicated bearer until timers clean up.
- Video upgrade fails: the second AAR asks for more bandwidth
  than policy or subscription allows, and the PCRF authorizes
  audio only or rejects the modification.
- One-way audio after handover: media flow descriptions still
  point at pre-handover addresses while the bearer was rebuilt
  with new filters.

---

## 🔌 Related Interfaces

- Rx (P-CSCF/AF ↔ PCRF)
- Gx (PGW ↔ PCRF) — where the authorized QoS becomes a PCC rule
- Gm (UE ↔ P-CSCF) — SIP signalling that triggers Rx
- Cx (CSCF ↔ HSS) — IMS registration behind the call
- N7 (SMF ↔ PCF) and N5 (AF ↔ PCF) — the 5G successors of Gx/Rx

---

## 🧠 PacketAlchemy Note

SIP negotiates the call. SDP describes the media. But neither can
reserve radio resources — that is Rx's job.

When a VoLTE call has signalling but poor audio, do not only read
the SIP trace. Check whether the AAR was accepted, whether Gx
installed the rule, and whether a QCI 1 bearer actually exists.
Voice quality is decided on Rx and Gx long before the first RTP
packet flows.

---

## 👤 Author

PacketAlchemy  
Telecom Engineering Notes | PS Core | Diameter | IMS | VoLTE
