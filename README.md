<div align="center">

<img src="./docs/readme/demoday.jpg" width="100%" alt="K-TECH PIONEERS DEMO DAY 피칭 타이머 대기 화면, 지구본 위에 07:00" />

<br/>

# KTP Pitch Timer

K-TECH PIONEERS 행사 무대에 띄우는 발표 타이머

[**DEMO DAY 타이머 열기**](https://ktp-demoday-timer.vercel.app) &nbsp;·&nbsp; [**PRE-DEMO DAY 타이머 열기**](https://ktp-predemo-timer.vercel.app)

</div>

<br/>
<br/>

<div align="center">

<sub>ABOUT</sub>

## 발표자도 청중도<br/>남은 시간을 한눈에 봐요

무대 화면에 크게 띄워 두는 타이머예요.<br/>
행사마다 키 비주얼에 맞춰 화면을 따로 만들었어요.

빌드 없이 HTML 파일 하나로 돌아가고 폰트도 폴더 안에 있어서,<br/>
행사장 인터넷이 끊겨도 화면이 그대로 나와요.

</div>

<br/>
<br/>

<div align="center">

<sub>DEMO DAY · 2026.12.10</sub>

## 피칭 7분, Q&A 8분

<img src="./docs/readme/demoday-last.jpg" width="49%" alt="마지막 1분, 숫자와 진행 바가 핑크로 바뀐 화면" />
<img src="./docs/readme/demoday-timesup.jpg" width="49%" alt="피칭이 끝나면 나오는 TIME'S UP 화면" />

RSVP 페이지의 지구본을 그대로 가져왔어요.<br/>
남은 시간이 줄수록 지구본은 흐려지고 숫자는 또렷해져요.

마지막 1분부터는 화면이 핑크로 바뀌고,<br/>
피칭이 끝나면 TIME'S UP 화면에서 바로 Q&A로 넘어가요.

<sub>지구본 밝기가 그대로인 이전 버전은 <a href="https://ktp-demoday-timer.vercel.app/v1.html">v1.html</a>에 남겨 두었어요.</sub>

</div>

<br/>
<br/>

<div align="center">

<sub>PRE-DEMO DAY</sub>

## 피칭 5분, Q&A 7분

<img src="./docs/readme/pre-demoday.jpg" width="88%" alt="PRE-DEMO DAY 타이머 대기 화면, 선으로 그린 구 위에 05:00" />

선으로 그린 구가 가운데에 떠 있는 화면이에요.<br/>
진행 방식은 DEMO DAY와 같아요.

<br/>
<br/>

<sub>NETWORKING DAY</sub>

## 3분 한 번

<img src="./docs/readme/networking.jpg" width="88%" alt="NETWORKING DAY 타이머, 지구 사진 위에 디지털 숫자 03:00" />

네트워킹 세션에서 쓴 첫 타이머예요.<br/>
단계 없이 3분을 한 번 셉니다.

</div>

<br/>
<br/>

<div align="center">

<sub>HOW TO USE</sub>

## 행사 당일엔 이렇게

주소를 열고 `F`로 전체화면을 켠 뒤 `Space`로 시작해요.<br/>
다음 팀으로 넘어갈 땐 `0`을 눌러 처음으로 돌려요.

키보드가 없으면 화면을 클릭해도 `Space`와 같고,<br/>
더블클릭하면 전체화면이 돼요.

<br/>

| 키 | 하는 일 |
|:---:|:---|
| `Space` | 시작, 일시정지 |
| `N` / `P` | 다음 단계, 이전 단계 |
| `R` | 지금 단계 리셋 |
| `0` | 처음으로 (다음 팀) |
| `↑` / `↓` | 1분 더하기, 빼기 (`Shift`와 같이 누르면 10초) |
| `T` | 10초 전으로 (종료 화면 미리 보기) |
| `F` | 전체화면 |
| `M` | 음소거 |

<sub>마우스를 움직이면 화면 아래에 단축키 안내가 3초 동안 나와요.</sub>

<sub>NETWORKING DAY 타이머는 단계가 하나라서 <code>N</code>, <code>P</code>, <code>0</code>이 없어요.</sub>

</div>

<br/>
<br/>

<div align="center">

<sub>FOR DEVELOPERS</sub>

## 고치고 배포하기

</div>

<br/>

**폴더 구성**

| 폴더 | 행사 | 배포 주소 |
|:---|:---|:---|
| `demoday/` | DEMO DAY | [ktp-demoday-timer.vercel.app](https://ktp-demoday-timer.vercel.app) |
| `pre-demoday/` | PRE-DEMO DAY | [ktp-predemo-timer.vercel.app](https://ktp-predemo-timer.vercel.app) |
| `/` (루트) | NETWORKING DAY | 배포하지 않음 |

**시간 바꾸기**

해당 폴더 `index.html`의 `PHASES`에서 `sec` 값을 고쳐요. 진행 바 길이 비율은 CSS `.seg[data-key="pitch"]`, `.seg[data-key="qna"]`의 `flex` 값이라 같이 맞춰 줘요.

```js
const PHASES = [
  { key: "pitch", label: "IR PITCH", sec: 7 * 60 },
  { key: "qna",   label: "Q&A",      sec: 8 * 60 },
];
```

행사 당일 갑자기 바뀌면 코드를 고치지 않고 시작 전에 `↑` `↓`로 맞춰도 돼요.

**배포**

KTP Vercel 계정(`ktp-dashboard`)에 행사마다 프로젝트를 따로 두고, Root Directory를 그 행사 폴더로 지정했어요. 그래서 한 행사 타이머를 고쳐도 다른 행사 사이트는 바뀌지 않아요.

| Vercel 프로젝트 | Root Directory | 배포 방법 |
|:---|:---|:---|
| `ktp-predemo-timer` | `pre-demoday` | `main`에 병합되면 자동 배포 |
| `ktp-demoday-timer` | `demoday` | 저장소 루트에서 Vercel CLI로 배포 |

새 행사 타이머는 비슷한 폴더를 복사해서 행사 이름과 시간을 바꾸고, Vercel에 새 프로젝트를 만들어 Root Directory를 그 폴더로 지정하면 돼요.

로컬에서 볼 때는 폴더 안에서 `python3 -m http.server`를 실행하고 `http://localhost:8000`을 열어요.

**브랜치**

`feature/*`에서 작업하고 `develop`에 Squash로 병합한 뒤, `develop`을 `main`에 merge commit으로 병합해요.

<br/>
<br/>

<div align="center">

<sub>K-TECH PIONEERS 행사 운영을 위해 만든 저장소예요.</sub>

</div>
