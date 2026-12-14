# No Ads Brain Rot

광고 없는 패러디 웹 게임 모음. Bottle of water V3.1 / Frost Base V4.9.

## 실행
`index.html`을 브라우저에서 열면 오프라인으로 플레이할 수 있습니다. 저장 파일 내보내기/불러오기를 지원합니다.

## GitHub 업데이트 배포
공개 저장소 `chunsik-011/html_games_offline_test`의 `main` 브랜치 루트에 `index.html`과 `version.json`을 함께 업로드합니다. 새 배포 때 런처의 CURRENT_VERSION 및 version.json의 version을 증가시키고, 최종 index.html 바이트의 SHA-256을 version.json에 기록합니다. 두 파일은 동일 커밋으로 배포하는 것을 권장합니다. 업데이트 버튼은 이 저장소에서 최신 버전을 조회하며 새 HTML을 검증하여 다운로드합니다. 브라우저는 기존 로컬 파일을 덮어쓸 수 없으므로 새 파일을 직접 열고 저장 백업을 가져와야 합니다. 게임은 오프라인에서도 실행되며 업데이트 확인에만 인터넷이 필요합니다.

## 저장
기존 저장 키 유지. 파일 경로 또는 기기가 변경되면 브라우저 저장소가 분리될 수 있으므로 JSON 백업을 먼저 내보내세요.

## 파일
- index.html: 통합 실행판
- version.json: 업데이트 정보
- games/: 개별 게임 HTML
- icon.svg: 런처 아이콘
