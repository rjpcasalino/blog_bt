---
title: 'Getting Real IPv6 on AT&T Fiber in Seattle (2026) with HE.net and ASUS'
layout: post
---

It is late 2026, I have symmetrical fiber in Seattle through **AT&amp;T** (formerly Quantum Fiber), and I still don't have native IPv6.

This [regional service footprint](https://en.wikipedia.org/wiki/Incumbent_local_exchange_carrier) (the legacy [U S West](https://en.wikipedia.org/wiki/U_S_West) &rarr; Qwest &rarr; [CenturyLink / Lumen](https://en.wikipedia.org/wiki/Lumen_Technologies) territory that AT&amp;T acquired from Lumen in February 2026) inherited CenturyLink's decade-old **[6RD](https://en.wikipedia.org/wiki/IPv6_rapid_deployment)** tunnel (`205.171.2.64`), which is notorious for high latency, flaky MTU behavior, and random stalls on large sites. Even under AT&amp;T—the company that once owned **Bell Labs**—there is still no real timeline for native dual-stack IPv6 here.

<div style="text-align: center; margin: 1.5em 0;">
  <img class="zoomable" src="/static/imgs/att-80s-logo.jpg" alt="1983 AT&T 12-bar Saul Bass logo" style="max-width: 340px; width: 100%; height: auto; background: #fff; border-radius: 8px; padding: 14px 20px; border: 1px solid var(--border-color); cursor: zoom-in;" loading="lazy" decoding="async">
  <p style="font-size: 0.85em; color: var(--text-muted); margin-top: 6px;"><em>1947: the transistor. 1969: Unix &amp; C. 2026: Seattle fiber still waiting on native IPv6.</em></p>
</div>

If you live in Seattle, use AT&amp;T's legacy fiber footprint (with a **C6500XK SmartNID**), and run an **ASUS router** (in my case, a **ZenWiFi BT10** AiMesh setup), you don't have to wait. You can get a real, routable `/64` (or `/48`) of public IPv6 running in about 20 minutes using **[Hurricane Electric's free 6in4 tunnel broker](https://tunnelbroker.net/)**—which has a Seattle PoP right down the road.

Here is the exact playbook that worked for me, including the gotchas.

<div style="display: flex; flex-wrap: wrap; gap: 16px; justify-content: center; margin: 1.5em 0;">
  <div style="flex: 1 1 200px; max-width: 31%; text-align: center;">
    <img class="zoomable" src="/static/imgs/c6500xk.jpg" alt="C6500XK SmartNID" style="width: 100%; height: 180px; object-fit: contain; background: #fff; border-radius: 6px; padding: 8px; cursor: zoom-in;" loading="lazy" decoding="async">
    <p style="font-size: 0.85em; color: #666; margin-top: 6px;"><em>C6500XK SmartNID (Transparent Bridge, Untagged, 1G port).</em></p>
  </div>
  <div style="flex: 1 1 200px; max-width: 31%; text-align: center;">
    <img class="zoomable" src="/static/imgs/zenwifi-bt10.jpg" alt="ASUS ZenWiFi BT10" style="width: 100%; height: 180px; object-fit: contain; background: #fff; border-radius: 6px; padding: 8px; cursor: zoom-in;" loading="lazy" decoding="async">
    <p style="font-size: 0.85em; color: #666; margin-top: 6px;"><em>ASUS ZenWiFi BT10 (VLAN 201 + HE.net 6in4 tunnel).</em></p>
  </div>
  <div style="flex: 1 1 200px; max-width: 31%; text-align: center;">
    <img class="zoomable" src="/static/imgs/beryl-ax.jpg" alt="GL.iNet Beryl AX (GL-MT3000)" style="width: 100%; height: 180px; object-fit: contain; background: #fff; border-radius: 6px; padding: 8px; cursor: zoom-in;" loading="lazy" decoding="async">
    <p style="font-size: 0.85em; color: #666; margin-top: 6px;"><em>GL.iNet Beryl AX (GL-MT3000) wireless backup bridge (tested for Dual-WAN failover).</em></p>
  </div>
</div>

## Put the C6500XK SmartNID into Transparent Bridge (Untagged) + ASUS VLAN 201

Hurricane Electric's 6in4 uses **IP protocol 41** (IPv6 encapsulated directly inside IPv4). It will not work cleanly behind double-NAT—your ASUS router needs to hold the public IPv4 address directly on its WAN interface.

1. Log into the C6500XK SmartNID (`https://192.168.0.1`).
2. Go to **Advanced Setup &rarr; WAN Settings**.
3. Set **ISP Protocol** to **Transparent Bridging** and **Transport Mode** to **Untagged**.
4. Apply and reboot the SmartNID.

On your ASUS router, set WAN to **Automatic IP (DHCP)** and enable VLAN 201 tagging under **LAN &rarr; IPTV &rarr; Select ISP Profile: Manual Setting &rarr; Internet VID `201`, PRIO `0`** (`switch_wantag=manual`, `switch_wan0tagid=201`, `vlan201@eth0`). Once it reconnects, your ASUS router's WAN IP should be a public AT&T IPv4 address.

*Note: Once in Transparent Bridge mode, **both** Ethernet ports on the C6500XK bridge directly to AT&T and disable the `192.168.0.1` web UI completely—so if you ever need to exit bridge mode, you'll need to factory-reset the SmartNID. Use the C6500XK's **1G port** (not the 10G port) and keep the SmartNID **Untagged**: letting the C6500XK handle `Tagged - 201` while passing `6in4` traffic triggers a known firmware bug that causes periodic self-reboots (see [Lessons Learned](#lessons-learned) below).*

## Create a Free Seattle Tunnel on Hurricane Electric

1. Sign up at [tunnelbroker.net](https://tunnelbroker.net/) and click **Create Regular Tunnel**.
2. Enter your current public IPv4 address (your ASUS router must respond to ICMP ping on WAN during tunnel creation—temporarily enable **Respond Ping Request from WAN** under **Firewall &rarr; General** if needed).
3. Pick the **Seattle, WA** tunnel server.
4. Note the five values HE gives you:
   - **Server IPv4 Address** (Remote Gateway)
   - **Server IPv6 Address**
   - **Client IPv6 Address**
   - **Routed /64** (your LAN IPv6 prefix)
   - **Tunnel ID** and **Update Key** (from the **Advanced** tab, for DDNS)

## Configure Static 6in4 on Your ASUS Router

In the ASUS Web UI, go to **IPv6**:

- **Connection type**: `Tunnel 6in4`
- **Server IPv4 Address**: HE's Seattle Server IPv4
- **Client IPv6 Address**: HE's Client IPv6 Address
- **IPv6 Prefix Length**: `64`
- **Server IPv6 Address**: HE's Server IPv6 Address
- **Tunnel MTU**: **`1460`** (AT&amp;T Fiber uses plain DHCP with a full 1500-byte WAN MTU, so `1460`&ndash;`1480` gives far better throughput than `1280` while leaving headroom for VLAN/encapsulation overhead; pair with `TCPMSS --set-mss 1400` clamping on `v6tun0`—see [Lessons Learned](#lessons-learned) below)
- **LAN IPv6 Prefix**: your HE **Routed /64**
- **Enable Router Advertisement**: `Enable`
- **Auto Configuration Setting**: `Stateless` (SLAAC)

Click **Apply**. Within a few seconds, devices on your LAN should pick up `2001:470:...` addresses via SLAAC and pass `test-ipv6.com`.

<div style="text-align: center; margin: 1.5em 0;">
  <img class="zoomable" src="/static/imgs/seattle-6in4-tunnel.jpg" alt="Ink cartoon of a cheerful IPv6 envelope riding inside the cab of a boxy 1990s Suzuki JA11 Jimny labeled IPv4 emerging from a 6in4 stone tunnel under a drizzly Seattle Space Needle skyline" style="max-width: 680px; width: 100%; height: auto; border-radius: 8px; border: 1px solid var(--border-color); cursor: zoom-in;" loading="lazy" decoding="async">
  <p style="font-size: 0.85em; color: var(--text-muted); margin-top: 6px;"><em>Protocol 41 in Seattle: IPv6 hitching a ride inside an IPv4 Suzuki JA11 Jimny through Hurricane Electric's 6in4 tunnel.</em></p>
</div>

### Verify Your IPv6 Firewall Is On

Because 6in4 has no built-in authentication, someone on a spoofable network can technically inject blind one-way protocol-41 packets toward your public IPv4. The defense is simple: **make sure your router's stateful IPv6 firewall is enabled** (**Firewall &rarr; General &rarr; Enable IPv6 Firewall**).

If you have SSH enabled on your ASUS router, you can confirm `FORWARD` is default-`DROP`:

<pre><code>ip6tables -L FORWARD -n -v | head -n 15</code></pre>

You want to see `Chain FORWARD (policy DROP)` with `RELATED,ESTABLISHED` and `br0 -> v6tun0` allowed, plus `TCPMSS clamp to PMTU`. With that in place, unsolicited or spoofed inbound IPv6 packets are dropped before they ever touch your LAN.

## Keep HE.net Updated When AT&T Rotates Your IPv4

AT&T hands out dynamic IPv4 leases via DHCP, and when your public IPv4 changes, your 6in4 tunnel will stop passing traffic until you tell HE.net your new endpoint IP.

### Option A (Easiest &amp; Fastest): Built-In ASUS DDNS

Stock ASUS firmware (`ASUSWRT`) actually includes **`WWW.TUNNELBROKER.NET`** natively via `inadyn`, and fires it within **1&ndash;2 seconds** whenever WAN binds a new IPv4:

1. Go to **WAN &rarr; DDNS**.
2. Set **Enable the DDNS Client** to **Yes** and **Server** to **`WWW.TUNNELBROKER.NET`**.
3. Enter your **Tunnel ID** as **Host Name**, your HE.net **Username**, and your HE.net **Update Key** as **Password / DDNS Key**.

### Option B (Optional Safety Net): 1-Minute Linux Timer

If you also want email notifications or a 60-second backup check from an always-on Linux box on your LAN (a Raspberry Pi, homenet server, etc.), a tiny 1-minute systemd timer works great:

<pre><code>#!/usr/bin/env bash
set -euo pipefail
source /etc/he-ddns.env   # HE_USER, HE_UPDATE_KEY, HE_TUNNEL_ID

CURRENT_IP="$(curl -4 -fsS --max-time 10 https://api.ipify.org)"
LAST_IP="$(cat /var/lib/he-ipv6-ddns/last_ip 2>/dev/null || true)"

if [ "$CURRENT_IP" != "$LAST_IP" ]; then
  RESP="$(curl -4 -fsS --max-time 10 \
    "https://${HE_USER}:${HE_UPDATE_KEY}@ipv4.tunnelbroker.net/nic/update?hostname=${HE_TUNNEL_ID}")"
  echo "HE.net DDNS update (${LAST_IP:-none} -> ${CURRENT_IP}): ${RESP}"
  echo "$CURRENT_IP" > /var/lib/he-ipv6-ddns/last_ip
fi</code></pre>

Mine already caught a real AT&T IP rotation (`97.113.49.207 -> 97.113.51.127`) within minutes and updated the tunnel automatically without me lifting a finger.

## Real-World Seattle Benchmarks

<div style="margin: 1.4em 0; text-align: center;">
<svg viewBox="0 0 760 150" xmlns="http://www.w3.org/2000/svg" style="max-width: 720px; width: 100%; height: auto; background: #faf8f3; border: 1px solid var(--border-color, #d8d4c8); border-radius: 8px; font-family: system-ui, -apple-system, sans-serif;">
  <defs>
    <marker id="arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#475569"/>
    </marker>
  </defs>
  <rect x="18" y="34" width="150" height="78" rx="8" fill="#fff" stroke="#334155" stroke-width="1.8"/>
  <text x="93" y="60" text-anchor="middle" font-size="13" font-weight="700" fill="#0f172a">C6500XK SmartNID</text>
  <text x="93" y="79" text-anchor="middle" font-size="11" fill="#475569">Transparent Bridge</text>
  <text x="93" y="96" text-anchor="middle" font-size="11" fill="#0f766e">Untagged • 1G Port</text>
  <line x1="168" y1="73" x2="212" y2="73" stroke="#475569" stroke-width="2" marker-end="url(#arr)"/>
  <rect x="218" y="24" width="218" height="98" rx="8" fill="#fff" stroke="#0f766e" stroke-width="2"/>
  <text x="327" y="48" text-anchor="middle" font-size="13" font-weight="700" fill="#0f172a">ASUS ZenWiFi BT10</text>
  <text x="327" y="67" text-anchor="middle" font-size="11" fill="#475569">WAN: VLAN 201 DHCP (IPv4)</text>
  <text x="327" y="84" text-anchor="middle" font-size="11" fill="#0f766e">v6tun0: HE.net 6in4 (MTU 1460)</text>
  <text x="327" y="102" text-anchor="middle" font-size="10.5" fill="#b45309">TCP MSS 1400 • IPv6 FW DROP</text>
  <line x1="436" y1="54" x2="486" y2="42" stroke="#475569" stroke-width="2" marker-end="url(#arr)"/>
  <line x1="436" y1="92" x2="486" y2="104" stroke="#0f766e" stroke-width="2" marker-end="url(#arr)"/>
  <rect x="492" y="16" width="248" height="50" rx="8" fill="#fffbeb" stroke="#d97706" stroke-width="1.6"/>
  <text x="616" y="37" text-anchor="middle" font-size="12" font-weight="700" fill="#92400e">WAN Dual-Stack (gai.conf 100)</text>
  <text x="616" y="54" text-anchor="middle" font-size="11" fill="#78350f">Native AT&amp;T IPv4 • ~668 Mbps / 9 ms</text>
  <rect x="492" y="80" width="248" height="54" rx="8" fill="#f0fdfa" stroke="#0f766e" stroke-width="1.6"/>
  <text x="616" y="102" text-anchor="middle" font-size="12" font-weight="700" fill="#115e59">LAN .home.arpa (gai.conf 110)</text>
  <text x="616" y="119" text-anchor="middle" font-size="11" fill="#134e4a">2001:470:b:68e::/64 • IPv6-First</text>
</svg>
<p style="font-size: 0.85em; color: var(--text-muted); margin-top: 6px;"><em>Final packet topology: VLAN 201 + HE.net 6in4 terminated on the ASUS router, with fast native IPv4 for WAN and native IPv6 for the LAN.</em></p>
</div>

Tested from a workstation behind an ASUS ZenWiFi BT10 AiMesh node (3&times; 25 MB Cloudflare downloads on the initial `MTU 1280` baseline, followed by 50 MB runs after raising the tunnel MTU):

<table style="width: 100%; border-collapse: collapse; margin: 1.2em 0;">
  <thead>
    <tr style="border-bottom: 2px solid #ccc; text-align: left;">
      <th style="padding: 8px;">Protocol</th>
      <th style="padding: 8px;">Download Speed</th>
      <th style="padding: 8px;">RTT to Cloudflare</th>
      <th style="padding: 8px;">Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr style="border-bottom: 1px solid #eee;">
      <td style="padding: 8px;"><strong>IPv4 (Native AT&T)</strong></td>
      <td style="padding: 8px;"><strong>534&ndash;714 Mbps</strong></td>
      <td style="padding: 8px;">~9 ms</td>
      <td style="padding: 8px;">Hardware NAT/FlowCache offloaded</td>
    </tr>
    <tr style="border-bottom: 1px solid #eee;">
      <td style="padding: 8px;"><strong>IPv6 (HE.net 6in4, MTU 1280)</strong></td>
      <td style="padding: 8px;"><strong>279&ndash;325 Mbps</strong></td>
      <td style="padding: 8px;">~33 ms</td>
      <td style="padding: 8px;">Initial baseline, software encapsulation on router CPU</td>
    </tr>
    <tr style="border-bottom: 1px solid #eee;">
      <td style="padding: 8px;"><strong>IPv6 (HE.net 6in4, MTU 1460/1480)</strong></td>
      <td style="padding: 8px;"><strong>~423 Mbps</strong></td>
      <td style="padding: 8px;">~33 ms</td>
      <td style="padding: 8px;">Higher tunnel MTU + TCP MSS clamped to 1400 on <code>v6tun0</code></td>
    </tr>
  </tbody>
</table>

Why is IPv6 slower than native IPv4? 6in4 encapsulation runs in software on the ASUS ARM CPU (bypassing Broadcom hardware FlowCache offload), and packets take a small detour through HE's Seattle PoP. Raising the tunnel MTU from `1280` to `1460`&ndash;`1480` still gives a big jump—**~420 Mbps of rock-solid, globally routable IPv6** is more than enough for daily browsing, streaming, and homenet services.

## Bonus: ASUS ZenWiFi BT10 Stability Tips

While dialing this in on ASUSWRT `3.0.0.6` (`ZenWiFi BT10` AiMesh), I also ran into two firmware quirks worth knowing if your AiMesh backhaul feels jittery:

- **Disable MLO backhaul (`mld_enable=0`) and narrow 5 GHz from 160 MHz to 80 MHz**: Broadcom's MLO backhaul (`smarthaul`) was flapping and causing 90&ndash;175 ms latency spikes across nodes. Turning MLO off and locking 5 GHz to 80 MHz dropped my AiMesh RTT to a flat **5.3 ms** (`0%` loss).
- **Turn off TrendMicro BWDPI completely**: Even with AiProtection off in the UI, `TM_EULA=1` and `bwdpi_db_enable=1` kept `tdts_udb` loaded and triggered kernel flowcache oopses on WAN bounces. Disabling those cleared it up completely.

## Update: Wireless Dual-WAN Failover (No Extra Ethernet Run Required)

After two unexpected 90-second C6500XK self-reboots in 13 hours (which also rotated our public IPv4 each time), I made two resilience upgrades so the rest of the household never notices a fiber hiccup:

1. **Moved off the C6500XK's 10G port to its 1G port** (zero link drops since) and enabled built-in **`WWW.TUNNELBROKER.NET` DDNS** on the ZenWiFi BT10 so HE.net IPv6 heals within 1&ndash;2 seconds of any IPv4 swap.
2. **Tested zero-wire Dual-WAN Fail Over**: Running a second Ethernet cable across the house from our backup **Comcast Xfinity NOW** gateway (their cheapest $30/mo prepaid 100 Mbps tier—which is no longer even offered to new customers; what happened to affordable internet?—running on the included **ARRIS TG1682G / XB3** DOCSIS 3.0 gateway, since Xfinity NOW stopped honoring BYOH activations) wasn't an option—and yes, there is a certain irony in failing over from AT&amp;T Fiber to Xfinity/Comcast, which itself absorbed AT&amp;T Broadband back in 2002 (all roads still lead back to Ma Bell). Instead, we tested **WAN &rarr; Dual WAN &rarr; Fail Over** on the ZenWiFi BT10 (`wans_dualwan=wan lan`, `wans_lanport=2`, `wans_mode=fo`) with a tiny Wi-Fi client bridge parked next to the router—first a headless **Raspberry Pi 3 Model B (`rex`)** running **NixOS (`aarch64-linux`)** with an **EDUP `mt7921u` Wi-Fi 6E USB dongle** (`NetworkManager` + `dnsmasq`), and then a dedicated **[GL.iNet Beryl AX (GL-MT3000)](https://www.gl-inet.com/products/gl-mt3000/)** in Repeater mode on **LAN 2 (`eth2`, `1000 Mbps Full`)**. *(Note: once the C6500XK self-reboots were solved by moving VLAN 201 to the ASUS router, I turned ASUS Dual-WAN off—`wans_dualwan=wan none`—and unplugged the secondary WAN port, keeping Xfinity NOW available as a manual/Wi-Fi fallback.)*

<div style="display: flex; flex-wrap: wrap; gap: 16px; justify-content: center; margin: 1.5em 0;">
  <div style="flex: 1 1 200px; max-width: 31%; text-align: center;">
    <img class="zoomable" src="/static/imgs/xfinity-xb3.jpg" alt="ARRIS TG1682G Xfinity XB3 Gateway" style="width: 100%; height: 180px; object-fit: contain; background: #fff; border-radius: 6px; padding: 8px; cursor: zoom-in;" loading="lazy" decoding="async">
    <p style="font-size: 0.85em; color: #666; margin-top: 6px;"><em>ARRIS TG1682G (Xfinity XB3) DOCSIS 3.0 gateway included with the $30/mo Xfinity NOW prepaid backup tier.</em></p>
  </div>
  <div style="flex: 1 1 200px; max-width: 31%; text-align: center;">
    <img class="zoomable" src="/static/imgs/pi3b.jpg" alt="Raspberry Pi 3 Model B running NixOS" style="width: 100%; height: 180px; object-fit: contain; background: #fff; border-radius: 6px; padding: 8px; cursor: zoom-in;" loading="lazy" decoding="async">
    <p style="font-size: 0.85em; color: #666; margin-top: 6px;"><em>Raspberry Pi 3 Model B (<code>rex</code>) running headless NixOS as a temporary Wi-Fi-to-Ethernet NAT failover bridge (100 Mbps <code>eth0</code>).</em></p>
  </div>
  <div style="flex: 1 1 200px; max-width: 31%; text-align: center;">
    <img class="zoomable" src="/static/imgs/mt7921u-dongle.jpg" alt="MediaTek MT7921U Wi-Fi 6 USB adapter" style="width: 100%; height: 180px; object-fit: contain; background: #fff; border-radius: 6px; padding: 8px; cursor: zoom-in;" loading="lazy" decoding="async">
    <p style="font-size: 0.85em; color: #666; margin-top: 6px;"><em>EDUP EP-AX1672 (AX3000M / MediaTek <code>mt7921u</code>) Wi-Fi 6E USB 3.0 dongle used on <code>rex</code> to join the backup Xfinity NOW SSID.</em></p>
  </div>
</div>

<table style="width: 100%; border-collapse: collapse; margin: 1.2em 0;">
  <thead>
    <tr style="border-bottom: 2px solid #ccc; text-align: left;">
      <th style="padding: 8px;">Dimension</th>
      <th style="padding: 8px;">Before: Pi 3B (<code>rex</code>) + EDUP USB</th>
      <th style="padding: 8px;">Tested Upgrade: GL.iNet Beryl AX (<code>GL-MT3000</code>)</th>
    </tr>
  </thead>
  <tbody>
    <tr style="border-bottom: 1px solid #eee;">
      <td style="padding: 8px;"><strong>Ethernet to ASUS WAN 1</strong></td>
      <td style="padding: 8px;">100 Mbps Fast Ethernet</td>
      <td style="padding: 8px;"><strong>1000 Mbps Full</strong> (10&times; faster)</td>
    </tr>
    <tr style="border-bottom: 1px solid #eee;">
      <td style="padding: 8px;"><strong>Measured Speed (Open Air 5 GHz)</strong></td>
      <td style="padding: 8px;">12.4 Mbps IPv4 / 9.9 Mbps IPv6</td>
      <td style="padding: 8px;"><strong>93.7 Mbps IPv4 / 22.1 Mbps IPv6</strong> (saturates Xfinity NOW)</td>
    </tr>
    <tr style="border-bottom: 1px solid #eee;">
      <td style="padding: 8px;"><strong>Final Spot Next to Router</strong></td>
      <td style="padding: 8px;">2.4 GHz (<code>-68 dBm</code>, 12.4 Mbps)</td>
      <td style="padding: 8px;">Locked to <strong>2.4 GHz</strong> (<code>-69 dBm</code>, <strong>30.5 Mbps</strong> — virtually tied with 5 GHz's 31.8 Mbps at <code>-81 dBm</code>, with 12 dB more signal margin)</td>
    </tr>
    <tr style="border-bottom: 1px solid #eee;">
      <td style="padding: 8px;"><strong>Tuning &amp; Offload</strong></td>
      <td style="padding: 8px;">Headless NixOS + <code>dnsmasq</code> NAT (microSD)</td>
      <td style="padding: 8px;"><strong>OpenWrt</strong> on internal flash, broadcast SSIDs off, <code>glipv6</code> (<code>nat6</code>), <strong>MT7981 hardware flow offloading</strong></td>
    </tr>
  </tbody>
</table>

With Dual-WAN enabled, 100% of household traffic rides AT&T + HE.net IPv6 in normal operation, and if AT&T ever drops, the ZenWiFi BT10 automatically rolls the whole house over to the Beryl AX's Gigabit Ethernet failover port (and thus NOW internet speeds, which are crap, but whatever!).

<a id="lessons-learned"></a>
### Lessons Learned (Dec 12&ndash;17 Follow-Up)

Live testing surfaced four real-world quirks worth documenting:

1. **C6500XK `Tagged - 201` + `6in4` self-reboots (solved!) &amp; `MTU 1460`:** Even on its 1G port (and with Dual-WAN off), the C6500XK kept self-rebooting every 2&ndash;8 hours (e.g., Dec 13 at `01:22 AM` and `09:43 AM` PST, ~68s physical `eth0` link-down each time). This is a known C6500XK firmware bug when the SmartNID handles **VLAN 201 tagging** while passing **6in4** tunnel traffic. Factory-resetting the C6500XK to **Transparent Bridge (`Untagged`)** and moving **VLAN 201** tagging onto the ZenWiFi BT10 (**LAN &rarr; IPTV &rarr; Manual Setting &rarr; VID `201`, PRIO `0`**) eliminated the C6500XK self-reboots completely. Raising `v6tun0` from `1280` to **`1460` MTU** (`ipv6_tun_mtu=1460`) pushed 50 MB Cloudflare throughput to **714 Mbps IPv4 / 423 Mbps HE.net IPv6**.
2. **TCP MSS clamping (`1400`) &amp; fast-rejecting broken HE.net IPv6 routes:** Even with `v6tun0` at `MTU 1460`, a few endpoints either stall on Path-MTU discovery or have a broken IPv6 route over HE.net's tunnel (notably `edge.cache.flakehub.com` at `2606:c220:6000::1`). On the ASUS router, clamping TCP MSS to **`1400`** in both directions on `v6tun0` (`ip6tables -t mangle ... TCPMSS --set-mss 1400`) and adding a top `FORWARD` `REJECT` rule for `2606:c220:6000::1/128` (`--reject-with icmp6-addr-unreachable`) makes affected clients fail over to IPv4 instantly without impacting IPv6 anywhere else.
3. **Dual-WAN port quirk &amp; current status:** On the ZenWiFi BT10, assigning the 10G `eth1` port as Secondary WAN caused Broadcom's switch driver to drop 100% of RX packets; moving the Beryl AX to the yellow **1G `LAN2` (`eth2`)** port with a static IP (`192.168.8.2` &rarr; `192.168.8.1`) fixed failover completely (`0` RX drops, 9-second failover). Once the C6500XK reboot bug was fixed, I disabled ASUS Dual-WAN (`wans_dualwan=wan none`) and unplugged the secondary WAN port to keep the router topology simple.
4. **HE.net DDNS `abuse` rate-limiting:** Running both the ASUS built-in Tunnelbroker DDNS *and* `bufflehead`'s 1-minute updater—especially during Dual-WAN failover/failback bounces—tripped HE.net's `abuse` cooldown. `bufflehead` now acts purely as an IP-rotation Unix-mail monitor (only calling HE.net as a fallback if IPv6 is actually down).

### Update (Dec 18&ndash;21): Preferring Fast IPv4 on WAN While Keeping LAN IPv6-First

<div style="text-align: center; margin: 1.5em 0;">
  <img class="zoomable" src="/static/imgs/gai-conf-traffic-cop.jpg" alt="Ink cartoon of a heron wearing a traffic-cop visor at a gai.conf signpost sending packets down the IPv6 lane to a cozy LAN .home.arpa house and down the IPv4 highway to WAN" style="max-width: 680px; width: 100%; height: auto; border-radius: 8px; border: 1px solid var(--border-color); cursor: zoom-in;" loading="lazy" decoding="async">
  <p style="font-size: 0.85em; color: var(--text-muted); margin-top: 6px;"><em>The <code>/etc/gai.conf</code> traffic cop: local <code>.home.arpa</code> traffic strolls home over IPv6 while WAN downloads take the fast native IPv4 expressway.</em></p>
</div>

Living with a 6in4 tunnel full-time taught me one more big lesson: **native AT&amp;T IPv4 is still 4&times;&ndash;6&times; faster and 24 ms lower latency than software-encapsulated 6in4** on everyday WAN downloads (measured across our fleet via 25 MiB `dl.google.com` transfers: `668 Mbps` IPv4 vs. `114 Mbps` IPv6 on the workstation, and `607 Mbps` vs. `163 Mbps` on the server). Letting Linux default to RFC 6724's global IPv6 preference meant every `nix` fetch, container pull, and browser download voluntarily took the slower 6in4 detour—while we still wanted **all local `.home.arpa` LAN traffic to stay IPv6-first** and IPv6-only hosts to remain reachable.

Four small network hacks solved every remaining annoyance:

1. **Split LAN/WAN address selection in `/etc/gai.conf` (RFC 10076 + RFC 6724):** Instead of disabling IPv6, we pin our local IPv6 prefixes *above* IPv4 (`::ffff:0:0/96` at `100`) and drop global public IPv6 (`::/0`) below it (`40`). In NixOS (`environment.etc."gai.conf".text`):

<pre><code>precedence ::1/128              120
precedence fdc4:4ce2:f2f0::/48  115
precedence 2001:470:b:68e::/64  110
precedence ::ffff:0:0/96        100
precedence ::/0                  40
precedence 2002::/16              5
precedence 2001::/32              5
precedence fc00::/7               3</code></pre>

   Now `ssh bufflehead.home.arpa` and internal services (`2001:470:b:68e::/64` &rarr; `110`) stay **IPv6-first**, dual-stack WAN downloads automatically pick **full-speed native IPv4** (`100 > 40`), and IPv6-only destinations (or explicit `curl -6` / `ssh -6`) still route seamlessly over HE.net.

2. **Idempotent 5-minute ASUS router rule enforcer (`asus-ipv6-rules.timer`):** Stock ASUSWRT wipes custom `ip6tables` rules and resets `dnsmasq` `ra-param` whenever the router reboots or reloads its firewall. A 5-minute systemd timer on our Linux server SSHes into `192.168.12.1` and idempotently re-asserts four fixes:
   - Bidirectional `TCPMSS --set-mss 1400` clamping on `v6tun0`
   - Explicit `FORWARD` `ACCEPT` for `icmpv6 --icmpv6-type packet-too-big` so Path MTU Discovery actually traverses the stateful IPv6 firewall
   - Fast-`REJECT` (`icmp6-addr-unreachable`) for broken HE.net routes like FlakeHub (`2606:c220:6000::1`), backed up by an AdGuard Home DNS rule (`||edge.cache.flakehub.com^$dnstype=AAAA`)
   - Patching `/etc/dnsmasq.conf` so Router Advertisements advertise **`ra-param=br0,mtu:1460,10,600`** directly to LAN clients (and stripping legacy CenturyLink `205.171.*` DNS entries from `/tmp/resolv.dnsmasq`)

<pre><code>ip6tables -t mangle -C FORWARD -o v6tun0 -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --set-mss 1400 2&gt;/dev/null || \
  ip6tables -t mangle -I FORWARD 1 -o v6tun0 -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --set-mss 1400
ip6tables -t mangle -C FORWARD -i v6tun0 -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --set-mss 1400 2&gt;/dev/null || \
  ip6tables -t mangle -I FORWARD 1 -i v6tun0 -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --set-mss 1400
ip6tables -C FORWARD -p icmpv6 --icmpv6-type packet-too-big -j ACCEPT 2&gt;/dev/null || \
  ip6tables -I FORWARD 1 -p icmpv6 --icmpv6-type packet-too-big -j ACCEPT
ip6tables -C FORWARD -d 2606:c220:6000::1 -j REJECT --reject-with icmp6-addr-unreachable 2&gt;/dev/null || \
  ip6tables -I FORWARD 1 -d 2606:c220:6000::1 -j REJECT --reject-with icmp6-addr-unreachable</code></pre>

3. **Linux `br_netfilter` trap on bridged workstations:** If a Linux desktop bridges Ethernet (`br0`) to a downstream host (like a Raspberry Pi) *and* runs Docker or `libvirt`, the kernel automatically loads `br_netfilter`—which routes Layer-2 bridged IPv6 frames through the host's `ip6tables` and silently drops SLAAC/IPv6 for the bridged device. Setting `boot.kernel.sysctl."net.bridge.bridge-nf-call-ip6tables" = 0;` fixes it permanently.

4. **Measure with a real payload:** Our homenet speed dashboard initially tested with 3 MB Cloudflare downloads, which hit HTTP `429` shaping and TCP slow-start overhead (falsely reporting `116 Mbps` on a `668 Mbps` fiber link). Switching to 25 MiB HTTP Range transfers against `dl.google.com` measuring pure transfer time (`time_total - time_starttransfer`) finally exposed the true IPv4 vs. 6in4 gap and confirmed how much snappier `gai.conf` WAN-IPv4 preference makes day-to-day work.

### Update (Dec 26): TCP BBR &amp; Smart IPv6-First Auto-Failover

One more real-world snag pushed this from "hand-tuned tunnel" to a genuinely self-healing dual-stack setup.

During a NixOS rebuild, `nix` pulled packages from a transatlantic binary cache in Finland (`cache.thalheim.io` at `2a01:4f9:4b:4084::1`). Over HE.net's 6in4 tunnel, packet reordering on that ~200 ms path caused Linux's default loss-based **TCP CUBIC** congestion control to collapse its window and crawl at **~440 KB/s (~3.5 Mbps)**—burning minutes on a single package while native IPv4 (`135.181.61.171`) ran at full speed.

Turning off IPv6 wasn't the answer—we *want* IPv6 used everywhere it works well—so we fixed both the transport layer and the failover layer:

1. **Enable TCP BBR + tunnel-tolerant reordering on Linux hosts:** Software-encapsulated 6in4 tunnels occasionally reorder packets across hops, which makes CUBIC panic and halve its throughput. Switching `zits` and `bufflehead` to **BBR + `fq`**, enabling **TCP MTU probing**, and raising **`tcp_reordering`** nearly **quadrupled** HE.net 6in4 single-stream throughput—and tightened Nix download stall timeouts so builds never hang for minutes:

<pre><code>boot.kernelModules = [ "tcp_bbr" ];
boot.kernel.sysctl = {
  "net.core.default_qdisc" = "fq";
  "net.ipv4.tcp_congestion_control" = "bbr";
  "net.ipv4.tcp_mtu_probing" = 1;
  "net.ipv4.tcp_reordering" = 12;
};

# NixOS nix.settings — fail fast instead of stalling on bad mirrors
nix.settings = {
  connect-timeout = 5;
  stalled-download-timeout = 30;
  download-attempts = 3;
};</code></pre>

<table style="width: 100%; border-collapse: collapse; margin: 1.2em 0;">
  <thead>
    <tr style="border-bottom: 2px solid #ccc; text-align: left;">
      <th style="padding: 8px;">Path (<code>bufflehead</code> &rarr; <code>dl.google.com</code>, 8 MiB Range)</th>
      <th style="padding: 8px;">Before (CUBIC)</th>
      <th style="padding: 8px;">After (BBR + <code>fq</code>)</th>
      <th style="padding: 8px;">Impact</th>
    </tr>
  </thead>
  <tbody>
    <tr style="border-bottom: 1px solid #eee;">
      <td style="padding: 8px;"><strong>HE.net 6in4 IPv6 (<code>v6tun0</code>)</strong></td>
      <td style="padding: 8px;">83.2 Mbps</td>
      <td style="padding: 8px;"><strong>316.2 Mbps</strong></td>
      <td style="padding: 8px;"><strong>3.8&times; faster</strong> over the exact same tunnel</td>
    </tr>
    <tr style="border-bottom: 1px solid #eee;">
      <td style="padding: 8px;"><strong>Native AT&amp;T IPv4</strong></td>
      <td style="padding: 8px;">617.7 Mbps</td>
      <td style="padding: 8px;"><strong>760.6 Mbps</strong></td>
      <td style="padding: 8px;">+23% cleaner pacing under <code>fq</code></td>
    </tr>
  </tbody>
</table>

2. **Dedicated `IPV6_FAST_REJECT` chain + self-healing `ipv6-watchdog`:** Instead of hand-editing router firewall rules every time some distant CDN has a broken HE.net route, we moved our fast-rejects into a dedicated **`IPV6_FAST_REJECT`** chain jumped at `FORWARD` rule #1 on the ZenWiFi BT10 (`192.168.12.1`) and wired up a 30-minute Python watchdog (`ipv6-watchdog.timer`) on `bufflehead`:
   - **Probes 13 dual-stack Nix, OS, and AI mirrors** (`cache.nixos.org`, `cache.flakehub.com`, `edge.cache.flakehub.com`, `cache.numtide.com`, `cache.thalheim.io`, `nix-community.cachix.org`, `dl.google.com`, `archive.ubuntu.com`, `security.ubuntu.com`, `cdn.openbsd.org`, `github.com`, `objects.githubusercontent.com`, `huggingface.co`).
   - **Strictly protects IPv6-only hosts:** Never quarantines an endpoint unless a healthy IPv4 path is verified.
   - **2-strike hysteresis &amp; 24-hour auto-heal:** If a dual-stack mirror fails IPv6 connect or drops below **15 Mbps and &ge; 4&times; slower than IPv4** on two consecutive 4&ndash;8 MiB probes, the watchdog inserts only that specific `/128` into `IPV6_FAST_REJECT` with `--reject-with icmp6-addr-unreachable`. Clients fail over to IPv4 via Happy Eyeballs in **under 1 ms** (`cache.thalheim.io` in `0.195s`, `edge.cache.flakehub.com` in `0.051s`) while every healthy IPv6 mirror (`cache.nixos.org` at `15.9 ms` RTT, `dl.google.com` at `316 Mbps`, and all `.home.arpa` LAN services) keeps using IPv6 untouched. After 24 hours, quarantined `/128`s automatically unquarantine and re-probe so transient peering bugs heal themselves.
   - **Atomic sync &amp; quick CLI:** The router chain is only touched when the desired `/128` set actually changes (preserving live packet/byte counters), and four tiny shell helpers (`v6-check`, `v6-reject`, `v6-allow`, `v6-status`) plus a live status table on our homenet dashboard let us inspect or override any route in seconds.

### Wait&mdash;Why Bother With IPv6 at All?

Fair question. Honestly, half the reason I went through all of this is simply because I'm a nerd—but there are real, practical upsides that make IPv6 worth having even if you aren't just doing it for sport:

- **No more NAT gymnastics:** Every machine on your LAN gets its own real, globally routable address (still safely behind your router's default-`DROP` stateful IPv6 firewall). If you self-host or run a homenet, you don't have to fight over a single public IPv4 or juggle port-forwarding rules for port `443`.
- **Direct peer-to-peer (VPNs, gaming, homenet):** WireGuard, Tailscale, multiplayer games, and host-to-host transfers can connect directly without NAT hole-punching, UPnP, or bouncing through third-party relay servers.
- **No CGNAT &amp; cleaner IP reputation:** As IPv4 addresses dry up, more ISPs shove customers behind shared Carrier-Grade NAT—where one noisy neighbor gets your IP rate-limited or buried in CAPTCHAs. With your own routed `/64` (or `/48`), your traffic isn't sharing an IPv4 identity with anyone else.
- **Reach IPv6-only hosts &amp; modern peering:** Roughly half of US internet traffic is already IPv6, and major networks (Cloudflare, Google, YouTube, Apple, AWS) prioritize IPv6 peering—plus you can actually reach IPv6-only servers and VPSs directly.
- **Future-proofing your own stack:** Running dual-stack at home forces your firewall rules, DNS, NixOS configs, and apps to actually work on the modern internet instead of pretending it's still 1999.

It is still absurd that fiber customers in a major tech hub have to tunnel IPv6 over IPv4 in 2026—but until AT&T finally ships native dual-stack, **C6500XK Transparent Bridge (Untagged) + ASUS VLAN 201 + HE.net 6in4** is fast enough and free... this all just means AT&T needs to get IPv6 native working soon! Please?

<div style="text-align: center; margin: 1.5em 0;">
  <img class="zoomable" src="/static/imgs/why-ipv6-jimny.jpg" alt="Ink cartoon of a smiling unsealed envelope with a white letter peeking out driving a modern 4th-generation Suzuki JB74 Jimny labeled IPv6 down a wide-open Pacific Northwest road past an IPv6 /64 NO NAT sign toward Mount Rainier while commuter cars sit jammed in a cramped NAT / CGNAT tunnel" style="max-width: 680px; width: 100%; height: auto; border-radius: 8px; border: 1px solid var(--border-color); cursor: zoom-in;" loading="lazy" decoding="async">
  <p style="font-size: 0.85em; color: var(--text-muted); margin-top: 6px;"><em>Why bother? So your traffic finally graduates from a tunneled 90s JA11 to a native modern JB74 Jimny—unwrapped and cruising on its own wide-open <code>/64</code>.</em></p>
</div>
