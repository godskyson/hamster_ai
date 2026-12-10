# hamster_ai · 햄스터S 파이썬 (태블릿 블루투스)

**현재 버전: BETA v1.0.1**

안드로이드 태블릿의 **Chrome**만으로 햄스터S 로봇을 블루투스로 연결하고, **파이썬 코드**로 제어하는 웹앱입니다.
USB 동글이나 PC 없이 태블릿 혼자 동작하며, 한 번 설치하면 인터넷 없이도 실행됩니다.

## 사용 방법

1. 안드로이드 태블릿 **Chrome**에서 이 저장소의 GitHub Pages 주소를 엽니다.
2. Chrome 메뉴(⋮) → **홈 화면에 추가** 또는 **앱 설치** → 홈 화면에 🐹 아이콘이 생깁니다.
3. 아이콘으로 앱을 열고 **🔍 햄스터 찾기** → 목록에서 `HAMSTER-S` 선택
4. 예제를 고르고 **▶ 실행**

> 삼성 인터넷, iPad/iPhone(Safari)은 웹 블루투스를 지원하지 않아 사용할 수 없습니다.
> 로봇은 한 번에 한 기기에만 연결됩니다. (PC 동글, nRF Connect 등과 동시 연결 불가)

## 코드 예시

PC용 `roboid` 라이브러리와 같은 방식으로 씁니다.

```python
from roboid import *

h = HamsterS()
h.leds('green')
h.move_forward(5)      # 5cm 앞으로
h.turn_left(90)        # 왼쪽 90도
print(h.left_proximity(), h.right_proximity())
dispose()
```

지원 기능: 바퀴(`wheels`, `move_forward`, `turn_left`, `*_sec`), 라인트레이서(`line_*`, `cross_*`), LED(`leds`, `left_led`…), 소리(`beep`, `sound`, `note`, `buzzer`), 센서(근접, 바닥, 밝기, 온도, 가속도, 배터리, 신호 세기, `tap`, `free_fall`), `wait`, `wait_until`, `time.sleep`

로봇 없이 연습하려면 **🧪 시뮬레이터**를 누르세요.

## 구성

| 파일 | 내용 |
|---|---|
| `index.html` | 앱 전체 (화면, 블루투스 통신, 브라우저용 roboid 호환 모듈) |
| `sw.js`, `manifest.webmanifest`, `icons/` | 설치형 앱(PWA)과 오프라인 실행 |
| `pyodide/` | 브라우저용 파이썬 엔진 Pyodide 0.29.0 |

앱을 고친 뒤에는 `sw.js`의 `VERSION` 값을 바꿔야 설치된 태블릿에 새 버전이 반영됩니다.

## 출처와 라이선스

- 햄스터S 블루투스 통신 규칙(20바이트 명령/센서 패킷)과 함수 구성은 **roboid** 파이썬 라이브러리
  (http://hamster.school, Copyright (C) 2016 Kwang-Hyun Park, **LGPL 2.1**)의 소스를 참고해 자바스크립트로 옮긴 것입니다.
  따라서 이 저장소의 코드는 **GNU LGPL 2.1** 조건을 따릅니다 (`LICENSE`).
- `pyodide/` 폴더의 파일은 **Pyodide** 프로젝트의 배포본이며 **MPL 2.0** 라이선스입니다 (`pyodide/LICENSE`).
- 햄스터S는 로보메이션의 제품이며, 이 앱은 로보메이션과 관계없는 교육용 비공식 도구입니다.
