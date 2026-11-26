# CQB LITE

실제 교범의 CQB(근접 전투) 절차를 배우고 그대로 실행하는 1인칭 택티컬 협동 게임입니다. 최대 5명, 언리얼 엔진 5.

- 게임 소개 · 개발 진행: https://lite-games-taupe.vercel.app/cqb.html
- 이 저장소에는 **Windows 설치 파일만** 올라옵니다 (오른쪽 **Releases**).

## 설치

1. [최신 릴리스](https://github.com/blendk0/cqb-lite/releases/latest)에서 `CQBLite-Setup.exe`를 받습니다.
2. 실행하면 Windows SmartScreen 창이 뜰 수 있습니다 → **추가 정보** → **실행**.
3. 설치가 끝나면 바탕 화면의 **CQB LITE**로 실행합니다.

설치 프로그램이 필요한 런타임(Visual C++ · DirectX)을 함께 설치하고, 방 만들기용 Windows 방화벽 허용(UDP 7777)을 추가합니다.

## 같이 하기 (개발 테스트 빌드)

- **방 만들기**: 시작 메뉴에서 *방 만들기 (호스트)*.
- **참가**: 호스트의 IP를 입력하고 *참가*.
  - 같은 공유기(집 · PC방)면 호스트의 내부 IP(예: `192.168.0.12`)로 바로 됩니다. 호스트 PC에서 `cmd` → `ipconfig` → *IPv4 주소*.
  - 인터넷 너머 친구와 하려면 호스트가 공유기에서 **UDP 7777** 포트포워딩을 해야 합니다. Steam 친구 초대는 다음 업데이트에서 지원합니다.
- 게임 중 **Esc**: 방에서 나가 시작 메뉴로.

## 권장 사양 (목표)

Windows 10 · 11 64비트, DirectX 12 그래픽 카드. 1080p 60fps(중급 PC) 목표로 최적화 중입니다.

## 출처

재질 · 소품: [Poly Haven](https://polyhaven.com) (CC0). 캐릭터 · 소총: Unreal Engine 템플릿 에셋. 게임 속 장비 이름은 모두 가상입니다.
