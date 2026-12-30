# 내 회선 수첩 · Android

회선별 잔여량, 월요금과 혜택, 가입·관리 일정을 한곳에서 확인하세요.

[Android v1.14 APK 다운로드](https://github.com/8yyddtwwgs-gif/MVNO-Android-Releases/releases/download/v1.14/MVNO-1.14-154.apk) · [v1.14 릴리스](https://github.com/8yyddtwwgs-gif/MVNO-Android-Releases/releases/tag/v1.14) · [전체 릴리스](https://github.com/8yyddtwwgs-gif/MVNO-Android-Releases/releases) · [SHA256SUMS.txt](SHA256SUMS.txt)

## 내 회선 수첩 v1.14 · 빌드 154

Android 8.0 이상에서 사용하세요. 기존 앱을 삭제하지 않고 업데이트할 수 있습니다.

**설치 전 기존 회선을 백업하세요.** 1.12 이전 버전에서 업데이트하면 ‘추가 메모’가 삭제됩니다. 일반 ‘메모’는 유지됩니다.

- 월별·일별 사용량 그래프를 같은 크기로 맞추고 올해와 직전 두 연도를 선택할 수 있게 했습니다. 저장 기록이 없는 날은 —로 표시됩니다.
- 요금계산기에서 해지일을 선택하면 해당 월 1일부터 해지일까지의 예상 요금을 계산합니다.
- 회선 관리에서 유지기간·할인·데이터 알림을 바로 설정할 수 있습니다. 오늘 조회한 데이터 잔량이 설정 기준 이하이면 홈 카드 테두리가 빨간색으로 바뀝니다.
- 로그인 만료 시 기존 잔량에 이전 조회 표시를 붙이고, 마이알뜰폰 회선 전환 시 이전 사용량이 잘못 저장될 위험을 줄였습니다.
- 증빙 사진 첨부와 검색 메뉴를 제거했습니다. 기존 저장 파일과 이벤트 페이지 캡처는 유지됩니다.
- 혜택 링크를 등록하거나 바꾸면 자동 캡처가 시작됩니다. 로그인 화면과 지연 로딩 때문에 일부 내용이 빠질 수 있으니 저장 결과를 확인하세요.
- 조회 사이트 주소는 **회선 수정**에서 변경합니다. 다른 망의 가림 번호가 겹치면 새 회선 추가와 번호이동 중 하나를 고를 수 있습니다.
- 암호화 백업에 캡처가 포함됩니다. 설정에서 선택한 백업 파일을 삭제할 수 있습니다.
- 홈에서 조회가 끝난 시각을 초 단위로 확인하고 설정의 각 항목을 접고 펼칠 수 있습니다.
- 앱 잠금은 지문을 먼저 확인하고 취소·오류·미등록 시 기기의 패턴, PIN 또는 비밀번호를 사용합니다. 기기에 화면 잠금이 없으면 먼저 등록하세요.
- 위젯 번호 가리기는 꺼짐, 가운데만, 뒤 4자리만 중에서 선택하세요. 앱 잠금을 켜도 위젯은 표시됩니다.
- **설정 → 백업과 앱 관리 → 앱 업데이트**에서 공식 최신 버전을 확인할 수 있습니다. 자동 업데이트(비권장)는 기본으로 꺼져 있습니다. 켜면 앱을 열 때 하루 한 번 확인하며 모바일 데이터가 사용될 수 있습니다. 설치는 직접 승인하세요.
- 앱 안에서 직접 선택한 APK도 인터넷으로 공식 최신 파일과 대조합니다. 해시, 패키지명, 서명 또는 빌드 조건이 맞지 않으면 설치를 중단합니다.

<details>
<summary>설치가 차단될 때 · 개발자 옵션 허용 방법</summary>

일반 설치가 된다면 개발자 옵션을 변경할 필요가 없습니다. **인증되지 않은 개발자** 안내가 표시될 때만 아래 절차를 검토하세요. 출처를 확인할 수 없는 파일이나 타인이 설치를 재촉하는 파일은 열지 마세요.

1. Galaxy에서는 **설정 → 휴대전화 정보 → 소프트웨어 정보 → 빌드 번호**를 7번 누릅니다. 기기에서 요구하면 화면 잠금으로 인증합니다.
2. 설정에서 **개발자 옵션**을 검색하고 **인증되지 않은 개발자의 앱 허용**을 선택합니다. 기기와 적용 시점에 따라 메뉴가 다를 수 있습니다.
3. 화면 안내에 따라 최초 24시간의 보안 대기를 마친 뒤 7일 또는 무기한을 선택합니다. 필요한 기간만 허용하는 편이 안전합니다.
4. 공식 APK와 아래 SHA-256을 다시 확인한 뒤 설치를 진행합니다. 별도로 설치 출처 권한을 요구하면 실제로 사용하는 앱에만 허용하고 설치 후 해제하세요. USB 디버깅은 필요하지 않습니다.

[Google 개발자 옵션 안내](https://developer.android.com/studio/debug/dev-options?hl=ko) · [Android 고객센터의 설치 절차](https://support.google.com/android/answer/17588095?hl=ko)

</details>

<details>
<summary>앱 검증 결과 및 확인하지 못한 범위</summary>

- 자동 테스트 105개 클래스 통과. 이 중 업데이트 검사는 42개 항목입니다.
- 개인정보·매니페스트·위젯 정적 검사 109개를 통과했습니다.
- 기존 인증서와 APK v2·v3 서명을 확인했습니다. 패키지는 `com.mvno.notebook.sync`입니다.
- 실기기 설치, 실제 지문 센서, 통신사 실계정 연동은 확인하지 않았습니다.

</details>

APK SHA-256

`32a4d678297a6441228d69ad13902455959b41572ca10e8fc3785dba3f9ca9e4`

[이전 v1.11 HTML 체험판 다운로드](https://github.com/8yyddtwwgs-gif/MVNO-Android-Releases/releases/download/v1.11/MVNO_Notebook_v1.11.html) · 가상 회선으로 동작하며 로그인, 인증, 동기화 및 설치는 시뮬레이션입니다.

## 이전 버전 미리보기

[v1.07 체험판](https://mvno-notebook-v107.netlify.app/) · [v1.03 앱](https://mvno-notebook-v103.netlify.app/) · [v1.03 위젯](https://mvno-notebook-v103.netlify.app/#widgets) · [v1.03 HTML 다운로드](https://github.com/8yyddtwwgs-gif/MVNO-Android-Releases/releases/download/v1.03/MVNO_Notebook_v1.03.html) · [v1.02 앱](https://mvno-notebook-v102.netlify.app/) · [전체 릴리스](https://github.com/8yyddtwwgs-gif/MVNO-Android-Releases/releases)
