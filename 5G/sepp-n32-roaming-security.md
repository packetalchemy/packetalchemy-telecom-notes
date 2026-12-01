# SEPP and N32: The 5G Roaming Firewall

## 📡 Overview

In 4G roaming, Diameter signalling between operators crossed the
interconnect largely in the clear, protected only by the Diameter Edge
Agent and the trust placed in the IPX provider. 5G closes that gap
with the **SEPP (Security Edge Protection Proxy)** — a dedicated
security gateway at the edge of every PLMN that guards all inter-PLMN
control-plane traffic on the **N32** reference point.

Every 5G service-based message that leaves one operator's core for
another — an AMF in the visited network talking to the home UDM or
AUSF, an SMF reaching the home PCF — passes through the visited
SEPP, across the interconnect, and through the home SEPP. Nothing
crosses the PLMN boundary unprotected.

---

## 🧩 SEPP Building Blocks

- **cSEPP / pSEPP** — the two roles of a SEPP. The consuming SEPP
  (cSEPP) sends a request toward the partner network; the producing
  SEPP (pSEPP) receives it and forwards it to the local NF. One SEPP
  plays both roles, depending on message direction.
- **N32-c** — the control plane between two SEPPs. Used for the N32
  handshake: negotiating security capabilities, exchanging certificates,
  and agreeing on the protection that N32-f will apply. Protected by
  mutual TLS (TLS 1.2 or above).
- **N32-f** — the forwarding plane. Carries the actual inter-PLMN
  service requests and responses, protected by PRINS (Protocol for
  N32 Interconnect Security).
- **PRINS** — the N32 application-layer security protocol. Sensitive
  information elements are encrypted with JWE, and the whole message
  (or selected parts) is integrity-protected and signed with JWS,
  so the interconnect can route the message without reading it.
- **IPX provider** — the roaming hub between operators. It transports
  N32 traffic but, with PRINS, cannot read the protected subscriber
  data inside it.

---

## 🔄 How N32 Protection Works

1. **Handshake (N32-c)** — the two SEPPs establish mutual TLS and
   negotiate: PRINS or TLS-only, the JWE/JWS algorithms, and the
   security capability each side supports.
2. **Message arrives** — a local NF (for example, a visited AMF)
   sends a service request toward a home NF. The local SEPP intercepts
   it at the PLMN edge.
3. **Protect (cSEPP)** — the cSEPP encrypts sensitive IEs (SUPI,
   authentication vectors, location data) with JWE and signs the
   message with JWS. Non-sensitive routing information stays readable
   so the IPX can forward it.
4. **Forward (N32-f)** — the protected message crosses the IPX to the
   partner SEPP, which verifies the signature and decrypts the
   protected IEs.
5. **Deliver (pSEPP)** — the pSEPP forwards the original, unprotected
   message to the destination NF inside the home PLMN. The return
   message follows the same path in reverse.

---

## ⚠️ Common Issues

- Handshake mismatch: the two SEPPs agree on no common PRINS
  algorithm, so N32-f never comes up and roaming signalling stalls
  before any procedure starts.
- Certificate expiry: N32-c mutual TLS breaks at once — every
  inter-PLMN procedure fails at the same time, which looks like a
  partner outage but is local.
- IPX modifying headers: an intermediate hop rewrites an HTTP/2
  header that the JWS covers, so signature verification fails and
  the pSEPP drops a perfectly valid message.
- JWE key rotation: keys rotate on one side before the other side
  learns the new key, and decryption fails for a window of time.
- Clock skew: JWS validation rejects messages whose timestamps fall
  outside the accepted window, so NTP drift between SEPPs shows up
  as intermittent roaming failures.
- SUPI exposed: a misconfigured data-type policy leaves the SUPI or
  authentication data unencrypted, defeating the whole point of PRINS.

---

## 🔌 Related Interfaces

- N32 — SEPP ↔ SEPP, inter-PLMN control plane (N32-c and N32-f)
- N27 — inter-PLMN NRF discovery, finding the partner's NFs
- N12 (AMF ↔ AUSF) — authentication across the roaming boundary
- N8 (AMF ↔ UDM) — subscription data retrieval from the home network
- N24 (visited SMF ↔ home SMF) — home-routed PDU sessions

---

## 🧠 PacketAlchemy Note

Roaming failures that hit every subscriber at once, with no error
inside either core, usually live on the boundary between the networks.

When inter-PLMN procedures fail across the board, check the edge
first: is the N32-c handshake up, are the TLS certificates valid,
and is the pSEPP accepting or dropping the protected messages?

---

## 👤 Author

PacketAlchemy  
Telecom Engineering Notes | 5G Core | SEPP | N32 | Roaming | Security | PRINS
