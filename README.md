![Platform](https://img.shields.io/badge/platform-MacOS-6d9fba) [![Release](https://img.shields.io/badge/Release-V1.0-fc1ba6)](https://github.com/yoons100/Accsoon-DNS-Helper/releases) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://github.com/yoons100/Accsoon-DNS-Helper/blob/main/LICENSE)

## Accsoon DNS Helper

<img width="1321" height="594" alt="dns" src="https://github.com/user-attachments/assets/6b61f743-1d3b-47fc-96ce-2247a2e648c6" />

**Accsoon DNS Helper**는 macOS에서 Accsoon SEE를 사용할 때 네트워크 안정성을 보조하기 위한 DNS 유틸리티입니다.

Accsoon SEE가 실행되면 Accsoon 송신기 네트워크를 감지해 로컬 DNS Resolver를 자동으로 활성화하고, SEE 사용이 끝나면 기존 DNS 설정을 자동으로 복원합니다.

주요 기능:

* Accsoon SEE 실행/종료 자동 감지
* Accsoon 네트워크 자동 감지
* Local DNS Resolver 자동 활성화
* SEE 종료 후 기존 DNS 자동 복원
* 유선 인터넷 + Accsoon Wi-Fi 동시 연결 지원
* 메뉴바 상태 표시
* 관리자 권한 Helper를 통한 안전한 DNS 설정 및 복구

**첫 실행 시**
- Accsoon DNS Helper는 DNS 설정을 안전하게 변경·복원하기 위해 **관리자 권한 승인**이 필요합니다.  
- 또한 macOS의 **로그인 항목 및 백그라운드 앱 허용**에서 Accsoon DNS Helper를 활성화해야 합니다.

<img width="827" height="673" alt="dns_setup" src="https://github.com/user-attachments/assets/de8bfde3-b472-4aea-8a56-e2cd7cdec825" />


### 사용 방법

1. `Accsoon DNS Helper.app`을 **Applications 폴더**에 설치하고 실행합니다.
2. Mac을 Accsoon 송신기 Wi-Fi에 연결합니다.
3. Accsoon SEE를 실행하면 DNS Resolver가 자동으로 `Active` 상태가 됩니다.
4. Accsoon SEE를 사용합니다.
5. SEE가 완전히 종료되면 DNS는 자동으로 원래 설정으로 복원됩니다.

**참고**  
Accsoon SEE는 화면을 닫거나 종료 명령을 실행한 뒤에도 내부 세션과 메인 프로세스가 완전히 종료되기까지 약 **30~40초**가 걸릴 수 있습니다.  
Accsoon DNS Helper는 SEE 세션이 완전히 종료된 것을 확인한 후 DNS를 원래 설정으로 복원합니다.  
따라서 SEE 종료 직후 잠시 DNS Resolver가 `Active`로 표시되는 것은 정상입니다.


**팁**  
Accsoon SEE 앱 없이 **독립적으로 영상 프리뷰, Syphon 출력, DNS Helper 기능을 통합해 사용할 수 있는 `Accsoon Bridge` 앱**은 아래 GitHub에서 받을 수 있습니다.

[https://github.com/yoons100/Accsoon-Bridge](https://github.com/yoons100/Accsoon-Bridge)

---

## Accsoon DNS Helper

**Accsoon DNS Helper** is a macOS utility designed to improve network stability when using Accsoon SEE.

When Accsoon SEE is running, the app automatically detects the Accsoon transmitter network and activates a local DNS Resolver. When SEE is fully closed, the original DNS configuration is automatically restored.

Key features:

* Automatic Accsoon SEE launch/exit detection
* Automatic Accsoon network detection
* Automatic Local DNS Resolver activation
* Automatic DNS restoration after SEE exits
* Supports wired Internet and Accsoon Wi-Fi simultaneously
* Menu bar status indicator
* Safe DNS configuration and recovery through a privileged helper

**First Launch**  
- Accsoon DNS Helper requires **administrator authorization** to safely modify and restore DNS settings.  
- You must also allow Accsoon DNS Helper under macOS **Login Items & Background Apps** so its helper service can run properly.

### How to Use

1. Install `Accsoon DNS Helper.app` in the **Applications** folder and launch it.
2. Connect your Mac to the Accsoon transmitter Wi-Fi.
3. Launch Accsoon SEE. The DNS Resolver will automatically become `Active`.
4. Use Accsoon SEE normally.
5. When SEE has fully exited, the original DNS configuration will be restored automatically.

**Note**  
Accsoon SEE may take approximately **30–40 seconds** to fully close its internal session and main process after the window is closed or the app is asked to quit.  
Accsoon DNS Helper waits until the SEE session has completely ended before restoring the original DNS configuration.  
Therefore, it is normal for the DNS Resolver to remain `Active` briefly after closing SEE.

**Tip**  
If you prefer a standalone solution without using the Accsoon SEE app, **`Accsoon Bridge` combines video preview, Syphon output, and DNS Helper functionality in a single application.**

Available on GitHub:
[https://github.com/yoons100/Accsoon-Bridge](https://github.com/yoons100/Accsoon-Bridge)

---
