<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img src="assets/banner-light.png" alt="TikTok KFC" width="620">
</picture>

### TikTok iOS Sideload Keychain Login Fix

**Make login actually work on sideloaded TikTok builds — then make the client behave like the real thing.**

![iOS](https://img.shields.io/badge/iOS-14%2B-000000?style=flat-square&logo=apple&logoColor=white)
![Tested](https://img.shields.io/badge/TikTok-46.1.0%20→%2048.0.0-25F4EE?style=flat-square)
![Certificates](https://img.shields.io/badge/certs-free%20·%20paid%20·%20enterprise-2E77D0?style=flat-square)
![Jailbreak](https://img.shields.io/badge/jailbreak-not%20required-6E56CF?style=flat-square)

</div>

---

> [!NOTE]
> KFC ships as a single `.deb` you inject into your **own** TikTok `.ipa`. No TikTok binary is distributed here — you bring your own.

## The problem

Sideloading TikTok on iOS is broken in three separate ways, and they stack:

1. **Login fails on free certificates.** Sideloaded TikTok builds only logs in on **paid or enterprise** certs. On a **free developer certificate**, login fails every time — and it is *not* as simple as the one-line keychain fix like every generic keychain-fix tweak repeats.
2. **The client is second-class even when it does log in.** **Live features and other features don't properly work on any sideloaded build**, paid and enterprise included, and a range of app functions misbehave because they disagree with the signing identity — leaving the app buggy and prone to crashes.
3. **The client advertises itself as modified.** Regardless of certificate type, a sideloaded build transmits signals that make it plainly a modified / sideloaded client from the server's point of view, increasing the risk of potential bans regardless of your activity within the app. 

## What KFC does

<table>
<tr><td width="33%" valign="top">

### 🔑 Login that works
Fixes login on **free-certificate** sideloads — the main feature — and does it properly, not with the keychain band-aid that doesn't hold. Paid and enterprise keep working too.

</td><td width="33%" valign="top">

### 🧩 Parity & stability
Restores **Full Live features** (broken on every stock sideload) and irons out the signing-identity bugs, so a sideloaded client behaves like the App Store build — across **free, paid, and enterprise certificates**.

</td><td width="33%" valign="top">

### 🧼 Clean client
Sanitises the client so it isn't needlessly broadcasting to external servers that it's a sideloaded / modified build.

</td></tr>
</table>

## Fixes Provided

| | Stock sideload | With KFC |
|---|:---:|:---:|
| **Login** — free cert | ❌ always fails | ✅ works |
| **Login** — paid / enterprise | ✅ works | ✅ works |
| **Live features** | ❌ broken on all certs | ✅ works |
| **General stability** | ⚠️ buggy (signing mismatch) | ✅ stable |
| **Clean client (network)** | ❌ broadcasts sideload | ✅ sanitised |

## Tested versions

Tested and working on the latest build of TikTok — all versions in between have also been tested. 

| TikTok version | Status |
|---|---|
| **48.0.0** | ✅ latest tested |
| *everything in between* | ✅ all tested |
| **46.1.0** | ✅ oldest tested |

## Requirements

- An iOS device running **iOS 14 or later** - if TikTok can be installed, so can KFC.
- Your **own** TikTok `.ipa`. (e.g. from decrypt.day)
- The **international** TikTok build — bundle id `com.zhiliaoapp.musically` (the global version used in 95+ countries). The other regional variants are **not** supported and will not work. 
- A code-signing certificate — **free, paid, or enterprise**.
- An app signer / injector that supports tweak injection (e.g. **Sideloadly**).
- Substrate, Substitute and ElleKit are **not** required — the hook library is already bundled in the `.deb`. Injecting any of them anyway will **not** conflict, so you can still build or include your own tweaks.

## Installation

```mermaid
flowchart LR
    A[Your TikTok .ipa] --> C{Sideload Tool<br/>+ inject KFC.deb}
    B[KFC .deb] --> C
    C --> D[Sign IPA with Any Certificate] --> E[Install to device]
    E --> F([Log in Successfully])
```

1. Download the latest **`KFC .deb`** from [Releases](../../releases).
2. Open your TikTok `.ipa` in **Sideloadly** (or another app signer that supports injecting tweaks).
3. Add the `KFC .deb` as the tweak to inject, then sign with your free/paid dev certificate and install.
4. Uncheck the option to inject CydiaSubstrate, or you can keep it. 
5. Launch TikTok and log in.

> [!NOTE] 
> Any sideloader tool that supports injecting can be used, sideloadly is the most consistent.  — KFC doesn't care which one injects it, only that the `.deb` ends up inside the app bundle. If Ksign, Esign or other on-device tools fail to inject the tweak or the app crashes on boot, use sideloadly to export the injected ipa then install the modified ipa using your on-device signing tool as usual. 

<br>

## What KFC does **not** do

> [!WARNING]
> Please read — this section is deliberately honest about what KFC is and isn't.

- ❌ **It is not a ban-evasion or anti-detection tool.** It makes **no promise** about detection or account status. In practice neither a clean nor a leaky build has actually drawn bans — it's simply *obvious* to TikTok when a client is modified which could ***potentially*** prevent bans. KFC's goal is a **correct, clean client**, not defeating TikTok.
- ❌ **It is not a jailbreak-detection bypass or spoof.** It contains **zero** anti-jailbreak code. It was built and tested for **non-jailbroken** devices. It has been tested on rootless jailbreaks, but it hides nothing about jailbreak state. Using a jailbreak allows the original app and entitlements to match a real build, rendering this tool useless. 
- ❌ **It does not ship or redistribute TikTok.** You supply your own `.ipa`.
- ❌ **It is not a mod / extra-features pack.** KFC is the login + parity + hygiene foundation. For extra in-app features please see xtcTikTok (coming soon). 

<br>

## Who it's for

- People who **must sideload** TikTok but still need working login.
- People who do not wish to buy a paid or enterprise certificate to sideload and use TikTok.
- **Tweak developers** who want a drop-in foundation — bundle KFC and build on top instead of re-solving login from scratch.
- Anyone running a non-App-Store build who wants it to behave like the real thing.

It's mostly aimed at developers to assist their tweak development or people who must sideload the app for various reasons but there are zero options or configuration it works independently. 

<br>

## FAQ

<details>
<summary><b>Why does login fail on a free certificate in the first place?</b></summary>

<br>Sideloaded TikTok only completes login under paid/enterprise signing. On a free developer certificate it fails every time, and the fix is more involved than the keychain tweak commonly suggested. KFC handles what that band-aid misses.
</details>

<details>
<summary><b>Are notifications also fixed?</b></summary>

<br>On a **free developer certificate** the notification entitlements the app needs simply aren't granted, so the only notifications that work are the badge counts on the app icon. With a **paid or enterprise certificate**, notifications work as normal. This isn't a limitation of KFC — it's just not possible on a free cert.
</details>

<details>
<summary><b>Will this stop me getting banned?</b></summary>

<br>No — and it doesn't claim to. KFC is not a ban-evasion tool and makes no promise about detection or account status. It does however provide the safest way to use the app on non-App-Store builds which ***may*** assist in preventing bans associated with using tweaks. See <a href="#what-kfc-does-not-do">What KFC does not do</a>.
</details>

<details>
<summary><b>Do I need Substrate, Substitute or ElleKit?</b></summary>

<br>No — the `.deb` already bundles the hook library this tweak needs. You can inject any other hook library to build your own tweaks or tools, and it ***will not*** conflict with KFC in any way.
</details>

<details>
<summary><b>Can I use KFC in my own tweak?</b></summary>

<br>Yes — go for it. As long as your tweak is non-commercial and you aren't charging for it, you're welcome to bundle or distribute KFC with it. If you do plan to charge, don't bundle it — point users to obtain and inject KFC themselves instead. See the <a href="assets/LICENSE.md">license</a> for the full terms.
</details>

<details>
<summary><b>Does it work on a jailbroken device?</b></summary>

<br>It was built and tested for non-jailbroken devices, and has also been tested on rootless jailbreaks and confirmed to work. It contains no anti-jailbreak-detection code whatsoever. If you plan on using a rootless jailbreak regardless, we recommend additionally using RootHide. However with a jailbreak you can simply install the app without the need of sideloading, rendering this tool useless. 
</details>

<details>
<summary><b>Does it touch my account or credentials?</b></summary>

<br>KFC fixes the client so login can complete and the app behaves correctly. You log in yourself, with your own credentials, exactly as normal. This tweak does not contact any external servers, collect logs, fingerprints, credentials or any information. Tweaks that you may pair with KFC often contact the devs own servers and are potentially malicious, we suggest being careful and personally verify the network requests of tweaks you use. 
</details>

<details>
<summary><b>Where's the full-featured version?</b></summary>

<br>This repository is KFC — the login/parity/hygiene foundation, distributed as a `.deb`. xtcTikTok is a separate project that adds full in-app features and bundles KFC inside it, but is still under development. 
</details>

<details>
<summary><b>What does KFC mean?</b></summary>

<br>Truly nothing. The TikTok logo is a music note which looks similar to a duck or bird (if you still have an imagination). We fried that bird.
</details>

<br>

## Disclaimer

> KFC is an independent, educational project. It is **not affiliated with, endorsed by, or connected to TikTok or ByteDance** in any way. "TikTok" and all related names and logos are trademarks of their respective owners. No TikTok software is distributed in this repository — you must supply your own copy. Use at your own risk.

---
<br>

<div align="center">

Made with ♥︎

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/xtc.png">
  <img src="assets/xtc-light.png" alt="Team XTC" width="60">
</picture>

</div>
