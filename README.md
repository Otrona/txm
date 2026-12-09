# txm

A fixed-size popup that shows a text file or web page a few large lines at a time. · 고정 창 텍스트 확대기

`txm` opens a borderless, always-on-top window in a screen corner and shows the text
in large type (26 pt by default), five lines per page. You turn pages with the
keyboard. The window keeps the same size when you change the font size, so it
never covers more of the screen than you planned. You can also make the background
translucent so your desktop or editor stays visible underneath while keeping the
text crisp. Your place in each file is remembered.

With no file given, `txm` reopens the last document from your reading history (or
shows a file chooser if the history is empty). With `-p` (or pressing `p` inside
the window), `txm` shows a crosshair: click a browser or document window and it
copies that window's text into a temporary file and opens it. In Firefox-family
browsers it switches the page to Reader View first, so you get the article without
menus and ads. Clicking a tab in the browser's tab bar switches to that tab before
capturing.

`txm` also works out where the text came from: the title and author of a web
article, or of the book a `.txt` file was taken from. It shows them in the status
bar, uses them to name saved files, and lets you copy a short citation.

`txm`은 화면 모서리에 테두리 없는 항상-위 창을 띄워 글을 큰 글씨(기본 26pt)로
한 번에 다섯 줄씩 보여 줍니다. 키보드로 넘기며, 글자 크기를 바꿔도 창 크기는
그대로입니다. 배경을 반투명하게 조절해 글자는 선명하게 유지하면서 아래 바탕화면이나
에디터를 보며 읽을 수도 있습니다. 파일마다 읽던 위치를 기억합니다.

파일을 주지 않으면 읽기 기록의 마지막 문서를 이어 엽니다(기록이 비어 있으면 파일
선택 창이 열립니다). `-p`로 실행하거나 창 안에서 `p`를 누르면 십자선이 나타나며,
브라우저나 문서 창을 클릭하면 그 창의 글을 임시 파일로 가져와 엽니다. Firefox
계열에서는 먼저 읽기 모드로 바꿔 본문만 가져오며, 탭 바의 탭을 클릭하면 그 탭으로
전환한 뒤 가져옵니다.

또한 글의 출처(웹 기사의 제목·저자, `.txt` 도서의 원래 책 제목·저자)를 찾아
상태 표시줄에 보여 주고, 저장 파일 이름과 인용 복사에 씁니다.

## Requirements · 필요한 것

- Python 3 with PyGObject and GTK 3 · PyGObject와 GTK 3가 있는 Python 3
- X11 (not Wayland) · X11 환경 (Wayland 미지원)
- `xdotool`, `xclip` for window capture · 창 캡처용
- Noto Serif and Noto Serif CJK KR fonts (recommended) · Noto Serif / Noto Serif CJK KR 글꼴 (권장)
- Optional · 선택: `curl` (fallback for fetching pages · 페이지 가져오기 대체 수단),
  `xwininfo` and `xprop` (more reliable tab clicks · 탭 클릭 정확도 향상),
  an X11 compositor such as Xfwm4 compositor (for background-only transparency · 배경만 반투명하게 표시할 때 필요)

Debian/Ubuntu:

```sh
sudo apt install python3-gi gir1.2-gtk-3.0 xdotool xclip fonts-noto-cjk curl x11-utils
```

## Install · 설치

```sh
mkdir -p ~/.local/bin
cp txm ~/.local/bin/txm
chmod +x ~/.local/bin/txm
```

## Usage · 사용법

```sh
txm book.txt          # open a file · 파일 열기
txm                   # reopen the last document (or choose a file) · 마지막 문서 이어 열기 (기록 없으면 파일 선택)
txm -p                # crosshair capture · 십자선으로 창 캡처
txm -t                # hide/show the running popup · 실행 중인 창 숨기기/보이기
txm -a 0.75 book.txt  # translucent background (0.2-1.0 or 20-100) · 배경 투명도 지정 (0.2~1.0 또는 20~100)
txm -r book.txt       # start from the top · 처음부터 열기
txm -l br book.txt    # open in the bottom-right corner · 우하단에 열기
txm -w 960 book.txt   # 960 px text width · 가로 폭 960px
txm -n book.txt       # no line overlap between pages (default) · 페이지 겹침 없이 (기본값)
txm -L book.txt       # no automatic web lookups · 자동 웹 검색 끄기
```

`txm -t` is handy on a global hotkey: it toggles the open window, or reopens the last
document if none is running.

`txm -t`를 전역 단축키에 걸어 두면 편합니다. 떠 있는 창을 숨기거나 다시 띄우고,
창이 없으면 마지막으로 읽던 문서를 엽니다.

### Troubleshooting options · 진단 옵션

```sh
txm --debug-lookup book.txt         # show the book search step by step · 도서 검색 과정 출력
txm --debug-url https://example.com # test title/author extraction for a URL · URL 제목·저자 추출 테스트
txm --debug-pick                    # check where a tab click lands · 탭 클릭 좌표·전환 진단
```

## Keys · 단축키

### Reading window · 읽기 창

| Key · 키 | Action · 동작 |
|---|---|
| Space, →, ↓ | Next page · 다음 |
| ←, ↑, Backspace | Previous page · 이전 |
| 1 2 3 4 | Top-left, top-right, bottom-left, bottom-right · 좌상, 우상, 좌하, 우하 |
| `+` / `-` | Font size, window size fixed · 글자 크기 (창 크기 고정) |
| `t` | Toggle background transparency (100% / translucent) · 배경 투명도 켜기/끄기 |
| `[` / `]` | Decrease / increase background opacity by 5% · 배경 투명도 5% 조절 |
| `o` | Toggle 1-line overlap (off by default) · 겹침 켜기/끄기 (기본 꺼짐) |
| `p`, Ctrl+P | Capture another window · 새 창 캡처 |
| `b` / `f` | Previous / next document · 이전/다음 문서 |
| Tab | Switch to the last document · 직전 문서로 전환 |
| `i`, Ctrl+I | Source details window · 상세 정보 창 |
| `r`, Shift+I, Ctrl+R | Look up the source again · 출처 다시 찾기 |
| Shift+R | Find the book the current passage is quoted from · 현재 구절의 원전 도서 찾기 |
| `m`, Ctrl+M | Reading history manager · 읽기 기록 관리 |
| `s`, Ctrl+S | Save as .txt · 저장 |
| Ctrl+C | Copy selection or visible page, then auto-hide · 선택 영역 또는 보이는 페이지 복사 후 자동 숨김 |
| Ctrl+A | Select all · 전체 선택 |
| `h`, Ctrl+H | Hide · 숨기기 |
| `q`, Esc | Quit · 닫기 |

Hover over the bottom edge of the window to see the status bar and the key list.
창 아래쪽에 마우스를 올리면 상태 표시줄과 단축키가 나타납니다.

### Details window (`i`) · 상세 정보 창

Shows the title, author, publisher and year, the original book if one was found,
the page URL, where the information came from, and your progress in the file.

제목, 저자, 출판사·연도, 찾은 원전 도서, 원본 URL, 정보의 출처, 진행률을 보여 줍니다.

| Key · 키 | Action · 동작 |
|---|---|
| 1–5 | Pick a candidate book · 후보 도서 선택 |
| `e` | Edit title and author by hand · 제목·저자 직접 수정 |
| `b` | Search book databases (for the current passage) · 도서 DB 검색 (현재 구절 기준) |
| `r` | Look up again (re-read the page for web captures) · 다시 찾기 (웹 캡처는 페이지 재추출) |
| `c` | Copy a citation, then auto-hide · 인용 복사 후 자동 숨김 |
| `m` | Switch to history manager · 읽기 기록 관리로 전환 |
| Esc, `i`, `q`, Space, Enter | Close · 닫기 |

### History manager (`m`) · 읽기 기록 관리

| Key · 키 | Action · 동작 |
|---|---|
| ↑ / ↓, `k` / `j`, Home / End | Move · 이동 |
| Enter, Space | Open · 열기 |
| `d`, Delete, Backspace | Remove from history · 기록에서 삭제 |
| `t` | Remove all temporary captures · 임시 캡처 모두 정리 |
| `x` | Remove everything except the current document · 현재 문서 외 모두 정리 |
| `i` | Switch to source details window · 상세 정보 창으로 전환 |
| Esc, `m`, `q` | Close · 닫기 |

Removing a local file only removes it from the history; the file itself is kept.
Removing a temporary capture also deletes its cached text.

로컬 파일은 기록에서만 빠지고 원본은 그대로 남습니다. 임시 캡처는 캐시 파일도 함께 지웁니다.

## Finding the source · 출처 찾기

- **Web captures · 웹 캡처**: `txm` reads the title and author from the captured
  text, then fetches the page's HTML once and reads its metadata (JSON-LD, `<meta>`
  tags, bylines). Tracking parameters such as `utm_*` are removed from the URL.
  Book databases are never searched automatically for web pages; press `Shift+R`
  or `b` in the details window if an article quotes a book and you want to find it.
  · 캡처한 글과 페이지 HTML의 메타데이터에서 제목·저자를 읽습니다. URL의 `utm_*` 같은
  추적 매개변수는 지웁니다. 웹 페이지는 도서 DB를 자동으로 검색하지 않으며, 기사에
  인용된 책을 찾으려면 `Shift+R` 또는 상세 정보 창의 `b`를 누르세요.
- **Book `.txt` files · 도서 `.txt` 파일**: `txm` first looks for `Title:` /
  `Author:` (`제목:` / `저자:`) lines at the top of the file. If there are none, it
  sends a few short sentences from the text to the
  [Open Library](https://openlibrary.org) full-text search, plus
  [Google Books](https://books.google.com) when `GOOGLE_BOOKS_API_KEY` is set. When
  no single book matches with confidence, it offers up to five candidates in the
  details window.
  · 먼저 파일 앞부분의 `제목:` / `저자:` 줄을 찾고, 없으면 본문의 짧은 문장 몇 개를
  Open Library 본문 검색(그리고 `GOOGLE_BOOKS_API_KEY`가 있으면 Google Books)으로
  보냅니다. 하나로 확정되지 않으면 상세 정보 창에 후보를 최대 5개 보여 줍니다.
- **Privacy · 개인 정보**: files under 1,000 characters, temporary captures and
  non-`.txt` files are never searched automatically, so short personal notes stay
  on your machine. `-L` turns off all automatic lookups.
  · 1,000자 미만 파일, 임시 캡처, `.txt`가 아닌 파일은 자동 검색하지 않으므로 짧은
  개인 메모가 밖으로 나가지 않습니다. `-L`로 자동 검색을 모두 끌 수 있습니다.
- **Results are saved · 결과 저장**: once found, picked or typed in, the source is
  stored with the file's reading position and is not looked up again.
  · 찾거나 고르거나 직접 입력한 출처는 읽기 위치와 함께 저장되어 다시 검색하지 않습니다.

### Proxy · 프록시

Lookups use the first proxy found in `TXM_PROXY`, `https_proxy`, `HTTPS_PROXY`,
`http_proxy` or `HTTP_PROXY`. If none is set, `txm` checks for a phone hotspot proxy
at `192.168.49.1:8282` (the default used by tethering apps such as NetShare) and
uses it if it answers.

검색은 `TXM_PROXY`, `https_proxy`, `HTTPS_PROXY`, `http_proxy`, `HTTP_PROXY` 순으로
찾은 프록시를 씁니다. 없으면 휴대폰 핫스팟 프록시 `192.168.49.1:8282`(NetShare 등의
기본값)가 응답하는지 확인해 사용합니다.

## Files · 파일

| Path · 경로 | Contents · 내용 |
|---|---|
| `~/.config/txm_state.json` | Position, font size, overlap, source details and global opacity preference · 파일별 위치, 글자 크기, 겹침, 출처 정보 및 전역 투명도 설정 |
| `~/.config/txm_history.json` | Last 30 documents · 최근 문서 30개 |
| `~/.config/txm_last.json` | Last opened document path · 마지막으로 읽던 문서 경로 |
| `~/.cache/txm_temp/` | Captured pages · 캡처한 페이지 |
| `~/.cache/txm.sock` | Socket used by `txm -t` · `txm -t`용 소켓 |

## Notes · 참고

- Capture works by sending Ctrl+A / Ctrl+C to the window you click, which replaces your
  clipboard. Terminal windows are refused so a running command is not interrupted.
  · 캡처는 클릭한 창에 Ctrl+A / Ctrl+C를 보내는 방식이라 클립보드 내용이 바뀝니다.
  실행 중인 명령이 끊기지 않도록 터미널 창은 거부합니다.
- Copying with `Ctrl+C` (or `c` in the details window) automatically hides the
  popup so you can paste immediately into another app; run `txm -t` to bring it back.
  · `Ctrl+C`(또는 상세 정보 창의 `c`)로 복사하면 다른 앱에 바로 붙여넣을 수 있도록
  팝업이 자동으로 숨겨지며, `txm -t`로 다시 띄울 수 있습니다.
- Background transparency (`t`, `[` / `]`, `-a`) keeps text opaque when an X11
  compositor is active (in Xubuntu: Settings → Window Manager Tweaks → Compositor)
  and is saved across sessions.
  · 배경 투명도(`t`, `[` / `]`, `-a`)는 X11 합성기가 켜져 있을 때(Xubuntu:
  설정 → 창 관리자 기능 조정 → 합성기) 글자를 선명하게 유지한 채 배경만 반투명하게
  표시하며, 설정은 재실행 후에도 유지됩니다.
- Inline CSS class markers such as `[.small-caps]` or `[.article__paragraph--cap]`
  are stripped from display and copy on load; the original file on disk is not modified.
  · `[.small-caps]`, `[.article__paragraph--cap]` 같은 인라인 CSS 클래스 마커는
  불러올 때 화면 표시와 복사에서만 제거하며, 원본 파일은 수정하지 않습니다.

## License

GNU General Public License v3.0. See [LICENSE](LICENSE).
