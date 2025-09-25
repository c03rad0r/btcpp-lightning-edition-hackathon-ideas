# noDNS: A Self-Sovereign DNS Alternative

This document outlines the concept of noDNS, a project that aims to create a decentralized and self-sovereign alternative to the traditional Domain Name System (DNS) and SSL certificate authorities.

## 1. Core Concept

The fundamental idea behind [noDNS](https://gitworkshop.dev/arjen@swissdash.site/no-dns) is to empower any individual, identified by their [Nostr](https://github.com/nostr-protocol) public key (`npub`), to self-publish their own DNS records and SSL certificates without relying on centralized authorities like ICANN or commercial Certificate Authorities (CAs).

## 2. How it Works

### 2.1. Self-Publishing DNS Records
-   A user can publish a single [Nostr](https://github.com/nostr-protocol) event that contains all the DNS records typically associated with a domain name (A, AAAA, MX, TXT, etc.).
-   This event is signed with the user's `npub`, ensuring its authenticity.
-   This replaces the need to register a domain through a traditional registrar.

### 2.2. DNS Resolution
-   Specialized DNS servers are set up to resolve queries for domains ending in `.nostr`, `.net`, or other designated top-level domains (TLDs).
-   When a query for `[npub].nostr` is received, the DNS server fetches the corresponding signed [Nostr](https://github.com/nostr-protocol) event from the relays.
-   The server returns the DNS records along with the `created_at` date and the signature from the Nostr event.
-   This allows the client to cryptographically verify that the response is genuine and was signed by the intended `npub`, eliminating the need to trust the DNS server itself.

### 2.3. Self-Signed SSL Certificates
-   Along with the DNS records, the user can also publish a self-signed SSL certificate in a separate [Nostr](https://github.com/nostr-protocol) event.
-   This certificate is specifically for their `[npub].nostr` domain.
-   A separate certificate is needed for each TLD (e.g., one for `[npub].nostr` and another for `[npub].net`).

### 2.4. The Client-Side Experience
-   To make this work in a browser, a local DNS resolver must be running on the user's machine.
-   **Workflow:**
    1.  A user types `[npub].nostr` into their browser.
    2.  The browser sends the DNS query to the **local DNS resolver**.
    3.  The local resolver fetches the relevant Nostr events (DNS records and the SSL certificate).
    4.  **Crucially**, before responding to the browser, the local resolver injects the self-signed SSL certificate into the operating system's certificate store (e.g., Keychain on macOS, Certificate Store on Windows).
    5.  The resolver then returns the normal DNS response to the browser.
    6.  The browser navigates to the resolved IP address. Because the certificate is now trusted by the OS, a secure HTTPS connection is established without any warnings.

```mermaid
sequenceDiagram
    participant User
    participant Browser
    participant LocalResolver as Local DNS Resolver
    participant NostrRelays as Nostr Relays
    participant Server

    User->>Browser: Enters [npub].nostr
    Browser->>LocalResolver: DNS Query for [npub].nostr
    LocalResolver->>NostrRelays: Fetch DNS & SSL records for npub
    NostrRelays-->>LocalResolver: Return signed Nostr events
    LocalResolver->>LocalResolver: Verify signatures
    LocalResolver->>User: Inject SSL Cert into OS Trust Store
    LocalResolver-->>Browser: Return IP Address [A record]
    Browser->>Server: HTTPS Request to IP
    Server-->>Browser: Secure content served
```

## 3. Use Cases and Applications

### 3.1. Standard Websites
-   Provides a censorship-resistant and permissionless way to host websites with HTTPS.

### 3.2. "Traveling" Servers
-   An `npub` is not tied to a specific IP address. A user can move their service between different servers and simply update their [Nostr](https://github.com/nostr-protocol) event with the new IP address.
-   This allows for dynamic and resilient infrastructure.

### 3.3. Services Behind a NAT (Private Networks)
-   A server without a public IP address can still be accessible.
-   **Workflow:**
    1.  The server (behind a NAT) purchases temporary access to a public IP address from a VPN-like service, paying with sats.
    2.  The VPN service sets up a reverse proxy.
    3.  When a consumer's browser hits the public IP with the `[npub].nostr` domain in the request header, the reverse proxy knows to tunnel the traffic to the correct machine on its private network.
    4.  This enables a secure, end-to-end HTTPS connection to a machine that doesn't have its own public IP.

```mermaid
sequenceDiagram
    participant UserBrowser as User's Browser
    participant PublicProxy as Public Reverse Proxy
    participant PrivateServer as Server behind NAT

    PrivateServer->>PublicProxy: Purchase Public IP with sats
    PublicProxy->>PrivateServer: Acknowledge and set up proxy rule
    UserBrowser->>PublicProxy: HTTPS Request for [npub].nostr
    PublicProxy->>PublicProxy: Lookup [npub].nostr, find PrivateServer
    PublicProxy->>PrivateServer: Forward request
    PrivateServer-->>PublicProxy: Respond with content
    PublicProxy-->>UserBrowser: Relay response
```

## 4. The Vision: A Permissionless Sovereign Stack

By combining these components, it's possible to create a completely permissionless and self-sovereign web stack that is bootstrapped with nothing more than:
-   [eCash](https://github.com/cashubtc/nuts) (for payments)
-   A random number generator (for key generation)

## 5. To-Dos

-   **Link to the initial implementations** of the [VPN](https://gitworkshop.dev/npub1c03rad0r6q833vh57kyd3ndu2jry30nkr0wepqfpsm05vq7he25slryrnw/relay.ngit.dev/micro-vpn-ansible) and [server](https://gitworkshop.dev/npub1c03rad0r6q833vh57kyd3ndu2jry30nkr0wepqfpsm05vq7he25slryrnw/relay.damus.io/paygress) components that enable the "behind-a-NAT" use case.