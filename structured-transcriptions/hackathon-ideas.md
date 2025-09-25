# Hackathon Ideas for TollGate - BTC++

This document outlines several hackathon project ideas related to the TollGate protocol, as discussed at the BTC++ conference for Bitcoin developers.

## 1. Introduction and Context

### [BTC++ Conference](https://btcplusplus.dev/)
- A conference for Bitcoin developers to collaborate, work, and share ongoing projects.
- The audience is highly technical, with about half of the attendees also being speakers.
- Organizers invited the submission of hackathon ideas for future events.

### [TollGate Protocol](https://github.com/OpenTollGate/tollgate/tree/main/protocol)
- A protocol that enables individuals to become internet service providers (ISPs) using their own networking hardware.
- A `TollGate client` installation is required to participate.

## 2. Hackathon Project Ideas

### Idea 1: Data Measurements

- **Current State:** TollGate currently measures and charges for internet access based on time (e.g., 1 satoshi per minute).
- **Goal:** Implement data-based measurement to charge users per megabyte (e.g., 1 satoshi per megabyte).
- **Motivation:** Measuring data instead of time allows for maintaining persistent, low-cost connections, which is critical for use cases like the Bitaxe miner. The Bitaxe needs a constant connection to submit valuable nonces but uses very little data, making time-based billing inefficient. Data-based billing would allow the Bitaxe to earn more than it spends.
- **Technical Details:**
    - Requires using tools like [`iptables`](https://linux.die.net/man/8/iptables), `ndsctl`, or [`nodogsplash`](https://github.com/nodogsplash/nodogsplash) to accurately track data usage per client.
    - This is necessary to track a user's data budget.
    - A previous attempt exists in the codebase but is untested.
    - A simple bash command pipeline provided by "Gio at [BattleMesh](https://battlemesh.org/)" demonstrated that this could be straightforward.
- **Two-Sided Measurement:**
    - **TollGate Provider:** Measures data consumed by its clients.
    - **Client:** Measures data received from the TollGate to verify they are not being overcharged.
    - The goal is to have matching numbers on both sides to ensure trust.
- **To-Do:**
    - Find the [bash command string](https://github.com/OpenTollGate/tollgate-module-basic-go/issues/19) from "Gio at battle mesh" (likely on GitHub).

### Idea 2: Desktop Payments Client

- **Goal:** Create a cross-platform desktop client that automatically discovers nearby TollGates, connects, and handles micropayments for internet access.
- **User Experience:** The process should be seamless, requiring minimal user interaction. Payments would occur automatically (e.g., every 10 seconds or per megabyte).
- **Suggested Technology:**
    - [`CDK`](https://github.com/cashubtc/cdk): A well-maintained Cashu wallet that could be used for payments.
    - [`Ansible` script for setting up a cdk testing environment](https://gitworkshop.dev/npub1c03rad0r6q833vh57kyd3ndu2jry30nkr0wepqfpsm05vq7he25slryrnw/relay.ngit.dev/esp32-mesh/tree/master/setup_cdk_testing.yml)
    - [`pytest` example on how to use the cdk wallet](https://gitworkshop.dev/npub1c03rad0r6q833vh57kyd3ndu2jry30nkr0wepqfpsm05vq7he25slryrnw/relay.ngit.dev/esp32-mesh/tree/master/tests/python/test_ecash_functionality.py)
- **Complexity:** Considered a straightforward, beginner-friendly project ("low-hanging fruit").
- **Prerequisites:**
    - A TollGate needs to be nearby for testing, or the participant must set one up.
    - Simple bash commands are available for connecting to the TollGate's Wi-Fi access point.
- **Technical Challenge (macOS):**
    - Apple MacBooks require putting the Wi-Fi into a specific mode to scan "vendor elements" of an SSID, which TollGate uses to broadcast pricing information.
    - A potential workaround might be needed to avoid relying solely on vendor elements.

### Idea 3: Dual SSID for Private and Public Access

- **Goal:** Allow a TollGate router to broadcast two separate Wi-Fi networks (SSIDs):
    1.  **Private Network:** A standard, password-protected Wi-Fi network for the TollGate owner's personal devices (phone, TV, smart fridge), which bypasses the payment portal.
    2.  **Public Network:** An open network for paying customers, where traffic is intercepted by a captive portal.
- **Technical Challenge:**
    - The current captive portal, [`Nodog Splash`](https://github.com/nodogsplash/nodogsplash), intercepts traffic from *both* SSIDs by default.
    - The objective is to configure `Nodog Splash` to only manage traffic from the public SSID.
    - This has been reported as possible but may require reverse engineering and debugging, as `Nodog Splash` is known to be buggy.
- **Complexity:** An intermediate to advanced project for participants with strong knowledge of networking, virtual networks, and firewalls.

### Idea 4: "Flash Routers" USB Stick

- **Goal:** Create a simple, automated way to turn a standard router into a TollGate by plugging in a USB stick.
- **User Experience:** The process should be "plug-and-play," requiring no manual configuration from the user.
- **Technical Details:**
    - The USB stick would likely contain a microcontroller capable of serial communication.
    - It would automatically log into the router and flash it with the TollGate firmware.
    - Could leverage the [`U-boot`](https://openwrt.org/docs/guide-user/installation/installation_methods/u-boot_tftp_recovery) bootloader on advanced [`OpenWRT`](https://github.com/openwrt) routers.
- **Motivation:** To increase the adoption and "virality" of TollGates by making the setup process extremely simple.
- **Target Audience:** Hackers and hardware enthusiasts (Red Hat).

### Idea 5: Mobile App

- **Goal:** Revisit and complete a mobile application for Android that provides the same seamless auto-connect and payment experience as the proposed desktop client.
- **Current State:**
    - A previous attempt at an app exists.
    - The necessary prerequisites on Android are confirmed to be possible:
        - Reading vendor elements.
        - Suggesting networks for one-tap connection.
        - Handling the captive portal within the app itself (capturing the "intent").
- **Why it's now feasible:** A major milestone was reached on the router-side: the ability to "top up" an existing session. Previously, a user couldn't add more data/time after their initial purchase expired. Now they can.
- **Complexity:** A "low-hanging fruit" for an app developer, as much of the foundational work is done.
- **Prerequisites:** Requires a TollGate for testing.
- **To-Do:**
    - Link to the [existing mobile app](https://github.com/hvmelo/tollgate_app) project.
    - Link to a write-up explaining [the importance of small, frequent transactions](https://gitworkshop.dev/npub1c03rad0r6q833vh57kyd3ndu2jry30nkr0wepqfpsm05vq7he25slryrnw/relay.ngit.dev/tollgate-quaterly-reports/tree/master/elaborate/first_draft/automation_of_purchases.md).

### Idea 6: Multi-WAN Bonding

- **Goal:** Enable a TollGate to bond multiple upstream internet connections (e.g., three unreliable connections) into a single, faster, more reliable one.
- **Technical Details:**
    - Modern routers support Multi-WAN, often for failover. This project aims for true bonding for increased speed.
    - This requires a **Multi-WAN bonding server** in the cloud.
    - The TollGate would split traffic across its different connections, send it to the bonding server, which reassembles it and sends it to the final destination.
- **TollGate Integration:**
    - The bonding server itself should operate like a TollGate, accepting eCash payments on a per-megabit basis.
    - This avoids user friction associated with traditional username/password accounts.
- **Complexity:** A highly advanced project ("can of worms") that could be a huge win if successful.

### Idea 7: VPN Payments

- **Goal:** Integrate a VPN service into TollGates that can be paid for with small, frequent eCash payments, similar to how TollGate itself works.
- **Motivation:**
    - For TollGates acting as exit nodes, using a VPN can protect the operator from potential trouble with their ISP.
    - Avoids the monthly subscription model of traditional VPNs.
- **Prior Work & Related Projects:**
    - **[L402](https://github.com/DhananjayPurohit/l402_middleware):** An Nginx plugin that accepts [eCash](https://github.com/cashubtc/nuts) for machine access.
    - **[Pagress](https://github.com/dhananjaypurohit/paygress):** A project utilizing L402.
    - **[microvpn for eCash](https://gitworkshop.dev/npub1c03rad0r6q833vh57kyd3ndu2jry30nkr0wepqfpsm05vq7he25slryrnw/relay.ngit.dev/micro-vpn-ansible):** A project for buying ports on a public IP address with eCash.
    - **[noDNS](https://gitworkshop.dev/arjen@swissdash.site/no-dns):** A project for self-sovereign DNS using [Nostr](https://github.com/nostr-protocol) `npub` keys.
- **Complexity:** Builds on several early-stage projects. The task would be to solidify and integrate these components into a usable VPN service for TollGates.


### Idea 8: Debian Package for TollGate

-   **Current State:** The TollGate image is currently built for [OpenWRT](https://github.com/openwrt), which runs on various router architectures and the Raspberry Pi. The [build system](https://github.com/OpenTollGate/tollgate-module-basic-go/blob/main/.github/workflows/build-package.yml) is complex and antiquated.
-   **Goal:** Create a Debian package for TollGate to simplify installation and expand platform support.
-   **Motivation:** A native Debian package would make it significantly easier to install TollGate on a wider range of devices, particularly single-board computers like the Raspberry Pi running Debian-based OSes.
-   **Technical Details:**
    -   This project would involve creating a `.deb` package.
    -   It would require adapting the firewall management from its current [OpenWRT](https://github.com/openwrt)-specific implementation to one compatible with Debian (e.g., using `iptables` directly or other standard Debian tools).
    -   While the [`NodogSplash`](https://github.com/nodogsplash/nodogsplash) captive portal is known to run on Debian, other dependencies and configurations will need to be investigated and adjusted.
-   **Complexity:** A good project for someone experienced with Debian packaging. It involves some investigation but could be a "low-hanging fruit" for the right person.

### Idea 9: ESP32 Client

-   **Concept:** Utilize the low-cost [ESP32](https://www.espressif.com/en/products/socs/esp32) microcontroller as a minimal, efficient TollGate client.
-   **Motivation:** The ESP32 is extremely cheap (around $1-$3), making it an accessible hardware option for deploying TollGates. It provides a low-cost way for anyone to offer internet access in exchange for [eCash](https://github.com/cashubtc/nuts).
-   **Performance:**
    -   Testing has shown the ESP32 can achieve up to 11 Mbps throughput, which is faster than some standard ISP gateways.
    -   While not as powerful as a full router (e.g., it cannot handle Multi-WAN), it is sufficient for basic access.
-   **GSM Integration:**
    -   ESP32 boards are available with [GSM](https://en.wikipedia.org/wiki/GSM) shields, allowing a SIM card to be connected for cellular backhaul.
    -   This would enable the creation of a portable, self-contained TollGate that could be deployed anywhere with a cellular signal.

### Idea 8: Debian Package for TollGate

-   **Current State:** The TollGate image is currently built for [OpenWRT](https://github.com/openwrt), which runs on various router architectures and the Raspberry Pi. The build system is complex and antiquated.
-   **Goal:** Create a Debian package for TollGate to simplify installation and expand platform support.
-   **Motivation:** A native Debian package would make it significantly easier to install TollGate on a wider range of devices, particularly single-board computers like the Raspberry Pi running Debian-based OSes.
-   **Technical Details:**
    -   This project would involve creating a `.deb` package.
    -   It would require adapting the firewall management from its current [OpenWRT](https://github.com/openwrt)-specific implementation to one compatible with Debian (e.g., using `iptables` directly or other standard Debian tools).
    -   While the [`Nodog Splash`](https://github.com/nodogsplash/nodogsplash) captive portal is known to run on Debian, other dependencies and configurations will need to be investigated and adjusted.
-   **Complexity:** A good project for someone experienced with Debian packaging. It involves some investigation but could be a "low-hanging fruit" for the right person.

### Idea 9: ESP32 Client

-   **Concept:** Utilize the low-cost [ESP32](https://www.espressif.com/en/products/socs/esp32) microcontroller as a minimal, efficient TollGate client.
-   **Motivation:** The ESP32 is extremely cheap (around $1-$3), making it an accessible hardware option for deploying TollGates. It provides a low-cost way for anyone to offer internet access in exchange for [eCash](https://github.com/cashubtc/nuts).
-   **Current State:** The existing implementation is a basic captive portal that does not yet redeem e-cash.
-   **Performance:**
    -   Testing has shown the ESP32 can achieve up to 11 Mbps throughput, which is faster than some standard ISP gateways.
    -   While not as powerful as a full router (e.g., it cannot handle Multi-WAN), it is sufficient for basic access.
-   **GSM Integration:**
    -   ESP32 boards are available with [GSM](https://en.wikipedia.org/wiki/GSM) shields, allowing a SIM card to be connected for cellular backhaul.
    -   This would enable the creation of a portable, self-contained TollGate that could be deployed anywhere with a cellular signal.
-   **Known Issues & Hackathon Enhancements:**
    -   The captive portal does not reliably redirect DNS requests from IPv6 addresses.
    -   The captive portal does not render correctly on all mobile devices.
    -   **eCash Redemption:** The portal does not yet redeem eCash notes. This could be implemented by adapting an existing [curl request script](https://github.com/OpenTollGate/tollgate-initial/blob/main/www/cgi-bin/curl_request.sh) for the ESP32.
    -   **Protocol Compatibility:** The implementation needs to be updated to be compatible with the latest [TollGate Improvement Proposals (TIPs)](https://github.com/OpenTollGate/tollgate/tree/main/protocol).
-   **To-Do:**
    -   Link to the ESP32 implementation of the TollGate protocol.


## 3. The Wi-Fi Map (Hackathon Idea)

-   **Goal:** Create a public map that shows the locations of active TollGates.
-   **Features:**
    -   TollGates could voluntarily announce their location. Operator privacy is paramount, so this would be an opt-in feature.
    -   The map could be a heat map, guiding users to areas with internet coverage.
-   **Technical Implementation:**
    -   Leverage existing [Nostr](https://github.com/nostr-protocol) projects for location sharing.
        -   **[Kosti's Map Project](https://github.com/k0sti/nostr-location):** A map that uses Nostr events to display user locations, likely using [GeoHashes](https://en.wikipedia.org/wiki/Geohash).
        -   **[Hazard's `wifistr` Event](https://github.com/hzrd149/wifistr):** A specific Nostr event `kind` created for announcing the location of Wi-Fi networks, which already uses [GeoHashes](https://en.wikipedia.org/wiki/Geohash).
-   **Alternative Approach (App-based):**
    -   Instead of building this functionality into the router firmware, a mobile app could be created.
    -   The app would use the phone's GPS to discover and announce the location of nearby open Wi-Fi networks, including TollGates.
    -   For TollGates, the app could also announce pricing information.
    -   This is a good option for an app developer who doesn't want to work with [OpenWRT](https://github.com/openwrt) firmware.
