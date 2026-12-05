# Attract-Mode LEO Terminal Using Subarray Whisper Bursts and Frozen-Flow Stand-Ins

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Digital & Information Technologies](https://unpatentable.org/innovation/?domain=digital-information-technologies)
**Subdomain:** [Satellite Communication](https://unpatentable.org/innovation/?domain=digital-information-technologies&subdomain=satellite-communication)

---

### Why We Invented This Technology
The false assumption, held by LEO terminal designers and operators, is that a satellite broadband terminal must stay awake and tracking: phased-array dishes draw roughly 15-45 W even when idle or in 'sleep' mode and 20-100 W in use (480-1,800 Wh per day), figures taken from off-grid blogs and vendor guides rather than operator documentation. That is a design choice inherited from grid-powered customers, not physics; phones and IoT radios reach milliwatt standby with wake-on-demand paging, yet no operator bears the user's energy cost, so nobody has optimised for it. Those who suffer are roughly 650-700 million people without electricity plus many more on weak grids (my estimate, not checked in this search), mostly rural households, clinics and schools in sub-Saharan Africa and South Asia: a typical solar home system delivers only tens to low hundreds of Wh per day, so the one broadband technology that can reach them needs a 150-500 W solar array and battery that can cost more than the terminal, and if nothing changes they stay offline, with the lost telehealth, schooling and income that implies. Sources: https://www.dishytech.com/how-much-power-does-starlink-use/ , https://gridwright.com/blog/starlink-mini-power-consumption , https://nexdaro.com/starlink-v2-vs-v3-power-consumption/ , https://satspeedcheck.com/blog/powering-starlink-off-grid/ , https://amyjay.substack.com/p/i-tried-starlink

### The Innovation
## Abstract
This LEO broadband terminal borrows "attract mode" from interactive exhibits: the façade stays live while the machinery is off. A milliwatt sentinel keeps unmodified client devices associated through a transmit-only "ghost" Wi-Fi beacon. A gateway-side "understudy" keeps their internet flows frozen but alive. Between them, a 16–64-element island of the main phased array exchanges connectionless, spread-spectrum "whisper" bursts costing about one joule each. These carry only pages, heartbeats and small notifications, with no tracking, registration or timing advance. The full array powers up only when an energy-crossover rule says broadband is cheaper. Estimated idle draw is 7–12 mW, and daily energy is roughly 25–55 Wh.

## Background & Prior Work
Consumer LEO terminals keep about a thousand element chains, the modem and the router powered to track satellites and stay registered. Vendor sleep schedules simply disconnect the household.

The building blocks of low-power reachability exist separately:
- **Wake-up signals:** 3GPP Release 19 adds low-power wake-up signals with envelope-detector receivers ([US20250310881A1](https://patents.google.com/patent/US20250310881A1/en)), so far discussed for handsets and NTN-IoT ([arXiv:2510.00678](https://arxiv.org/pdf/2510.00678)).
- **Satellite paging:** a LEO/MEO packet-data filing describes sleep/wake paging cycles ([US20170366251A1](https://patents.google.com/patent/US20170366251A1/en)).
- **Sleep proxies:** these keep sleeping LAN hosts reachable ([Jimeno et al., 2008](https://cse.usf.edu/~kchriste/energy/ipccc08.pdf); [Reich et al., 2010](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/green99.pdf)).
- **Registration-light return links:** asynchronous spread-spectrum ALOHA (E-SSA, ETSI S-MIM).
- **Energy-detect wake:** Wake-on-WLAN (Mishra et al., 2006) woke solar-powered rural routers.

None of these keeps unmodified phones associated, with live push channels, while the array, modem and access-point receiver are unpowered. None uses a fraction of the broadband aperture as a joule-scale relay for the few bytes that otherwise force terminals to stay on.

## Competitive Landscape & Strategic Edge
SpaceX, Amazon Kuiper, Eutelsat OneWeb and antenna makers such as Kymeta, All.Space and Hanwha Phasor compete on throughput, size and cost. They treat idle power as a thermal figure, not a market gate. Solar-home-system providers cannot host a 15–45 W parasitic load.

The blind spot is that always-on operation is driven less by users than by liveness traffic. Push-channel heartbeats, keepalives and reachability amount to a few hundred bytes per quarter-hour. Industry responses are smaller arrays or timers. Nobody has split one aperture into a liveness tier and a broadband tier with an explicit energy rule between them. An open specification lets any operator or terminal maker adopt it.

## Core Concept
The terminal runs an exhibit-style state machine with four states:
- **Attract:** sentinel only.
- **Whisper:** subarray island, about 1 J per transaction.
- **Show:** full-array broadband.
- **Reset:** state hand-off before power-down.

**1. Sentinel domain (always on).** It contains a microcontroller with a 32.768 kHz temperature-compensated RTC (≤2 ppm), a low-power Wi-Fi SoC acting as ghost access point, a 2.4 GHz wake receiver and a power-gating controller.
- The ghost AP transmits beacons only (interval 300–1,000 TU, about 0 dBm) with its receiver off.
- Clients in power-save keep hearing beacons and stay associated, so their sockets are never torn down.
- Any client transmission trips the wake receiver. One option is a Schottky envelope detector with a nanopower comparator (about −45 dBm, <10 µW, roughly 10 m line-of-sight; estimate). The other is duty-cycled RSSI sniffing on a low-power 2.4 GHz transceiver (30 µs every 300 µs, about 1.5 mW; estimate).
- The SoC must be receive-ready within 3 ms, so that one of the client's 802.11 retries (spread over roughly 9–20 ms of backoff) is acknowledged.
- ARP, DHCP and cached DNS are answered locally.

**2. Whisper tier.** A contiguous island of M = 64 elements (8×8, half-wavelength pitch) inside the N ≈ 1,024-element array has its own power rail. It is driven by a narrowband transceiver (≤2 MHz) and the microcontroller.
- **Uplink waveform:** asynchronous spread-spectrum ALOHA with a preamble, BPSK, a rate-1/3 code, 1.024 Mcps and spreading factor 16–256. No timing advance, slot grant or registration is needed.
- **Burst header:** a 48-bit rotating pseudonym, a 32-bit counter and a 64-bit authentication tag, keyed during the last Show.
- **Rate scaling:** EIRP ∝ M², so R_up,M = R_up,N·(M/N)². Receive G/T ∝ M, so R_dn,M = R_dn,N·(B_w/B)·(M/N).
- **Worked rates:** with assumed references R_up,N = 10 Mbps, R_dn,N = 100 Mbps in B = 240 MHz, and B_w = 1 MHz, whisper gives about 39 kbps up and 26 kbps down.
- **Pointing:** half-power beamwidth is about 102°/√M ≈ 13°. Open-loop pointing from day-old orbital elements, the RTC and a stored mount attitude therefore suffices. A ±3° budget equals ±31 km at 600 km slant range, and 2 ppm drift displaces a satellite about 9 km per week.
- **Doppler:** up to about ±280 kHz at 14 GHz, pre-compensated from the same elements.
- **Downlink:** two receive windows follow each uplink burst.

Energy per transaction (estimates):
- Transmit: 64 × 0.15 W + 0.7 W ≈ 10 W for about 50 ms.
- Receive: 64 × 0.06 W + 0.5 W ≈ 4.3 W for 2 × 40 ms.
- Total: about 0.9 J, against about 160 J for a Show entry (40 W × 4 s, design target).

**3. Paging.** A 16-element sub-island (4×4, beamwidth about 25°, about 1.5 W) listens every T_p = 20 s for a 128-bit burst at about 6.5 kbps.
- The burst holds a time counter, a paging-group filter, a next-cue pointer and a CRC.
- Each listen costs about 25 ms × 1.5 W ≈ 37 mJ, or about 1.9 mW average.
- The next-cue pointer gives satellite direction and Doppler for the following occasion, like a show-control cue list.
- After a missed burst the microcontroller falls back to SGP4 propagation.
- A daily "almanac drip" of about 2 kB refreshes the orbital elements.

**4. Understudy (gateway side).** A non-terminating flow stand-in retains the terminal's address, its NAT bindings and a frozen-flow table (5-tuple and sequence state) synchronised during Reset.
- It answers zero-payload TCP keepalives. It never spoofs acknowledgements for payload and never touches TLS.
- Inbound payload on a frozen flow is held and triggers a page.
- The segments travel by whisper downlink and are delivered by the ghost AP at the client's DTIM. The client's reply returns by whisper.
- Client heartbeats take the reverse route.
- A text notification therefore arrives without the full array ever powering.

**5. Promotion rule.** Whisper energy is E_w = e_up·b_up + e_dn·b_dn, with e_up ≈ 2.1 J/kB and e_dn ≈ 1.3 J/kB from the figures above. The terminal promotes to Show when any of these holds:
- E_w accumulated over a sliding 10 s window exceeds η·E_show (η ≈ 0.2, about 32 J, i.e. roughly 15 kB up or 25 kB down).
- Queueing delay exceeds 2 s.
- A button is pressed.

Promotion is itself a whisper transaction. The reply carries a cue (satellite, channel, slot, timing advance, Doppler), so the full array enters without search. Client frames are buffered meanwhile, and TCP's SYN retransmissions cover the gap. An optional joule token bucket fed by the solar charge controller raises η when the battery is low. Show ends after 20–60 s without above-threshold demand, and Reset hands off the flow table, elements, time and pseudonym seed.

**Idle budget (estimate).**

| Item | Average draw |
|---|---|
| RTC and microcontroller | 0.05 mW |
| Ghost beacons | 1–5 mW |
| LAN wake receiver | 0.01–1.5 mW |
| Ku paging listen | about 2 mW |
| Heartbeat relays, three phones (about 12 transactions/h) | about 3 mW |
| Regulators | about 0.5 mW |
| **Total** | **about 7–12 mW (<0.3 Wh/day)** |

One hour of Show at 35 W adds 35 Wh.

**Optional embodiment (higher risk).** Without operator support, the sentinel power-gates a commercial terminal and the understudy runs as a cloud tunnel endpoint. Scheduled micro-Shows replace whisper. Minutes-long commercial boot times make this far costlier in energy.

## Physics & Logical Feasibility
All link claims follow from coherent-array scaling: transmit EIRP ∝ M² and receive G/T ∝ M. Whisper trades (N/M)² of data rate for zero entry overhead. Its uplink energy per bit is about N/M worse than Show, which is why the crossover rule exists.

Spreading keeps on-axis EIRP density below normal operation. At M = 64 the EIRP falls 24 dB. Concentrating into 1.25 MHz instead of an assumed 60 MHz carrier adds 17 dB, for a net of about −7 dB. Paging at 16 elements closes because rate scales with M/N at fixed satellite power density.

Assumptions:
- The operator radiates a roughly 1 MHz paging/whisper carrier into cells holding sleeping terminals and demodulates asynchronous bursts.
- The per-element DC figures (0.15 W transmit, 0.06 W receive) are estimates for Ku-band beamformer ICs.
- Clients tolerate sparse beacons.

## Implementation Readiness & Key Constraints
The work fits within US$250,000 over about 14 months:
- **Phase 1 (about $50k):** ghost-AP firmware on an open Wi-Fi SoC and the understudy as a Linux eBPF/netfilter module. Measure how long unmodified Android and iOS push channels survive over an emulated link.
- **Phase 2 (about $130k):** a 64-element Ku-band island from commercial quad beamformer ICs, a narrowband transceiver and a microcontroller. A software-defined-radio satellite emulator supplies Doppler and delay. Measure joules per transaction and wake latency.
- **Phase 3 (about $50k):** validate open-loop pointing passively against live LEO downlinks using public orbital elements, then publish the waveform and state-machine specification.
- **Contingency:** about $20k.

Dependencies are operator adoption for on-orbit service, island power-rail partitioning in terminal PCBs, and regulatory review of off-axis emissions.

## Utility & Purpose
Several hundred million off-grid people own solar home systems. A 50 Wp system yields roughly 140 Wh/day (estimate: four sun-hours, 70% system efficiency). That cannot carry a terminal consuming 480–1,800 Wh/day.

This architecture cuts the terminal's share to roughly 25–55 Wh/day for 45–90 minutes of real broadband. Phones stay reachable for messages around the clock at under 0.3 Wh/day. Beneficiaries are rural households, clinics, schools, agricultural cooperatives and disaster-relief teams. Immediate uses are messaging, mobile money, telehealth consultations and on-demand video sessions that begin within seconds of a user touching their phone.

## Potential Applications & Impact
The same three tiers apply to other intermittently used terminals:
- battery-powered maritime and pastoralist terminals;
- vehicle-mounted terminals drawing on parked batteries;
- remote sensor gateways;
- emergency caches that must sit dormant for months yet remain pageable.

For operators, whisper bursts free beam-time now spent servicing idle registered terminals. Paging dwell is a small fraction of a hopped beam. They also open a metered "reachability-only" service tier.

More broadly, the design reframes terminal engineering around energy per useful session instead of peak throughput. It gives standards bodies a concrete liveness-tier waveform for phased-array customer equipment. It also offers solar-home-system designers a cooperative load that follows the battery, not one that drains it.

## Market/Adoption Feasibility (If Applicable)
The added bill of materials is modest (estimate, under US$10 at volume): a microcontroller, an RTC crystal, a narrowband transceiver, power switches and an envelope detector. The island reuses existing elements and beamformer ICs.

The principal barrier is operator cooperation. Regenerative payloads or gateways must demodulate asynchronous spread bursts and schedule paging dwells, and PoPs must host the understudy. Enablers include software-defined payloads, existing split-TCP gateway proxies, Release 19 wake-up-signal momentum, and pay-as-you-go solar distributors seeking connectivity bundles. Open publication removes licensing friction for second-tier constellations and terminal ODMs.

## Risk & Counterarguments
- **Client compatibility:** some Wi-Fi drivers may disconnect from a beacon-only access point or reject long beacon intervals. Missed first frames rely on retries.
- **Background chatter:** phone background traffic could trigger frequent Shows. The purse and thresholds mitigate this but add latency.
- **False wakes:** interference can trip the envelope detector.
- **Off-axis emissions:** the 13° whisper beam raises emissions toward the geostationary arc relative to the full array's sidelobes. Wider spreading or larger exclusion angles may be required.
- **Privacy and security:** the understudy sees flow metadata (not content), and pseudonyms must resist tracking.
- **Protocol drift:** QUIC connection migration and changing heartbeat behaviour may erode frozen-flow lifetimes.
- **Adoption:** operators may decline to implement the waveform.

## Open Questions & Future Research Directions
- What island size M is optimal against regulatory masks and collision capacity per cell?
- Can a local-oscillator-free envelope receiver at Ku band page through a higher-gain fixed sub-aperture?
- How should whisper traffic be multiplexed across overlapping satellites, and does multi-satellite reception give useful diversity?
- Which client behaviours determine frozen-flow lifetime across Android and iOS versions?
- Can 3GPP NTN or DVB adopt the whisper burst as a standard liveness tier?
- Could whisper-only service (text messaging and payments at about 1 J per message) stand alone as an ultra-low-cost product?
- How should purse policies be co-designed with charge controllers and day-ahead solar forecasts?

## Novelty Threshold Justification
**Medium Novelty.** The individual blocks are known: paging sleep cycles for LEO terminals ([US20170366251A1](https://patents.google.com/patent/US20170366251A1/en)), wake-up receivers ([US20250310881A1](https://patents.google.com/patent/US20250310881A1/en)), sleep proxies ([Jimeno et al.](https://cse.usf.edu/~kchriste/energy/ipccc08.pdf)), spread ALOHA and Wake-on-WLAN.

Three things are new relative to that art:
- A power-islanded fraction of the broadband aperture is used as a connectionless, open-loop-pointed, joule-scale relay.
- That relay carries only the liveness bytes of flows frozen between a beacon-only ghost access point and a non-terminating gateway understudy.
- An explicit energy-crossover rule governs promotion to the full array.

Three capped searches found no disclosure of this combination. The search was not exhaustive.

## References & Prior Art Checks
Found by search:
- [US20170366251A1](https://patents.google.com/patent/US20170366251A1/en), LEO/MEO packet data services with paging sleep cycle.
- [US20170171808A1](https://patents.google.com/patent/US20170171808A1/en), low-power mode in satellite broadcast data.
- [US20250310881A1](https://patents.google.com/patent/US20250310881A1/en), LP-WUS paging indication.
- [arXiv:2510.00678](https://arxiv.org/pdf/2510.00678), sustainable 6G terrestrial and non-terrestrial networks.
- [Jimeno, Christensen, Nordman, 2008](https://cse.usf.edu/~kchriste/energy/ipccc08.pdf), network connection proxy.
- [Reich et al., USENIX ATC 2010](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/green99.pdf), "Sleepless in Seattle No Longer".

From recall (not searched):
- del Rio Herrero and De Gaudenzi, E-SSA.
- ETSI TS 102 721 (S-MIM).
- Mishra et al., "Wake-on-WLAN", WWW 2006.
- IEEE 802.11ba.

**Prior art searched:**
1. Query: "phased array satellite user terminal partial array subarray low-power mode low data rate keepalive sleep patent LEO". Used US20170366251A1 and US20170171808A1. No subarray keepalive mode was found.
2. Query: "low-power wake-up receiver LEO satellite broadband user terminal paging idle mode non-terrestrial network LP-WUS Ku-band". Used US20250310881A1 and arXiv:2510.00678. No Ku-band broadband-terminal wake-up receiver was found.
3. Query: "sleep proxy satellite terminal preserve TCP push notification connections while terminal powered down gateway wake on inbound traffic". Used Jimeno et al. and Reich et al. No satellite-specific proxy was found.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/attract-mode-leo-terminal-using-subarray-whisper-bursts-and-frozen-flow-stand-ins)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-attract-mode-leo-terminal-using-subarray-whisper-bursts-and-frozen-flow-stand-ins)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-attract-mode-leo-terminal-using-subarray-whisper-bursts-and-frozen-flow-stand-ins)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Attract-Mode-LEO-Terminal-Using-Subarray-Whisper-Bursts-and-Frozen-Flow-Stand-Ins.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Attract-Mode-LEO-Terminal-Using-Subarray-Whisper-Bursts-and-Frozen-Flo.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Attract-Mode-LEO-Terminal-Using-Subarray-Whisper-Bursts-and-Frozen-F.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/iVXQ1axnlF1uUEJHZmfkDMxtQYpmtYuty39dNNMAClQ)
- [View Implementation Guide on Arweave](https://arweave.net/e1GrmTAvKYcVFRj023vhAiMQsdp1quKtxP5oAsqzp-E)

**Suggested Citation:**
> Unpatentable.org (2026). *Attract-Mode LEO Terminal Using Subarray Whisper Bursts and Frozen-Flow Stand-Ins.* Defensive Publication Series.
> https://unpatentable.org/innovation/attract-mode-leo-terminal-using-subarray-whisper-bursts-and-frozen-flow-stand-ins

---

```json
{
  "domain": "Digital & Information Technologies",
  "subdomain": "Satellite Communication",
  "published": "2026-12-05",
  "arweave_main_tx": "iVXQ1axnlF1uUEJHZmfkDMxtQYpmtYuty39dNNMAClQ",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "e1GrmTAvKYcVFRj023vhAiMQsdp1quKtxP5oAsqzp-E",
  "value_unlocked": "$66B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
