<div align="center">

# PC클린 · PCClean

**게임이 왜 끊기는지 찾아 주는 무료 Windows 최적화 프로그램**

FPS 분석부터 발열·병목 진단, 효과가 확인된 것만 고치는 원클릭 최적화와 되돌리기까지.

Find out why your games stutter — FPS and bottleneck reports, and one-click fixes that can be undone.

[**⬇ 다운로드 (Windows 10/11, 64비트)**](https://github.com/haruna404/PCclean-Public/releases/latest/download/PCClean-win-Setup.exe)
 · [모든 버전](https://github.com/haruna404/PCclean-Public/releases)
 · [English](#english)

<img src="images/game-report.png" alt="게임 리포트 화면" width="820">

</div>

## 이런 프로그램이에요

- **게임 리포트** — 한 판이 끝나면 평균 FPS·1% 최저·끊김 횟수·CPU·그래픽·온도를 그래프로 보여 주고, 무엇이 발목을 잡았는지(병목) 알려 줘요.
- **최적화 전후 비교** — 같은 게임의 지난 판과 나란히 놓고 “평균 FPS 78 → 92”처럼 숫자로 보여 줘요. 정말 빨라졌는지 바로 알 수 있어요.
- **원클릭** — 버튼 한 번이면 10초 동안 설정·시작 프로그램·지금 CPU를 먹는 프로그램·지난 게임 리포트를 살펴보고, 고칠 것과 직접 하면 좋은 것을 나눠 보여 줘요. 고친 건 **한 번에 되돌릴 수 있어요.**
- **게임 부스트** — 게임이 켜지면 전원 모드를 최고 성능으로 바꾸고 골라 둔 프로그램을 닫았다가, 게임이 꺼지면 원래대로 돌려요.
- **점검** — 자동 실행 프로그램과 설정을 살펴봐요. 프로그램마다 ‘이게 뭐예요?’, ‘끄면 어떻게 돼요?’ 설명이 붙어 있어요 (111개).
- **정리** — 임시 파일, Windows 업데이트 찌꺼기, 오류 보고서를 지워요. 일주일 넘은 파일만 지워요.
- **진단 · 모니터** — CPU·메모리·디스크·온도를 재서 느려지는 원인을 순서대로 알려 줘요.
- **한국어 / English** — 왼쪽 메뉴 아래 지구본 버튼으로 바꿔요.

<img src="images/oneclick.png" alt="PC클린 원클릭 화면" width="820">

## 안전하게 만들었어요

- **바꾼 설정은 전부 기록되고, ‘기록’ 탭에서 하나씩 되돌릴 수 있어요.** ‘정리’로 지운 임시 파일은 되돌릴 수 없어요 (그래서 일주일 넘은 것만 지워요).
- 게임 파일과 게임 프로세스는 건드리지 않고, 게임에 코드를 넣지도 않아요. 그래서 안티치트와 부딪힐 일을 줄였어요.
- 메모리 ‘청소’, 레지스트리 ‘튜닝 팩’처럼 효과가 확인되지 않은 기능은 일부러 넣지 않았어요.
- 원클릭은 디스코드·OBS 같은 프로그램을 닫지 않고, 백신·드라이버는 어떤 기능도 건드리지 않아요.
- 내 PC 정보를 어디에도 보내지 않아요. PC클린이 직접 인터넷에 접속하는 건 새 버전 확인뿐이에요 (끌 수 있어요).
  드라이버 받는 곳·프로그램 검색·문제 알리기 버튼은 누르면 브라우저로 그 페이지를 열어 줄 뿐이에요.

## 설치

1. 위의 **다운로드**를 눌러 `PCClean-win-Setup.exe`를 받아요.
2. 더블클릭하면 몇 초 만에 설치되고 켜져요. 관리자 권한은 필요 없어요.
3. 파란 **‘Windows의 PC 보호’** 창이 뜨면 **추가 정보 → 실행**을 눌러요.
   아직 유료 코드 서명 인증서가 없어서 뜨는 창이에요.

**업데이트:** 새 버전이 나오면 프로그램 위쪽에 알림이 떠요. ‘업데이트’를 누르면 바뀐 부분만 받아요.
**제거:** Windows 설정 → 앱 → 설치된 앱 → PC클린 → 제거.

## 측정 도우미 (선택)

CPU·GPU 온도와 게임 FPS는 Windows가 일반 프로그램에 알려 주지 않아서, 설정 탭에서 켤 수 있는 작은 도우미 서비스가 대신 읽어 와요.

- 켤 때 관리자 확인 창이 한 번 떠요.
- **읽기만 하고**, FPS는 Windows가 남기는 화면 기록(DirectX)을 세는 방식이라 게임에 아무것도 넣지 않아요.
- Vulkan·OpenGL로 그리는 게임은 FPS를 잴 수 없어요.

## 자주 묻는 질문

**백신이 경고해요.** 서명이 없는 새 프로그램이라 그럴 수 있어요. 받은 파일이 이 페이지의 Releases에서 온 건지 확인해 주세요.

**FPS가 정말 오르나요?** 원클릭은 효과가 확인된 것만 바꿔요. 그래픽이 이미 한계까지 일하는 게임(리포트에 ‘병목: 그래픽’)은 게임 그래픽 옵션을 낮추는 게 가장 효과가 커요. 리포트가 그 방법도 알려 줘요.

**문제가 생겼어요.** [Issues](https://github.com/haruna404/PCclean-Public/issues)에 남겨 주세요. 설정 → ‘기록 폴더 열기’의 `log.txt`를 같이 올려 주시면 빨리 찾을 수 있어요.

---

<a id="english"></a>

## English

**PCClean** is a Windows optimizer for gamers that finds what is slowing your PC down and fixes only what is proven to help. Every setting it changes is recorded and can be undone (deleted temporary files cannot come back).

<img src="images/english.png" alt="PCClean in English" width="820">

- **Game reports** — average FPS, 1% low, stutters, CPU, GPU, temperatures and the bottleneck, after every match.
- **Before / after** — puts a match next to your last one of the same game (“average FPS 78 → 92”), so you can see whether it really got faster.
- **One-click** — looks at settings, startup programs, busy programs and your last game report, then fixes the ticked items. *Undo all* puts them back.
- **Game boost** — best-performance power mode and closing chosen apps while a game runs, restored when it ends.
- **Check · Clean · Diagnose · Monitor** — startup programs with plain explanations, safe cleanup of old temporary files, and live measurements.
- Never touches game files or processes and injects nothing (so anti-cheat trouble is unlikely), no "memory cleaners" or registry tweak packs. PCClean itself only goes online to check for updates; driver, search and report buttons just open a page in your browser.

**Install:** download [`PCClean-win-Setup.exe`](https://github.com/haruna404/PCclean-Public/releases/latest/download/PCClean-win-Setup.exe) and run it (Windows 10/11, 64-bit, no admin rights needed). If SmartScreen appears, choose *More info → Run anyway* — the app is not code-signed yet. Switch the language with the globe button at the bottom of the left menu.

Questions and bug reports: [Issues](https://github.com/haruna404/PCclean-Public/issues).
