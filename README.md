# Windows Forms 계산기와 메모장

C# Windows Forms로 만든 작은 프로그램입니다. 한 창 안에서 계산기 화면과 메모장 화면을 그림 버튼으로 바꿔 가며 씁니다.

- 기간: 2023.05
- 기술: C#, Windows Forms, .NET Framework 4.7.2

## 기능

- 계산기: 값1, 값2 칸에 숫자를 넣고 `+`, `-`, `*`, `/` 버튼을 누르면 결과 칸에 값이 나옵니다.
- 메모장: 글을 쓰고 저장 버튼을 누르면 `C:\memo.txt`에 저장합니다.

## 구성

| 경로 | 내용 |
| --- | --- |
| `calculatorAndNotepad/calculatorAndNotepad.sln` | Visual Studio 솔루션 |
| `calculatorAndNotepad/Program.cs`, `Form1.cs` | 시작점과 메인 창. 계산기·메모장 화면을 바꿔 끼웁니다. |
| `calculatorAndNotepad/panel/calculator.*` | 계산기 화면(UserControl) |
| `calculatorAndNotepad/panel/notepad.*` | 메모장 화면(UserControl) |
| `calculatorAndNotepad/Properties/` | Visual Studio가 만든 설정·리소스 파일 |

## 실행 방법

Windows에서 Visual Studio로 `calculatorAndNotepad/calculatorAndNotepad.sln`을 열고 실행합니다. 솔루션은 Visual Studio 2022에서 만들었고, 대상은 .NET Framework 4.7.2입니다. 화면 글꼴은 D2Coding으로 지정되어 있습니다.

- 메모장은 `C:\` 바로 아래에 파일을 쓰기 때문에, 쓰기 권한이 없으면 저장할 때 오류가 날 수 있습니다.
- 계산기는 입력값 검사가 없어서, 칸을 비우거나 숫자가 아닌 값을 넣고 버튼을 누르면 오류가 납니다.
