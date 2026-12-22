# VoWiFi and the ePDG: IMS Voice over Untrusted Wi-Fi

## 📡 Overview

VoWiFi (Voice over Wi-Fi) lets a UE register to the same IMS
core it uses for VoLTE, but over any Wi-Fi network instead of
the radio access network. The trick is trust: the operator
does not control that Wi-Fi, so the UE first builds an IPsec
tunnel into the core. The network element that terminates
that tunnel is the ePDG (evolved Packet Data Gateway).

Once the tunnel is up, the UE has an inner IP address from
the PGW, reaches a P-CSCF, and sends the same SIP REGISTER
it would send over LTE. To IMS, VoWiFi and VoLTE look almost
identical — only the access leg is different.

---

## 🔍 How the UE Gets In

### 1. ePDG discovery — DNS

The UE resolves the ePDG FQDN, typically
`epdg.epc.mnc<MNC>.mcc<MCC>.3gppnetwork.org` (TS 23.003),
and gets one or more ePDG addresses. A wrong or missing DNS
record means VoWiFi never even starts.

### 2. IKEv2 tunnel — SWu

UE ↔ ePDG is the SWu interface: IKEv2 (UDP 500, or UDP 4500
with NAT-T when the Wi-Fi sits behind NAT) sets up IPsec
ESP child SAs. MOBIKE lets the tunnel survive a change of
the UE's outer IP address, for example moving between
Wi-Fi networks.

### 3. Authentication — EAP-AKA'

Inside IKEv2, the UE proves its identity with EAP-AKA'
(RFC 5448), using the same USIM credentials as LTE attach.
The ePDG forwards this over SWm (Diameter) to the AAA
server, which checks with the HSS over SWx. No SIM
authentication, no tunnel — Wi-Fi access alone proves
nothing about the subscriber.

### 4. PDN connection — S2b

After authentication, the ePDG creates a session to the PGW
over S2b, usually GTPv2-C (PMIPv6 is the alternative). The
PGW allocates the UE's inner IP address for the requested
APN — for voice, the IMS APN — and returns the P-CSCF
address in the IKEv2 configuration payload. From here on,
SIP signalling and voice media flow inside the IPsec
tunnel, anchored at the same PGW as a VoLTE session would
be. That common anchor is what makes VoLTE ↔ VoWiFi
handover possible without dropping the IMS registration.

### 5G note

In 5G, untrusted non-3GPP access terminates on the N3IWF
instead of an ePDG (trusted Wi-Fi uses a TNGF). The idea is
unchanged: IKEv2/IPsec in, EAP-AKA' authentication, then a
PDU session to the UPF.

---

## ⚠️ Common Issues

- **ePDG DNS fails:** the `epdg.epc…3gppnetwork.org` name
  does not resolve, or resolves to a decommissioned ePDG —
  the UE never attempts IKEv2.
- **UDP 500/4500 blocked:** hotel, office, or ISP firewalls
  that block IKE or ESP break VoWiFi while normal browsing
  works fine. NAT-T on UDP 4500 helps, but only if it is
  allowed through.
- **EAP-AKA' rejected:** AAA/HSS problems, a barred
  subscription, or a mismatch in the identity the UE
  presents — the tunnel dies during authentication, before
  any SIP.
- **No P-CSCF in the IKE configuration:** the tunnel comes
  up and the UE gets an IP address, but no P-CSCF is
  returned for the IMS APN, so there is nobody to REGISTER
  with. Same failure shape as an empty PCO on LTE.
- **No QoS guarantee:** unlike the QCI 1 dedicated bearer
  in VoLTE, Wi-Fi offers no operator-controlled QoS. A
  congested or weak Wi-Fi link shows up directly as jitter,
  delay, and one-way audio.
- **MTU and fragmentation:** IPsec overhead shrinks the
  usable MTU; large SIP messages or media packets that
  fragment badly can cause silent call-setup failures.

---

## 🔌 Related Interfaces

- SWu (UE ↔ ePDG) — IKEv2 / IPsec tunnel over untrusted
  Wi-Fi
- SWm (ePDG ↔ AAA) — Diameter, carries EAP-AKA'
  authentication
- SWx (AAA ↔ HSS) — subscriber authentication data
- S2b (ePDG ↔ PGW) — GTPv2-C session anchoring the UE's
  inner IP address
- Gm (UE ↔ P-CSCF) — SIP registration and calls, inside
  the tunnel
- DNS (UE ↔ DNS) — ePDG FQDN resolution before anything
  else

---

## 🧠 PacketAlchemy Note

VoWiFi is not a separate voice service. It is VoLTE's IMS
registration arriving through a tunnel instead of a radio
bearer — same P-CSCF, same SIP, same PGW anchor. That is
why troubleshooting splits cleanly in two: if IKEv2 or
EAP-AKA' fails, it is an access problem; if the tunnel is
up and REGISTER fails, debug it exactly like VoLTE.

When a user says "Wi-Fi calling works at home but not at
the office," think UDP 500/4500 and DNS first — the IMS
core usually never saw the attempt.

---

## 👤 Author

PacketAlchemy  
Telecom Engineering Notes | IMS | VoWiFi | ePDG | IPsec | IKEv2
