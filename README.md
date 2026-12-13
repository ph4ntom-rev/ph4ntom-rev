<h1 align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&weight=700&size=30&duration=3000&pause=1000&color=00FF41&center=true&vCenter=true&width=620&lines=ph4ntom;linux+kernel+%26+native+reverse+engineering;android+malware+dissection+%26+threat+intel" alt="Typing SVG" />
</h1>

<p align="center">
  <a href="https://github.com/pkshih/rtw/commits/rtw-next/?author=ph4ntom-rev&since=2026-11-01"><img src="https://img.shields.io/badge/Linux_Kernel-wifi:_rtw89_(7_Patches)-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux Kernel"/></a>
  <a href="https://github.com/ph4ntom-rev/ph4ntom-ida-bridge"><img src="https://img.shields.io/badge/IDA_Pro_9.5-CTree_%26_Microcode-blueviolet?style=for-the-badge" alt="IDA Pro 9.5"/></a>
  <a href="https://bazaar.abuse.ch/user/49805/"><img src="https://img.shields.io/badge/MalwareBazaar-First--Seen_FUD-critical?style=for-the-badge&logo=shield&logoColor=white" alt="MalwareBazaar"/></a>
  <a href="https://threatfox.abuse.ch/user/53753/"><img src="https://img.shields.io/badge/ThreatFox-Verified_C2_IOCs-00C853?style=for-the-badge" alt="ThreatFox"/></a>
</p>

<p align="center">
  🌐 <a href="https://ph4ntom-rev.uz/"><strong>ph4ntom-rev.uz</strong></a> &nbsp;·&nbsp;
  📫 <a href="mailto:owner@ph4ntom-rev.uz"><strong>owner@ph4ntom-rev.uz</strong></a> &nbsp;·&nbsp;
  🐧 <a href="https://lore.kernel.org/linux-wireless/?q=owner%40ph4ntom-rev.uz"><strong>LKML (<code>linux-wireless</code>)</strong></a> &nbsp;·&nbsp;
  🧬 <a href="https://bazaar.abuse.ch/user/49805/"><strong>MalwareBazaar</strong></a> &nbsp;·&nbsp;
  🦊 <a href="https://threatfox.abuse.ch/user/53753/"><strong>ThreatFox</strong></a> &nbsp;·&nbsp;
  🔗 <a href="https://urlhaus.abuse.ch/browse/reporter/ph4ntom_rev/"><strong>URLhaus</strong></a>
</p>

---

### 🔬 Overview

```text
> whoami
ph4ntom — reverse engineer & low-level systems developer specializing in
native binary dissection (x86_64 / ARM64 / DEX), Linux kernel 802.11 wireless
internals, and static multi-stage mobile malware intelligence & upstream disruption.

> cat /etc/motd
"The binary never lies. The decompiler sometimes does."
```

### ⚡ Upstream Contributions, Tooling & Threat Intelligence

| Project / Feed | Technical Scope & Highlights | Status |
|:---------------|:-----------------------------|:------:|
| **[Linux Kernel — `wifi: rtw89`](https://github.com/pkshih/rtw/commits/rtw-next/?author=ph4ntom-rev&since=2026-11-01)** | **`7` upstream patches merged into `rtw-next` & `wireless-next`** ([`0202cb50fe9f`](https://github.com/pkshih/rtw/commit/0202cb50fe9fba862bd1cbc8079b56c9b29a2c4f)..[`92608bb5f14f`](https://github.com/pkshih/rtw/commit/92608bb5f14f4c6f18c987055c5dfd51771ea51d) + [`f754e82fe7ba`](https://github.com/pkshih/rtw/commit/f754e82fe7ba513a7bbdc8b32d565c68007ca2e9), [`3726cfb25e29`](https://github.com/pkshih/rtw/commit/3726cfb25e29da05f64b1a3a8e41315017822645), `Cc: stable@vger.kernel.org`) — fixes `NULL vif` kernel dereference in `rtw89_ops_tx()`, signed `radiotap` rate handling, non-`chanctx` channel restoration, control-frame `seq_ctrl` reads, and `ASSIGN_SEQ` / `NO_ACK` / retry semantics & PCI TX status reporting on raw 802.11 injection | ✅ **[Merged (`rtw-next`)](https://github.com/pkshih/rtw/commits/rtw-next/?author=ph4ntom-rev&since=2026-11-01)** |
| **[ph4ntom IDA Bridge](https://github.com/ph4ntom-rev/ph4ntom-ida-bridge)** | Autonomous MCP, REST, CLI & headless (`idalib`/`idat`) reverse-engineering control plane for IDA Pro 9.0–9.5 (`Hex-Rays CTree` & `Microcode IR`, non-blocking live debugger, ARM64/x64 struct & vtable reconstruction) — **`138` MCP tools, `150` REST endpoints** | 🚀 **[v7.0.0](https://github.com/ph4ntom-rev/ph4ntom-ida-bridge/releases/tag/v7.0.0)** |
| **[ph4ntom Vitrum](https://github.com/ph4ntom-rev/ph4ntom-vitrum)** | Closed-access *in-vitro* static malware dissection, deterministic anti-hallucination verification, and proactive cyber threat intelligence (CTI) & upstream disruption platform (`Vetted CERT/CSIRT & Researcher Access Only`) | 🛡️ **[v1.0.2](https://github.com/ph4ntom-rev/ph4ntom-vitrum)** |
| **[Public Threat Intelligence (`@ph4ntom_rev`)](https://community.abuse.ch/u/ph4ntom_rev)** | World First-Seen FUD payloads & unpacked multi-stage cores ([MalwareBazaar](https://bazaar.abuse.ch/user/49805/)), verified multi-platform C2 & delivery IOCs across Windows, macOS, Linux & Android ([ThreatFox](https://threatfox.abuse.ch/user/53753/)), live payload-delivery tracking ([URLhaus](https://urlhaus.abuse.ch/browse/reporter/ph4ntom_rev/)), and continuous registrar/hoster/CERT upstream infrastructure disruption (strict pre-publication Anti-FP validation) | 🎯 **[Live Feed](https://community.abuse.ch/u/ph4ntom_rev)** |
| **[rtw89 Monitor Injection](https://github.com/ph4ntom-rev/rtw89-monitor-injection)** | Multi-kernel backport (`v6.1`–`v7.4-rc1`) & RTL8852AE `tracefs`/kprobe hardware validation suite for Realtek `rtw89` monitor mode and raw 802.11 injection | 📦 **[Reference Tree](https://github.com/ph4ntom-rev/rtw89-monitor-injection)** |

### 🧬 Research Focus

- **Multi-Stage Mobile & Native Malware Dissection:** Strictly static *in-vitro* reconstruction of tampered mobile/archive containers, multi-layer AEAD crypters, OLLVM Mixed Boolean-Arithmetic (MBA) native `.so` implants, virtualized dispatchers, and covert C2/HVNC protocols.
- **Kernel & Firmware Internals:** Linux `mac80211` / `cfg80211` wireless driver internals, Realtek `802.11ax/be` TX/RX descriptors, and static firmware reversing in IDA Pro 9.5.

### 📫 Contact & Research Collaboration

For Threat Intelligence indicator exchange (`TLP:CLEAR` / `TLP:AMBER`), vetted platform inquiries, coordinated vulnerability disclosure (CVD), or Linux kernel patch review:
- **Email:** [`owner@ph4ntom-rev.uz`](mailto:owner@ph4ntom-rev.uz)

---

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=ph4ntom-rev&style=for-the-badge&color=00ff41&label=PROFILE+VIEWS" alt="Profile Views"/>
</p>
