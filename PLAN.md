# Live Chat Customizer - 2일 개발 계획

## 📅 전체 일정 개요

**목표**: 2일 안에 MVP (v1.0.0) 완성 및 테스트 완료
**기간**: Day 1 (8시간) + Day 2 (8시간) = 총 16시간
**결과물**: Chrome Web Store 배포 가능한 확장 프로그램

---

## 🎯 Day 1: 기반 구축 및 핵심 기능 (8시간)

### ✅ Day 1 - Session 1 (2시간): 프로젝트 셋업

#### 1.1 프로젝트 초기화 (30분)
- [ ] Git 저장소 확인
- [ ] `package.json` 생성
  - TypeScript, Webpack, Jest 등 의존성 추가
  - 빌드 스크립트 설정
- [ ] `.gitignore` 생성
- [ ] `README.md` 작성

**의존성 목록**:
```json
{
  "dependencies": {
    "tsyringe": "^4.8.0"
  },
  "devDependencies": {
    "typescript": "^5.3.0",
    "webpack": "^5.89.0",
    "webpack-cli": "^5.1.4",
    "ts-loader": "^9.5.1",
    "copy-webpack-plugin": "^12.0.0",
    "@types/chrome": "^0.0.253",
    "jest": "^29.7.0",
    "ts-jest": "^29.1.1",
    "@types/jest": "^29.5.11"
  }
}
```

#### 1.2 TypeScript 설정 (20분)
- [ ] `tsconfig.json` 생성
  - strict mode 활성화
  - ES2020 타겟
  - decorators 활성화 (DI용)
- [ ] `tsconfig.build.json` 생성 (빌드용)

#### 1.3 Webpack 설정 (40분)
- [ ] `webpack.config.js` 생성
  - 멀티 엔트리 포인트 설정:
    - `content-script.ts`
    - `background.ts`
    - `popup.ts`
    - `options.ts`
  - CSS 로더 설정
  - 파일 복사 플러그인 (manifest, icons, HTML)
  - 개발/프로덕션 모드 분리

#### 1.4 Chrome Extension Manifest (30분)
- [ ] `manifest.json` 생성 (Manifest V3)
- [ ] 아이콘 파일 준비 (16x16, 48x48, 128x128)
- [ ] 권한 설정 (`storage`, `activeTab`, `scripting`)
- [ ] Host permissions (Google Meet, Zoom)

**예상 결과**: `npm run build` 실행 시 `dist/` 폴더에 확장 프로그램 생성

---

### ✅ Day 1 - Session 2 (2시간): Clean Architecture 기반 구조

#### 2.1 Domain Layer (45분)

**엔티티 작성**:
- [ ] `src/domain/entities/ChatStyle.ts`
  ```typescript
  interface ChatStyle {
    id: string;
    platform: Platform;
    background: BackgroundStyle;
    message: MessageStyle;
    layout: LayoutStyle;
    emoji: EmojiStyle;
  }
  ```
- [ ] `src/domain/entities/Platform.ts`
  ```typescript
  enum Platform {
    GoogleMeet = 'google-meet',
    Zoom = 'zoom'
  }
  ```
- [ ] `src/domain/entities/FilterRule.ts`
- [ ] `src/domain/entities/HighlightRule.ts`

**리포지토리 인터페이스**:
- [ ] `src/domain/repositories/IStyleRepository.ts`
- [ ] `src/domain/repositories/ISettingsRepository.ts`

#### 2.2 Application Layer (45분)

**Use Cases 작성**:
- [ ] `src/application/use-cases/ApplyChatStyle.ts`
  - 채팅창에 스타일 적용
  - 플랫폼 어댑터 호출
- [ ] `src/application/use-cases/SaveSettings.ts`
  - 설정을 Chrome Storage에 저장
- [ ] `src/application/use-cases/LoadSettings.ts`
  - 저장된 설정 로드

**DTO 작성**:
- [ ] `src/application/dto/StyleDTO.ts`
- [ ] `src/application/dto/SettingsDTO.ts`

#### 2.3 Infrastructure Layer (30min)

**Repository 구현**:
- [ ] `src/infrastructure/repositories/ChromeStorageStyleRepository.ts`
  - Chrome Storage API 래퍼
  - 비동기 get/set 메서드

**Chrome API 래퍼**:
- [ ] `src/infrastructure/chrome/StorageWrapper.ts`
  - `chrome.storage.sync` 추상화

---

### ✅ Day 1 - Session 3 (2시간): Google Meet 플랫폼 어댑터

#### 3.1 플랫폼 어댑터 인터페이스 (20분)
- [ ] `src/infrastructure/platform-adapters/IPlatformAdapter.ts`
  ```typescript
  interface IPlatformAdapter {
    detectPlatform(): boolean;
    getChatContainer(): HTMLElement | null;
    getMessages(): HTMLElement[];
    applyStyle(style: ChatStyle): void;
    setupObserver(callback: MutationCallback): void;
  }
  ```

#### 3.2 Google Meet 어댑터 구현 (1시간 20분)
- [ ] `src/infrastructure/platform-adapters/GoogleMeetAdapter.ts`
  - DOM 선택자 정의
    ```typescript
    private selectors = {
      chatContainer: '.p4ZXGd',  // 채팅 컨테이너
      messageList: '.z38b6',      // 메시지 리스트
      message: '.oIy2qc'          // 개별 메시지
    };
    ```
  - `detectPlatform()`: URL 확인 (`meet.google.com`)
  - `getChatContainer()`: 채팅 컨테이너 찾기
  - `applyStyle()`: CSS 적용
    - 배경 투명도: `background-color: rgba(r, g, b, opacity)`
    - 폰트 스타일: `font-family`, `font-size`, `font-weight`
  - `setupObserver()`: MutationObserver 설정

**테스트 방법**:
- Google Meet 실제 페이지에서 선택자 확인
- Chrome DevTools로 DOM 구조 분석

#### 3.3 기본 스타일 적용 로직 (20min)
- [ ] CSS Injection 유틸리티 작성
  - `src/infrastructure/utils/StyleInjector.ts`
  - `injectCSS(element: HTMLElement, css: string)`

---

### ✅ Day 1 - Session 4 (2시간): Content Script 및 기본 UI

#### 4.1 DI Container 설정 (30min)
- [ ] `src/di-container.ts` 생성
  - TSyringe 설정
  - 의존성 등록
  ```typescript
  container.register<IStyleRepository>('IStyleRepository', {
    useClass: ChromeStorageStyleRepository
  });
  ```

#### 4.2 Content Script 메인 (45min)
- [ ] `src/presentation/content-script/main.ts`
  ```typescript
  // 플랫폼 감지
  // 어댑터 로드
  // 설정 로드 및 적용
  // 플로팅 버튼 표시
  ```
- [ ] `src/presentation/content-script/ChatCustomizer.ts`
  - 실제 스타일 적용 로직
  - MutationObserver 관리

#### 4.3 플로팅 버튼 UI (45min)
- [ ] `src/presentation/content-script/FloatingButton.ts`
  - 드래그 가능한 버튼 생성
  - 클릭 시 간단한 설정 패널 토글
  - 최소화/최대화 기능

**HTML 구조**:
```html
<div id="live-chat-customizer-floating">
  <button id="toggle-button">🎨</button>
  <div id="quick-panel" class="hidden">
    <label>배경 투명도</label>
    <input type="range" min="0" max="100" />
  </div>
</div>
```

**스타일링**:
- [ ] `src/presentation/content-script/styles.css`
  - z-index 높게 설정
  - Shadow DOM 사용 고려

---

## 🎯 Day 2: 기능 확장 및 완성 (8시간)

### ✅ Day 2 - Session 1 (2시간): Zoom 지원 추가

#### 5.1 Zoom 플랫폼 어댑터 (1시간 30분)
- [ ] `src/infrastructure/platform-adapters/ZoomAdapter.ts`
  - DOM 선택자 정의 (Zoom용)
    ```typescript
    private selectors = {
      chatContainer: '.chat-container',
      messageList: '.chat-receiver__message-list',
      message: '.chat-message'
    };
    ```
  - Google Meet 어댑터와 동일한 인터페이스 구현
  - Zoom 특화 스타일 적용 로직

**선택자 확인**:
- Zoom 웹 클라이언트 (zoom.us/wc/join)에서 테스트
- 실제 미팅 참여하여 DOM 확인

#### 5.2 플랫폼 자동 감지 (30min)
- [ ] `src/infrastructure/platform-adapters/PlatformDetector.ts`
  ```typescript
  class PlatformDetector {
    static detect(): IPlatformAdapter | null {
      if (GoogleMeetAdapter.canHandle()) return new GoogleMeetAdapter();
      if (ZoomAdapter.canHandle()) return new ZoomAdapter();
      return null;
    }
  }
  ```

---

### ✅ Day 2 - Session 2 (2시간): 고급 스타일링 기능

#### 6.1 메시지 필터링 (45min)
- [ ] `src/application/use-cases/FilterMessages.ts`
  - 키워드 기반 필터
  - 정규식 지원
  - 메시지 숨김/표시

**구현 로직**:
```typescript
messages.forEach(msg => {
  const text = msg.textContent || '';
  const shouldHide = filterRules.some(rule =>
    new RegExp(rule.pattern).test(text) && rule.action === 'hide'
  );
  msg.style.display = shouldHide ? 'none' : 'block';
});
```

#### 6.2 키워드 하이라이팅 (45min)
- [ ] `src/application/use-cases/HighlightMessages.ts`
  - 정규식으로 텍스트 매칭
  - 일치하는 부분에 `<span>` 태그로 감싸기
  - 우선순위에 따른 스타일 적용

#### 6.3 고급 스타일 옵션 (30min)
- [ ] 채팅창 크기 조절
  - 너비/높이 슬라이더
  - CSS `width`, `height` 적용
- [ ] 이모지 크기 조절
  - 이모지 선택자 찾기
  - `font-size` 또는 `transform: scale()` 적용

---

### ✅ Day 2 - Session 3 (2시간): UI 완성

#### 7.1 Popup UI (45min)
- [ ] `src/presentation/popup/popup.html`
  ```html
  <div class="popup-container">
    <h3>Live Chat Customizer</h3>
    <div class="toggle-section">
      <label>활성화</label>
      <input type="checkbox" id="enable-toggle" />
    </div>
    <button id="open-options">전체 설정 열기</button>
  </div>
  ```
- [ ] `src/presentation/popup/popup.ts`
  - 현재 플랫폼 표시
  - 빠른 토글 기능
  - Options 페이지 열기

#### 7.2 Options Page UI (1시간)
- [ ] `src/presentation/options/options.html`
  - 탭 UI (배경, 메시지, 레이아웃, 필터)
  - 각 설정 섹션
    - 배경 투명도 슬라이더
    - 색상 피커 (HTML5 `<input type="color">`)
    - 폰트 선택 드롭다운
    - 크기 조절 슬라이더

- [ ] `src/presentation/options/options.ts`
  - 설정 로드/저장
  - 실시간 미리보기 (iframe 또는 mock 데이터)
  - 초기화 버튼

**UI 레이아웃**:
```
┌─────────────────────────────────────┐
│  Live Chat Customizer - 설정        │
├─────────────────────────────────────┤
│ [배경] [메시지] [레이아웃] [필터]    │
├─────────────────────────────────────┤
│                                     │
│  배경 투명도: [========○-] 80%      │
│  배경 색상: [#ffffff] [색상 선택기]  │
│                                     │
│  폰트: [Sans-serif ▼]               │
│  크기: [==○=====] 14px              │
│                                     │
│  [저장] [초기화]                     │
└─────────────────────────────────────┘
```

#### 7.3 스타일링 (15min)
- [ ] `src/presentation/popup/styles.css`
- [ ] `src/presentation/options/styles.css`
  - 깔끔한 모던 UI
  - 반응형 레이아웃

---

### ✅ Day 2 - Session 4 (2시간): 테스트 및 마무리

#### 8.1 단위 테스트 (45min)
- [ ] Domain 계층 테스트
  ```typescript
  // ChatStyle.test.ts
  describe('ChatStyle', () => {
    it('should create valid chat style', () => {
      // ...
    });
  });
  ```
- [ ] Use Case 테스트
  ```typescript
  // ApplyChatStyle.test.ts
  ```

**테스트 커버리지 목표**: 70% 이상

#### 8.2 통합 테스트 (30min)
- [ ] Google Meet에서 실제 테스트
  - 배경 투명도 적용 확인
  - 메시지 스타일 변경 확인
  - 필터링 동작 확인
- [ ] Zoom에서 실제 테스트
  - 동일한 기능 확인

#### 8.3 버그 수정 및 최적화 (30min)
- [ ] 발견된 버그 수정
- [ ] 성능 최적화
  - MutationObserver throttling
  - 불필요한 리렌더링 방지
- [ ] 메모리 누수 확인

#### 8.4 빌드 및 패키징 (15min)
- [ ] 프로덕션 빌드 실행
  ```bash
  npm run build
  ```
- [ ] `dist/` 폴더 압축 (ZIP)
- [ ] Chrome에서 로드 테스트
  - `chrome://extensions`
  - "압축해제된 확장 프로그램 로드"

---

## 📋 체크리스트 요약

### Day 1 완료 기준
- [ ] 프로젝트 빌드 성공 (`npm run build`)
- [ ] Google Meet에서 배경 투명도 조절 가능
- [ ] 플로팅 버튼 표시 및 기본 설정 패널 동작
- [ ] 설정 저장/로드 기능 동작

### Day 2 완료 기준
- [ ] Zoom 지원 완료
- [ ] 모든 UI 페이지 완성 (Popup, Options)
- [ ] 필터링 및 하이라이팅 동작
- [ ] 테스트 통과 (단위 + 통합)
- [ ] 배포 가능한 ZIP 파일 생성

---

## 🎨 UI/UX 스타일 가이드

### 디자인 원칙
1. **미니멀리즘**: 불필요한 요소 제거, 깔끔한 인터페이스
2. **직관성**: 사용자가 즉시 이해할 수 있는 UI
3. **일관성**: 모든 페이지에서 동일한 디자인 언어 사용

### 색상 팔레트
```css
:root {
  --primary: #4285f4;      /* Google Blue */
  --secondary: #34a853;    /* Green */
  --background: #ffffff;
  --surface: #f8f9fa;
  --text-primary: #202124;
  --text-secondary: #5f6368;
  --border: #dadce0;
}
```

### 타이포그래피
- **제목**: 16px, Medium (500)
- **본문**: 14px, Regular (400)
- **캡션**: 12px, Regular (400)
- **폰트**: system-ui, -apple-system, sans-serif

---

## 🚀 빌드 및 실행 명령어

### 개발 모드
```bash
npm install           # 의존성 설치
npm run dev          # Watch 모드로 빌드
```

### 프로덕션 빌드
```bash
npm run build        # 프로덕션 빌드
npm run test         # 테스트 실행
npm run lint         # 린팅
```

### Chrome에 로드
1. `chrome://extensions` 접속
2. "개발자 모드" 활성화
3. "압축해제된 확장 프로그램 로드" 클릭
4. `dist/` 폴더 선택

---

## 📊 진행 상황 추적

### Day 1 진행률
- [ ] Session 1: 프로젝트 셋업 (0/4)
- [ ] Session 2: Clean Architecture 구조 (0/3)
- [ ] Session 3: Google Meet 어댑터 (0/3)
- [ ] Session 4: Content Script & UI (0/3)

**Day 1 완료율**: 0/13 작업

### Day 2 진행률
- [ ] Session 1: Zoom 지원 (0/2)
- [ ] Session 2: 고급 스타일링 (0/3)
- [ ] Session 3: UI 완성 (0/3)
- [ ] Session 4: 테스트 & 마무리 (0/4)

**Day 2 완료율**: 0/12 작업

---

## 🎯 성공 지표

### 기능 완성도
- [x] Google Meet 배경 투명도 조절
- [x] Zoom 배경 투명도 조절
- [x] 메시지 스타일링 (폰트, 색상, 크기)
- [x] 채팅창 크기 조절
- [x] 필터링 기능
- [x] 하이라이팅 기능
- [x] 설정 저장/로드
- [x] Popup UI
- [x] Options UI
- [x] 플로팅 버튼

### 품질 지표
- [ ] 테스트 커버리지 ≥ 70%
- [ ] 빌드 에러 없음
- [ ] ESLint 경고 없음
- [ ] Chrome 확장 프로그램 경고 없음
- [ ] 메모리 사용량 < 50MB
- [ ] CPU 사용률 < 5% (idle)

---

## ⚠️ 리스크 및 대응 방안

### 리스크 1: DOM 선택자 변경
- **문제**: Google Meet/Zoom이 DOM 구조를 변경할 수 있음
- **대응**:
  - 여러 대체 선택자 준비
  - querySelector 실패 시 재시도 로직
  - 에러 핸들링 강화

### 리스크 2: CSP(Content Security Policy) 제약
- **문제**: 일부 사이트에서 인라인 스타일 차단
- **대응**:
  - CSS 파일로 스타일 주입
  - `chrome.scripting.insertCSS` API 사용

### 리스크 3: 시간 부족
- **문제**: 2일 안에 모든 기능 구현이 어려울 수 있음
- **대응**:
  - MVP 기능에 집중 (배경 투명도, 기본 스타일링)
  - 고급 기능(필터링, 하이라이팅)은 우선순위 낮춤
  - 필요시 Day 3로 연장

---

## 📝 참고 자료

### 개발 문서
- [Chrome Extension Manifest V3](https://developer.chrome.com/docs/extensions/mv3/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Webpack Configuration](https://webpack.js.org/configuration/)

### 플랫폼별 참고
- [Google Meet DOM 구조 분석](https://meet.google.com/)
- [Zoom Web Client](https://zoom.us/wc/join)

### Clean Architecture
- [The Clean Architecture (Uncle Bob)](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)

---

## ✅ 최종 목표

**2일 후 달성할 것**:
1. ✅ Google Meet과 Zoom에서 채팅창 배경 투명도 조절 가능
2. ✅ 메시지 스타일 커스터마이징 (폰트, 색상, 크기)
3. ✅ 직관적인 UI (Popup, Options, 플로팅 버튼)
4. ✅ 설정 저장/로드 기능
5. ✅ 배포 가능한 Chrome 확장 프로그램 패키지
6. ✅ 기본 테스트 커버리지

**선택 사항** (시간 허용 시):
- 메시지 필터링
- 키워드 하이라이팅
- 이모지 크기 조절
- 채팅창 위치 조절

---

이 계획을 따라 진행하면 2일 안에 완성 가능합니다! 🚀
