# Dure Ecosystem

🌐 **Languages:** [English](README.md) | [한국어](README.ko.md)

Business ecosystem connecting merchants and customers through integrated services.

## Services

| Service | Purpose | URL |
|---------|---------|-----|
| **Dure One** | Business directory listing | [dure.one](https://dure.one) |
| **Dure Installer** | MyCart & Prosody cloud installer | [installer.dure.app](https://installer.dure.app) |
| **Dure Responder** | SMS auto-responder for orders | [responder.dure.app](https://responder.dure.app) |
| **Dure Sijang** | Customer shopping client | [sijang.dure.app](https://sijang.dure.app) |
| **Dure MyCart** | Shopping solution platform | [mycart.dure.app](https://mycart.dure.app) |

## Downloads

### Dure Installer

| Arch | Windows | MacOS | Linux | Android |
|:-----|:-------:|:-----:|:-----:|:-------:|
| X86_64(AMD64) | [GUI](https://github.com/dure-one/dure-installer/releases/latest/download/dure-installer-x86_64.exe) | [GUI](https://github.com/dure-one/dure-installer/releases/latest/download/dure-installer-x86_64-apple-darwin.tar.gz) | [GUI](https://github.com/dure-one/dure-installer/releases/latest/download/dure-installer-x86_64-unknown-linux-musl.tar.gz) | [APK](https://github.com/dure-one/dure-installer/releases/latest/download/dure-installer-all-signed.apk) |
| I686(x86) | [GUI](https://github.com/dure-one/dure-installer/releases/latest/download/dure-installer-i686.exe) | - | - | - |
| AARCH64(ARM64) | [GUI](https://github.com/dure-one/dure-installer/releases/latest/download/dure-installer-aarch64.exe) | [GUI](https://github.com/dure-one/dure-installer/releases/latest/download/dure-installer-aarch64-apple-darwin.tar.gz) | [GUI](https://github.com/dure-one/dure-installer/releases/latest/download/dure-installer-aarch64-linux-android.tar.gz) | [APK](https://github.com/dure-one/dure-installer/releases/latest/download/dure-installer-all-signed.apk) |

### Dure Responder

| Arch | Windows | MacOS | Linux | Android |
|:-----|:-------:|:-----:|:-----:|:-------:|
| X86_64(AMD64) | [GUI](https://github.com/dure-one/dure-responder/releases/latest/download/dure-responder-x86_64.exe) | [GUI](https://github.com/dure-one/dure-responder/releases/latest/download/dure-responder-x86_64-apple-darwin.tar.gz) | [GUI](https://github.com/dure-one/dure-responder/releases/latest/download/dure-responder-x86_64-unknown-linux-musl.tar.gz) | [APK](https://github.com/dure-one/dure-responder/releases/latest/download/dure-responder-all-signed.apk) |
| I686(x86) | [GUI](https://github.com/dure-one/dure-responder/releases/latest/download/dure-responder-i686.exe) | - | - | - |
| AARCH64(ARM64) | [GUI](https://github.com/dure-one/dure-responder/releases/latest/download/dure-responder-aarch64.exe) | [GUI](https://github.com/dure-one/dure-responder/releases/latest/download/dure-responder-aarch64-apple-darwin.tar.gz) | [GUI](https://github.com/dure-one/dure-responder/releases/latest/download/dure-responder-aarch64-linux-android.tar.gz) | [APK](https://github.com/dure-one/dure-responder/releases/latest/download/dure-responder-all-signed.apk) |

### Dure Sijang

| Arch | Windows | MacOS | Linux | Android |
|:-----|:-------:|:-----:|:-----:|:-------:|
| X86_64(AMD64) | [GUI](https://github.com/dure-one/dure-sijang/releases/latest/download/dure-sijang-x86_64.exe) | [GUI](https://github.com/dure-one/dure-sijang/releases/latest/download/dure-sijang-x86_64-apple-darwin.tar.gz) | [GUI](https://github.com/dure-one/dure-sijang/releases/latest/download/dure-sijang-x86_64-unknown-linux-musl.tar.gz) | [APK](https://github.com/dure-one/dure-sijang/releases/latest/download/dure-sijang-all-signed.apk) |
| I686(x86) | [GUI](https://github.com/dure-one/dure-sijang/releases/latest/download/dure-sijang-i686.exe) | - | - | - |
| AARCH64(ARM64) | [GUI](https://github.com/dure-one/dure-sijang/releases/latest/download/dure-sijang-aarch64.exe) | [GUI](https://github.com/dure-one/dure-sijang/releases/latest/download/dure-sijang-aarch64-apple-darwin.tar.gz) | [GUI](https://github.com/dure-one/dure-sijang/releases/latest/download/dure-sijang-aarch64-linux-android.tar.gz) | [APK](https://github.com/dure-one/dure-sijang/releases/latest/download/dure-sijang-all-signed.apk) |

## System Flow

### Consumer Journey
1. Search businesses via **Dure Sijang** app from **Dure One** directory
2. Consult/order through SMS, XMPP, Naver TalkTalk, KakaoTalk
3. Write reviews (Google Business, XMPP)

### Merchant Journey
1. Auto-install **Dure MyCart** and chat server via **Dure Installer**
2. Configure products/services in **Dure MyCart**
3. Advertise through **Dure One** directory
4. Automate SMS/messenger orders and generate payment links via **Dure Responder**

### Review Integration
- Google Business reviews → Service improvement
- XMPP reviews (microblogging/tweeting) → Service improvement
- ⚠️ Naver Smart Place: No API available
- ⚠️ KakaoTalk Business Store: No API available

### Consultation/Quote/Order Channels
- Naver TalkTalk → Product consultation
- KakaoTalk Business → Channel/chatbot consultation
- Dure Responder (SMS/XMPP) → Order automation

### Product Listing Platforms
- Google Merchant Center → Product display
- Google Search Console → Site registration
- Naver Search Advisor → Site registration
- Daum Webmaster Tools → Site registration

## License

Dual-licensed under Apache-2.0 OR MIT
