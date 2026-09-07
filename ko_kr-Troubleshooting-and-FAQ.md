# ❓ 문제 해결 및 FAQ

| 주제 | 빠른 해결책 |
| :--- | :--- |
| **ModVersionGuard 시작 중단** | Java 25 기반의 Minecraft 26.2+에서 실행 중인지 확인하세요. |
| **버튼 겹침 현상** | 다른 모드가 `InBedChatScreen` 레이아웃을 크게 변경했는지 확인하세요. |
| **채팅 입력이 계속되는 경우** | '채팅 숨기기'를 클릭하여 버튼에 '채팅 표시'가 나타나는지 확인하세요. |

---

## ❓ 자주 묻는 질문 (FAQ)

### Q1: Bed Chat Hider는 멀티플레이어 서버에서 작동하나요?
**답변**: 네! Bed Chat Hider는 100% 클라이언트 전용입니다. 서버에 설치할 필요가 없습니다.

### Q2: 이 모드는 Fabric API가 필요한가요?
**답변**: 아니요. Bed Chat Hider는 **런타임 의존성이 전혀 없으며** 순수 Fabric Loader만으로 구동됩니다.

### Q3: 게임이 ASCII 경고 배너를 출력하며 실행되지 않는 이유는 무엇인가요?
**답변**: 내장된 `ModVersionGuard`가 세이브를 안전하게 보호합니다. 지원되지 않는 버전에서 실행을 시도하면 세이브 손상을 방지하기 위해 게임 시작을 안전하게 중단합니다. Minecraft 26.2+ 이상으로 업데이트하세요.

### Q4: 셰이더 및 다른 수면 모드와 함께 사용할 수 있나요?
**답변**: 네! Bed Chat Hider는 Iris/Sodium 셰이더와 완벽히 호환되며, 특히 **Vanilla Outsider: True Sleep**과 함께 사용할 때 최고의 시각 효과를 선사합니다.

---

*관련 페이지*: [[홈|ko_kr-Home]] | [[버전 호환성|ko_kr-Version-Compatibility]] | [[True Sleep과의 시너지|ko_kr-True-Sleep-Synergy]]
