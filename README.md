# 얼굴 누끼 (face_cutout)

사진에서 **얼굴(머리)만 남기고 배경을 투명하게** 만들어 주는 무료 Windows 프로그램입니다.
목·옷·배경은 지우고, 머리카락 결과 잔머리는 살려서 PNG로 저장합니다.

- 🔒 **인터넷 연결 없이 PC 안에서만 처리합니다.** 사진·결과·기록을 어디에도 보내지 않습니다.
- 💸 **무료입니다.** 광고·회원가입·결제가 없고, 회사·기관에서 업무용으로 써도 됩니다.
- 📦 **설치가 필요 없습니다.** 압축을 풀고 `face_cutout.exe`를 실행하면 됩니다.

🏠 홈페이지: HOMEPAGE_URL

> 이 저장소는 **완성된 프로그램(실행 파일)을 배포하는 곳**입니다. 내려받기는 [Releases](https://github.com/freeshadow80/face_cutout/releases/latest)에서 할 수 있습니다.

[English](#english)

---

## 내려받기

1. [**최신 버전 내려받기 (Releases)**](https://github.com/freeshadow80/face_cutout/releases/latest)에서 `face_cutout_v<버전>.zip`을 받습니다.
2. 압축을 풀고 폴더 안의 `face_cutout.exe`를 실행합니다.

| 항목 | 내용 |
|---|---|
| 운영체제 | Windows 10 / 11 (64비트) |
| 설치 | 필요 없음 (폴더째 지우면 제거 끝) |
| GPU | 있으면 자동 사용 (NVIDIA·AMD·Intel, 별도 설치 없음), 없으면 CPU로 처리 |
| 처리 시간 | GPU 사용 시 빠름 / CPU만 쓰면 사진 1장에 약 15~40초 |
| 지원 형식 | png, jpg, jpeg, bmp, webp, tif |

- 폴더 구조(`runtime\`, `models\`, `docs\`)를 그대로 두어야 합니다. exe만 따로 꺼내면 실행되지 않습니다.
- 대상 PC에 Visual C++ 재배포 패키지(x64)가 없으면 설치가 필요할 수 있습니다.

### 받은 파일 확인 (SHA-256)
각 릴리스 설명에 zip 파일의 SHA-256 값이 적혀 있습니다. PowerShell에서 아래 명령의 결과와 비교해 보세요.

```powershell
Get-FileHash .\face_cutout_v1.2.0.zip -Algorithm SHA256
```

### 처음 실행할 때 "Windows의 PC 보호" 창이 뜨면
코드 서명(인증서)이 없는 프로그램이라 Windows SmartScreen 경고가 나올 수 있습니다. 악성 코드가 발견됐다는 뜻이 아니라 "서명·평판 정보가 없는 앱"이라는 안내입니다.

- **[추가 정보] → [실행]** 을 누르면 됩니다. 한 번 실행하면 다시 묻지 않습니다.
- 미리 막으려면 압축을 풀기 전에 zip 파일 우클릭 → 속성 → **'차단 해제'** 체크 → [확인] 후 압축을 푸세요.
- 회사 PC에서 [실행] 버튼이 보이지 않으면 IT 담당자에게 허용을 요청하세요.

---

## 주요 기능

- **얼굴만 깔끔하게** — 목·옷·배경은 지우고, 모자·두건 같은 머리 착용물은 턱선 위까지 포함합니다.
- **머리카락 결까지** — 정밀 윤곽 처리로 잔머리와 머리카락 끝을 살립니다.
- **여러 명도 한 번에** — 단체 사진은 얼굴마다 따로 저장합니다(`원본이름_face1.png`, `_face2` …).
- **여러 장 한꺼번에** — 사진이나 폴더를 창에 끌어다 놓으면 차례로 처리해 자동 저장합니다.
- **저장 형식** — PNG(투명, 기본) / WebP(투명, 용량 작음) / 흰 배경 JPG(증명사진·문서용).
- **원본은 그대로** — 원본 해상도·색을 유지하고 새 파일로 저장합니다. 같은 이름이 있으면 덮어쓰지 않습니다.
- **위치 정보 보호** — 기본 설정에서는 결과에 촬영 정보·위치(GPS)를 남기지 않습니다.
- **자동 처리** — 감시 폴더를 지정하면 새로 들어오는 사진을 자동으로 처리합니다.
- **클립보드** — 화면 캡처 후 `Ctrl+V`로 바로 처리하고, 결과를 다시 클립보드로 복사해 바로 붙여넣을 수 있습니다.
- **Windows 연동** — 탐색기 우클릭 메뉴, 트레이 상주, Windows 시작 시 자동 실행.
- **화면 언어** — 한국어 · English · 日本語 · 中文(简体)

## 이럴 때 쓰면 좋아요

- 어린이집·유치원 아이들 사진에서 얼굴만 따서 알림장·앨범·게시물 꾸미기
- 프로필·명함·안내문에 쓸 얼굴 이미지 만들기
- 단체 사진에서 사람별 얼굴 한꺼번에 오려 내기
- 발표 자료·포스터에 투명 배경 얼굴 넣기

## 사용 방법

1. `face_cutout.exe`를 실행합니다.
2. 사진(여러 장 또는 폴더)을 창에 끌어다 놓거나 **[＋ 사진 추가]** 를 누릅니다.
3. 처리가 끝나는 즉시 저장 폴더(기본 `내 사진\FaceCutout`)에 저장됩니다.

자세한 사용법은 프로그램의 **[❓ 도움말]** 또는 zip 안의 `docs\README.md`를 참고하세요.

---

## 사용 조건 (요약)

**할 수 있어요**
- 개인·회사·학교·어린이집 등 누구나 무료로 사용 (업무용 포함, 설치 대수 제한 없음)
- 만든 결과 이미지는 자유롭게 사용 (상업적 용도 포함)
- 받은 그대로 회사·기관 안에서 임직원에게 나눠 쓰기
- 이 저장소나 홈페이지 주소 알려 주기

**할 수 없어요**
- 프로그램 판매·대여, 유료 서비스·제품에 넣기
- 다른 사이트·자료실에 다시 올리기
- 프로그램 수정·역설계

프로그램은 **실행 파일(바이너리)로만 배포합니다.** 전체 조건은 [LICENSE.txt](LICENSE.txt)(zip 안의 `docs\LICENSE.txt`와 같음)에 있으며, 한국어 원문이 기준입니다.

함께 들어 있는 AI 모델과 구성요소(MediaPipe, YuNet, BiRefNet, MODNet, ONNX Runtime, DirectML 등)는 각자의 라이선스를 따르며, 고지 내용은 zip 안의 `docs\notices\` 폴더에 있습니다. 포함된 모델의 사용 조건에 따라 **감시·신원 확인이나 사람의 생명과 관련된 판단에는 사용할 수 없습니다.**

## 문의

- 버그 제보·제안: 이 저장소의 [Issues](https://github.com/freeshadow80/face_cutout/issues)

개인이 만들어 무료로 나누는 프로그램이라 답변이 늦을 수 있습니다.

---

<a id="english"></a>
## English

**Face Cutout** is a free Windows program that keeps only the face (head) in a photo and makes the background transparent.

- 🔒 **Works offline on your PC.** Photos, results and logs are never sent anywhere.
- 💸 **Free** — no ads, no sign-up, no payment. Companies and organizations may use it too.
- 📦 **No installation** — unzip and run `face_cutout.exe`.
- Windows 10 / 11 (64-bit). Uses the GPU automatically if available (DirectML), otherwise the CPU.
- UI languages: 한국어 · English · 日本語 · 中文(简体)

**Download:** [Latest release](https://github.com/freeshadow80/face_cutout/releases/latest). Each release lists the SHA-256 of the zip file.
If Windows shows "Windows protected your PC", click **More info → Run anyway** (the program is not code-signed).

**Terms (summary):** free to use for anyone, including commercial use of the result images and sharing unchanged copies within your organization. You may not sell it, include it in paid products, re-upload it to other sites, or modify/reverse-engineer it. The program is distributed as an executable (binary) only. See [LICENSE.txt](LICENSE.txt) (the Korean text prevails). It may not be used for surveillance, identity recognition, or decisions affecting human life.

**Contact:** [Issues](https://github.com/freeshadow80/face_cutout/issues)
