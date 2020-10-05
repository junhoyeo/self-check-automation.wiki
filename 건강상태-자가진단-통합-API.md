9월 7일, 기존 방식을 두고 새로 개발된 [**건강상태 자가진단 웹앱**](https://hcs.eduro.go.kr/)의 통합 API 문서입니다.

학생 정보(학교, 이름, 생년월일)와 설정한 비밀번호(처음 정보 입력 시 초기화하지 않았는데도 이를 요구한다면 `1234`로 먼저 확인해 보는 것을 권장)를 입력해 **로그인**을 하면, **참여자 목록**이 표시됩니다(대부분의 학교가 개인별로 사용하고 있으나, 시스템 상에는 그룹별 관리가 가능한 것으로 추정).

이후 진단 문항에 응답한 뒤 제출하고, 결과가 **정상**일 경우 등교가 가능하고, **유증상**일 경우에는 학교 측을 통해 등교가 제한됩니다.

제출 시간이 기록되는데, [당일 오전 시간 이후가 아니라면(새벽 등) 해당일로 기록이 되지 않는다고 하니](http://www.topstarnews.net/news/articleView.html?idxno=831921) 유의해야 합니다.

## POST https://goehcs.eduro.go.kr/v2/findUser
## POST https://goehcs.eduro.go.kr/v2/selectUserGroup
## POST https://goehcs.eduro.go.kr/registerServey