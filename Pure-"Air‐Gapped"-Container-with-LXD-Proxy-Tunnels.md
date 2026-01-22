## Documentation: Pure "Air-Gapped" Container with LXD Proxy Tunnels
_Following IDEAFast AE isolation approach_

### 1. Context and Architecture

This document details the creation of `model-nnpbc`, a container designed for maximum network isolation.

**Critical Requirement:** The container must have **zero network interfaces** (no `eth0`, no bridge attachment). It operates in a "network-less" state.

**Connectivity Solution:**
Since the container has no network stack to route packets, we use **LXD Proxy Devices** to create point-to-point tunnels for ingress and egress.

* **Ingress (Incoming):** A Host Port (2222) is tunneled directly to the Container's SSH socket (Loopback).
* **Egress (Outgoing):** The Container's Localhost (port 3128) is tunneled out to an **External Squid Proxy** (`PROXY_IP_ADDRESS`).
* **The Result:** The container "thinks" the internet proxy is running on its own localhost (`127.0.0.1:3128`). It has no concept of an outside network, gateway, or subnet.

---

### 2. Initialization & Interface Stripping

*Goal: Create the container but prevent it from starting (to avoid partial configuration). Immediately strip the default network interface to ensure it is air-gapped.*

```bash
# 1. Initialize the container (Do NOT start it yet)
lxc init ubuntu:24.04 model-nnpbc

# 2. Remove the default network interface
# This removes 'eth0' entirely (adapt based on defaults). The container will only have 'lo' (loopback).
lxc config device remove model-nnpbc eth0

```

---

### 3. Tunnel Configuration (The "Invisible" Network)

*Goal: Manually construct the input and output pipes using LXD Proxy devices.*

**A. Ingress Tunnel (SSH Access)**
We map the Host's port 2222 to the Container's internal port 22.

```bash
lxc config device add model-nnpbc ssh-ingress proxy \
    listen=tcp:0.0.0.0:2222 \
    connect=tcp:127.0.0.1:22 \
    bind=host

```

* `bind=host`: Tells LXD to open the listener port (2222) on the Physical Host machine.
* `connect`: Forwards traffic to the container's loopback interface.

**B. Egress Tunnel (Proxy Access)**
This is the critical step for your restricted browsing. We map a port *inside* the container to the external PROXY_IP_ADDRESS (e.g. Squid configured with filtering ACL).

* **Container sees:** `127.0.0.1:3128`
* **LXD forwards to:** `PROXY_IP_ADDRESS:3128`

```bash
# Replace PROXY_IP_ADDRESS with your actual Squid Server IP (e.g., 192.168.1.50)
lxc config device add model-nnpbc squid-egress proxy \
    listen=tcp:127.0.0.1:3128 \
    connect=tcp:PROXY_IP_ADDRESS:3128 \
    bind=container

```

* `bind=container`: Tells LXD to open the listener port (3128) *inside the container's namespace*.
* `connect`: Forwards traffic out to the target IP on the physical network.

---

### 4. Cloud-Init Configuration (Auto-Proxy Setup)

*Goal: Configure the OS to use the "Local" tunnel for all traffic. Since the container has no routing table, we must tell it that the Proxy is located at `127.0.0.1`.*

We inject this configuration *before* the first boot so that `apt update` works immediately.

```bash
lxc config set model-nnpbc user.user-data "#cloud-config
# 1. Configure APT to use the Localhost Tunnel
apt:
  proxy: http://127.0.0.1:3128/

# 2. Configure System Environment Variables
# We point all traffic to localhost, where LXD will catch it and tunnel it out.
write_files:
  - path: /etc/environment
    content: |
      PATH=\"/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games\"
      http_proxy=\"http://127.0.0.1:3128/\"
      https_proxy=\"http://127.0.0.1:3128/\"
      ftp_proxy=\"http://127.0.0.1:3128/\"
      no_proxy=\"localhost,127.0.0.1,::1\"
    append: false

# 3. Notification
runcmd:
  - echo 'Air-gap Proxy Tunnels configured.'
"

```

---

### 5. Start and Verify

*Goal: Boot the container and confirm strict isolation.*

```bash
# 1. Start the container
lxc start model-nnpbc

# 2. Verify Interface Isolation
lxc exec model-nnpbc -- ip addr
# Result: You should ONLY see the 'lo' (Loopback) interface. No eth0.

```

**Verification Tests:**

**Test 1: Ingress (SSH)**
From the Host (Machine 1), connect to the mapped port.

```bash
ssh -p 2222 root@127.0.0.1
# Success: Logs into the container.

```

**Test 2: Egress (APT)**
Inside the container, run an update.

```bash
lxc exec model-nnpbc -- apt update
# Success: APT connects to 127.0.0.1:3128, LXD tunnels it to PROXY_IP, Squid handles the request.

```

**Test 3: Leak Test**
Try to ping or connect to a public IP directly.

```bash
lxc exec model-nnpbc -- ping 8.8.8.8
# Result: "Network is unreachable" (Correct behavior. There is no route out.)

```