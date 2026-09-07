# ⚙️ 설정 및 무구성 설계

| 매개변수 | 사양 요건 |
| :--- | :--- |
| **구성 파일** | `0`개 디스크 파일 (`config/` 폴더 손대지 않음) |
| **설정 GUI** | 불필요 (침대 화면의 플러그 앤 플레이 토글 버튼) |
| **상태 유지 모델** | 메모리 내 세션 저장 (`BedChatHiderClient.hideChat`) |
| **ModMenu 연동** | 메타데이터와 함께 모드 목록에 표시 (설정 화면 불필요) |

---

## 📌 Zero-Configuration Architecture

Bed Chat Hider는 **무설정(Zero-Configuration)** 철학을 바탕으로 제작되었습니다:
* 유지 관리할 복잡한 TOML, JSON 또는 YAML 구성 파일이 없습니다.
* 플레이 전 파일을 수정할 필요가 없습니다. 게임을 실행하고 침대에 누워 버튼을 클릭하기만 하면 됩니다.
* 선택한 토글 상태는 전체 게임 세션 동안 계속 유지됩니다.

---

*관련 페이지*: [[홈|ko_kr-Home]] | [[세션 상태 유지|ko_kr-Session-State-Persistence]] | [[무의존성 architecture|ko_kr-Zero-Dependency-Design]]
