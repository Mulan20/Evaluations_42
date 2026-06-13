*This project has been created as part of the 42 curriculum by tjerdnap.*

# Description

NetPractice is a hands-on project designed to teach essential networking fundamentals through discovery and practice. The goal is to configure small-scale networks to ensure functionality and connectivity between devices.

The project features 10 progressive levels where you must troubleshoot and configure non-functioning network diagrams. To succeed, you must achieve **Full Connectivity**, meaning every node in the diagram must be able to communicate with every other reachable node. This requires a deep understanding of Layer 3 (Network Layer) concepts, specifically:
- **IP Addressing:** Configuring valid IPv4 addresses.
- **Subnetting:** Using subnet masks and CIDR notation to define logical networks.
- **Routing:** Configuring routing tables to direct packets to the correct destination.
- **Gateways:** Setting up default gateways to allow communication between different networks.

# Instructions

### Installation & Usage
This project uses a browser-based interface provided by the school. To run it:

1.  Download and extract the project archive:
    ```bash
    tar -xvzf net_practice.tgz
    ```
2.  Open the interface in a modern web browser (Google Chrome is recommended for compatibility):
    ```bash
    google-chrome net_practice/index.html
    ```
3.  In the "Training" tab, enter your intra login (`tjerdnap`) and click **Start**.
4.  Modify the network configuration fields (IP, Mask, Routes).
5.  Click **Check again** to verify your solution. The logs at the bottom will assist with troubleshooting.

### Submission
Once a level is successfully solved, a **"Get my config"** button will appear.
1.  Download the configuration file for the solved level.
2.  Repeat for all 10 levels.
3.  Place all **10 .json configuration files** at the **root** of your Git repository alongside this README.

> **Evaluation Note:** During the defense, you must solve 3 random levels live within 15 minutes. No external tools are allowed, except for a simple calculator (e.g., `bc`).

# Resources

## AI Usage
AI tools were used as a conversational tutor during this project to:
* Clarify specific networking concepts (e.g., the difference between a switch and a router).
* Generate practice questions to test understanding of subnet calculations.
* Verify the logic behind routing table entries.

## Networking Concepts

### OSI Layers
The OSI (Open Systems Interconnection) model describes how computer systems communicate. While there are 7 layers, NetPractice focuses primarily on **Layer 3**.

* **Layer 7 - Application:** Enables applications to display data to the user (e.g., HTTP, web browsers).
* **Layer 6 - Presentation:** Handles data formatting, encryption, and compression to ensure the data is readable by the application.
* **Layer 5 - Session:** Establishes, manages, and terminates connections (sessions) between local and remote applications.
* **Layer 4 - Transport:** Manages data transmission, reliability, and flow control (e.g., TCP, UDP).
* **Layer 3 - Network:** Responsible for routing and logical addressing (IP Addresses). **(This is the primary focus of NetPractice)**.
* **Layer 2 - Data Link:** Handles node-to-node data transfer and error detection between physically connected devices (uses MAC Addresses and Switches).
* **Layer 1 - Physical:** Transmits raw bits (0s and 1s) over physical media like cables or wireless signals.

### TCP/IP Addressing (Transmission Control Protocol/Internet Protocol)
This project uses IPv4 (Internet Protocol version 4) to identify devices on a network. They are 32-bit numbers represented as four decimal octets (e.g., `192.168.1.1`).
* **Network Portion:** Identifies the specific network or subnet.
* **Host Portion:** Identifies the specific device within that network.

#### Private IP Addresses
Private IP addresses are reserved blocks of addresses that are not routable on the public internet. They are used for local area networks (LANs) to allow devices to communicate internally without using up public IP addresses.
* **Class A:** `10.0.0.0` to `10.255.255.255`
* **Class B:** `172.16.0.0` to `172.31.255.255`
* **Class C:** `192.168.0.0` to `192.168.255.255`

### Subnet Masks & CIDR
A subnet mask is used to distinguish the Network portion of an IP from the Host portion.
* **Subnet Mask:** A sequence of `1`s followed by `0`s. The `1`s represent the network.
    * Example: `255.255.255.0` (Binary: `11111111.11111111.11111111.00000000`)
* **CIDR Notation:** A shorthand way to write the subnet mask, indicating how many bits are used for the network.
    * `/24` means the first 24 bits are the network (Matches `255.255.255.0`).
    * `/30` means the first 30 bits are the network (Matches `255.255.255.252`). This leaves only 2 bits for hosts (4 IPs total, 2 usable), often used for direct router-to-router connections.

### Default Gateway
A default gateway is a router interface that connects a local network to external networks.
* When a device tries to contact an IP *outside* its own subnet, it sends the traffic to the Default Gateway.
* **Crucial Rule:** The Default Gateway's IP address must be within the same subnet as the device trying to use it.

### Routers vs. Switches
* **Switch (Layer 2):** Connects devices **within the same network**. It uses MAC addresses to forward data. Devices on the same switch must have IPs in the same subnet to talk directly.
* **Router (Layer 3):** Connects **different networks** together. It uses IP addresses and routing tables to determine the "next hop" for a packet to reach its final destination.

## External Links
* **PowerCert Animated Videos:** https://www.youtube.com/@PowerCertAnimatedVideos - A useful YouTube channel for visual explanations of networking concepts.