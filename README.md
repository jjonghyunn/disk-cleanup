# disk_cleanup.py — 로컬 디스크 공간 확보  
<sub>2026-10-29  Jonghyun Park w/ Claude</sub>  
랩탑 C: 여유 공간이 부족할 때 ① 재생성 가능한 캐시를 지우고 ② OneDrive 파일을 "온라인 전용"으로 되돌려 로컬 점유를 비우는 Windows 전용 스크립트.

---

## 배경 — 왜 용량이 차는가

OneDrive Files On-Demand 는 파일을 열면 로컬로 내려받고(hydrate) 그대로 **로컬에 남긴다**. 캡처 PNG·MHTML 처럼 한 번 보고 마는 대용량 파일이 쌓이면 클라우드에는 279 GB, 그중 로컬 점유가 40 GB 씩 되는 상황이 생긴다.

`attrib -P +U <파일>` 은
- `-P` : "이 장치에 항상 유지" 핀 해제
- `+U` : "공간 확보(온라인 전용)" 표시 → OneDrive 가 로컬 내용을 회수

**파일은 클라우드에 그대로 남고 목록에도 계속 보인다.** 더블클릭하면 다시 내려받는다(삭제 아님).

---

## 사용법

```bash
python disk_cleanup.py              # 현황 + dry-run (아무것도 안 바꿈)
python disk_cleanup.py --report     # 현황 리포트만 — 어느 폴더/확장자가 로컬을 먹는지
python disk_cleanup.py --cache --apply       # 캐시 삭제만 실제 수행
python disk_cleanup.py --dehydrate --apply   # OneDrive 온라인화만 실제 수행
python disk_cleanup.py --apply               # 둘 다 (RUN_* 상수 기준)
```

- **기본은 항상 dry-run** — `--apply` 없이는 어떤 파일도 건드리지 않는다.
- 실행 로그는 스크립트 폴더 아래 `logs\disk_cleanup_log_YYMMDD_HHMM.txt` 로 남는다 (`LOG_TO_FILE` / `LOG_DIR`). `LOG_KEEP_DAYS`(기본 30일)보다 오래된 로그는 저장할 때 자동 삭제된다.

### 권장 실행 순서

싼 것부터 쓰고, 모자랄 때만 비싼 것을 쓴다.

```bash
python disk_cleanup.py --report             # 1) 어디가 로컬을 먹는지 확인
python disk_cleanup.py --cache              # 2) 캐시 삭제 목록 확인 (dry-run)
python disk_cleanup.py --cache --apply      # 3) 캐시만 삭제 — 여기서 충분하면 끝
python disk_cleanup.py --dehydrate          # 4) 아직 모자랄 때만, 먼저 dry-run
python disk_cleanup.py --dehydrate --apply  # 5) 온라인화 실행
```

**`--apply` 단독(캐시+온라인화 동시)은 권장하지 않는다.** 자기 환경에서 무엇이 지워지는지 이미 아는 경우에만 쓸 것. 이유는 네 가지다.

- **캐시 삭제는 공짜지만 온라인화는 아니다.** 캐시는 지워도 자동 재생성되고 네트워크를 안 쓴다. 반면 온라인화한 파일은 다시 쓰려면 전량 재다운로드다. 캐시만으로 목표 공간이 채워지면 OneDrive 는 건드릴 이유가 없는데, `--apply` 단독은 그 판단을 할 틈 없이 둘 다 실행한다.
- **온라인화는 중간에 멈출 수 없다.** 대상 파일 하나씩 속성을 바꾸므로 수천 개면 십수 분이 걸리고, 처리된 파일을 되돌리는 기능은 스크립트에 없다 (수동으로 `attrib -U +P` 를 걸어야 한다).
- **사고가 나면 원인이 섞인다.** 둘을 같이 돌린 뒤 프로그램이 이상해지면 `Temp` 삭제 탓인지 온라인화 탓인지 구분이 안 된다.
- **효과 측정이 흐려진다.** 캐시 삭제는 즉시 반영되지만 OneDrive 의 로컬 회수는 비동기라 스크립트가 끝난 뒤에도 계속 진행된다. 마지막 "종료 여유 공간" 한 줄에 두 효과가 시차를 두고 섞인다.

### 정기 실행 (작업 스케줄러)

위 순서로 한 번 돌려 보고 지워지는 대상을 확인했다면, `--apply` 를 작업 스케줄러에 하루 1~2회 걸어 두는 것도 방법이다.

- **브라우저 자동화(Selenium·Playwright 캡처 등)가 도는 시간대는 피한다.** `CACHE_MAX_AGE_DAYS = None` 이면 방금 만든 폴더도 지우므로, 실행 중인 Chrome 임시 프로필을 지워 세션 생성 에러(`SessionNotCreatedException` 류)를 낼 수 있다. 자동화 작업이 모두 끝난 직후나 시작 전으로 잡을 것. v1.3 부터는 최근 6시간 안에 수정된 `Temp\scoped_dir*`(Selenium Chrome 임시 프로필)는 기본으로 지우지 않지만(`CACHE_PROTECT_RECENT`), Playwright 등 다른 경로의 프로필은 보호하지 않으니 시간대 분리가 여전히 안전하다.
- 온라인화는 **업로드가 끝난 파일에만** 효과가 있다. 방금 만든 파일은 다음 회차에 회수된다.
- 자동화가 Temp 에 남기는 잔재는 생각보다 크다 — 측정 사례에서 Temp 가 하루 1.5 GB 이상 늘었고, 같은 기간 캡처 산출물 증가분(약 0.65 GB)보다 컸다.
- 실행 파일은 `pythonw.exe` 로 지정하면 콘솔 창 없이 돈다. 결과는 로그 파일로 확인.

---

## 상단 상수

### 실행 모드
| 상수 | 설명 |
|---|---|
| `RUN_CACHE_CLEAN` / `RUN_DEHYDRATE` | 플래그(`--cache`/`--dehydrate`) 없이 `--apply` 만 줬을 때 무엇을 돌릴지 |

### OneDrive 온라인화
| 상수 | 설명 |
|---|---|
| `ONEDRIVE_ROOT` | 스캔 시작 경로. **빈 값 `""` 이면 자동 탐지** (env `OneDriveCommercial`→`OneDrive`→`OneDriveConsumer` → 홈의 `OneDrive*` 폴더). 계정이 여러 개이거나 하위 폴더만 대상일 때만 직접 지정 |
| `DEHYDRATE_EXTS` | 대상 확장자. `[]` 로 비우면 확장자 무관 전체 (최대 확보, 대신 열 때마다 다운로드).<br>⚠ **여기 없는 확장자는 아무리 커도 영원히 대상이 안 된다** — `.csv` 가 빠져 있어 추출 결과 `output` 폴더들이 수 GB 를 계속 점유하고 있었다(2026-07-29 수정). `.xlsx`/`.json`/`.zip` 은 주석으로 준비돼 있으니 필요 시 해제 |
| `DEHYDRATE_EXCLUDE_DIRS` | `.git`·`node_modules`·`.venv` 등 제외 — **git 저장소를 온라인화하면 git 이 매우 느려지고 깨질 수 있음** |
| `DEHYDRATE_EXCLUDE_KEYWORDS` | 작업 중 폴더 제외용 (경로 substring, 대소문자 무시). 기본값은 `[]` (제외 없음). 예: `["작업중", "in_progress"]` |
| `DEHYDRATE_MIN_MB` | 이 크기 미만은 건너뜀 (기본 0.5MB) — 작은 파일은 효과 대비 재다운로드 번거로움만 큼 |

### 캐시 삭제
| 상수 | 설명 |
|---|---|
| `CACHE_TARGETS` | `(%LOCALAPPDATA% 하위 폴더명, 설명)` 목록. 절대경로를 적으면 그대로 사용. **폴더 자체는 유지하고 하위 항목만** 삭제.<br>기본: `CrashDumps` · `npm-cache\_cacache` · `Temp` · `pip\Cache`. `ms-playwright` 는 지우면 `playwright install` 재실행이 필요해 주석 처리 |
| `CACHE_PROTECT_KEYWORDS` | 경로에 이 문자열이 있으면 삭제 제외. 기본 `\claude`, `\gen_py` — **`Temp\claude` 는 실행 중인 Claude Code 세션 작업 파일이라 지우면 진행 중 작업이 끊긴다** (실제로 겪은 사고). `Temp\gen_py` 는 win32com(Outlook 자동화 등) 캐시라, 정기 실행이 그런 작업과 겹쳐도 안 지우도록 제외 |
| `CACHE_PROTECT_RECENT` | `{경로 문자열: 시간}`. 경로에 문자열이 있고 **최근 N시간 안에 수정**됐으면 삭제 제외, 더 오래된 건 끝난 실행의 잔재로 보고 삭제. 기본 `{\scoped_dir: 6}` — Selenium headless Chrome 임시 프로필이라, 정리가 브라우저 자동화 실행과 겹치면 실행 중인 Chrome 이 죽어 작업이 timeout/에러로 빠진다 |
| `CACHE_MAX_AGE_DAYS` | 숫자를 넣으면 그보다 오래된 항목만 삭제 (`None` = 전부) |

### 공통
`DRIVE`(여유 공간 표시 대상), `PROGRESS_EVERY`(진행률 출력 간격), `REPORT_TOP_N`, `LOG_TO_FILE` / `LOG_DIR`(로그 폴더, 기본 `logs`) / `LOG_BASENAME` / `LOG_KEEP_DAYS`(로그 보관 일수, `None` = 삭제 안 함)

---

## 동작 요약

| 모드 | 하는 일 |
|---|---|
| `--report` | 로컬에 내려와 있는(hydrate 된) 파일만 집계 → 상위 폴더·확장자 랭킹 출력. 변경 없음 |
| 캐시 삭제 | `CACHE_TARGETS` 하위 항목 삭제. 사용 중이라 못 지우는 파일은 자동 skip |
| 온라인화 | 조건에 맞는 파일마다 `attrib -P +U` 와 같은 속성 변경(`SetFileAttributesW` 직접 호출), `PROGRESS_EVERY` 마다 진행률·여유 공간 출력 |

파일 상태 판별은 Windows 파일 속성 비트로 한다 — `FILE_ATTRIBUTE_OFFLINE(0x1000)` / `RECALL_ON_DATA_ACCESS(0x400000)` 가 있으면 이미 온라인 전용이라 대상에서 제외, `PINNED(0x80000)` 는 `-P` 로 해제해야 온라인화가 먹는다.

---

## 되돌리기 (다시 로컬로)

```bash
# 특정 폴더를 항상 로컬 유지로
attrib -U +P "C:\...\폴더\*" /s /d
```
또는 탐색기에서 폴더 우클릭 → **"이 장치에 항상 유지"**. 개별 파일은 그냥 열면 자동으로 받아진다.

---

## 알려진 함정 (2026-07-29 수정)

- **캐시 삭제가 항상 `0.00 GB` 로 끝났다** — `clean_cache()` 가 `CACHE_TARGETS` 의 상대명을
  `resolve_cache_target()` 없이 그대로 `os.path.isdir()` 에 넘겨, `Temp` 를 *현재 작업 폴더* 기준으로
  찾다가 전부 "경로 없음" 으로 skip 했다. 실제로는 Temp 5.1GB / CrashDumps 0.67GB 가 남아 있었다.
  → 수정 후 dry-run 에서 **6.42 GB** 로 정상 집계.
- **온라인화했는데 여유 공간이 안 늘 때** — 두 경우다.
  ① 대상이 이미 온라인 전용이었다 (로그의 "대상 N GB" 는 논리 크기라 실제 점유가 아님).
  ② 그 파일이 **아직 클라우드에 업로드되지 않았다.** 업로드가 끝나야 로컬을 비울 수 있다.
  구분법: 파일 속성에 `REPARSE_POINT`(0x400) 가 있으면 업로드 완료, 없으면 미완료.

## 알려진 함정 (2026-10-06 수정)

- **온라인화가 "완료 N/N" 인데 확보 0 GB** — 대상 처리를 `attrib.exe` 에 맡겼는데, `attrib` 은 **260자(MAX_PATH)
  넘는 경로**에서 "매개 변수 형식이 틀립니다" 를 내고 아무것도 바꾸지 않으면서 **종료코드는 0** 을 돌려준다.
  캡처 파일은 SharePoint 라이브러리 경로가 길어 대부분 여기에 걸렸다(4,485개 처리 보고, 실제 확보 -0.06 GB).
  → `SetFileAttributesW` 직접 호출로 교체. python 은 longPathAware 라 긴 경로도 그대로 처리된다. 수정 후 약 9 GB 확보.
- **python 이 보는 속성값은 탐색기·PowerShell 과 다르다** — 자리표시자 위장(placeholder disguise) 때문에 python 에선
  `REPARSE_POINT`(0x400)·`OFFLINE`(0x1000) 비트가 빠져 보인다 (같은 파일이 PowerShell `0x501620`, python `0x500020`).
  업로드 완료 여부를 판별할 땐 PowerShell `(Get-Item -LiteralPath …).Attributes` 로 볼 것.

## 주의

- **OneDrive 동기화가 완료된 파일만** 온라인화된다. 아직 업로드 안 된 파일은 `attrib` 이 실패하고 그대로 로컬에 남는다(안전).
- 오프라인(비행기/네트워크 없음) 상태에서 필요한 자료는 미리 열어두거나 `DEHYDRATE_EXCLUDE_KEYWORDS` 로 제외할 것.
- 캐시 삭제는 되돌릴 수 없지만 전부 재생성되는 항목이다 (npm 캐시는 다음 설치 시 재다운로드, 크래시 덤프는 진단용 잔재).
- 실행 중 다른 프로그램이 쓰고 있는 파일은 건너뛴다 — 필요하면 브라우저·에디터를 닫고 재실행.

> 어디가 로컬을 먹는지는 환경마다 다르다. `--report` 로 먼저 상위 폴더·확장자를 확인한 뒤 대상을 정할 것.
