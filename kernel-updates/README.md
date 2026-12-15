## TB371FC One UI 9 · R10 커널 업데이트

R10의 **OTA 앱 → 커널 설정**에서 사용합니다. [서명 목록](https://github.com/arkinu19/TB371FC-OneUI9-OTA/blob/main/kernel-updates/kernel_manifest.kmi)과 [설치 패키지](https://github.com/arkinu19/TB371FC-OneUI9-OTA/releases/tag/kernel-ota-2)는 정식 OTA 저장소에서 제공합니다. ROM과 커널 버전은 따로 관리됩니다. ROM을 업데이트해도 현재 커널은 유지됩니다.

| 커널 | 패키지 |
|---|---|
| OneUI9-Original | TB371FC-stock.kota |
| OneUI9-Optimized | TB371FC-nonroot.kota |
| OneUI9-KSU-Original | TB371FC-ksu.kota |
| OneUI9-KSU-Optimized | TB371FC-ksunext.kota |

- **커널 업데이트 확인**을 누르면 R10 QA10 기준으로 두 Original에서는 Optimized 두 종류를 선택할 수 있습니다. Optimized에서는 현재 종류의 새 버전을 확인합니다. **커널 변경**에는 나머지 세 종류가 표시됩니다.
- 이번에 갱신한 OneUI9-Optimized의 음성 호출에는 R10 QA09 이후의 호출어 서비스와 호출어 관리 1.21이 필요합니다. KSU 모듈 없이 동작합니다. 나머지 세 패키지는 이전과 같습니다.
- TB371FC용 커널 설치 서비스가 포함된 R10에서만 사용하세요. R9.3에서는 먼저 호환되는 R10 ROM이 필요합니다. 일반 ROM OTA 폴더에 커널 파일을 넣지 마세요.
- 데이터를 백업하고 PC 복구 수단을 준비하세요. 외부 전원을 연결하고 배터리가 60%를 넘는 상태에서 첫 잠금 해제 후 2분 이상 기다리세요. 기록 도중 전원이 끊기면 부팅에 실패할 수 있습니다.
- 기록과 검증이 끝나면 **지금 재부팅**을 눌러 적용합니다. **이전 커널로 되돌리기**를 누르면 방금 한 변경이 취소됩니다. 검증에 실패하면 재부팅하지 마세요.
- 실기기에서는 r43 한 대로 두 Optimized 간 전환과 음성 호출을 확인했습니다. 다른 설치 기반은 PC에서 검사했습니다.

## English

Use Kernel settings on a compatible TB371FC One UI 9 R10 ROM. The kernel catalog and ROM updates are independent. In QA10, both Original variants offer both Optimized kernels under Check for kernel updates. Optimized variants check for newer versions of their current kernel. Change kernel lists the other three variants.

Back up your data, prepare PC recovery, connect power, charge above 60% and wait two minutes after the first unlock. Restart only after a verified write. Reverting cancels the change. Hardware testing covered one r43 tablet. Other installation bases were checked offline.
