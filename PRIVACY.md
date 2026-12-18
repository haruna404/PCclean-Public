# PC클린이 다루는 정보 (개인정보 안내)

> 한 줄 요약: **광고도, 사용 통계 수집도 없어요.** 게임 기록과 설정은 내 PC에만 저장해요. 인터넷에는 아래 표에 적은 때에만 연결해요.

## 인터넷에 연결하는 때 (이것뿐이에요)

| 언제 | 어디로 | 무엇을 | 끄는 법 |
|---|---|---|---|
| 새 버전 확인 | GitHub (이 저장소의 릴리스) | “가장 새 버전이 몇이에요?”만 물어봐요. 내 정보는 안 보내요 | 설정 › 업데이트 › ‘새 버전이 나왔는지 알아서 확인하기’ 끄기 |
| 업데이트를 눌렀을 때 | GitHub | 새 버전 파일을 받아요. 받은 파일은 SHA-256으로 진짜인지 확인해요 | 누르지 않으면 안 받아요 |
| 진단 탭 ‘Windows 업데이트에서 확인’을 눌렀을 때 | Microsoft Windows 업데이트 | Windows가 하는 것과 같은 드라이버 찾기예요. PC클린이 따로 보내는 건 없어요 | 누를 때만 |
| 인터넷 품질 재기 (켠 사람만) | 내가 고른 주소 (예: 1.1.1.1)와 우리 집 공유기 | 핑(아주 작은 확인 신호)만 보내요. 주소를 이름(예: google.com)으로 적으면 그 이름을 IP로 바꾸는 DNS 조회도 한 번 해요 | 처음엔 꺼져 있어요 |
| ‘검색해 보기’를 눌렀을 때 | Google 검색 | 그 프로그램 이름으로 검색 페이지를 열어요 | 누를 때만 |
| ‘문제 알리기’를 눌렀을 때 | GitHub 새 이슈 페이지 | 버전, PC 사양(제조사·모델·CPU·그래픽·메모리·Windows 버전), 관리자 권한 여부, 측정 도우미 여부, 화면 언어가 미리 적힌 페이지가 열려요. 이 사양은 페이지 주소에 담겨 GitHub에 전해지고, **누구나 보는 글로 올라가는 건 내가 ‘Submit’을 눌렀을 때**예요 | 누를 때만 |
| 드라이버 받는 곳 열기 | 제조사 공식 사이트 | 그 사이트를 브라우저로 열어요 | 누를 때만 |

광고, 사용 통계, 분석 도구는 **없어요.**

## 내 PC에 남기는 것

측정 도우미의 오류 기록만 빼고 모두 `%LOCALAPPDATA%\GameTuner` 폴더에 있어요 (설정 › 정보 › ‘기록 폴더 열기’).

| 파일 | 내용 | 얼마나 |
|---|---|---|
| settings.json | 설정 | 하나 |
| history.json | PC클린이 바꾼 설정과 되돌리기 정보 | 되돌린 기록은 최근 300개까지 |
| game-sessions.json | 게임 리포트 (FPS·온도·CPU 등 숫자) | 최근 30판 |
| play-log.json | 판마다 숫자 몇 개 (플레이 시간·평균 FPS) | 2000판 |
| pc-changes.json | Windows 업데이트·드라이버 변경 날짜 | 300개 |
| benchmarks.json | 벤치마크 결과 (숫자) | 50개 |
| boost-state.json | 게임하는 동안만: 잠시 닫은 프로그램의 이름과 실행 파일 위치(게임이 끝나면 다시 열려고), 바꾸기 전 전원 모드 | 게임이 끝나면 지워요 |
| oneclick-last.json · watch-state.json | 마지막 원클릭 결과, 이미 알려 준 새 자동 시작 프로그램 이름 | 하나씩 |
| log.txt | 오류 기록 | 1MB가 넘으면 log.txt.old로 (최대 약 2MB) |
| temp-helper.log (측정 도우미 설치 폴더) | 측정 도우미의 오류 기록 | 1MB가 넘으면 .old로 |

- 창 제목·문서 이름·웹사이트 주소는 **저장하지도 보내지도 않아요.** 기록에는 프로그램 이름(예: chrome)만 남아요.
  (게임할 때 닫을 프로그램 목록을 만들 때 ‘창이 있는 프로그램인지’만 그 자리에서 확인해요.)
- 내보내기(CSV/JSON)와 문제 알리기 글에서는 사용자 이름·PC 이름·내 폴더 경로를 자동으로 빼요. 직접 입력한 핑 주소도 ‘직접 고른 주소’로 바꿔 적어요. 다만 아주 짧은 이름(1~2글자)이나 다른 곳의 경로는 남을 수 있으니, 남에게 보낼 땐 한번 열어 보세요.
- 설정 백업 파일에는 인터넷 품질 재기(켜짐·주소)와 베타 설정을 넣지 않아요. 불러올 때도 이 PC의 설정 그대로 둬요.
- 게임 리포트 파일에는 그 판에 CPU를 많이 쓴 프로그램 이름(예: chrome)이 들어 있어요. 남에게 보낼 땐 한번 열어 보세요.
- PC클린을 지우면 프로그램은 사라지고, 위 기록 폴더는 직접 지울 때까지 남아요 (다시 설치했을 때 이어서 쓰라고요).

## 측정 도우미 (켠 사람만)

온도와 FPS를 재는 작은 Windows 서비스예요. 관리자 권한으로 설치하고, 설정 탭에서 언제든 지울 수 있어요.
- 이 PC 안에서만 PC클린과 이야기해요 (인터넷 연결 없음).
- 일반 사용자는 도우미를 켜고, 상태·온도·FPS 숫자를 읽는 것만 할 수 있어요. 바꾸거나 다른 명령을 시킬 수는 없어요.
- FPS는 물어본 사람의 Windows 계정에서 돌아가는 프로그램 것만 알려 줘요 (다른 계정의 게임은 안 보여요).

---

# What PCClean handles (privacy)

> In one line: **no ads and no usage statistics.** Game records and settings are stored on your PC. PCClean goes online only in the cases below.

**It goes online only to:** ask GitHub for the newest version number (can be turned off) and download an update when you press Update (checked with SHA-256); ping an address you chose and your router (off by default; a name instead of a number also means one DNS lookup); look for drivers through Windows Update when you press ‘Check Windows Update’ in Diagnose; and open pages you click — a Google search for a program name, a GitHub issue page with the version, PC specs (maker, model, CPU, graphics, memory, Windows), admin and helper status and language pre-filled (the specs reach GitHub in the page address; nothing is posted publicly until you press Submit), a maker's driver page.
No ads, no usage statistics, no analytics.

**On your PC** (`%LOCALAPPDATA%\GameTuner`): settings, the change history (undone entries capped at 300), game reports (last 30 games), a short line per game (2000 games), Windows update and driver dates (300), benchmark results (50), the last One-click result, startup programs already announced, an error log (moved aside past 1 MB), and only during a game: the names and file locations of programs closed for it (to reopen them) and the power mode before, deleted when the game ends. The measuring helper keeps its own error log next to its program. Window titles, document names and web addresses are never stored or sent; records keep only program names (when listing programs to close for games, it only checks on the spot whether a program has a window). Exports and problem reports have user names, PC names and your folder paths taken out automatically, and a typed ping address shows as ‘an address you chose’; very short names or other paths can remain, so look before sending. Settings backups leave out the internet measuring choice, its address and the beta choice. Uninstalling removes the program; the record folder stays until you delete it.

**The measuring helper** (only if you install it) is a small Windows service for temperatures and FPS. It talks only to PCClean on this PC. Normal users can only start it and read its status, temperatures and FPS, and FPS is given only for programs of the asking Windows account.
