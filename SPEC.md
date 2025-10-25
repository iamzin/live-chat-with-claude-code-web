# Live Chat Customizer - Chrome Extension Specification

## 1. 개요

### 1.1 프로젝트 목표
Google Meet, Zoom 등의 라이브 채팅 창을 커스터마이징하여 발표 시 시각적 가독성을 향상시키는 Chrome 브라우저 확장 프로그램

### 1.2 주요 사용 사례
- 발표자가 Google Meet에서 채팅 배경을 투명하게 하여 화면 공유 시 채팅을 실시간으로 확인
- Zoom 웨비나/미팅에서 채팅창 스타일을 커스터마이징하여 시각적 개선
- OBS 등 방송 소프트웨어에서 브라우저 소스로 채팅창 캡처

### 1.3 기술 스택
- **언어**: TypeScript
- **아키텍처**: Clean Architecture
- **플랫폼**: Chrome Extension (Manifest V3)
- **빌드 도구**: Webpack
- **스타일링**: CSS Modules / Styled Components (TBD)

---

## 2. 지원 플랫폼

### 2.1 우선 지원 플랫폼
1. **Google Meet** (meet.google.com)
2. **Zoom** (zoom.us)

### 2.2 향후 확장 가능 플랫폼 (Phase 2)
- YouTube Live
- Twitch
- Microsoft Teams

---

## 3. 핵심 기능 (MVP)

### 3.1 채팅창 스타일 커스터마이징

#### 3.1.1 배경 투명도 조절
- **기능**: 채팅창 배경의 투명도를 0% (완전 투명) ~ 100% (불투명) 범위에서 조절
- **UI**: 슬라이더 컨트롤
- **저장**: 플랫폼별로 설정 저장

#### 3.1.2 채팅 메시지 스타일링
- **폰트**:
  - 폰트 패밀리 선택 (기본 시스템 폰트 + 웹 폰트)
  - 폰트 크기 조절 (10px ~ 32px)
  - 폰트 굵기 (Regular, Medium, Bold)

- **색상**:
  - 텍스트 색상 (Color Picker)
  - 배경 색상 (Color Picker)
  - 사용자별 색상 하이라이팅 옵션

#### 3.1.3 채팅창 레이아웃
- **크기 조절**:
  - 너비: 200px ~ 800px
  - 높이: 300px ~ 1200px
  - 비율 고정 옵션

- **위치 조절**:
  - 드래그 앤 드롭으로 위치 이동
  - 화면 모서리/중앙 스냅 기능
  - 위치 좌표 저장

#### 3.1.4 메시지 필터링 및 하이라이팅
- **필터링**:
  - 키워드 기반 필터 (정규식 지원)
  - 특정 사용자 메시지 필터
  - 시스템 메시지 숨기기 옵션

- **하이라이팅**:
  - 키워드 하이라이팅 (배경색, 텍스트 색상)
  - 멘션 하이라이팅
  - 중요도 레벨별 색상 구분

#### 3.1.5 채팅 속도 제어
- **슬로우 모드**: 메시지 표시 딜레이 설정 (0ms ~ 5000ms)
- **자동 스크롤**: 새 메시지 자동 스크롤 ON/OFF
- **메시지 개수 제한**: 화면에 표시할 최대 메시지 수

#### 3.1.6 이모지 및 스티커
- **이모지 크기**: 100% ~ 300% 조절
- **애니메이션**: 이모지 애니메이션 ON/OFF
- **인라인 표시**: 이모지 인라인/별도 라인 표시

### 3.2 설정 UI

#### 3.2.1 Chrome 확장 프로그램 팝업
- **위치**: Chrome 툴바의 확장 프로그램 아이콘 클릭
- **기능**:
  - 빠른 토글 (커스터마이징 ON/OFF)
  - 주요 설정 바로가기
  - 현재 활성 플랫폼 표시
  - "전체 설정" 버튼 (Options 페이지로 이동)

#### 3.2.2 페이지 내 플로팅 버튼
- **위치**: 채팅창 근처 또는 화면 모서리
- **기능**:
  - 드래그 가능한 플로팅 버튼
  - 클릭 시 인라인 설정 패널 표시
  - 최소화/최대화 토글
  - 실시간 미리보기

#### 3.2.3 전체 설정 페이지 (Options Page)
- **위치**: chrome://extensions -> 확장 프로그램 옵션
- **기능**:
  - 모든 커스터마이징 옵션 접근
  - 플랫폼별 설정 관리
  - 설정 가져오기/내보내기 (JSON)
  - 초기화 버튼

### 3.3 OBS 연동 지원
- **투명 배경 모드**: 배경을 완전 투명하게 설정 가능
- **채팅창 추출**: 채팅창만 별도 윈도우로 띄우기 (Browser Source용)
- **최적화**: 불필요한 UI 요소 제거 모드

---

## 4. Clean Architecture 설계

### 4.1 레이어 구조

```
src/
├── domain/                    # 도메인 계층
│   ├── entities/             # 엔티티
│   │   ├── ChatMessage.ts
│   │   ├── ChatStyle.ts
│   │   ├── FilterRule.ts
│   │   └── HighlightRule.ts
│   ├── repositories/         # 리포지토리 인터페이스
│   │   ├── IStyleRepository.ts
│   │   └── ISettingsRepository.ts
│   └── services/             # 도메인 서비스
│       └── ChatStyleService.ts
│
├── application/              # 애플리케이션 계층
│   ├── use-cases/           # 유스케이스
│   │   ├── ApplyChatStyle.ts
│   │   ├── FilterMessages.ts
│   │   ├── HighlightMessages.ts
│   │   ├── SaveSettings.ts
│   │   └── LoadSettings.ts
│   └── dto/                 # Data Transfer Objects
│       ├── StyleDTO.ts
│       └── SettingsDTO.ts
│
├── infrastructure/           # 인프라 계층
│   ├── repositories/        # 리포지토리 구현
│   │   ├── ChromeStorageStyleRepository.ts
│   │   └── ChromeStorageSettingsRepository.ts
│   ├── platform-adapters/   # 플랫폼별 어댑터
│   │   ├── GoogleMeetAdapter.ts
│   │   ├── ZoomAdapter.ts
│   │   └── BasePlatformAdapter.ts
│   └── chrome/              # Chrome API 래퍼
│       ├── StorageWrapper.ts
│       └── MessageWrapper.ts
│
└── presentation/             # 프레젠테이션 계층
    ├── content-script/      # Content Scripts
    │   ├── main.ts
    │   ├── ChatCustomizer.ts
    │   └── FloatingButton.ts
    ├── popup/               # Extension Popup
    │   ├── popup.html
    │   ├── popup.ts
    │   └── components/
    ├── options/             # Options Page
    │   ├── options.html
    │   ├── options.ts
    │   └── components/
    └── background/          # Service Worker
        └── background.ts
```

### 4.2 의존성 규칙
- **Domain**: 외부 의존성 없음 (순수 비즈니스 로직)
- **Application**: Domain에만 의존
- **Infrastructure**: Domain, Application에 의존
- **Presentation**: 모든 계층에 의존 가능 (DI 컨테이너 사용)

### 4.3 의존성 주입
- **DI Container**: TSyringe 또는 InversifyJS 사용
- **인터페이스 기반**: 모든 의존성은 인터페이스를 통해 주입

---

## 5. 플랫폼별 구현 상세

### 5.1 Google Meet
- **채팅창 선택자**: `.chat-window`, `.conversation-view`
- **메시지 선택자**: `.chat-message-item`
- **주요 기능**:
  - 채팅창 배경 투명도
  - 메시지 스타일링
  - 이모지 크기 조절

### 5.2 Zoom
- **채팅창 선택자**: `.chat-container`, `.chat-receiver-list`
- **메시지 선택자**: `.chat-message`
- **주요 기능**:
  - 채팅창 배경 투명도
  - 메시지 스타일링
  - 필터링/하이라이팅

### 5.3 플랫폼 감지
- URL 패턴 매칭
- DOM 구조 분석
- 자동 플랫폼 전환

---

## 6. 데이터 모델

### 6.1 ChatStyle (엔티티)
```typescript
interface ChatStyle {
  id: string;
  platform: Platform;
  background: {
    opacity: number;        // 0 ~ 1
    color: string;          // HEX color
  };
  message: {
    fontFamily: string;
    fontSize: number;       // px
    fontWeight: number;
    textColor: string;
    backgroundColor: string;
  };
  layout: {
    width: number;
    height: number;
    position: { x: number; y: number };
  };
  emoji: {
    scale: number;          // 1 ~ 3
    enableAnimation: boolean;
  };
  createdAt: Date;
  updatedAt: Date;
}
```

### 6.2 FilterRule (엔티티)
```typescript
interface FilterRule {
  id: string;
  type: 'keyword' | 'user' | 'system';
  pattern: string;          // 정규식 지원
  action: 'hide' | 'show';
  enabled: boolean;
}
```

### 6.3 HighlightRule (엔티티)
```typescript
interface HighlightRule {
  id: string;
  type: 'keyword' | 'mention';
  pattern: string;
  style: {
    backgroundColor: string;
    textColor: string;
    fontWeight?: number;
  };
  priority: number;
  enabled: boolean;
}
```

---

## 7. Chrome Extension 구조

### 7.1 Manifest V3
```json
{
  "manifest_version": 3,
  "name": "Live Chat Customizer",
  "version": "1.0.0",
  "permissions": [
    "storage",
    "activeTab",
    "scripting"
  ],
  "host_permissions": [
    "https://meet.google.com/*",
    "https://*.zoom.us/*"
  ],
  "content_scripts": [
    {
      "matches": [
        "https://meet.google.com/*",
        "https://*.zoom.us/*"
      ],
      "js": ["content-script.js"],
      "css": ["content-styles.css"],
      "run_at": "document_idle"
    }
  ],
  "background": {
    "service_worker": "background.js"
  },
  "action": {
    "default_popup": "popup.html",
    "default_icon": {
      "16": "icons/icon16.png",
      "48": "icons/icon48.png",
      "128": "icons/icon128.png"
    }
  },
  "options_page": "options.html"
}
```

### 7.2 Content Script 동작
1. 페이지 로드 감지
2. 플랫폼 식별
3. 적절한 어댑터 로드
4. 저장된 설정 적용
5. 플로팅 버튼 표시
6. MutationObserver로 동적 변경 감지

### 7.3 Background Service Worker
- 설정 동기화
- 플랫폼 간 메시지 전달
- 업데이트 체크

---

## 8. 주요 유스케이스

### 8.1 채팅창 배경 투명도 조절
1. 사용자가 투명도 슬라이더 조작
2. `ApplyChatStyle` 유스케이스 실행
3. 플랫폼 어댑터가 적절한 CSS 적용
4. 설정 자동 저장

### 8.2 메시지 필터링
1. 사용자가 필터 규칙 추가
2. `FilterMessages` 유스케이스 실행
3. MutationObserver가 새 메시지 감지
4. 필터 규칙에 따라 메시지 숨김/표시

### 8.3 키워드 하이라이팅
1. 사용자가 하이라이팅 규칙 추가
2. `HighlightMessages` 유스케이스 실행
3. 정규식으로 메시지 검색
4. 일치하는 텍스트에 스타일 적용

---

## 9. 비기능 요구사항

### 9.1 성능
- 채팅창 렌더링 지연 < 50ms
- 메모리 사용량 < 50MB
- CPU 사용률 < 5% (idle 상태)

### 9.2 호환성
- Chrome 버전: 88 이상
- TypeScript: 5.0 이상
- Node.js: 18 이상 (개발 환경)

### 9.3 보안
- XSS 방어: 사용자 입력 sanitize
- CSP 준수: Content Security Policy 준수
- 권한 최소화: 필요한 권한만 요청

### 9.4 사용성
- 직관적인 UI/UX
- 실시간 미리보기
- 명확한 에러 메시지

---

## 10. 개발 로드맵

### Phase 1: MVP (v1.0.0)
- [x] 프로젝트 구조 설정
- [ ] Google Meet 지원
  - [ ] 배경 투명도 조절
  - [ ] 메시지 스타일링
  - [ ] 크기/위치 조절
- [ ] Zoom 지원
  - [ ] 배경 투명도 조절
  - [ ] 메시지 스타일링
- [ ] 기본 UI
  - [ ] Chrome 확장 팝업
  - [ ] 플로팅 버튼
  - [ ] 옵션 페이지
- [ ] 설정 저장/로드

### Phase 2: 고급 기능 (v1.1.0)
- [ ] 메시지 필터링
- [ ] 키워드 하이라이팅
- [ ] 채팅 속도 제어
- [ ] 이모지 크기 조절

### Phase 3: 향후 개선사항 (v2.0.0+)
- [ ] 프리셋 저장/전환 기능
- [ ] 프리셋 공유/내보내기
- [ ] 채팅 로그 저장/내보내기
- [ ] 슈퍼챗/도네이션 하이라이팅
- [ ] TTS (텍스트 읽기)
- [ ] YouTube Live, Twitch 지원
- [ ] 그린스크린 모드

---

## 11. 테스트 전략

### 11.1 단위 테스트
- 도메인 계층: 100% 커버리지 목표
- 애플리케이션 계층: 90% 커버리지 목표
- 테스트 프레임워크: Jest

### 11.2 통합 테스트
- 플랫폼 어댑터 테스트
- Chrome API 통합 테스트

### 11.3 E2E 테스트
- Playwright 사용
- Google Meet, Zoom 실제 페이지 테스트

---

## 12. 빌드 및 배포

### 12.1 개발 환경
```bash
npm run dev        # 개발 모드 (watch)
npm run build      # 프로덕션 빌드
npm run test       # 테스트 실행
npm run lint       # 코드 린팅
```

### 12.2 배포
- Chrome Web Store 배포
- 자동 버전 관리 (Semantic Versioning)
- 릴리즈 노트 자동 생성

---

## 13. 기술 부채 및 제약사항

### 13.1 알려진 제약사항
- Google Meet/Zoom의 DOM 구조 변경 시 업데이트 필요
- CSP가 엄격한 사이트에서 일부 기능 제한 가능
- Shadow DOM 사용 사이트에서 스타일 적용 어려움

### 13.2 향후 개선 필요
- 다국어 지원 (i18n)
- 접근성 (a11y) 개선
- 다크 모드 지원

---

## 14. 참고 자료

- [Chrome Extension Manifest V3 가이드](https://developer.chrome.com/docs/extensions/mv3/)
- [Clean Architecture (Robert C. Martin)](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [TypeScript 공식 문서](https://www.typescriptlang.org/docs/)
