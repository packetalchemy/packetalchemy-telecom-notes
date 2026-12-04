# 5G Authentication: 5G AKA, SUCI and the AUSF

## 📡 Overview

Before a 5G network gives a subscriber anything — a slice, a PDU
session, a voice call — it must prove the subscriber is who they
claim to be, and the subscriber must prove the network is genuine.
That mutual proof is **5G AKA**, the authentication method of the
5G standalone core, run between the UE, the serving network's
**AUSF (Authentication Server Function)** and the home network's
**UDM (Unified Data Management)**.

Unlike 4G, the permanent subscriber identity never travels in the
clear. The UE sends a **SUCI (Subscription Concealed Identifier)** —
the SUPI encrypted with the home network's public key — and only
the home network can de-conceal it back into the **SUPI
(Subscription Permanent Identifier)**.

---

## 🧩 Authentication Building Blocks

- **SUPI** — the permanent subscriber identity (IMSI-based or
  NAI-based). It is the key to the subscription in the UDM, and it
  must never appear unencrypted on the radio.
- **SUCI** — the concealed SUPI. Built with ECIES: the UE encrypts
  the SUPI with the home network's public key (provisioned on the
  USIM). Only the home network's **SIDF (Subscription Identifier
  De-concealing Function)**, inside the UDM, can reverse it.
- **5G-GUTI** — the temporary identity the network assigns after a
  successful registration. Later procedures use the 5G-GUTI so the
  SUCI is only sent when no valid temporary identity exists.
- **AUSF** — the authentication server in the serving network. It
  talks to the home UDM, checks the UE's response, and derives the
  anchor key **K<sub>AUSF</sub>**.
- **UDM / ARPF** — the home subscription store. The **ARPF
  (Authentication Credential Repository and Processing Function)**
  holds the long-term key K and generates the authentication vector:
  RAND, AUTN, XRES\* and K<sub>AUSF</sub>.
- **SEAF** — the Security Anchor Function, co-located with the AMF.
  It forwards authentication messages and derives
  **K<sub>SEAF</sub>** from K<sub>AUSF</sub>, the seed for all
  further keys (K<sub>AMF</sub>, NAS keys, gNB keys).

---

## 🔄 How 5G AKA Works

1. **Registration Request** — the UE sends a SUCI (or a 5G-GUTI)
   to the AMF. The AMF (as SEAF) asks the AUSF to authenticate the
   UE: `Nausf_UEAuthentication_Authenticate Request`.
2. **Vector request** — the AUSF asks the home UDM for an
   authentication vector: `Nudm_UEAuthentication_Get Request`,
   carrying the SUCI and the serving network name.
3. **De-conceal and generate** — the UDM's SIDF decrypts the SUCI
   to the SUPI, and the ARPF generates RAND, AUTN, XRES\* and
   K<sub>AUSF</sub>. It also derives **HXRES\***, a hash of the
   expected response, so the serving network never sees XRES\*.
4. **Challenge** — the AUSF sends RAND and AUTN to the UE via the
   AMF. The USIM checks AUTN: it verifies the network's
   authentication token and the sequence number SQN, proving the
   network holds the shared key K.
5. **Response** — the UE computes **RES\*** from RAND and K. The
   AMF hashes it to **HRES\*** and compares it with HXRES\*. A match
   proves the UE holds K.
6. **Confirm** — the AMF sends RES\* to the AUSF, which compares it
   with XRES\*. On success the AUSF releases K<sub>SEAF</sub> to the
   AMF, and the key hierarchy continues: K<sub>AMF</sub>, then NAS
   ciphering and integrity keys, then the gNB keys.

The alternative method is **EAP-AKA'**, used mainly for
non-3GPP access and private-network scenarios, where the same
credentials are carried inside an EAP exchange instead of NAS.

---

## ⚠️ Common Issues

- SUCI de-conceal failure: the home public key on the USIM does
  not match the UDM's private key (wrong key identifier or a stale
  provisioning), so the UDM cannot recover the SUPI and
  authentication never starts.
- Sync failure: the USIM rejects AUTN because the sequence number
  SQN is out of range, and returns AUTS. The UDM must re-sync the
  SQN before a fresh vector is issued — a loop here blocks every
  attach for that subscriber.
- Null-scheme SUCI: some deployments send the SUPI unconcealed for
  emergency or test subscribers. Any null-scheme SUCI in production
  traffic is a privacy and configuration fault, not a feature.
- Serving network name mismatch: K<sub>AUSF</sub> is bound to the
  serving network name. A wrong SN name in the AUSF request derives
  keys the UE cannot reproduce, and authentication fails after a
  correct-looking challenge.
- UDM unreachable in roaming: the visited AUSF cannot reach the
  home UDM (N13/N8 blocked or SEPP misconfigured), so every inbound
  roamer fails authentication at the same step.
- K<sub>SEAF</sub> not released: the AUSF confirms RES\* but the
  AMF never receives the anchor key — registration stalls after
  authentication with no NAS security established.

---

## 🔌 Related Interfaces

- N1 — UE ↔ AMF, NAS carrying the authentication messages
- N12 — AMF (SEAF) ↔ AUSF, `Nausf_UEAuthentication`
- N13 — AUSF ↔ UDM, `Nudm_UEAuthentication`
- N8 — AMF ↔ UDM, subscription data after authentication
- N32 — SEPP ↔ SEPP, authentication across the roaming boundary

---

## 🧠 PacketAlchemy Note

When a subscriber cannot register at all — no PDU session, no
service, no error beyond an authentication reject — the fault is
usually before the core ever sees a session request.

Check the identity first: is a real SUCI arriving, can the home
UDM de-conceal it, and does the vector exchange complete? A clean
5G AKA is the foundation every later procedure stands on.

---

## 👤 Author

PacketAlchemy  
Telecom Engineering Notes | 5G Core | 5G AKA | AUSF | UDM | SUCI | Authentication
