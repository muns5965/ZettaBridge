# ZettaBridge — Android 17용 StyleTap 포팅

**한국어** · [English](README.md) · [원본 ZettaBridge README](docs/README-original.md)

> **실험 중인 비공식 포크입니다.** StyleTap 또는 ZettaBridge의 공식 배포판이 아닙니다.

32비트 전용 Palm OS 에뮬레이터 **StyleTap 0.8.0034**를 64비트 전용 **Android 17** 휴대폰에서 루팅 없이 실행하는 것이 목표입니다. 32비트 네이티브 코드는 [ZailoxTT/ZettaBridge](https://github.com/ZailoxTT/ZettaBridge)가 변환합니다.

## 브랜치

| 브랜치 | 내용 |
| --- | --- |
| `main` | 2026-10-01 시점의 원본 코드. **StyleTap 수정은 아직 없음** |
| [`feature/styletap-android17`](https://github.com/muns5965/ZettaBridge/tree/feature/styletap-android17) | StyleTap 포팅 작업본 |

StyleTap 수정은 실기기 검증을 마친 뒤 `main`에 병합합니다. 원본의 [v0.1.1](https://github.com/ZailoxTT/ZettaBridge/releases/tag/v0.1.1) 변경은 아직 `main`에 반영하지 않았습니다.

## 현재 상태

2026-10-26 작업본(`732982e`) 기준입니다.

| 항목 | 상태 |
| --- | --- |
| 디버그 APK 빌드, StyleTap 가져오기 | 확인 |
| `libStyleTap.so` 로딩, JNI 메서드 18개 등록 | 확인 |
| StyleTap 시작, Palm 화면 표시, 펜·영문 입력 | 실기기 확인 |
| 한글 입력 | **미지원.** StyleTap 자체의 문자 처리 문제로 멈춤 |
| 한글 입력 시 멈춤을 막는 필터 | 구현, 실기기 결과 대기 |
| 네트워크 주소 조회(`SIOCGIFCONF`) | 구현, 실기기 결과 대기 |
| Web Tools 접속 | 미검증 |

필터는 한글을 입력해 주는 기능이 아니라, 한글이 StyleTap에 전달되지 않게 막는 기능입니다.

## 설치와 시험

1. [디버그 APK Actions](https://github.com/muns5965/ZettaBridge/actions/workflows/styletap-debug-apk.yml)에서 `feature/styletap-android17`의 성공한 빌드를 내려받습니다.
2. ZettaBridge를 설치하고, 합법적으로 확보한 StyleTap APK를 가져와 실행합니다.
3. 문제가 생기면 StyleTap 항목을 길게 눌러 **Last run report**를 복사합니다. ADB는 필요 없습니다.

디버그 APK는 빌드마다 서명이 달라 업데이트가 거부될 수 있습니다. 앱을 삭제하면 저장된 데이터도 지워집니다.

StyleTap APK와 네이티브 라이브러리는 이 저장소에 포함하지 않습니다.

## 원본 문서와 라이선스

- 원본 README: [영어](docs/README-original.md) · [러시아어](docs/README-original.ru.md)
- 원저작자: [ZailoxTT](https://github.com/ZailoxTT)
- 원본 라이선스가 그대로 적용됩니다: PolyForm Noncommercial 1.0.0 및 PolyForm Perimeter 1.0.1([LICENSE](LICENSE))
