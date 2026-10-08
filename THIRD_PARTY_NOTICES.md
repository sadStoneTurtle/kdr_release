# 제3자 구성 요소 고지

김대리는 아래 오픈소스 소프트웨어와 인공지능 모델을 포함하거나 함께 사용합니다.
각 구성 요소에는 해당 라이선스가 적용됩니다(김대리 이용약관 제7조).

> 이 목록은 직접 의존하는 주요 구성 요소입니다. 각 구성 요소가 다시 의존하는
> 하위 패키지까지 포함한 전체 목록은 이후 버전에서 자동 생성해 함께 제공합니다.

## 인공지능 모델

김대리는 처음 실행할 때 아래 모델을 내려받아 사용자의 컴퓨터에서만 실행합니다.

| 구성 요소 | 권리자 | 라이선스 | 비고 |
|---|---|---|---|
| A.X 4.0 Light | SK Telecom | Apache License 2.0 | 대화·의도 정규화 모델. 커뮤니티 양자화본(GGUF)을 사용 |
| ax7bplanner-v3 | sadStoneTurtle | Apache License 2.0 | A.X 4.0 Light를 바탕으로 엑셀 작업 계획 수립용으로 **추가 학습(파인튜닝)하여 수정한 모델** |

Apache License 2.0 전문: [`LICENSES/Apache-2.0.txt`](LICENSES/Apache-2.0.txt)

## 실행 엔진

| 구성 요소 | 라이선스 | 비고 |
|---|---|---|
| Ollama | MIT License | 첫 실행 때 설치 마법사가 공식 배포처에서 내려받는다 |

## 데스크톱 앱 (Rust · Tauri)

| 구성 요소 | 라이선스 |
|---|---|
| Tauri 및 공식 플러그인(shell, dialog, updater, process) | MIT License 또는 Apache License 2.0 |
| serde, serde_json | MIT License 또는 Apache License 2.0 |
| reqwest | MIT License 또는 Apache License 2.0 |
| tokio | MIT License |
| rand | MIT License 또는 Apache License 2.0 |
| base64 | MIT License 또는 Apache License 2.0 |
| urlencoding | MIT License |

## 화면 (JavaScript)

| 구성 요소 | 라이선스 |
|---|---|
| React, React DOM | MIT License |
| Radix UI | MIT License |
| lucide-react | ISC License |
| zustand | MIT License |
| qrcode.react | ISC License |
| tailwind-merge, clsx | MIT License |
| class-variance-authority | Apache License 2.0 |

## 엑셀·AI 처리 엔진 (Python)

| 구성 요소 | 라이선스 |
|---|---|
| Python | Python Software Foundation License |
| FastAPI | MIT License |
| Uvicorn | BSD 3-Clause License |
| Pydantic | MIT License |
| HTTPX | BSD 3-Clause License |
| openpyxl | MIT License |
| xlwings | BSD 3-Clause License |
| Pillow | MIT-CMU License |
| keyring | MIT License |
| websockets | BSD 3-Clause License |
| pywin32 (Windows) | Python Software Foundation License |
| appscript (macOS) | Public Domain |
| PyInstaller 부트로더 | GPL 2.0 with Bootloader Exception |
| Nuitka 런타임 | Apache License 2.0 |
