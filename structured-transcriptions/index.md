# Index of Tools and Resources

This document serves as a central index for all tools, projects, and resources mentioned across the structured transcriptions. It's intended to be a starting point for gathering links and pointers to the respective sources.

## 1. TollGate Protocol Related

### Core Tools and Technologies
- [TollGate Protocol](https://github.com/OpenTollGate/tollgate/tree/main/protocol) - The main protocol for decentralized internet access
- [eCash](https://github.com/cashubtc/nuts) - Digital cash system used for payments
- [Nodog Splash](https://github.com/nodogsplash/nodogsplash) - Captive portal software
- [iptables](https://linux.die.net/man/8/iptables) - Linux utility for network packet filtering
- [U-boot](https://openwrt.org/docs/guide-user/installation/installation_methods/u-boot_tftp_recovery) - Bootloader for embedded systems
- [OpenWRT](https://github.com/openwrt) - Linux distribution for embedded devices
- [Bitaxe](https://github.com/skot/bitaxe) - Compact Bitcoin miner
- [GSM](https://en.wikipedia.org/wiki/GSM) - Cellular network technology
- [ESP32](https://www.espressif.com/en/products/socs/esp32) - Low-cost microcontroller for TollGate clients
- [TollGate OpenWRT Build System](https://github.com/OpenTollGate/tollgate-module-basic-go/blob/main/.github/workflows/build-package.yml) - The workflow that we use to build our openwrt image

### Related Projects and Libraries
- [CDK](https://github.com/cashubtc/cdk) - Cashu development kit
- [Ansible](https://www.redhat.com/en/ansible-collaborative) - Automation tool
- [pytest](https://github.com/pytest-dev/pytest) - Python testing framework
- [L402](https://github.com/DhananjayPurohit/l402_middleware) - Nginx plugin for eCash payments
- [Pagress](https://github.com/dhananjaypurohit/paygress) - Project utilizing L402
- [microvpn for eCash](https://gitworkshop.dev/npub1c03rad0r6q833vh57kyd3ndu2jry30nkr0wepqfpsm05vq7he25slryrnw/relay.ngit.dev/micro-vpn-ansible) - VPN service with eCash payments
- [noDNS](https://gitworkshop.dev/arjen@swissdash.site/no-dns) - Self-sovereign DNS alternative
- [Kosti's Map Project](https://github.com/k0sti/nostr-location) - Nostr-based map project
- [Hazard's `wifistr` Event](https://github.com/hzrd149/wifistr) - Nostr event for Wi-Fi location sharing
- [ESP32 Mesh](https://gitworkshop.dev/npub1c03rad0r6q833vh57kyd3ndu2jry30nkr0wepqfpsm05vq7he25slryrnw/relay.ngit.dev/esp32-mesh) - ESP32 implementation of the TollGate protocol

## 2. noDNS Project Related
- [Nostr](https://github.com/nostr-protocol) - Decentralized social network protocol
- [GeoHashes](https://en.wikipedia.org/wiki/Geohash) - Geocoding system

## 3. Hackathon Ideas
- [BTC++ Conference](https://btcplusplus.dev/) - Bitcoin developer conference
- [BattleMesh](https://battlemesh.org/) - Community event for mesh networking

## 4. To-Do Items for Link Collection
- [x] Find the [bash command string](https://github.com/OpenTollGate/tollgate-module-basic-go/issues/19) from Gio at battle mesh
- [x] Link the [Ansible scripts](https://gitworkshop.dev/npub1c03rad0r6q833vh57kyd3ndu2jry30nkr0wepqfpsm05vq7he25slryrnw/relay.ngit.dev/esp32-mesh/tree/master/setup_cdk_testing.yml) and [`pytest` examples](https://gitworkshop.dev/npub1c03rad0r6q833vh57kyd3ndu2jry30nkr0wepqfpsm05vq7he25slryrnw/relay.ngit.dev/esp32-mesh/tree/master/tests/python/test_ecash_functionality.py) for CDK
- [x] Link to the [existing mobile app](https://github.com/hvmelo/tollgate_app) project
- [x] Link to a write-up explaining [the importance of small, frequent transactions](https://gitworkshop.dev/npub1c03rad0r6q833vh57kyd3ndu2jry30nkr0wepqfpsm05vq7he25slryrnw/relay.ngit.dev/tollgate-quaterly-reports/tree/master/elaborate/first_draft/automation_of_purchases.md)
- [x] Create Mermaid diagrams for noDNS workflow
- [x] Link to the initial implementations of the [VPN](https://gitworkshop.dev/npub1c03rad0r6q833vh57kyd3ndu2jry30nkr0wepqfpsm05vq7he25slryrnw/relay.ngit.dev/micro-vpn-ansible) and [server](https://gitworkshop.dev/npub1c03rad0r6q833vh57kyd3ndu2jry30nkr0wepqfpsm05vq7he25slryrnw/relay.damus.io/paygress) components for noDNS "behind-a-NAT" use case
- [x] Link to the ESP32 implementation of the TollGate protocol