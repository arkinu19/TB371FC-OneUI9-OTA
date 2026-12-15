**[한국어](README.md)** · [English](docs/README.en.md) · [日本語](docs/README.ja.md) · [简体中文](docs/README.zh-CN.md) · [繁體中文](docs/README.zh-TW.md) · [Tiếng Việt](docs/README.vi.md) · [Русский](docs/README.ru.md)

![One UI 9.0 · TB371FC · Android 17](assets/banner.svg)

# TB371FC · One UI 9.0 OTA

Lenovo Xiaoxin Pad Pro 12.7 (2023) **TB371FC**에 설치된 비공식 One UI 9.0 ROM의 누적 업데이트를 배포합니다.

**[최신 OTA](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/latest)** · [버전별 변경 기록](docs/releases.md) · [ROM 설치 안내](https://github.com/arkinu19/TB371FC-OneUI9/blob/main/README.md)

> [!IMPORTANT]
> 순정 ZUI에서 처음 설치할 때는 OTA ZIP을 사용할 수 없습니다. 업데이트 전에 중요한 데이터를 다른 기기에 백업하세요. R10은 아직 배포되지 않았습니다.

## 업데이트 방법

1. R7 이상에서는 **설정 → 소프트웨어 업데이트**를 열고 공식 저장소를 선택하세요. R5나 R6를 사용 중이라면 먼저 ROM 설치 안내에서 현재 버전에 맞는 경로를 확인하세요.
2. 중간 버전을 건너뛰고 최신 누적판을 바로 설치할 수 있습니다. 대상 버전과 배터리 잔량을 확인하고, 설치와 재부팅이 끝날 때까지 전원을 끄지 마세요.
3. 부팅 후 설치 버전을 확인하세요. R8.2부터는 업데이트 앱에서 [버전별 기준](patch-catalogs)과 설치된 패치 상태를 비교할 수 있습니다.

## R9.3 · v26

[R9.3 릴리스](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/v26)는 R9부터 R9.2까지의 변경 사항을 포함합니다. Smart View 연결 호환성을 개선했고, 지원하는 화면에서는 1080p로 30fps 또는 60fps를 선택할 수 있습니다. HDCP를 지원하지 않아 DRM 보호 영상은 무선 미러링으로 재생할 수 없습니다.

## 수동 다운로드와 검증

릴리스의 **Assets**에서 `TB371FC_OneUI9.0_R9.3_v26_OTA.zip`을 받으세요. GitHub의 **Source code** 압축 파일은 설치용으로 사용할 수 없습니다. 다운로드 폴더에서 PowerShell로 확인하세요.

```powershell
Get-FileHash .\TB371FC_OneUI9.0_R9.3_v26_OTA.zip -Algorithm SHA256
```

v26 ZIP의 SHA-256은 `09b077237f45e56542fd53effadccd5fc2429c5e1415a04b12edf0862d3bc457`입니다. 값이 다르면 설치를 중단하세요.

## 문제 신고

**설정 → 소프트웨어 업데이트 → 버그 리포트**에 설치 버전, 재현 순서, 연결한 기기 모델을 적어 주세요. 진단 요청을 받으면 항목을 확인한 후 전송 여부를 선택하세요. 진단 파일과 개인 정보는 공개 게시판에 올리지 마세요.
