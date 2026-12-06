# txm

A fixed-size popup that shows a text file or web page a few large lines at a time. · 고정 창 텍스트 확대기

`txm` opens a borderless, always-on-top window in a screen corner and shows the text
in large type (26 pt by default), five lines per page. You turn pages with the
keyboard. The window keeps the same size when you change the font size, so it
never covers more of the screen than you planned. Your place in each file is
remembered.

With no file given, `txm` shows a crosshair: click a browser or document window and
it copies that window's text into a temporary file and opens it. In Firefox-family
browsers it switches the page to Reader View first, so you get the article without
menus and ads.

`txm`은 화면 모서리에 테두리 없는 항상-위 창을 띄워 글을 큰 글씨(기본 26pt)로
한 번에 다섯 줄씩 보여 줍니다. 키보드로 넘기며, 글자 크기를 바꿔도 창 크기는
그대로입니다. 파일마다 읽던 위치를 기억합니다.

파일을 주지 않으면 십자선이 나타나고, 브라우저나 문서 창을 클릭하면 그 창의 글을
임시 파일로 가져와 엽니다. Firefox 계열에서는 먼저 읽기 모드로 바꿔 본문만 가져옵니다.

## Requirements · 필요한 것

- Python 3 with PyGObject and GTK 3 · PyGObject와 GTK 3가 있는 Python 3
- X11 (not Wayland) · X11 환경 (Wayland 미지원)
- `xdotool`, `xclip` for window capture · 창 캡처용
- Noto Serif and Noto Serif CJK KR fonts (recommended) · Noto Serif / Noto Serif CJK KR 글꼴 (권장)

Debian/Ubuntu:

```sh
sudo apt install python3-gi gir1.2-gtk-3.0 xdotool xclip fonts-noto-cjk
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
txm                   # crosshair capture · 십자선으로 창 캡처
txm -p                # same, explicitly · 위와 같음
txm -t                # hide/show the running popup · 실행 중인 창 숨기기/보이기
txm -r book.txt       # start from the top · 처음부터 열기
txm -l br book.txt    # open in the bottom-right corner · 우하단에 열기
txm -w 960 book.txt   # 960 px text width · 가로 폭 960px
txm -n book.txt       # no line overlap between pages · 페이지 겹침 없이
```

`txm -t` is handy on a global hotkey: it toggles the open window, or reopens the last
document if none is running.

`txm -t`를 전역 단축키에 걸어 두면 편합니다. 떠 있는 창을 숨기거나 다시 띄우고,
창이 없으면 마지막으로 읽던 문서를 엽니다.

## Keys · 단축키

| Key · 키 | Action · 동작 |
|---|---|
| Space, →, ↓ | Next page · 다음 |
| ←, ↑, Backspace | Previous page · 이전 |
| 1 2 3 4 | Top-left, top-right, bottom-left, bottom-right · 좌상, 우상, 좌하, 우하 |
| `+` / `-` | Font size, window size fixed · 글자 크기 (창 크기 고정) |
| `o` | Toggle 1-line overlap · 겹침 켜기/끄기 |
| `p`, Ctrl+P | Capture another window · 새 창 캡처 |
| `b` / `f` | Previous / next document · 이전/다음 문서 |
| Tab | Switch to the last document · 직전 문서로 전환 |
| `s`, Ctrl+S | Save as .txt · 저장 |
| Ctrl+C | Copy selection, or the visible page · 선택 영역 또는 보이는 페이지 복사 |
| Ctrl+A | Select all · 전체 선택 |
| `h` | Hide · 숨기기 |
| `q`, Esc | Quit · 닫기 |

Hover over the bottom edge of the window to see the status bar and this key list.
창 아래쪽에 마우스를 올리면 상태 표시줄과 단축키가 나타납니다.

## Files · 파일

| Path · 경로 | Contents · 내용 |
|---|---|
| `~/.config/txm_state.json` | Position, font size and overlap for each file · 파일별 위치, 글자 크기, 겹침 |
| `~/.config/txm_history.json` | Last 30 documents · 최근 문서 30개 |
| `~/.cache/txm_temp/` | Captured pages · 캡처한 페이지 |
| `~/.cache/txm.sock` | Socket used by `txm -t` · `txm -t`용 소켓 |

## Notes · 참고

- Capture works by sending Ctrl+A / Ctrl+C to the window you click, which replaces your
  clipboard. Terminal windows are refused so a running command is not interrupted.
  · 캡처는 클릭한 창에 Ctrl+A / Ctrl+C를 보내는 방식이라 클립보드 내용이 바뀝니다.
  실행 중인 명령이 끊기지 않도록 터미널 창은 거부합니다.
- Works with [ebch](https://github.com/Otrona/ebch): `ebch book.epub 3 -x` extracts a
  chapter and opens it in `txm`. · `ebch`로 뽑은 챕터를 바로 `txm`으로 열 수 있습니다.

## License

GNU General Public License v3.0. See [LICENSE](LICENSE).
