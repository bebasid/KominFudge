<div align="center">

#### BEBASID Menu
| [BEBAS🕊️ID](https://github.com/bebasid/bebasid/blob/main/README.en.md) | [BEBAS🕊️DNS](https://github.com/bebasid/bebasdns/blob/main/README.en.md) | [BEBAS🕊️IT](https://github.com/bebasid/bebasit/blob/master/README.en.md) | **K🕊️minFudge** |
|-|-|-|-|

#### Bahasa / Language
| <img src="https://em-content.zobj.net/thumbs/120/twitter/351/flag-indonesia_1f1ee-1f1e9.png" width="16"/> [Indonesia](README.md) | <img src="https://github.com/twitter/twemoji/blob/master/assets/svg/1f1fa-1f1f8.svg" width="16"/> **English** |
|-|-|

<p align="center">
    <img src="https://github.com/bebasid/KominFudge/blob/reorganize/assets/icon/logo-black.svg#gh-light-mode-only" alt="BEBASID LOGO" width="500">
    <img src="https://github.com/bebasid/KominFudge/blob/reorganize/assets/icon/logo.svg#gh-dark-mode-only" alt="BEBASID LOGO" width="500">
    <br>
    "Refuse to be blocked, Agree to blocking.
    <br>
    Because Kominfo blocking recklessly, let's <i>unblock!</i>"
    <br></br>
    <b>
        KominFudge: Panduan (Pemula)
    </b>
</p>

</div>

<div align="center"><p>

<a href="#">
<!--
<img src="https://hits.seeyoufarm.com/api/count/incr/badge.svg?url=https%3A%2F%2Fgithub.com%2Fbebasid%2FKominFudge&count_bg=%23222222&title_bg=%23222222&icon=myspace.svg&icon_color=%23FFFFFF&title=WATCHERS+%5BTODAY+%2F+TOTAL%5D&edge_flat=true"/>
</a>
<br>
//-->

<a href="LICENSE">
    <img alt="Static Badge" src="https://img.shields.io/badge/CC--BY--SA--4.0-white?style=for-the-badge&logo=andela&logoColor=white&label=License&labelColor=222">
</a>

<img alt="Static Badge" src="https://img.shields.io/badge/2022-white?style=for-the-badge&logo=fireship&logoColor=white&label=Released&labelColor=222">

### Social <br>

<a href="https://discord.gg/bebasid-630415907021389825">
    <img alt="Discord" src="https://img.shields.io/discord/630415907021389825?style=for-the-badge&logo=discord&logoColor=white&label=Discord&labelColor=222&color=white">
</a>

<a href="https://t.me/bebasidbykini">
    <img alt="Static Badge" src="https://img.shields.io/badge/join-white?style=for-the-badge&logo=telegram&logoColor=white&label=Telegram&labelColor=222">
</a>

### Donate <br>

<a href="https://trakteer.id/bebasidbykini">
    <img alt="Static Badge" src="https://img.shields.io/badge/donate-white?style=for-the-badge&logo=buymeacoffee&logoColor=white&label=Trakteer&labelColor=222">
</a>

<a href="https://saweria.co/bebasid">
    <img alt="Static Badge" src="https://img.shields.io/badge/donate-white?style=for-the-badge&logo=iconjar&logoColor=white&label=Saweria&labelColor=222">
</a>
</p></div>
<p align="center"><sup><b>DISCLAIMER</b>: </br><em>Kominfudge is not responsible for any damages caused to your device, do with your own risk.</em></sup></p>

## About KominFudge

KominFudge is a documentation about internet censorship in Indonesia and how to bypass it, to be able to access the Internet freely.

This documentation comprises three documents:

- **Guide (beginner)**, which describes how to and software to bypass internet censorship in general, sorted from the easiest to the hardest, along with KominFudge recommendations.

- [**Power User (advanced)**](https://github.com/bebasid/KominFudge/blob/reorganize/Advanced-README.en.md), which describes how internet censorship is implemented in Indonesia in detail, and a  more sophisticated censorship bypass method.

- [**Findings**](https://github.com/bebasid/KominFudge/blob/reorganize/FINDINGS.md), which documented findingt discovered by us.

Please read from start to finish, or see the "Navigation" section to select the desired section to read.

> [!CAUTION]  
> Kominfudge is not responsible for any damages caused to your device; use this information at your own risk.

### Navigation

- [Top Choices](#top-choices)
- [Choosing less-STRICT ISP](#choosing-less-strict-isp)
  - [Effort level to unblock with DPI](#effort-level-to-unblock-with-dpi)
- [Choosing the right DNS](#choosing-the-right-dns)
  - [DNS Applications](#dns-applications)
  - [How to change DNS](#how-to-change-dns)
- [Applications to eliminate DPI](#applications-to-eliminate-dpi)
  - [Trick to bypass DPI without application](#trick-to-bypass-dpi-without-application)
  - [Trick to bypass DPI using router](#trick-to-bypass-dpi-using-router)
- [List of hosts file](#list-of-hosts-file)
  - [How to unblock using hosts file](#how-to-unblock-using-hosts-file)
- [Choosing secure VPN](#choosing-secure-vpn)
  - [VPN for Advanced Users](#vpn-for-advanced-users)
- [Tor Applications](#tor-applications)

This project would not exist without your [contributions](/kredit.en.md).  
*Oh, if you want to contribute, take a look [at this first](/CONTRIBUTING.en.md).*

## Top Choices[🔝](#navigation)

DNS: [1.1.1.1](https://1.1.1.1)  
<em>Most intuitive DNS resolver and easy to use.</em>

DPI: [PowerTunnel](https://github.com/krlvm/PowerTunnel)  
<em>Intuitive and Open Source.</em>

Filehost: [bebasid](https://bebasid.com)  
<em>Host file with a lot of content.</em>

VPN: [ProtonVPN](https://protonvpn.com)  
<em>Free and secure.</em>

## Choosing less-STRICT ISP[🔝](#navigation)
ISP is your Internet provider; this list will help you understand more about how Indonesian ISPs [blocking](/sssssssssssssssssssssssssssssssssss.md).

### <ins>IP Transit</ins> 
<sup><b>To determine which transit IP your ISP is using, you can check on https://bgp.tools or https://bgp.he.net</b></sup><br>

ISPs that use these upstreams will not be able to change DNS in the usual way due to port 53 redirection to each Transit IP provider DNS resolvers, following the <a href="https://youtu.be/q1706yrzzws?t=18927">National DNS that was unveiled during IDNOG 2022.</a><br>
| ASN | Name | Blocking using DNS | Note | Example of affected ISP |
| :---: | :---: | :---: | :---: | :---: |
| - | - | - | - | - |

<sup style="text-align: center;">If your ISP does not comply with National DNS regulation but uses Transit IP as shown above, you will experience the same blocking and must use encrypted DNS.<br>, Or you can use a DNS that is not routed towards those Transit IPs if available.</sup><br>

<b>This IP transit redirects several popular DNS resolvers, so you must use less popular DNS resolvers.</b>

| ASN | Name | Blocking using DNS | Blocked DNS | Note | Example of affected ISP |
| :---: | :---: | :---: | :---: | :---: | :---: |
| [AS4800](https://bgp.tools/as/4800) | PT Aplikanusa Lintasarta| [Yes](https://github.com/bebasid/KominFudge/assets/115700386/91cf9077-fb59-4116-81fa-97ff4feda561) | All DNS that routed towards Lintasarta Transit IP AS4800 | [Proof of Redirection](https://github.com/bebasid/KominFudge/assets/115700386/91cf9077-fb59-4116-81fa-97ff4feda561) | Trisula, Netciti |
| [AS55685](https://bgp.tools/as/55685) | PT Jala Lintas Media | [Yes](https://cdn.bebasid.com/KominFudge/jlm-dnsn.png) | Cloudflare 1.1.1.1, Google, OpenDNS | [Proof of Redirection](https://cdn.bebasid.com/KominFudge/jlm-dnsn-bukti.png) | PT Hyperindo Media Perkasa |
| [AS23947](https://bgp.tools/as/23947) | PT Mora Telematika Indonesia | [Yes](https://github.com/bebasid/KominFudge/assets/115700386/d435da85-2582-46a5-8ade-61eb143554af) | Quad9 | Redirecting Quad9 at Transit IP level as can be seen at [traceroute result.](https://github.com/bebasid/KominFudge/assets/115700386/cd5fce78-20fd-4e0b-ba79-cc50adab4ad3) | PT Queen Network Indonesia |


<sup style="text-align:center;">If your ISP does not comply with National DNS regulation but uses Transit IP as shown above, you will experience the same blocking and must use encrypted DNS.<br>Or you can use a DNS that is not routed towards those Transit IPs if available.</sup><br>



<b>For ISPs that use these upstream providers, you must use WARP/VPN, GoodbyeDPI, or GreenTunnel/PowerTunnel.</b>
| ASN | Name | Blocking using DPI | Note | Example of affected ISP |
| :---: | :---: | :---: | :---: | :---: |
| [AS7713](https://bgp.tools/as/7713) | PT Telkom Indonesia | [Yes](https://img001.prntscr.com/file/img001/tszSvllaRfe6S6K5TRLrmg.png) | First ISP that implemented DPI in 2016 (for blocking Netflix) | Several Universities and local ISPs that use upstream AS7713 |
| [AS4787](https://bgp.tools/as/4787) | PT Cyberindo Aditama (CBN) | [Yes](https://img001.prntscr.com/file/img001/dP4otLNfSjSFWPU1neVaRg.png) | [DPI Proof](https://github.com/bebasid/KominFudge/assets/115700386/c914196e-1d5f-4aaf-ab86-b9ea174959e9), [Traceroute Proof](https://github.com/bebasid/KominFudge/assets/115700386/bc518070-1d81-4ce0-b768-7de95bdf82a0). CBN DPI is weak. | [Exabytes VPS](https://github.com/bebasid/KominFudge/assets/115700386/c914196e-1d5f-4aaf-ab86-b9ea174959e9) |
| [AS9341](https://bgp.tools/as/9341) / [AS38757](https://bgp.tools/as/38757)  | PT. Indonesia Comnet Plus (ICONNET) | [Yes](https://img001.prntscr.com/file/img001/gP7q6CGxRnaDd-Qb54ZLbA.png) | | |
| [AS55655](https://bgp.tools/as/55655) | PT Saranainsan Mudaselaras (SIMS/MVNET) | [Yes](https://github.com/bebasid/KominFudge/assets/115700386/ec33b986-84d3-4506-8d1d-83170cf5cba1) | | |
| [AS55685](https://bgp.tools/as/55685) | PT Jala Lintas Media | [Yes](https://github.com/bebasid/KominFudge/assets/115700386/fae16197-0d9b-47e7-8d53-22ae800f35a8) | | PC24, Hyperindo Media Perkasa |
| [AS23947](https://bgp.tools/as/23947) / [AS131111](https://bgp.tools/as/131111) | PT Mora Telematika Indonesia | [Yes](https://github.com/user-attachments/assets/445dda3d-0ab4-4510-acf2-7ec8dda470bd) | [Traceroute to Moratel](https://github.com/user-attachments/assets/b1fbb770-3767-4026-8dfa-a7828942d491) | PT Queen Network Indonesia |
| [AS17995](https://bgp.tools/as/17995) | PT iForte Solusi Infotek | [Ya](https://github.com/user-attachments/assets/1a0258fd-790c-4194-bf88-522720219339) | [Traceroute Proof](https://github.com/user-attachments/assets/8fc57c52-fef6-43c7-9a16-f7f2d3e31352) | Transjakarta Wi-Fi is affected, beware. |





<sup style="text-align:center;">If your ISP does not use DPI but uses those upstreams, you can use an anti-DPI tool to bypass</sup><br>

<b>Internet Exchange using DPI middlebox:</b>
| Name | Using DPI | Example of affected CDN | Note |
| :---: | :---: | :---: | :---: |
| - | - | - | - | - |

### <ins>Fiber ISP</ins> 

##
> [!NOTE]  
> Almost all ISPs violate freedom of internet access by implementing the National DNS programme, and because of it, users cannot change to other resolvers other than the ISP ones. Especially for users who want to use other DNS blocking services such as OpenDNS and NextDNS and because of it, making it not suitable for users who want to implement a filter other than TrustPositif, which is well-known for its strange blocking policy. <br>But, National DNS implementation varied across ISPs. Some are only redirecting or blocking UDP 53  <i>(Such as FirstMedia)</i>, some are into international connection, and some are redirecting or blocking TCP 53 <i>(Examples: MyRepublic dan Smartfren)</i>.<br><br>
> <b>For ISPs that already checked and confirmed as implementing the National DNS, we have added a legend on how ISPs implement the National DNS:</b><br><br>
>     <b>International</b> = Blocking port 53 towards international connection<br>
>     <b>Local</b> = Blocking port 53 towards local connection (across Indonesia) within OpenIXP, IIX, CXC, JKT-IX, etc<br>
>     <b>TCP</b> = Blocking TCP port 53, making Zone Transfer impossible for those using providers with this designation
>     <b>DoH/DoT</b> = Blocking encrypted DNS, not suitable for those who want privacy

**Residential ISP**
| Name | Blocking using DNS | Blocking using DPI | Sending TCP RST to server | Note |
| :---: | :---: | :---: | :---: | :---: |
| Indihome | Yes (International, Local) & IPv6 DNS Injection (Out) | Yes | Yes | Telkom's residential offering. Indihome DPI is  also sending TCP RST to the server |
| CBN | Yes (Google, OpenDNS, Cloudflare, Quad9) (Including TCP for those servers) | Yes | No |
| Biznet Home | Yes (International, Local) | No | No | |
| MyRepublic | Yes (International, Local) | Yes | No | |
| FirstMedia | Yes (International, Local) | Yes | Yes |
| Megavision | Yes (International, Local) | No | ? | Other name: StarNET  |
| Indosat HiFi/MNC Play | Yes (International, Local, TCP) | Yes | No |  |
| Iconnet PLN | Yes (International, Local) | Yes | Yes | Iconnet DPI also sending TCP RST to server. Two-way DPI blocking. Several DNS, such as Google, Cisco, and Cloudflare, are redirected to ICON DNS, and others are blocked |
| PT Netciti Persada | Yes (Cloudflare, Google, OpenDNS, Adguard, Quad9) | No | ? | Blocking DoH/DoT, just wow... |
| Oxygen | Yes (DoH/DoT, Google, Quad9) | Yes | No | Other name: Moratelindo <br /> Blocking Google DoH and DoT with BGP blackholling. Google DNS and Quad 9 IPs are redirected to Moratel servers. Also implementing DPI |
| Citranet | Yes | Yes/No (Depends on routing)? | DPI from Citranet upstream. If routed towards Indosat and some of their upstreams, it will be affected |
| Padi Net | Yes (International, Local) | No | ? |
| Fiberstream | Yes (International, Local) | No | ? | Residential ISP of G-MEDIA |
| Balifiber | Yes | No | ? |
| PT Media Cepat Indonesia | Yes (International, Local) | No | ? |
| Melsa | Yes (International, Local) | No | ? | Blocking port 53 other than hijacked Google DNS |
| Circle One | Yes | No | ? |  |
| WINET (PT Wahyu Aditama Network) | Yes (International, Local) | Depends on routing | ? | Affected by DPI from BIX |
| MyNet | Yes | Depends on routing | ? | Affected by DPI from BIX |
| Bnetfit | Yes | Yes (International, Local, TCP) | No | Owned by PT Jala Lintas Media |
| Marvatel | Yes | No | No | |
| NusaNet | Yes (Google. Quad9, OpenDNS, Cloudflare) | Yes/No (Depends on routing) | | Affected by DPI from Indosat upstream | 
| XL Home | Yes | Yes | |  | 
| PT Wifiku Indonesia | Yes | Yes (Affected by PT Saranainsan Mudaselaras) | - | [Affected by DPI from SIMS](https://explorer.ooni.org/m/20240216083434.045341_ID_webconnectivity_bb1e9b43c363469e) | 
| VIBERLINK | Yes | No | | |
| Tri Data Raya Internet | Yes | No | | |
| Rama Wima Nusantara | Yes (International, Local) | No | No | |
| PT Starlink Indonesia (Starlink) | Yes | No | No | Starlink Indonesia |

**Corporate ISP**
| Name | Blocking using DNS | Blocking using DPI | Sending TCP RST to server | Note |
| :---: | :---: | :---: | :---: | :---: |
| Astinet | Yes (DNS Injection for International DNS via Transparent Proxy) | Yes | ? | Telkom's corporate offering. Overseas DNS is redirected first to the Telkom proxy within TELIN, so the ACL whitelist for overseas DNS will not work because during the query, the query will be read as the IP address of the Telkom proxy, not the own IP address. This is very disruptive for corporate users who have an overseas server or use a custom filtering server such as NextDNS, ControlD, OpenDNS, etc |
| Linknet | Yes | No | No | FirstMedia's corporate offering | 
| Lintasarta | Yes (International, Local, DoH/DoT) | No | No | Implementing National DNS, this provider blocks popular DoH/DoT resolvers by blackholing |
| Biznet Metronet | Yes (International) | Yes | Yes | aka Biznet Dedicated |
| PT Metrasat | Yes | Yes | ? |
| PT Pasifik Satelit Nusantara | Yes | No | ? |
| PT Artha Telekomindo | Yes | No | ? |
| PT Hawk Teknologi Solusi | Yes | No | ? |
| PT Jaringanku Sarana Nusantara | Yes (International, Local, DoH/DoT) | No |? | Other name: JSN. This provider is locking DoH/DoT by blackholing the domain in its DNS and forcing it on its users. DoH/DoT domain in JSN DNS is redirected to `127.0.0.1` and `::1`, making it unusable. Solutions are self-hosting their own DoH/DoT server or using a host file |
| PT. Infotama Lintas Global | Yes (Out, Local) | No |? |
| PT Remala Abadi | Yes | No | No | Other name: Tachyon |
| PT iForte Global internet | Yes | Yes | No |  |
| PT Cipta Informatika Cemeriang | Yes | No | ? |
| PT Lexa Net | Yes | No | ? | Other name: PT Lexa Global Akses |
| PT Media Sarana Data  | Yes (Out, Local) | No | ? | Other name: G-MEDIA |
| PT Artorius Telemetri Sentosa | Yes | No | ? |
| D-NET | Yes (Google, OpenDNS, Cloudflare, Quad9) (Including TCP for those servers) | No | ? | Other name: PT Core Mediatech <br />Only redirecting Google, Cloudflare, and Quad9 DNS |
| PT Sumber Koneksi Indotelematika | Yes | No | ? |
| ProNET | Yes | Yes/No (Depends on routing) | Yes | Other name: PT Trisari Data Indonesia<br />Several Public DNS resolvers like Cloudflare, Alibaba DNS, and several Indonesian DNS resolvers are blocked. |
| PT Media Jaringan Telekomunikasi | Yes | No | ? |
| PT Sekawan Global Komunika | Yes | No | ? |
| PT INFORMASI NUSANTARA TEKNOLOGI | Yes | No | ? |
| Orion Cyber Internet | Yes | No | ? | Popular DNS resolvers like Cloudflare, Google, Quad9, Level3, etc are redirected to ISP server |
| PT AGTI | Yes (Out, Local) | No | ? | Other name: PT. Arjuna Global Teknologi Indonesia |
| PT Parsaoran Global Datatrans | Yes | No | - | Other name: HSP NET |
| PT Fiber Networks Indonesia | Yes (Out, Local) | No | ? | Other name: FIBERNET |
| PT Power Telecom Indonesia | Yes | Yes | ? | DPI does not blocking Vimeo |
| PT Solnet Indonesia | Yes | No | ? | | 
| PT Data Utama Dinamika | Yes | Yes | Yes | Affected by Lintasarta |
| PT BIT TEKNOLOGI NUSANTARA | Yes | Yes | ? | [Affected by iForte](https://media.discordapp.net/attachments/709386084894900236/1112694319992807454/image.png) |
| PT Hyperindo Media Perkasa | Yes | Yes | ? | [Affected by PT Jala Lintas Media](https://prnt.sc/CIOWaL3q56Eh) |
| PT Hipernet Indodata | Yes (Cloudflare, Google, Quad9, OpenDNS, Level3, along with the TCP 53) | No | | |
| PT PC24 Telekomunikasi Indonesia | Yes | Yes | [Yes, Telkom DPI is strong](https://github.com/bebasid/KominFudge/assets/115700386/7582353b-7254-4c23-ba5a-267ac77a73d3) | [Probably affected by Telkom and JLM. Blocking traceroute](https://github.com/bebasid/KominFudge/assets/115700386/34096f0c-4a94-45fd-93cf-f22ddfb4ec6d) | |
| PT Widya Intersat Nusantara (IP One) | Yes (International, Local) | No | | |

### <ins>Mobile ISP</ins>
| Name | Blocking using DNS | Blocking using DPI | Sending TCP RST to server |  Note |
| :---: | :---: | :---: | :---: | :---: |
| Telkomsel / By.U / KartuHalo | Yes (International, Local, TCP) | Yes | Yes | Telkomsel DPI also sending TCP RST to server |
| XL / Axis / Live On | Yes (International, Local, TCP) | Yes | Yes | XL DPI also sending TCP RST to server | 
| 3 | Yes (Google, OpenDNS) | Yes | Yes | Three hijack Google and OpenDNS servers and redirect them to its resolver |
| Indosat | Yes (Google, OpenDNS) | Yes | No, but throttling connection to blocked sites if Host/SNI header is detected | Starting on 4-5 October 2023, Indosat hijacks Google and OpenDNS servers and redirects them to its resolver 
| Smartfren | Yes (International, Local, TCP, DoH/DoT) | Yes | No | Blocking Google DoH/DoT |

### <ins>Effort level to unblock with DPI</ins>
How much effort is  needed to unblock with DPI per-ISP

| Name | Effort | Bypass MikroTik & IPTables |
| :---: | :---: | :---: |
| Telkomsel / By.U / Kartu Halo | High | Not Possible |
| Indihome | High | Not Possible |
| XL / Axis / Live On | High | Not Possible |
| Iconnet | High | Not Possible |
| Indosat | Medium | Not Possible (IM3) & Possible (Hi-Fi, Transit IP) |
| FirstMedia | Medium | Not Possible (HTTP) & Possible (HTTPS) |
| PT Jala Lintas Media | Medium | Possible |
| PT Mora Telematika Indonesia | Medium | Possible |
| Smartfren | Medium | Possible |
| 3 | Low | Possible |
| CBN | Low | Possible |
| PT SaranaInsan Mudaselaras (SIMS) | Low | Possible |
| iForte | Low | Possible |

**THIS DATA IS NOT COMPLETE. IF YOU WANT TO ADD MORE, PLEASE GIVE FURTHER INFORMATION**

<sup><em>Take this with a grain of salt, all ISPs will change their blocking method without notice.</em></sup>


## Choosing the right DNS[🔝](#navigation)
DNS is a simple way for Kominfo to block, but DNS can be [changed!](#how-to-change-dns). 
This is a list of DNS resolvers that can be used instead of blocking resolvers of *Kominfo*.

| Name | Note | IPv4 | IPv4 2 | Alternative Port | IPv6 | IPv6 2 | DoH | DoT |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |  :---: |  :---: |
| ⭐ [BebasDNS Default](https://github.com/bebasid/bebasdns/tree/main?tab=readme-ov-file#dns-bawaan-default) | DNS service by bebasid/KINI, [blocking ad and malware](https://github.com/bebasid/bebasdns/tree/main?tab=readme-ov-file#daftar-blokir-dns:~:text=Blocklists%20%2D%20Untuk%20DNS%20Default) | - | - | - | - | - | [`https://dns.bebasid.com/dns-query`](https://dns.bebasid.com/dns-query) | `dns.bebasid.com` |
| [BebasDNS Malware](https://github.com/bebasid/bebasdns/tree/main?tab=readme-ov-file#dns-antivirus-malware) | [blocking malware](https://github.com/bebasid/bebasdns/tree/main?tab=readme-ov-file#daftar-blokir-dns:~:text=Blocklists%20%2D%20Untuk%20DNS%20Antivirus%20(Malware)) | - | - | - | - | - | [`https://antivirus.bebasid.com/dns-query`](https://antivirus.bebasid.com/dns-query) | `antivirus.bebasid.com` |
| [BebasDNS Unfiltered](https://github.com/bebasid/bebasdns/tree/main?tab=readme-ov-file#dns-tanpa-disaring-unfiltered) | [without any blocking](https://github.com/bebasid/bebasdns/tree/main?tab=readme-ov-file#dns-tanpa-disaring-unfiltered:~:text=Khusus%20tanpa%20pemblokiran%20perangkat%20lunak%20jahat%20(malware)%2C%20tanpa%20blokir%20pelacakan%20(tracking)%20dan%20tidak%20memblokir%20iklan%20(ads).) | - | - | - | - | - | [`https://dns.bebasid.com/unfiltered`](https://dns.bebasid.com/unfiltered) | `unfiltered.dns.bebasid.com` |
| [BebasDNS Family](https://github.com/bebasid/bebasdns/tree/main?tab=readme-ov-file#family-default) | [blocking malware & adult website](https://github.com/bebasid/bebasdns/tree/main?tab=readme-ov-file#daftar-blokir-dns:~:text=Blocklists%20%2D%20Untuk%20DNS%20Internet%20Sehat%20(Family)) | - | - | - | - | - | [`https://internetsehat.bebasid.com/dns-query`](https://internetsehat.bebasid.com/dns-query) | `internetsehat.dns.bebasid.com` |
| Cloudflare DNS | - | `1.1.1.1` | `1.0.0.1` | - | `2606:4700:4700::1111` | `2606:4700:4700::1001` | `cloudflare-dns.com/dns-query`  | `1dot1dot1dot1.cloudflare-dns.com` |
| Cloudflare Secure DNS | Blocking malware | `1.1.1.2` | `1.0.0.2` | - | `2606:4700:4700::1112` | `2606:4700:4700::1002` | `security.cloudflare-dns.com/dns-query`  | `security.cloudflare-dns.com` |
| Cloudflare Family DNS | Blocking malware & adult sites | `1.1.1.3` | `1.0.0.3` | - | `2606:4700:4700::1113` | `2606:4700:4700::1003` | `family.cloudflare-dns.com/dns-query`  | `family.cloudflare-dns.com` |
| Google DNS | - | `8.8.8.8` | `8.8.4.4` | - | `2001:4860:4860::8888` | `2001:4860:4860::8844` | `dns.google/dns-query` | `dns.google` |
| OpenDNS | - | `208.67.222.222` | `208.67.220.220` | `5353, 443` | ` 2620:119:35::35` | `2620:119:53::53` | `doh.opendns.com/dns-query` | - |
| OpenDNS Familyshield | Blocking adult sites | `208.67.222.123` | `208.67.220.123` | `5353, 443` | - | - | `doh.familyshield.opendns.com/dns-query` | - |
| Quad9 Secured | Blocking malware | `9.9.9.9` | `149.112.112.112` | `9953` | `2620:fe::fe` | `2620:fe::9` | `dns.quad9.net/dns-query` | `tls://dns.quad9.net` | 
| Quad9 Secured with ECS | Blocking malware, supporting ECS | `9.9.9.11` | `149.112.112.11` | `9953` | `2620:fe::11` | `2620:fe::fe::11` | `dns11.quad9.net/dns-query` | `tls://dns11.quad9.net` |
| Quad9 Unsecured | Alternative DNS resolvers from Quad9 that does not block malware | `9.9.9.10` | `149.112.112.10` | `9953` | `2620:fe::10` | `2620:fe::fe:10` | `dns10.quad9.net/dns-query` | `tls://dns10.quad9.net` |
| Quad9 Unsecured ECS | Alternative DNS resolvers from Quad9 that does not block malware, supporting ECS | `9.9.9.12` | `149.112.112.12` | `9953` | `2620:fe::12` | `2620:fe::fe:12` | `dns12.quad9.net/dns-query` | `tls://dns12.quad9.net` |
| [AhaDNS](https://blitz-setup.ahadns.com) | - | ? | ? | ? | ? | ? | `blitz.ahadns.com` | ? |
| BlahDNS | - | `45.91.92.121`  | X | - | `2a0e:dc0:6:23::2` | X | `doh-ch.blahdns.com/dns-query` | `dot-ch.blahdns.com` |
| [RethinkDNS](https://rethinkdns.com/configure) | - | ? | ? | - | ? | ? | `basic.rethinkdns.com` | `max.rethinkdns.com` |
| NextDNS | - | `45.90.28.233` | `45.90.30.233` | `5353` | `2a07:a8c0::` | `2a07:a8c0::` | `dns.nextdns.io` | `dns.nextdns.io` |
| LibreDNS | - | `116.202.176.26` | X | - | X | X | `doh.libredns.gr/dns-query` | `dot.libredns.gr` |
| [ControlD](https://controld.com/free-dns) | - | `76.76.2.2` | `76.76.10.2` | - | `2606:1a40::2` | `2606:1a40:1::2` | `freedns.controld.com/p1` | `p1.freedns.controld.com`|
| AdGuard DNS | Blocking ad and malware | `94.140.14.14` | `94.140.15.15` | `5353` | `2a10:50c0::ad1:ff` | `2a10:50c0::ad2:ff` | `https://dns.adguard-dns.com/dns-query` | `dns.adguard-dns.com` |
| DNS.SB | - | `185.222.222.222` | `45.11.45.11` | `53` | `2a09::` | `2a11::` | `https://45.11.45.11/dns-query` | `tls://dot.sb:853` |
| [DNSWarden](https://dnswarden.com/customfilter.html) | - | ? | ? | ? | ? | ? | ? | ? |

<sup>More comprehensive list can be seen at [Adguard KB](https://adguard-dns.io/kb/general/dns-providers/) and [Curl wiki](https://github.com/curl/curl/wiki/DNS-over-HTTPS). You can create your own DNS over HTTPS with [Cloudflare Workers](https://github.com/tina-hello/doh-cf-workers) or [with PHP](https://github.com/NotMikeDEV/DoH).</sup>

## DNS Applications[🔝](#navigation)
*These DNS applications can help you in configuring DNS resolvers on your system.*

> ⚠ **ATTENTION** ⚠  
> If your ISP is also blocking using DPI, also use [applications to eliminate DPI](#applications-to-eliminate-dpi).

1. [Nebulo](https://nebulo.app) [Android]  
<em>Application to easily change DNS on Android.</em>

2. [DNSCloak](https://apps.apple.com/app/id1452162351) [iOS]  
<em>Application to change DNS and configure dnscrypt on iOS.</em>

3. [DNSCrypt](https://dnscrypt.info) [Windows,macOS,Linux]  
<em> Self-host DNS that can do forwarding to DNSCrypt & DNS over HTTPS servers.</em>

4. [SimpleDNSCrypt](https://simplednscrypt.org) [Windows]  
<em>An easy-to-use graphical DNSCrypt client.</em>

5. [DNS Profile Creator](https://dns.notjakob.com/tool.html) [Browser]  
<em>Easily create Apple mobileconfig.</em>

6. [YogaDNS](https://yogadns.com) [Windows]  
<em>DNS changer for Windows.</em>

7. [RethinkDNS](https://rethinkdns.com) [Android]  
<em>Application to change DNS and ad blocker.</em>

8. [Intra](https://getintra.org) [Android]  
<em>Application to change DNS on Android.</em>

9. [AdGuard Home](https://github.com/AdguardTeam/AdGuardHome) [Windows, macOS, Linux]  
<em> Self-host DNS with integrated AdBlock, encrypted upstream and downstream.</em>

10. [Stubby](https://github.com/getdnsapi/stubby) [Windows, macOS, Linux]  
<em> Self-hosted DNS that can do forwarding to a DNS over TLS server.</em>

11. [InviZible](https://github.com/Gedsh/InviZible) [Android]  
<em>An Android application for DNS and Tor.</em>

## How to change DNS[🔝](#navigation)
<em>Now, you have got the List, so how to use it?</em>

### <ins>Android</ins>
1. **Settings** > **Other Wireless Connections** > **Private DNS**  
2. Type the [DNS hostname](#choosing-the-right-dns) and tap **Save**.

### <ins>iOS</ins>

1. **Settings** > **Wi-Fi** > ***wifi*** 
2. Tap `(i)` icon.  
3. Change the IP Address into **Static** and type the [DNS hostname](#choosing-the-right-dns) on the DNS column.

### <ins>Windows</ins>

#### Windows 7 to Windows 10:  
1. **Control Panel** > **Network and Internet** > **Network and Sharing Center** > **Connections** > **Properties**   
2. Click **Internet Protocol Version 4 (TCP/IPv4)** twice.  
3. Change from **Obtain DNS server address automatically** to **Use the following DNS server addresses**.  
4. Type the [DNS hostname](#choosing-the-right-dns) on the DNS column and click **OK**.

#### Windows 11:
1. Open **Settings** on Windows 11, Go to **Network & Internet** and click **Properties**.    
2. On the **DNS server assignment** section, click **Edit** button.  
3. Change from **Automatic** to **Manual**.  
4. On *Preferred DNS*, type `1.1.1.1`/`8.8.8.8`/`9.9.9.9` and on Alternate type `1.0.0.1`/`8.8.4.4`/`149.112.112.112`.
5. On *Preferred* and *Alternate DNS* Encryption, choose **Encrypted only (DNS-over-HTTPS)** option. 
6. Click **Save**.

### <ins>macOS</ins>
1. **System Preferences** > **Network** > **Wi-Fi** > **Advanced** > **DNS**  
2. Click `+` button and type the [DNS hostname](#choosing-the-right-dns) on the DNS column,
3. Then click **OK** and **Apply**.

### <ins>Linux</ins>
1. Open **Terminal**  
2. Type the command `nano /etc/resolv.conf` to edit `/etc/resolv.conf`.  
3. Change the file content into something like this (replace `<dns hostname>` with one of the DNS hostname [listed here](#choosing-the-right-dns)).
```
nameserver <dns hostname>
nameserver <dns hostname>
```
Note: Some components that are installed on Linux distributions (like NetworkManager) may change the content of `/etc/resolv.conf` without notice. To prevent this, you can type `chattr +i /etc/resolv.conf` after editing the file. If you want to change the content of `/etc/resolv.conf` again, you can type `chattr -i /etc/resolv.conf`.

### <ins>Browser</ins>

#### Chromium-based browser
1. **Settings** > **Privacy and Security**
2. Type the [DNS hostname](#choosing-the-right-dns) on the DNS column.

#### Firefox-based browser
1. **Settings** > **Network Settings**
2. Type the [DNS hostname](#choosing-the-right-dns) on the DNS column.

#### <ins><b>How to determine if the DNS is properly configured?</b></ins>  
Go to [DNSLeakTest](https://dnsleaktest.com) or [BrowserLeaks](https://browserleaks.com/dns) or [AnonymFlow DNS Leak Test](https://www.anonymflow.com/en/tools/dns-leak-test) (shows which resolvers answer and their ISP/ASN) for testing.
If the ISP DNS is being shown instead of one you have already set, you can download [DNSCrypt](https://dnscrypt.info) or [SimpleDNSCrypt](https://simplednscrypt.org).

## Applications to eliminate DPI[🔝](#navigation)
Now, many [ISPs](#choosing-less-strict-isp) are using Deep Packet Inspection as a blocking method.

You can eliminate the DPI with these applications:

> ⚠ **ATTENTION** ⚠  
> Do not forget to change [DNS](#dns-applications) first or using [Hosts file](#list-of-hosts-file) if your [ISP](#choosing-less-strict-isp) is also using DNS for blocking.

> ℹ️ **Info**  
> We are also providing config for the application and ISP in [this folder](/dpi-circumvention-config).


1. [GoodbyeDPI](https://github.com/ValdikSS/GoodbyeDPI) [Windows]  
<em>CLI application to eliminate DPI.</em>

2. [GreenTunnel](https://github.com/SadeghHayeri/GreenTunnel) [Windows,macOS,Linux]  
<em>GUI application to eliminate DPI.</em>

3. [PowerTunnel](https://github.com/krlvm/PowerTunnel) [Windows,macOS,Linux,[Android](https://github.com/krlvm/PowerTunnel-Android)]  
<em>GUI application to eliminate DPI (2).</em>

4. [SNI-Mask](https://github.com/macronut/SNI-Mask) [Windows]  
<em>Proxy to eliminate DPI.</em>

5. [Accesser](https://github.com/URenko/Accesser) [Windows,macOS,Linux]  
<em>Application to solve TCP RST, used primarily in Mainland China.</em>

6. [GhosTCP](https://github.com/macronut/ghostcp) [Windows]  
<em>Securing TCP connection.</em>

7. [sniffjoke](https://github.com/vecna/sniffjoke) [Linux]  
<em>Securing wiretap/sniff/IDS.</em>

8. [SpoofDPI](https://github.com/xvzc/SpoofDPI) [macOS,Linux]  
<em>Spoofing your DPI.</em>

9. [Zapret](https://github.com/bol-van/zapret/blob/master/docs/readme.eng.md) [Linux, FreeBSD]  
<em>DPI Circumvention Tool.</em>

10. [DPITunnel](https://github.com/zhenyolka/DPITunnel-cli) [Linux,[Android](https://github.com/zhenyolka/DPITunnel-android)]  
<em>CLI application for Linux.</em>

11. [Geneva](https://github.com/kkevsterrr/geneva) [Linux]  
<em>AI-powered DPI Circumvention Tool.</em> 

### Trick to bypass DPI without application[🔝](#navigation)

#### <ins>On Linux</ins>

*Drop **TCP RST** and **lamanlabuh** with IPTables, run these commands*:
```
sudo iptables -I INPUT -p tcp --tcp-flags ALL RST,ACK -j DROP 
sudo iptables -A INPUT -p tcp -m string --string "Location: http://lamanlabuh.aduankonten.id/" --algo bm -j DROP
```
*For **firewall-cmd**, run this command*:
```
sudo firewall-cmd --direct --add-rule ipv4 filter INPUT 0 -p tcp --tcp-flags ALL RST,ACK -j DROP
```

*Use the firewall-cmd one for Linux distributions that use firewalld, like Fedora and OpenSUSE, in the terminal. Note that those commands will not work if the ISP is also sending TCP RST to the server (List of ISPs can be seen in the Sending TCP RST to server column on the above table).*

### Trick to bypass DPI using router[🔝](#navigation)

#### <ins>OpenWRT</ins>
Follow this tutorial https://github.com/bebasid/bebasit/blob/master/docs/openwrt-tutorial.en.md

### <ins>MikroTik</ins>
Follow this tutorial https://github.com/bebasid/bebasit/blob/master/docs/mikrotik-tutorial.en.md

## List of hosts file[🔝](#navigation) 
Some users, they will prefer this way
If you prefer to use the hosts file, here is the list:

| List | Alternative |
| :---: | :---: |
| [bebasid](https://raw.githubusercontent.com/bebasid/bebasid/master/releases/hosts) |
| [mul14](https://gist.githubusercontent.com/mul14/eb05e88fcec5bb195cbb/raw/611c0693c460fc5bd7037c6d9d43fa6c0ce4fd7c/hosts) |
| [tumblr](https://gist.github.com/mul14/eb05e88fcec5bb195cbb?permalink_comment_id=2556197#gistcomment-2556197) |
| [Netflix](https://gist.github.com/mul14/eb05e88fcec5bb195cbb?permalink_comment_id=3235083#gistcomment-3235083) | [2](https://gist.github.com/mul14/eb05e88fcec5bb195cbb?permalink_comment_id=3324456#gistcomment-3324456) |
| [nhentai](https://gist.github.com/mul14/eb05e88fcec5bb195cbb?permalink_comment_id=3324461#gistcomment-3324461) |
| [Binance](https://gist.github.com/mul14/eb05e88fcec5bb195cbb?permalink_comment_id=3727848#gistcomment-3727848) |
| [Reddit](https://gist.github.com/mul14/eb05e88fcec5bb195cbb?permalink_comment_id=3878656#gistcomment-3878656) |
| [Steam](https://gist.github.com/mul14/eb05e88fcec5bb195cbb?permalink_comment_id=4250815#gistcomment-4250815) | [2](https://pastebin.com/auhuXvAD) |

## How to unblock using hosts file[🔝](#navigation)
So, you have the file... now what?

### On Windows
1. Copy the text inside the hosts file that you have chosen before.
2. Open File Explorer and go to `C:\Windows\System32\drivers\etc`.  
3. Paste text to the **hosts** file.

### On Android

#### ROOT:
1. Copy the text inside the hosts file that you have chosen before.  
2. Open File Explorer and go to `/system/etc`.  
3. Paste text to the **hosts** file.

#### NON-ROOT:
1. Copy the text inside the hosts file that you have chosen before.
2. Create the file and paste the text inside that file.
3. Install [Virtual Hosts](https://github.com/x-falcon/Virtual-Hosts) or [Host Go](https://play.google.com/store/apps/details?id=dns.hosts.server.change).
4. Tap **Select Host File** or **Import HOSTS file** and choose the file that you have created before.

## Choosing secure VPN[🔝](#navigation)
Ah, VPN, the easiest way to bypass the block if any of the above methods do not work, *But* do not download an insecure and untrustworthy VPN!
Take a look at this list of secure VPN that you can use instead of untrustworthy VPN:

| Name | Positive | Negative | Server |
| :---: | :---: | :---: | :---: |
| [Mullvad](https://mullvad.net/) | A secure paid VPN | Paid | 867 |
| [ProtonVPN](https://protonvpn.com) | A "secure" "free" VPN | Lack of Split-tunneling on free plan and [this](https://arstechnica.com/information-technology/2021/09/privacy-focused-protonmail-provided-a-users-ip-address-to-authorities) | 100 |
| [Windscribe](https://windscribe.com) | Split-tunneling and many features | 15GB per month and [this](https://arstechnica.com/gadgets/2021/07/vpn-servers-seized-by-ukrainian-authorities-werent-encrypted) | 15 |
| [ExpressVPN](https://expressvpn.com) | Fast | Not that secure and paid | 148 |
| [Psiphon](https://psiphon.ca) | Open Source | ? | ? |
| [OVPN](https://ovpn.com) | **Secure** | Paid | 102 |

### VPN for Advanced Users[🔝](#navigation)
VPN in this section needs configuration; if you just want an out-of-the-box VPN, please ignore this.

| Name | Description |
| :---: | :---: |
| [OpenVPN](https://openvpn.net) | VPN system that implements techniques to create secure point-to-point or site-to-site connections |
| [Wireguard](https://wireguard.com) | Similar to OpenVPN |
| [Softether](https://softether.org) | Similar to OpenVPN(?) |

## Tor Applications[🔝](#navigation)
And, this is the most extreme part, using Tor.

1. [Tor Browser](https://www.torproject.org) [Windows,macOS, Linux, Android]  
<em>Official browser of Tor Project.</em>

2. [Orbot](https://guardianproject.info/apps/org.torproject.android) [Android]  
<em>Proxy with Tor.</em>

3. [Onion Browser](https://onionbrowser.com) [iOS]  
<em>Tor browser for iOS.</em>

4. [InviZible](https://github.com/Gedsh/InviZible) [Android]  
<em>Android application for DNS and Tor.</em>
---

<p align="center">Share this project</p>
<div id="sosial">
 <p align="center">
  <a href="https://twitter.com/intent/tweet?text=https%3A//github.com/bebasid/KominFudge"><img src="https://img.shields.io/badge/X%20%2F%20Twitter-white?style=for-the-badge&logo=x&logoColor=black"/></a>
  <a href="https://www.facebook.com/sharer/sharer.php?u=https%3A//github.com/bebasid/KominFudge"><img src="https://img.shields.io/badge/Facebook-white?style=for-the-badge&logo=facebook&logoColor=black"/></a>
 </p>
</div>
