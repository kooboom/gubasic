<img src="docs/icons/ide.svg" width="96" alt="GuBASIC IDE 아이콘">

# GuBASIC

**Flutter™로 만든 비주얼 베이직 스타일의 RAD 도구.**

### ▶ [웹 IDE 열기](https://kooboom.github.io/gubasic/ide/) — 설치 없이 브라우저에서 바로

![폼을 그리고, 버튼을 더블클릭하고, 코드 한 줄을 쓰고, F5를 누르는 모습](docs/images/first-app.gif)

폼 그리기 → 컨트롤 더블클릭 → BASIC 몇 줄 → F5로 실행. 만든 것은 웹, Windows, macOS 앱으로 내보냅니다. 처음이라면 [5분 만에 첫 앱 만들기](docs/FIRST_APP.ko.md)부터 해 보세요.

[English](README.md)

## 누구를 위한 도구인가

- **처음 앱을 만들어 보는 취미 개발자:** 툴킷을 배우기 전에 창과 버튼이 움직이는 것부터 보고 싶은 사람.
- **비주얼 베이직이 그리운 사람:** 그리기 → 더블클릭 → 코드 → 실행의 작업 방식을 다시 쓰고 싶은 사람.
- **일을 자동화하고 싶은 직장인과 교사:** 반복되는 업무를 덜어 줄 프로그램을 직접 만들고 싶은 사람.

## 예제

| 계산기: 숫자 버튼 10개를 처리기 하나로 | 성적표(Scores): CSV 명단을 Grid에 띄우고 합계·평균을 내어 PDF로 저장 |
|---|---|
| <img src="docs/images/calculator.png" width="273" alt="실행 중인 계산기 예제"> | <img src="docs/images/scores.png" width="505" alt="실행 중인 Scores 예제"> |

둘 다 IDE의 예제에 있고, hello, quiz, typing, askname, weather(`Http`와 JSON으로 보는 지금 날씨), notes(앱 자신의 `Database`에 보관하는 메모), livequiz(폰으로 답하고 TV에 경주를 보이는 퀴즈), shooter(슈팅 게임), duel(한 키보드에서 둘이, 또는 혼자 컴퓨터와 하는 격투 게임)도 함께 있습니다.

> **상태: 3단계 v0.8 "격투 게임" 완료**([v0.8.0](https://github.com/kooboom/gubasic/releases/tag/v0.8.0), 개발판).
>
> - **지금 할 수 있는 것:** 버튼, 레이블, 텍스트 상자, 목록, 그리드, 메뉴 들로 폼을 그리고, 색을 입히고 이름을 완성하고 오류를 설명해 주는 편집기로 이벤트 처리기를 쓰고, F5로 실행합니다. 프로젝트는 브라우저나 폴더에 보관하고, 웹·Windows·macOS 앱으로 내보냅니다. 업무에 쓰는 것: 열기·저장 대화상자, 텍스트·CSV 파일, 날짜와 `Format`, `Grid` 컨트롤, PDF 파일, 웹 서비스를 위한 `Http`와 JSON, 앱 자신의 데이터를 위한 `Database`(SQLite), 중단점, 한 단계씩 실행, 직접 실행 창이 있는 디버거.
> - **함께 쓰기:** `WebSocket`, 그리고 여러 기기가 [중계 서버](docs/RELAY_SERVER.ko.md)를 거쳐 한 프로그램을 동시에 쓰는 `Room`. 데스크톱 IDE는 시험해 볼 중계 서버를 스스로 띄웁니다. 웹 IDE에서는 `Room.Server`에 중계 서버 주소를 적습니다.
> - **게임:** 프레임, 좌우 뒤집기, 충돌 검사가 있는 `Sprite`, 효과음과 음악, 동시에 누른 키와 한 번 누름을 세는 키 입력.
> - **그 밖에:** macOS·Windows용 IDE 앱([apps/ide](apps/ide)), 언어만 따로 실행하는 [놀이터](https://kooboom.github.io/gubasic).
> - **알려진 한계:** macOS·Windows 앱은 서명하지 않은 개발판입니다. 휴대폰 앱(3단계)은 나중에 옵니다. 전체 목록: [docs/KNOWN_ISSUES.ko.md](docs/KNOWN_ISSUES.ko.md). 다음 계획: [로드맵](docs/ROADMAP.ko.md).
>
> GuBASIC은 개인 취미 프로젝트라서 이슈와 질문에 대한 답이 늦을 수 있습니다.

---

## 왜 만드나

옛 비주얼 베이직에는 아직 무엇도 제대로 대체하지 못한 작업 흐름이 있었습니다.

1. 폼 위에 버튼을 끌어다 놓는다.
2. 속성 창에서 캡션을 바꾼다.
3. 버튼을 더블클릭한다.
4. `Command1_Click` 안에 `Label1.Caption = "안녕"`이라고 쓴다.
5. F5를 누른다.

요즘 크로스플랫폼 도구들은 훨씬 강력하지만, 이 *그리기 → 더블클릭 → 코드 작성 → 실행* 흐름은 사라졌습니다. GuBASIC은 그 흐름을 맥에서 먼저 되살리고, 내부적으로 Flutter를 써서 같은 프로젝트를 주요 플랫폼 모두에 출시할 수 있게 합니다.

GuBASIC은 일부러 즐기려고 만드는 프로젝트이기도 합니다. 무언가를 만드는 도구를 만드는 재미를 위해, 한 사람이 언어와 인터프리터와 트랜스파일러와 IDE를 직접 만듭니다.

## 동작 방식 (그림 한 장)

```
 ┌──────────────────────── GuBASIC IDE (Flutter 데스크톱 앱) ────────────────────────┐
 │  폼 디자이너  →  form.yaml            코드 편집기  →  .gbas (BASIC)               │
 │                       │                                  │                        │
 │                       └───────────────┬──────────────────┘                        │
 │                                파서 → AST                                         │
 │                       ┌───────────────┴──────────────────┐                        │
 │               인터프리터 (F5)                     트랜스파일러 (빌드)             │
 │            IDE 안에서 즉시 실행                Flutter 프로젝트 생성              │
 │                                               → macOS / Windows / iOS /          │
 │                                                 Android / 웹                      │
 └───────────────────────────────────────────────────────────────────────────────────┘
```

- **개발하는 동안**은 F5를 누르면 인터프리터가 IDE 안에서 앱을 바로 실행합니다. Flutter를 설치할 필요가 없습니다.
- **출시할 때**는 트랜스파일러가 BASIC을 Dart로 바꾸고, Flutter로 네이티브 앱을 빌드합니다.

## 언어 맛보기

```vb
Dim clickCount As Integer

Sub Form_Load()
    lblMessage.Caption = "버튼을 눌러 보세요"
End Sub

Sub btnHello_Click()
    clickCount = clickCount + 1
    Dim name = InputBox("이름이 무엇인가요?")
    MsgBox("안녕하세요, " & name & "님! (" & clickCount & ")")
End Sub
```

`await`도, 위젯도, build context도 없습니다. 예전처럼 이벤트와 코드만 있습니다. 같은 프로그램을 폼과 함께 [examples/hello](examples/hello)에 넣어 두었습니다.

## 문서

| 문서 | 내용 |
|---|---|
| [docs/DESIGN.ko.md](docs/DESIGN.ko.md) | 구조와 모든 설계 결정, 그리고 그 이유 |
| [docs/LANGUAGE.ko.md](docs/LANGUAGE.ko.md) | GuBASIC 언어 명세 초안 |
| [docs/ROADMAP.ko.md](docs/ROADMAP.ko.md) | 단계와 목표, 1.0에서 *하지 않을* 것 |
| [docs/KNOWN_ISSUES.ko.md](docs/KNOWN_ISSUES.ko.md) | 지금은 일부러 고치지 않은 문제와 다시 볼 시점 |
| [CLAUDE.md](CLAUDE.md) | 이 저장소에서 일하는 AI 코딩 도구의 규칙 (영문) |

## 플랫폼

| | 개발 환경 | 출시 대상 |
|---|---|---|
| macOS | ✅ (주력) | ✅ |
| Windows | ✅ | ✅ |
| iOS | — | ✅ (맥, Xcode, 애플 개발자 계정 필요) |
| Android | — | ✅ |
| 웹 | — | ✅ |

## GuBASIC을 만드는 방식

GuBASIC은 **Jungmo Gu**가 설계하고 이끕니다. 문서와 코드 초안 작성에는 AI 코딩 도구(Claude)의 도움을 받으며, 모든 변경은 직접 검토합니다. AI가 참여한 커밋에는 `Co-Authored-By` 줄이 붙어 있어서, 어디에 AI가 관여했는지 기록으로 남습니다.

AI와 함께 언어와 IDE를 만드는 과정 자체가 이 프로젝트의 재미이자 기록입니다.

## 라이선스

MIT — [LICENSE](LICENSE)를 보세요. © 2026 Jungmo Gu

GuBASIC으로 만든 앱은 만든 사람의 것입니다. 폼과 코드는 쓴 사람의 것이고, 라이선스도 그 사람이 정합니다. 내보낸 앱에는 GuBASIC의 플레이어와 그것이 쓰는 글꼴·패키지가 들어 있고, 그 고지가 함께 들어갑니다.

## 상표와 관계 고지

GuBASIC은 독립적인 개인 프로젝트입니다. **마이크로소프트나 구글과 제휴하거나, 그들의 보증·후원을 받는 프로젝트가 아닙니다.**

- Visual Basic은 Microsoft Corporation의 상표입니다. "비주얼 베이직 스타일"은 GuBASIC이 영감을 받은 프로그래밍 방식을 설명하는 표현입니다.
- Flutter와 관련 로고는 Google LLC의 상표입니다. GuBASIC은 Flutter SDK로 만들어집니다.
