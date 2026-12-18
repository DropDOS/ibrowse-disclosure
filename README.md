# IBrowse Buffer Overflow in Delta Force 2

A stack buffer overflow in NovaLogic's IBrowse embedded browser component, present in Delta Force 2 (released 2000). This writeup documents the vulnerability, how it works, and why we think it's worth talking about even though only a small number of people still play the game.

## Who we are

We're independent security researchers who spend our time reverse engineering old software. This wasn't a targeted hunt - we stumbled into this while building tools to analyze legacy game binaries. We're not trying to scare anyone or make a name off a 26-year-old game. We just think the findings are interesting and worth documenting honestly.

## What we found

Delta Force 2 ships with an embedded web browser called IBrowse (User-Agent: `NovaLogic IBrowse 2.0`). When you click "Internet" in the main menu, IBrowse makes an HTTP request to a lobby server and renders the response. The lobby page carries authentication tokens in the HTML `<TITLE>` element - a design choice that's unusual but functional.

The problem is in how IBrowse hands that title data back to the game. The function `ibrowse_GetTitle()` copies the entire contents of the `<TITLE>` element into a caller-provided buffer with **no size parameter**. The game's NK token handler allocates a fixed-size buffer on the stack and calls this function, trusting that the title will be short. It isn't, if someone crafts the page.

An attacker who controls the HTTP response (or can modify it in transit) can put a long payload in the title, overflow the stack buffer, overwrite the return address, and redirect execution to attacker-controlled code. We confirmed this end-to-end: the exploit spawns an arbitrary process on the target machine with no user interaction beyond opening the Internet screen.

**Proof of concept** - calc.exe spawning on a target machine through the overflow, triggered by simply loading the lobby page.

[![Proof of concept video](https://img.youtube.com/vi/6pLLH7XQ_F8/maxresdefault.jpg)](https://youtu.be/6pLLH7XQ_F8)

A local copy is also included in this repo: [poc.mov](poc.mov)

## How it works, briefly

We're deliberately keeping this high-level. The goal is to explain the class of bug, not provide a recipe.

1. **The game requests a lobby page over plain HTTP/1.0** - no TLS, no certificate validation, no integrity checks on the response.

2. **IBrowse parses the HTML and extracts the title.** The title contains game tokens (NK and CK values) used for authentication. This is the game's normal behavior.

3. **The title contents are copied into a fixed-size stack buffer** inside the NK token handler. The handler allocates roughly 2.3KB on the stack. The copy has no bounds check.

4. **A crafted title overwrites the return address** at a known offset. The game binary has no ASLR, no DEP, and no stack canaries - standard for software from 2000.

5. **A return-oriented gadget redirects execution to shellcode** placed immediately after the return address on the stack. The shellcode runs with the full privileges of the game process.

No clicks, no dialogs, no warnings. The player opens the Internet screen, the page loads, and code runs.

## Attack scenarios

The vulnerability can be triggered without compromising the lobby server itself. Because the game uses plain HTTP with no verification, an attacker only needs to control what the game sees when it makes the request.

**DNS spoofing.** The game resolves the lobby hostname through normal DNS. A forged DNS response pointing the hostname to an attacker-controlled IP is enough. The attacker runs a server that responds with the crafted page, and every client that resolves the poisoned name gets hit. This can happen at the router level, through local DNS cache poisoning, or via a compromised upstream resolver. The game has no way to tell the difference between the real server and the fake one because there is no TLS or certificate validation.

**ARP spoofing on a local network.** On a shared network (LAN party, internet cafe, dorm, shared WiFi), an attacker can ARP spoof the gateway or the lobby server's IP and intercept the HTTP request in transit. They either serve their own response or modify the legitimate one on the way back.

**Rogue WiFi / evil twin.** Set up an access point with DHCP that points DNS at the attacker's machine. Any player who connects and opens the Internet screen in the game triggers the exploit automatically.

**Modified Startup.htm via trojanized mods.** The game loads a local file (Startup.htm) on launch that tells IBrowse which lobby to connect to. A tampered mod, map pack, or skin download could change this redirect to point at a malicious server. There are no integrity checks on the file.

In all of these cases the player does nothing unusual. They open the game, go to the Internet screen, and the exploit fires on page load. No extra clicks, no prompts, no warnings.

## Why this matters

"It's a 26-year-old game that a few people play." Fair. Here's why we think it's still worth writing up.

**The game is still played.** Small communities keep DF2 and other NovaLogic titles alive through private servers. These are real people on real machines, often running the game without any additional security hardening because it's "just an old game." The game runs with whatever privileges the user has - on many of these setups, that's admin.

**The attack surface is the network, not the server.** You don't need to compromise the lobby server. You need to be on the same network as the player and intercept one HTTP request. Anyone at a LAN event, on shared WiFi, or on the same home network can trigger this. The player doesn't need to click anything - just opening the Internet screen is enough.

**It's a pattern, not an isolated bug.** IBrowse was NovaLogic's standard embedded browser. It shipped in multiple titles across the Delta Force and Joint Operations series. We haven't tested other games, but the architecture (HTTP lobby, tokens in page metadata, unbounded title extraction) is likely shared. If the same IBrowse component is used in games with larger active playerbases, the impact scales.

**Old games get a pass they shouldn't.** There's a general assumption that legacy games aren't worth securing because they're "not important." But they run as native executables with no sandboxing on machines that people also use for banking, email, and work. A compromised game process is a compromised machine. The age of the software doesn't change that.

**It's a teaching example.** The vulnerability is clean and self-contained: an unbounded copy from an attacker-controlled source into a fixed stack buffer, in a protocol with no transport security, in a binary with no modern mitigations. It's a textbook case of how protocol-level design decisions (putting data in HTML metadata, using plain HTTP) can create exploitation opportunities that wouldn't exist with basic precautions.

## What makes exploitation straightforward

- **No ASLR**: The game and its DLLs load at fixed addresses every time.
- **No DEP**: The stack is executable.
- **No stack canaries**: There's nothing between the buffer and the return address.
- **No TLS**: The HTTP response can be intercepted or forged by anyone on the network path.
- **Stable DLL bases**: Several loaded DLLs provide reliable gadget addresses with no null bytes.
- **Predictable stack layout**: The buffer offset to the return address is constant.

These aren't unusual for a 2000-era Windows application. That's part of the point - a lot of old software still running today has the same profile.

## What can be done

**For players:**
- Run the game in a virtual machine or sandbox. Don't run it on a machine you use for anything sensitive.
- Avoid playing on untrusted networks (public WiFi, large LAN events with unknown participants).
- Use a VPN or firewall rules to restrict the game's network access to known-good servers.

**For server operators:**
- There's no patch from NovaLogic (the studio closed in 2016). Community patches would need to hook or replace the IBrowse title extraction to add bounds checking.
- Restricting the lobby to HTTPS with a trusted certificate would prevent MITM, but IBrowse almost certainly doesn't support TLS.

**For the community broadly:**
- If you maintain community patches or launchers for NovaLogic games, consider adding a proxy layer that validates lobby responses before they reach IBrowse, or replacing IBrowse entirely with a modern embedded browser.

## Disclosure

NovaLogic closed in 2016 and was acquired by THQ Nordic (now Embracer Group). There is no active maintainer outside of a few dedicated unpaid, passionate developers, for Delta Force 2, no bug bounty, and no security contact. The game has been effectively abandonware for years.

We're publishing this because we believe the small but awesome community that still plays deserves to know what they're running. We have not released working exploit code and don't plan to. The technical details here are enough for someone with RE skills to reproduce the finding, but that's true of any honest vulnerability writeup.

## Timeline

- **2026-12**: Vulnerability discovered during reverse engineering of IBrowse.dll
- **2026-12**: Confirmed end-to-end exploitation in isolated lab environment
- **2026-12**: This writeup published (private, limited distribution)

## Credit

Found and documented by independent researchers as part of ongoing binary security research.

---

*This document is intended for security education and community awareness. If you have questions or maintain a community patch for NovaLogic games, feel free to reach out.*
