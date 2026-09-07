# 📜 게임 규칙 (GameRules)

| 매개변수 | 정책 및 적용 범위 |
| :--- | :--- |
| **Mod Category** | **Pure Client-Side Quality-of-Life Mod** |
| **등록된 커스텀 GameRules** | `0` (서버 측 규칙 없음) |
| **서버 상호작용** | 없음 (클라이언트 로컬 UI 수정 전용) |
| **멀티플레이어 호환성** | 100% 바닐라 및 모드 서버와 완벽 호환 |

---

## 📌 비등록 정책 및 설계 범위

Bed Chat Hider는 의도적으로 **커스텀 GameRules를 등록하지 않습니다**:
* 이 모드는 클라이언트 화면 렌더러(`InBedChatScreen` 및 `ChatScreen`) 내부에서만 순수하게 작동합니다.
* 수면과 관련된 서버 게임 규칙(`playersSleepingPercentage` 또는 `doDaylightCycle` 등)은 100% 그대로 유지되며 정상 작동합니다.
* 플레이어는 서버 측 지원이나 권한 없이도 클라이언트에 Bed Chat Hider를 설치한 상태로 모든 바닐라 또는 모드 전용 서버에 접속할 수 있습니다.

---

*관련 페이지*: [[홈|ko_kr-Home]] | [[명령어 및 설계 정책|ko_kr-Commands]] | [[설정 및 무구성 설계|ko_kr-Configuration]]
