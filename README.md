# 앱별 개인정보처리방침

아래에서 앱을 선택하세요. **공개 주소**와 **저장소의 개정본**은 반영 시점에 따라 다를 수 있습니다. 계정 삭제나 문의 전에 사용 중인 버전의 안내를 확인하세요.

| 앱과 공개 주소 | 계정과 기록 관리 | 개정본 |
| --- | --- | --- |
| [퀴즈 앱](https://brokenmental.github.io/privacy-policy/quiz/) | 마이페이지에서 회원 탈퇴. 스토어 구매 내역은 별도 관리 | [HTML](quiz/index.html) |
| [일기공부](https://brokenmental.github.io/privacy-policy/diarystudy/) | 설정에서 회원 탈퇴. AI 분석 요청과 탈퇴 후 남는 정산 기록 안내 | [HTML](diarystudy/index.html) |
| [라펀다스](https://brokenmental.github.io/privacy-policy/lafundas/) | 기기에서 데이터 초기화. 스토어·광고 정보는 별도 관리 | [HTML](lafundas/index.html) |
| [두뇌 놀이터](https://brokenmental.github.io/privacy-policy/brain-playground/) | 기기 기록과 Google Play Games 데이터는 따로 관리 | [HTML](brain-playground/index.html) |
| [배워언어](https://brokenmental.github.io/privacy-policy/learn-lang/) | 서버 백업만 삭제하거나 본인 확인 후 앱 계정까지 삭제 | [HTML](learn-lang/index.html) |
| [시프띵](https://brokenmental.github.io/privacy-policy/shifthing/) | 계정 삭제 신청 후 3일 안에 취소 가능 | [HTML](shifthing/index.html) |
| [AI Meter Widget](https://brokenmental.github.io/privacy-policy/ai-meter/) | Windows에서 사용량 조회와 작업 알림을 따로 해제하고 PC에 남은 기록 삭제 | [HTML](ai-meter/index.html) |

Google 로그인 비밀번호는 Google 계정에서 변경합니다. 앱 삭제나 로그아웃만으로 클라우드 기록이 삭제되지 않을 수 있습니다. 삭제 기능을 사용할 수 없으면 해당 앱의 방침에 있는 문의처로 연락하세요. 비밀번호, 인증번호, 구매 토큰이나 일기 원문은 보내지 마세요.

## 계정과 외부 전송 및 삭제 범위 정정

2026년 12월 31일 공지한 퀴즈 앱, 일기공부, 배워언어, 두뇌 놀이터의 방침은 각각 게시 시점부터 적용합니다. 각 문서 상단에서 개정 전 방침을 열어 비교할 수 있습니다. 배워언어는 [이용약관의 시행 시각](https://brokenmental.github.io/terms-of-service/learn-lang/)이 방침과 다릅니다.

[변경과 검증 기록](todo_logs/todo_log_2026-12-31.md#계정과-외부-전송-및-삭제-범위-정정)

## 반복 실행과 디스크 사용량

1. 개발 전과 검증 직전에 저장소 전체와 `learn-lang/`의 파일 수와 바이트 합계를 기록한다. 숨김 파일을 포함하고 `.git`과 링크는 제외한다. 공유 캐시와 가상 디스크는 별도로 표시한다.
2. 저장소 루트에서 `Get-ChildItem -Path */index.html -File | ForEach-Object { $html = Get-Content -LiteralPath $_.FullName -Raw -Encoding utf8; if ($html -notmatch '<title>' -or $html -notmatch 'viewport' -or $html -notmatch '</html>') { throw $_.Name }; $_.Directory.Name }` 명령을 같은 조건으로 두 번 실행한다. 각 실행 후 같은 범위를 측정하고 새 경로가 계속 생기는지 확인한다. 다른 작업이 파일을 생성한다면 해당 출력도 따로 측정한다.
3. 모든 앱의 `index.html`을 검사한다. 이전 방침과 공개 URL은 유지한다. 정리 전후 수치와 보존 이유, 재검증 결과는 날짜별 작업 로그에 남긴다.
