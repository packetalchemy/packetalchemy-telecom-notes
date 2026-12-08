# Voice in 5G SA: EPS Fallback and VoNR

## 📡 Overview

A 5G standalone (SA) network carries data beautifully — but a phone
still needs to make a voice call. 5G itself has no circuit-switched
voice, and early SA deployments often have no VoNR (Voice over NR)
either. So 3GPP defined two ways to deliver voice in 5G SA:
**EPS Fallback** and **VoNR**.

- **VoNR** — the native path: the voice call stays on 5G NR, carried
  as an IMS call over a dedicated QoS flow, exactly like VoLTE on 4G.
- **EPS Fallback** — the bridge path: when the network cannot serve
  voice on NR, it moves the UE to LTE/EPC for the duration of the
  call, where a normal VoLTE call takes place, and returns the UE to
  5G afterwards.

Which path is used is a network decision, driven by UE capability,
subscription, radio coverage, and operator policy. An engineer who
reads a failed-call trace in 5G SA must first know which of the two
paths the network attempted.

---

## 🧩 Voice Building Blocks

- **IMS** — the IP Multimedia Subsystem. Voice in both 4G and 5G is
  an IMS service (SIP), not a core-network service. The UE registers
  with the IMS (P-CSCF) over the PDU session / PDN connection.
- **5QI=1** — the QoS flow for conversational voice: guaranteed bit
  rate, low delay (100 ms packet delay budget), high priority. In
  EPS Fallback the same service maps to QCI=1 on the LTE bearer.
- **Voice-centric vs data-centric** — a UE setting (TS 23.221). A
  voice-centric UE prefers a RAT that can serve voice; a
  data-centric UE stays on 5G and accepts that voice may be
  unavailable. The network reads this preference during registration.
- **N26 interface** — the interworking interface between AMF and
  MME. It enables a seamless inter-system handover (5GS ↔ EPS) with
  context transfer, so the UE does not have to re-attach from scratch.
- **Redirection vs handover** — EPS Fallback can move the UE in two
  ways: an N26-based handover (context preserved, faster) or an RRC
  redirection (the UE is told to move to LTE and re-attaches there).
  Redirection works even without N26, at the cost of a longer gap.
- **EPS Fallback indication** — the flag the network sends when it
  decides the voice call cannot stay on NR (e.g. in a PDU Session
  Modification or a NAS message), triggering the move to E-UTRAN.

---

## 🔄 How EPS Fallback Works

1. **IMS registration on 5G** — the UE registers to 5GS and then to
   IMS over its default PDU session. Voice capability is signalled:
   the UE reports it is IMS-voice capable, and the network confirms
   whether VoNR is supported in this area.
2. **Call initiation** — the user dials. SIP INVITE goes to the IMS.
   The P-CSCF asks the network for a voice bearer: a QoS flow with
   5QI=1 (via the PCF, `Npcf_SMPolicyControl`, and the SMF).
3. **The fallback decision** — the AMF/SMF see that VoNR is not
   available here (no NR voice support, or policy). Instead of
   setting up the 5QI=1 flow on NR, the network triggers EPS
   Fallback.
4. **Move to LTE** — with N26, the AMF and MME perform an
   inter-system handover: the UE moves to E-UTRAN with its session
   context transferred. Without N26, the gNB redirects the UE to LTE
   and the UE performs a Tracking Area Update / attach to EPC.
5. **VoLTE call** — on LTE the UE has an IMS PDN connection (or the
   transferred session) and a QCI=1 dedicated bearer. The IMS call
   proceeds as an ordinary VoLTE call.
6. **Return to 5G** — when the call ends, the UE moves back to NR:
   either by network-controlled redirection (fast return) or by
   idle-mode reselection to a 5G cell.

The whole detour is invisible to the user — except for a slightly
longer call setup time (typically 1–3 seconds extra) compared with a
native VoNR call.

---

## 📶 How VoNR Works

When the deployment supports it, voice never leaves 5G:

1. **IMS registration on NR** — the UE registers to IMS over a 5G
   PDU session, and the network confirms VoNR support for this
   tracking area.
2. **QoS flow setup** — on call initiation, the SMF creates a QoS
   flow with 5QI=1 (plus 5QI=5 for IMS signalling) on the existing
   PDU session, and the gNB sets up a dedicated DRB for it.
3. **Call on NR** — SIP signalling and RTP voice media flow over NR
   end to end. If the UE moves out of NR coverage mid-call, the
   network hands the call over to LTE — a VoNR-to-VoLTE handover,
   the mirror image of EPS Fallback.
4. **No detour** — call setup is faster than EPS Fallback, and the
   UE keeps its 5G data session untouched throughout the call.

VoNR is the target architecture. EPS Fallback is the migration tool
that lets operators launch 5G SA voice before NR coverage and IMS
support are ready everywhere.

---

## ⚠️ Common Issues

- Fallback never triggers: the UE is voice-centric but the network
  does not support VoNR and EPS Fallback is misconfigured — the call
  fails at the SIP stage with no bearer and no fallback attempt.
- No N26, slow fallback: without the AMF–MME interface the network
  falls back to RRC redirection; call setup stretches and the IMS
  re-registration on LTE can time out, dropping the call.
- 5QI=1 flow rejected: the SMF/PCF cannot establish the voice QoS
  flow (policy, slice, or subscription missing the voice service),
  so the call is rejected before any fallback is attempted.
- UE stuck on LTE after the call: fast return to NR is not
  configured, so the subscriber stays on 4G for data until reselection
  happens — visible as "5G disappeared after a call".
- Voice-centric mismatch: a data-centric UE stays on 5G and the call
  fails, while a voice-centric UE in a no-voice area falls back on
  every call — both are configuration, not radio faults.
- Emergency calls: emergency voice must never depend on VoNR
  availability; the network falls back to EPS (or CSFB in NSA) for
  emergency sessions even where normal VoNR is supported.

---

## 🔌 Related Interfaces

- N1 — UE ↔ AMF, NAS (registration, voice capability, fallback indication)
- N26 — AMF ↔ MME, inter-system handover for EPS Fallback
- N2 / N3 — gNB ↔ AMF / UPF, NR radio and user plane for VoNR
- S1-MME / S1-U — eNB ↔ MME / SGW, the LTE side of the fallback
- Gm — UE ↔ P-CSCF, SIP signalling for the IMS voice call
- N5 / Rx — P-CSCF ↔ PCF, voice QoS authorisation (5QI=1)
- N7 — SMF ↔ PCF, QoS policy for the voice flow
- S6a — MME ↔ HSS, subscription data for the LTE attach after fallback

---

## 🧠 PacketAlchemy Note

When a 5G SA subscriber reports "calls fail, data is fine", do not
start with the radio. Ask first: was this call supposed to be VoNR
or EPS Fallback? Check whether a 5QI=1 flow was requested, whether
the fallback indication was sent, and whether the UE actually
reached LTE and re-registered to IMS.

Most 5G voice faults live in that decision — not in the air
interface.

---

## 👤 Author

PacketAlchemy  
Telecom Engineering Notes | 5G Core | VoNR | EPS Fallback | IMS Voice | 5QI=1 | N26
