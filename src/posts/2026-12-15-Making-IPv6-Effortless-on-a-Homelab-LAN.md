---
title: 'Making IPv6 Effortless on a Homenet LAN'
layout: post
---

Getting a routable `/64` of IPv6 into the house (covered in [my previous post on HE.net + AT&amp;T Fiber](/posts/2026-12-11-IPv6-on-Quantum-Fiber-in-Seattle-with-HE-net-and-ASUS.html)) is only half the battle.

The reason most home-network folks still type `192.168.12.122` into their terminal every day isn't because IPv6 is broken — it's because **nobody wants to memorize `2001:470:b:68e:315:7418:f977:1085`**.

<div style="text-align: center; margin: 1.5em 0;">
  <img class="zoomable" src="/static/imgs/thurber-ipv6-hero.jpg" alt="Thurber-style ink cartoon of a bewildered home-network tinkerer staring at tangled IPv6 squiggles while a calm heron watches" style="max-width: 680px; width: 100%; height: auto; border-radius: 8px; border: 1px solid var(--border-color); cursor: zoom-in;" loading="lazy" decoding="async">
  <p style="font-size: 0.85em; color: var(--text-muted); margin-top: 6px;"><em>SLAAC gives every box a 64-bit random suffix; the heron does not see what the fuss is about.</em></p>
</div>

Once you apply four small conventions, IPv6 on a LAN stops feeling like a hex-typing punishment and actually becomes *nicer* than IPv4. Here is the exact playbook we use across our NixOS + OpenBSD homenet.

## Mirror the Last IPv4 Octet

By default, SLAAC hands every Linux and BSD box a random 64-bit interface ID (and rotates temporary privacy addresses on top of it). That's great for laptops on coffee-shop Wi-Fi, and terrible for servers you SSH into.

The fix: keep SLAAC for default routing, and pin one **human-readable static address** per host that mirrors its last IPv4 octet:

<table>
  <thead>
    <tr>
      <th>Host</th>
      <th>Role</th>
      <th>IPv4</th>
      <th>Static IPv6</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>osprey</code></td>
      <td>OpenBSD DNS &amp; AdGuard Home</td>
      <td><code>192.168.12.80</code></td>
      <td><code>2001:470:b:68e::80</code></td>
    </tr>
    <tr>
      <td><code>junco</code></td>
      <td>NixOS Workstation</td>
      <td><code>192.168.12.58</code></td>
      <td><code>2001:470:b:68e::58</code></td>
    </tr>
    <tr>
      <td><code>heron</code></td>
      <td>NUC8 Services (Immich, Jellyfin, Dash)</td>
      <td><code>192.168.12.122</code></td>
      <td><code>2001:470:b:68e::122</code></td>
    </tr>
    <tr>
      <td><code>kingfisher</code></td>
      <td>Raspberry Pi 4B Mini TV</td>
      <td><code>192.168.12.138</code></td>
      <td><code>2001:470:b:68e::138</code></td>
    </tr>
    <tr>
      <td><code>merganser</code></td>
      <td>Raspberry Pi OTA Broadcast Tuner</td>
      <td><code>192.168.12.92</code></td>
      <td><code>2001:470:b:68e::92</code></td>
    </tr>
    <tr>
      <td><code>flicker</code></td>
      <td>OrangePi Zero2 TV Bridge</td>
      <td><code>192.168.12.72</code></td>
      <td><code>2001:470:b:68e::72</code></td>
    </tr>
  </tbody>
</table>

*(Yes, `::122` is technically hex `0x122`, not decimal `122` — and it doesn't matter at all as long as every host is unique inside your `/64`. Visual parity with your existing IPv4 mental map beats mathematical purity every time.)*

On **NixOS** (static interface):

<pre><code>networking.interfaces.eno1.ipv6.addresses = [
  { address = "2001:470:b:68e::122"; prefixLength = 64; }
];</code></pre>

On **NetworkManager** (e.g., a Wi-Fi-connected SBC like `flicker`):

<pre><code>nmcli con mod "YourSSID" +ipv6.addresses "2001:470:b:68e::72/64"
nmcli con up "YourSSID"</code></pre>

## Go DNS-First with `.home.arpa` + `AAAA`

The real secret to making IPv6 effortless is **never typing IP addresses at all**.

Use the RFC 8375 reserved residential domain (`.home.arpa`) on your local authoritative resolver (we run **Unbound** on `osprey` as primary and a mirrored Unbound instance on `heron` for failover) and publish matching `A` and `AAAA` records for every host and reverse-proxied web service:

<pre><code>local-data: "osprey.home.arpa. IN A 192.168.12.80"
local-data: "osprey.home.arpa. IN AAAA 2001:470:b:68e::80"
local-data: "heron.home.arpa. IN A 192.168.12.122"
local-data: "heron.home.arpa. IN AAAA 2001:470:b:68e::122"
local-data: "dash.home.arpa. IN AAAA 2001:470:b:68e::122"
local-data: "flicker.home.arpa. IN AAAA 2001:470:b:68e::72"</code></pre>

Because modern Linux, macOS, Windows, and browsers follow **RFC 6724** (Happy Eyeballs / IPv6 preference), the moment an `AAAA` record exists, `ssh heron.home.arpa`, `curl https://dash.home.arpa`, and `nixos-rebuild --target-host user@heron.home.arpa` **automatically speak IPv6** — with zero flags and zero hex to remember.

**Rule of thumb:** Don't add an `AAAA` record for a host until its static `::X/64` address is actually pinned and pingable. Otherwise clients will try IPv6 first and stall waiting for the fallback timeout.

## Dual-Stack Gotchas We Actually Hit

A few real-world snags that bite almost everyone the first week they turn on IPv6 on a homenet LAN:

- **AdGuard Home per-client rules need BOTH IPv4 and IPv6:** If you create a custom client rule (for example, giving your workstation its own upstream DNS while keeping ad-blocking), and you only list `192.168.12.58`, half your queries will arrive from `2001:470:b:68e::58` and silently bypass your rule. Always add both addresses to the client entry.
- **Bracket syntax for raw URLs:** Whenever you *do* hit a raw IPv6 address with a port, wrap it in square brackets: `http://[2001:470:b:68e::72]:61208/api/4/quicklook` (and in `curl`, pass `-g` or quote the URL so your shell doesn't treat `[...]` as a glob).
- **Quick CLI muscle memory:** `ping -6`, `ssh -6`, and `curl -6` force IPv6 when you want to verify a path isn't quietly falling back to IPv4. `ip -6 neigh` is your new `arp -a`.
- **Keep primary and failover DNS in lockstep:** If `osprey` has an `AAAA` record and `heron` doesn't (or vice versa), clients will randomly flip between IPv6 and IPv4 depending on which server answered. Keep both zone lists identical.

## The Payoff

<div style="text-align: center; margin: 1.5em 0;">
  <img class="zoomable" src="/static/imgs/thurber-pnw-birds.jpg" alt="Thurber-style ink cartoon of four Pacific Northwest birds perched neatly on a single wire" style="max-width: 680px; width: 100%; height: auto; border-radius: 8px; border: 1px solid var(--border-color); cursor: zoom-in;" loading="lazy" decoding="async">
  <p style="font-size: 0.85em; color: var(--text-muted); margin-top: 6px;"><em>The flock in order: heron, junco, kingfisher, and osprey — all speaking IPv6 on the same wire.</em></p>
</div>

Once every server has `::last-octet` pinned and an `AAAA` record in `.home.arpa`:

- You stop typing IP addresses altogether — `ssh root@flicker.home.arpa` and `https://dash.home.arpa` just work over IPv6.
- Every node has a clean, globally routable address without NAT gymnastics.
- When you *do* glance at a firewall log or `ss -tunap` output, `2001:470:b:68e::72` is just as immediately readable as `192.168.12.72`.

IPv6 doesn't have to feel foreign. Give your hosts human-readable suffixes, put `.home.arpa` DNS in front of everything, and let RFC 6724 do the rest.

---

Times are changing, the times are changing, [Brian Wilson once was heard to have said to his overbearing father](https://www.youtube.com/watch?v=fexAfLbcwGM), and they are changing every day, each and every way. What can I say—[maybe I will see you by the bay](https://www.youtube.com/watch?v=dsGi9DaiqHo). I can't help it. The computer makes alive what was once dead in the fact that a *New Yorker* writer could have drawn these if he were alive today. [James Thurber](https://en.wikipedia.org/wiki/James_Thurber) was his name (more at the [Thurber House](https://www.thurberhouse.org/)). Rest in Power they say, or so I hear them say. Remember to check for mistakes, for this is all SI nowadays. I spy SI and I spy it in the sky moving in airwaves. Just use your best thinking cap.
