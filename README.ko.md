# Fire HD 8 (2018, 8세대, karnak) LineageOS 24.0

[English](README.md) | **한국어**

아마존 Fire HD 8 2018(8세대, 코드명 karnak)용 **비공식 LineageOS 24.0(Android 17)** 빌드입니다. 빌드 파일은 이 저장소의 **Releases**에 있습니다. 이전 LineageOS 23.2(Android 16) 빌드도 Releases에 남아 있습니다.

실험용 빌드입니다. 개인 태블릿 한 대에서만 시험했습니다.

## 되는 것과 안 되는 것

| 되는 것 | 확인하지 못한 것 |
|---|---|
| 화면, 터치 | 유선 이어폰과 블루투스 오디오에서의 Dolby |
| Wi-Fi(24.0-20261210부터 소스에서 빌드한 드라이버) | 소스에서 빌드한 블루투스 드라이버(24.0-20261210)로 블루투스 오디오·키보드·마우스 |
| 블루투스: 켜기, 페어링, 오디오(블루투스 스피커로 확인, 24.0-20261207부터) | |
| 블루투스 키보드와 마우스 | |
| 전면·후면 카메라, 사진과 동영상(후면 카메라를 앱에 알리는 것은 24.0-20261207부터) | |
| 파일 전송(MTP)과 다른 USB 모드(24.0-20261207부터) | |
| 스피커 소리, Fire OS의 Dolby 튜닝 포함(Dolby Atmos, 24.0-20261209부터) | |
| 유선 이어폰(24.0-20261208부터) | |
| 마이크(동영상 녹화로 확인) | |
| 가속도·조도 센서 | |
| 배터리, USB 충전 | |
| 하드웨어 영상 디코딩(SOOP·치지직 방송 시청 확인) | |
| 기본 업데이터로 OTA 업데이트(24.0-20261206부터) | |
| 충전 제어: 한도에서 충전을 멈추고 그동안 충전기 전원으로 동작(24.0-20261210부터) | |
| 배터리 정보: 설계 용량과 최대 용량(24.0-20261210부터, 최대 용량은 용량표에서 얻은 추정값이며 닳은 정도를 잰 값이 아님) | |
| 직접 추가한 MindTheGapps 17 arm으로 Google 앱(24.0-20261212부터) | Google 앱을 설치한 상태의 OTA 업데이트 |

- 23.2 빌드 사용자들이 XDA에 알려 준 블루투스, MTP, 후면 카메라 문제는 24.0-20261207에서, 유선 이어폰은 24.0-20261208에서 고쳤습니다. 재생을 멈출 때마다 블루투스 헤드셋이 끊기던 문제는 24.0-20261209에서 고쳤습니다. 자세한 내용은 릴리스 노트에 있습니다.
- 24.0-20261209부터 Dolby Atmos(설정 → 소리 → Dolby Atmos)가 기본으로 켜져 있어, 스피커에 Fire OS와 같은 Dolby 튜닝이 적용됩니다. 이전 빌드에는 Dolby 처리가 없어서 스피커 소리가 작았습니다. 원래 소리를 원하시면 거기서 끄세요.
- 24.0-20261210부터 앱 화면이 다시 하드웨어 오버레이를 써서 스크롤이 더 부드럽습니다(23.2 빌드부터 검은 번쩍임을 피하려고 GPU로 합성했었습니다). Wi-Fi, 블루투스, WMT 커널 모듈은 Fire OS 모듈 대신 이 커널에 맞춰 소스에서 빌드합니다.
- Google Play 서비스는 들어 있지 않습니다. 앱은 F-Droid나 Aurora Store로 설치할 수 있습니다.
- 24.0-20261212부터 커널이 MindTheGapps 17이 Google Play 서비스에 쓰는 EROFS 이미지를 읽을 수 있어서, Google 앱을 직접 추가할 수 있습니다. MindTheGapps 17의 arm64가 아니라 **arm** 패키지를 쓰고(이 태블릿의 Android는 32비트입니다), TWRP에서 ROM 다음에, 첫 부팅 전이나 데이터 초기화 직후에 설치하세요. 태블릿 한 대에서 Google Play 서비스가 시스템 권한 앱으로 돌고 Play 스토어가 동작하는 것을 확인했습니다. RAM이 1.5 GB라서 Google 앱을 넣으면 태블릿이 느려지고 백그라운드 앱이 더 자주 닫힙니다.

## 영상 해상도

- 하드웨어 영상 디코더는 **1920x1088까지** 지원합니다.
- SOOP과 치지직 앱은 1440p를 제공하는 방송에서도 하드웨어 디코더를 쓰도록 디코더 크기를 1080p로 제한했습니다.
- 1440p 화질을 직접 고르면 소프트웨어 디코더로 넘어가 매우 느립니다(초당 1~5프레임). **1080p 이하를 고르세요.** 1080p로 다시 고르면 방송을 나가지 않아도 10초쯤 뒤 하드웨어 디코더로 돌아옵니다.

## 설치 전에 필요한 것

- **부트로더 언락과 TWRP**가 이미 되어 있어야 합니다. Fire OS 버전에 따라 케이스를 열고 테스트 포인트를 단락시키는 하드웨어 작업(amonet)이 필요합니다. [XDA의 karnak amonet 언락 가이드](https://xdaforums.com/t/unlock-root-twrp-unbrick-fire-hd-8-2018-karnak-amonet-3.3963496/)를 따르세요. 이 저장소에는 언락 도구나 TWRP가 없습니다.
- Fire OS나 다른 ROM에서 넘어올 때는 **데이터 초기화가 필요**합니다. 중요한 파일은 먼저 PC로 옮겨 두세요.
- 비공식 빌드이며 AOSP test-keys로 서명되어 있습니다. 사용에 따른 책임은 사용자에게 있습니다.

## 설치

1. TWRP로 부팅합니다.
2. **Wipe → Advanced Wipe**에서 Dalvik/ART Cache, Cache, Data를 지웁니다(다른 ROM에서 넘어올 때).
3. ROM zip을 태블릿에 복사한 뒤 **Install**로 설치합니다. 또는 **Advanced → ADB Sideload**를 켜고 PC에서 `adb sideload lineage-24.0-<날짜>-UNOFFICIAL-karnak.zip`을 실행합니다.
4. **Reboot → System**. 첫 부팅은 몇 분 걸립니다.

ROM zip은 boot, system, vendor 파티션만 씁니다. TWRP(recovery)는 그대로 남습니다.

## 업데이트

TWRP에서 새 ROM zip을 설치하면 데이터는 그대로 남습니다. 설치 뒤 Dalvik/ART Cache만 지우면 됩니다. 이 저장소의 23.2 빌드에서 24.0으로도 데이터를 유지한 채 올릴 수 있습니다. Android에서 `adb reboot recovery`로 TWRP에 바로 들어갈 수 있습니다.

## OTA 업데이트

24.0-20261206 빌드부터는 LineageOS 기본 **업데이터**가 이 저장소의 새 릴리스를 찾아 태블릿에서 바로 설치합니다.

- **설정 → 시스템 → 업데이터**에서 새 빌드를 확인하고 내려받은 뒤 설치를 누릅니다. 태블릿이 TWRP로 재부팅해 zip을 스스로 설치하고 다시 켜집니다(시험에서는 재부팅부터 다시 켜지기까지 4분쯤 걸렸습니다). 데이터는 그대로 남습니다.
- OTA를 지원하는 첫 빌드(24.0-20261206)는 위의 방법대로 TWRP에서 한 번 직접 설치해야 합니다. 그보다 이전 빌드의 업데이터는 이 저장소를 찾지 못합니다.
- 업데이터는 이 저장소의 [`ota/karnak.json`](ota/karnak.json) 목록을 읽습니다. 새 릴리스를 올릴 때 이 목록도 함께 고칩니다.
- 모든 빌드가 같은 키(AOSP test-keys)로 서명되어 있어 데이터를 지우지 않고 덮어 설치됩니다.
- TWRP가 설치를 시작하지 않고 메인 화면에 머물면 **Install**에서 `/data/lineageos_updates/` 폴더의 zip을 직접 골라 설치하세요.
- 설치 중에 꺼지지 않도록 충전기를 연결해 두세요.

## USB 디버깅

adb를 쓰려면 설정 → 태블릿 정보 → 빌드 번호를 7번 눌러 개발자 옵션을 켜고, 개발자 옵션에서 USB 디버깅을 켠 뒤 화면에 뜨는 허용 창에서 허용을 누르세요.

## 소스

각 릴리스에 GPL 소스를 함께 올립니다.

- `sources-*-karnak.zip`: 이 빌드에서 바꾼 소스입니다. 프로젝트마다 `git format-patch` 패치가 있고, `PROJECTS.tsv`에 원본 저장소 주소와 기준 커밋이 있습니다. 기반은 LineageOS 24.0과 GitHub mt8163 조직의 karnak 트리(device/amazon/karnak, kernel 4.9, vendor, hardware/amazon, lineage-23.2 브랜치)입니다.
- `kernel-amazon-karnak-*.tar.xz`: 빌드에 쓴 커널 전체 소스입니다(24.0부터).
- `mt66xx-modules-src-*.tar.xz`(24.0-20261210부터): vendor 이미지에 들어가는 Wi-Fi, 블루투스, WMT 커널 모듈의 소스와 빌드 명령입니다.
- 그 밖의 vendor 이미지 Amazon/MediaTek 블롭은 이 소스로 빌드하지 않습니다. 그 GPL 부분은 Amazon의 Fire 태블릿 소스 코드 페이지(Fire HD 8 8세대)에 있습니다.

## 감사

- LineageOS 프로젝트.
- 이 포트의 바탕이 된 karnak device, kernel, vendor, hardware 트리를 만든 [mt8163](https://github.com/mt8163) 팀과 기여자들(488315, bengris32, R0rt1z2 외).
- amonet을 만든 k4y0z와 xyz\`.
- Wi-Fi·블루투스 드라이버를 빌드하는 MediaTek 연결 모듈 소스(WMT, Wi-Fi, 블루투스)를 공개한 [amazon-oss](https://github.com/amazon-oss) 프로젝트.
- Dolby manager 앱을 만든 AOSPA(Paranoid Android) 프로젝트(Apache-2.0).
- 문제를 알려 준 XDA 사용자들.
