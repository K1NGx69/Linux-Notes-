Network management and analysis in Kali Linux are fundamental for any cybersecurity professional. In Linux, your network interfaces, routing rules, and DNS settings are all controlled through simple commands or text files.

---

## 1. Interface Analysis: `ifconfig` vs. `ip`

While `ifconfig` is the classic tool for viewing network details, modern Linux systems (including Kali 2026) also rely heavily on the `ip` command.

- **`eth0`**: Your primary wired/virtual ethernet interface.
    
- **`lo`**: The **Loopback Interface** (`127.0.0.1`). This is the system talking to itself.
    
- **`inet`**: Your IPv4 address (e.g., `10.0.2.15`).
    
- **`ether`**: Your MAC address—a physical "fingerprint" of your network card.
    

---

## 2. Testing & Routing

### Connectivity with `ping`

`ping` uses **ICMP (Internet Control Message Protocol)** to check if a remote host is alive.

- **TTL (Time To Live)**: Tells you how many "hops" (routers) the packet can pass through before it expires.
    
- **Latency**: Measured in `ms`. High latency usually indicates network congestion or physical distance.
    

### The Routing Table

The routing table is the "map" the kernel uses to decide where a packet goes.

- **Default Gateway (`0.0.0.0`)**: This is the exit point. If the kernel doesn't know where a specific IP is, it sends it to this gateway (usually your router).
    

---

## 3. Network Manipulation (Spoofing & Stealth)

In Kali, we often change our identity to bypass security filters or stay anonymous.

### Changing IP & MAC

1. **MAC Spoofing**: Useful for bypassing MAC filters on Wi-Fi or local networks.
    
    - _Step:_ Take the interface `down`, change the hardware (`hw ether`), then bring it back `up`.
        
2. **IP Assignment**: Manually setting an IP can help you communicate with a device on a different subnet.
    
3. **DHCP Renewal**: `dhclient` acts as a request to the router: "Please give me a new lease/IP."
    

---

## 4. The Domain Name System (DNS)

DNS translates names (`google.com`) to IPs (`142.250.x.x`). In Linux, this is controlled by the **Resolver**.

### `dig` (Domain Information Groper)

`dig` is the "cat" of DNS. It pulls back every record a domain has:

- **A**: IPv4 address.
    
- **MX**: Mail server records (useful for phishing/email reconnaissance).
    
- **NS**: Name servers.
    

### `/etc/resolv.conf`

This file tells your system which DNS server to trust.

- **Tip**: If your internet isn't working but you can `ping 8.8.8.8`, your DNS is likely broken. Check this file first.
    

---

## 5. Local Mapping: `/etc/hosts`

The `/etc/hosts` file is checked **before** the system asks a DNS server. It is your "local phonebook."

- **Cybersecurity Use Case**: If you are performing a web application test on a domain that doesn't "exist" yet on the public internet, you map its IP to the name here so your browser can reach it.
    
- **Redirection**: You can map `malicious-site.com` to `127.0.0.1` to effectively block it on your local machine.
    

---

### Network Analysis Summary Table

|**Tool**|**Purpose**|**Key Flag / File**|
|---|---|---|
|**`ifconfig`**|View/Change IP & MAC|`hw ether` (for MAC)|
|**`ip route`**|Check the "map" to the internet|`show`|
|**`ping`**|Test if a host is alive|`-c [count]`|
|**`dig`**|Gather DNS intel|`any`, `mx`, `ns`|
|**`dhclient`**|Request new IP from router|`-r` (release)|
|**`/etc/hosts`**|Manual IP-to-Name mapping|N/A|