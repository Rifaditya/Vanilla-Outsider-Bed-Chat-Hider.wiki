# ⚡ 무의존성 architecture

| 매개변수 | 기술 사양 |
| :--- | :--- |
| **Runtime Dependencies** | **Zero Runtime Dependencies** (`fabricloader: >=0.16.9`, `minecraft: >=26.2-`, `java: >=25`) |
| **런타임 Fabric API** | **불필요** (v1.0.2에서 제거됨) |
| **JAR 파일 크기** | 최소한의 크기 (~528 KB) |
| **모드팩 모드 수** | 독립형 플러그 앤 플레이 |

---

## 🎯 런타임 의존성 제로 철학

많은 편의성 모드가 불필요하게 무거운 런타임 라이브러리 번들에 의존합니다. Bed Chat Hider는 바닐라 Minecraft GUI 클래스와 표준 Fabric Loader 진입점만을 사용하여 완벽한 기능을 구현합니다:
1. **버전 충돌 0%**: Fabric API 하위 모듈 버전 불일치로 인한 충돌이 전혀 발생하지 않습니다.
2. **즉각적인 로딩**: 클라이언트 초기화 중 종속성 그래프 확인 지연이 전혀 없습니다.
3. **모든 모드팩 호환**: 설치된 모드 프레임워크 버전에 관계없이 모든 클라이언트 인스턴스에 즉시 투입할 수 있습니다.

---

*관련 페이지*: [[홈|ko_kr-Home]] | [[버전 호환성|ko_kr-Version-Compatibility]] | [[개발자 환경 설정 및 빌드|ko_kr-Developer-Setup-and-Building]]
