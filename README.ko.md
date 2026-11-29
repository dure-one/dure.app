# 두레 생태계

🌐 **Languages:** [English](README.md) | [한국어](README.ko.md)

사업자와 고객을 연결하는 통합 서비스 생태계

## 서비스

| 서비스 | 목적 | URL |
|--------|------|-----|
| **두레원** | 사업자용 전화번호부 | [dure.one](https://dure.one) |
| **두레인스톨러** | 마이카트 & Prosody 클라우드 인스톨러 | [installer.dure.app](https://installer.dure.app) |
| **두레응답기** | SMS 자동응답기 | [responder.dure.app](https://responder.dure.app) |
| **두레시장** | 고객용 쇼핑 클라이언트 | [sijang.dure.app](https://sijang.dure.app) |
| **두레마이카트** | 쇼핑몰 솔루션 플랫폼 | [mycart.dure.app](https://mycart.dure.app) |

## 다운로드

### 두레인스톨러

| 아키텍처 | Windows | MacOS | Linux | Android |
|:--------|:-------:|:-----:|:-----:|:-------:|
| X86_64(AMD64) | [GUI](https://github.com/dure-one/dure-installer/releases/latest/download/dure-installer-x86_64.exe) | [GUI](https://github.com/dure-one/dure-installer/releases/latest/download/dure-installer-x86_64-apple-darwin.tar.gz) | [GUI](https://github.com/dure-one/dure-installer/releases/latest/download/dure-installer-x86_64-unknown-linux-musl.tar.gz) | [APK](https://github.com/dure-one/dure-installer/releases/latest/download/dure-installer-all-signed.apk) |
| I686(x86) | [GUI](https://github.com/dure-one/dure-installer/releases/latest/download/dure-installer-i686.exe) | - | - | - |
| AARCH64(ARM64) | [GUI](https://github.com/dure-one/dure-installer/releases/latest/download/dure-installer-aarch64.exe) | [GUI](https://github.com/dure-one/dure-installer/releases/latest/download/dure-installer-aarch64-apple-darwin.tar.gz) | [GUI](https://github.com/dure-one/dure-installer/releases/latest/download/dure-installer-aarch64-linux-android.tar.gz) | [APK](https://github.com/dure-one/dure-installer/releases/latest/download/dure-installer-all-signed.apk) |

### 두레응답기

| 아키텍처 | Windows | MacOS | Linux | Android |
|:--------|:-------:|:-----:|:-----:|:-------:|
| X86_64(AMD64) | [GUI](https://github.com/dure-one/dure-responder/releases/latest/download/dure-responder-x86_64.exe) | [GUI](https://github.com/dure-one/dure-responder/releases/latest/download/dure-responder-x86_64-apple-darwin.tar.gz) | [GUI](https://github.com/dure-one/dure-responder/releases/latest/download/dure-responder-x86_64-unknown-linux-musl.tar.gz) | [APK](https://github.com/dure-one/dure-responder/releases/latest/download/dure-responder-all-signed.apk) |
| I686(x86) | [GUI](https://github.com/dure-one/dure-responder/releases/latest/download/dure-responder-i686.exe) | - | - | - |
| AARCH64(ARM64) | [GUI](https://github.com/dure-one/dure-responder/releases/latest/download/dure-responder-aarch64.exe) | [GUI](https://github.com/dure-one/dure-responder/releases/latest/download/dure-responder-aarch64-apple-darwin.tar.gz) | [GUI](https://github.com/dure-one/dure-responder/releases/latest/download/dure-responder-aarch64-linux-android.tar.gz) | [APK](https://github.com/dure-one/dure-responder/releases/latest/download/dure-responder-all-signed.apk) |

### 두레시장

| 아키텍처 | Windows | MacOS | Linux | Android |
|:--------|:-------:|:-----:|:-----:|:-------:|
| X86_64(AMD64) | [GUI](https://github.com/dure-one/dure-sijang/releases/latest/download/dure-sijang-x86_64.exe) | [GUI](https://github.com/dure-one/dure-sijang/releases/latest/download/dure-sijang-x86_64-apple-darwin.tar.gz) | [GUI](https://github.com/dure-one/dure-sijang/releases/latest/download/dure-sijang-x86_64-unknown-linux-musl.tar.gz) | [APK](https://github.com/dure-one/dure-sijang/releases/latest/download/dure-sijang-all-signed.apk) |
| I686(x86) | [GUI](https://github.com/dure-one/dure-sijang/releases/latest/download/dure-sijang-i686.exe) | - | - | - |
| AARCH64(ARM64) | [GUI](https://github.com/dure-one/dure-sijang/releases/latest/download/dure-sijang-aarch64.exe) | [GUI](https://github.com/dure-one/dure-sijang/releases/latest/download/dure-sijang-aarch64-apple-darwin.tar.gz) | [GUI](https://github.com/dure-one/dure-sijang/releases/latest/download/dure-sijang-aarch64-linux-android.tar.gz) | [APK](https://github.com/dure-one/dure-sijang/releases/latest/download/dure-sijang-all-signed.apk) |

## 시스템 흐름

### 소비자 여정
1. **두레시장** 앱으로 **두레원**에서 원하는 업체 검색
2. SMS, XMPP, 네이버 톡톡, 카카오톡으로 상담/주문 진행
3. 리뷰 작성 (구글 비즈니스, XMPP)

### 사업자 여정
1. **두레인스톨러**로 **두레마이카트**와 채팅서버 자동 설치 및 관리
2. **두레마이카트**로 상품/서비스 구성
3. **두레원**을 통해 광고
4. **두레응답기**로 SMS/메신저 주문 자동화 및 결제 링크 생성

### 리뷰 연동
- 구글 비즈니스 리뷰 → 서비스 개선
- XMPP 리뷰 (마이크로블로깅/트위팅) → 서비스 개선
- ⚠️ 네이버 스마트플레이스: API 미제공
- ⚠️ 카카오톡 비즈니스 매장: API 미제공

### 상담/견적/주문 채널
- 네이버 톡톡 → 제품 상담
- 카카오톡 비즈니스 → 채널/챗봇 상담
- 두레응답기 (SMS/XMPP) → 주문 자동화

### 상품 진열 플랫폼
- 구글 판매자센터 → 상품 진열
- 구글 서치콘솔 → 사이트 등록
- 네이버 서치어드바이저 → 사이트 등록
- 다음 웹마스터 도구 → 사이트 등록

## 라이선스

Apache-2.0 또는 MIT 듀얼 라이선스
