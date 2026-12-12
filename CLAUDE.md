# 우리집 홈캠 (homecam)

안 쓰는 아이폰(13 mini)을 삼각대에 거치해 아기 방 홈캠으로 쓰고, 아이패드 미니/아이폰 17 Pro에서 실시간으로 보는 웹앱.

## 구조
- `index.html` 한 파일(HTML+CSS+JS). 빌드 없음. GitHub Pages(main 브랜치 루트)로 배포.
- WebRTC 영상 전송, 연결 중계(시그널링)는 PeerJS 공개 서버 + jsDelivr CDN의 `peerjs@1.5.4`.
- 카메라 기기는 8자리 코드(localStorage `hc_id`)로 Peer ID `hc-baby-<코드>`를 연다. 보기 기기는 코드를 입력해 호출(`hc_view`에 저장).

## 지킬 것
- 카메라(getUserMedia)는 https에서만 동작. 로컬 파일로는 테스트 불가 → Pages 주소나 `npx serve` + https 터널 사용.
- iOS Safari는 백그라운드/화면 잠금 시 송출이 멈춘다. Wake Lock + 앱을 화면에 유지.
- 아기 영상이므로 프라이버시 우선: 서버에 영상 저장 없음, 코드는 8자리 랜덤, 외부 분석/광고 스크립트 금지.
- 사용자 UI 문구는 한국어.

## 아직 안 된 것 / 다음 할 일
1. 실제 기기 테스트 (13 mini 카메라 ↔ 아이패드 미니/17 Pro 뷰어). 현재 코드는 실기기 미검증.
2. 외부 네트워크(LTE)에서 보기: TURN 서버 필요(예: 무료 티어 Metered/Cloudflare). `new Peer(..., {config:{iceServers:[...]}})`.
3. 소리/움직임 감지 알림, 양방향 말하기, 야간 화질 보정.
4. 홈 화면 추가용 PWA(manifest, 아이콘). 서비스 워커는 선택.
5. 보기 코드 외에 PIN 등 추가 인증 검토.
