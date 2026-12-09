# ktp-pitch-timer

K-TECH PIONEERS 행사에서 발표 시간을 화면에 띄우는 타이머입니다. 빌드 없이 HTML 파일 하나로 돌아가고, 폰트도 폴더 안에 있어서 행사장 인터넷이 끊겨도 그대로 나옵니다.

## 타이머 목록

| 폴더 | 행사 | 시간 | 배포 주소 |
|---|---|---|---|
| `/` (루트) | NETWORKING DAY | 3분 한 번 | 없음 |
| `pre-demoday/` | PRE-DEMO DAY | 피칭 5분, Q&A 7분 | https://ktp-predemo-timer.vercel.app |
| `demoday/` | DEMO DAY | 피칭 7분, Q&A 8분 | https://ktp-demoday-timer.vercel.app |

DEMO DAY 타이머는 남은 시간이 줄수록 뒤의 지구본이 흐려지고 숫자가 또렷해집니다. 지구본 밝기가 그대로인 이전 버전은 `demoday/v1.html`(https://ktp-demoday-timer.vercel.app/v1.html)에 남겨 두었습니다.

## 쓰는 법

주소를 열고 `F`로 전체화면을 켠 뒤 `Space`로 시작합니다. 마우스를 움직이면 화면 아래에 단축키 안내가 3초 동안 나옵니다.

`pre-demoday`와 `demoday`는 피칭이 끝나면 TIME'S UP 화면이 나오고, `Space`를 누르면 Q&A가 시작됩니다. 다음 팀으로 넘어갈 때는 `0`을 눌러 처음으로 돌립니다. 키보드가 없으면 화면을 클릭해도 `Space`와 같고, 더블클릭하면 전체화면이 됩니다.

아래 단축키는 `pre-demoday`, `demoday` 기준입니다. 루트 타이머는 단계가 하나라서 `N`, `P`, `0`이 없습니다.

| 키 | 동작 |
|---|---|
| `Space` | 시작, 일시정지 |
| `N` / `P` | 다음 단계, 이전 단계 |
| `R` | 지금 단계 리셋 |
| `0` | 처음으로 (다음 팀) |
| `↑` / `↓` | ±1분, `Shift`와 같이 누르면 ±10초 |
| `T` | 10초 전으로 (종료 화면 확인용) |
| `F` | 전체화면 |
| `M` | 음소거 |

마지막 1분부터는 화면이 핑크로 바뀌고, 0초가 되면 종료음이 납니다. 타이머가 도는 동안에는 노트북 화면이 꺼지지 않습니다.

## 시간 바꾸기

해당 폴더 `index.html`의 `PHASES`에서 `sec` 값을 고칩니다. 진행 바 길이 비율은 CSS `.seg[data-key="pitch"]`, `.seg[data-key="qna"]`의 `flex` 값이라 같이 맞춰 줍니다.

```js
const PHASES = [
  { key: "pitch", label: "IR PITCH", sec: 7 * 60 },
  { key: "qna",   label: "Q&A",      sec: 8 * 60 },
];
```

행사 당일 바꿀 일이 생기면 코드를 고치지 않아도 시작 전에 `↑` `↓`로 조정할 수 있습니다.

## 배포

KTP Vercel 계정(`ktp-dashboard`)에 폴더마다 프로젝트를 따로 두고, 이 저장소에 연결해 두었습니다. `main`에 머지되면 자동으로 배포됩니다.

| Vercel 프로젝트 | Root Directory |
|---|---|
| `ktp-predemo-timer` | `pre-demoday` |
| `ktp-demoday-timer` | `demoday` |

새 행사 타이머를 만들 때는 비슷한 폴더를 복사해서 행사 이름과 시간을 바꾸고, Vercel에 새 프로젝트를 만들어 Root Directory를 그 폴더로 지정합니다.

로컬에서 볼 때는 폴더 안에서 `python3 -m http.server`를 실행하고 `http://localhost:8000`을 엽니다.
