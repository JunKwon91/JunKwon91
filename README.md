# 박준권 · React Native 개발자

실시간 채팅, 동영상 피드, 결제, 지도 길안내처럼 사용자가 매일 손으로 만지는 모바일 기능을 만들어 온 **4년차 React Native 개발자**입니다.
설계부터 출시·운영까지 맡아 왔고, 요즘은 디자인 시스템과 네이티브 모듈처럼 여러 앱이 함께 쓰는 기반을 만드는 일에 집중하고 있습니다.

[이메일](mailto:gusals3078@gmail.com)

---

## 기술 스택

| 분야 | 기술 |
|---|---|
| 모바일 | ![React Native](https://img.shields.io/badge/React_Native-61DAFB?style=flat-square&logo=react&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white) ![iOS](https://img.shields.io/badge/iOS-000000?style=flat-square&logo=apple&logoColor=white) ![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white) |
| 상태·데이터 | ![Zustand](https://img.shields.io/badge/Zustand-433E38?style=flat-square&logoColor=white) ![Recoil](https://img.shields.io/badge/Recoil-3578E5?style=flat-square&logoColor=white) ![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white) ![MMKV](https://img.shields.io/badge/MMKV-4A90E2?style=flat-square&logoColor=white) |
| UI·애니메이션 | ![Reanimated](https://img.shields.io/badge/Reanimated-001A72?style=flat-square&logoColor=white) ![styled-components](https://img.shields.io/badge/styled--components-DB7093?style=flat-square&logo=styledcomponents&logoColor=white) ![FlashList](https://img.shields.io/badge/FlashList-7950F2?style=flat-square&logoColor=white) |
| 실시간·연동 | ![STOMP/WebSocket](https://img.shields.io/badge/STOMP%2FWebSocket-010101?style=flat-square&logo=socketdotio&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black) |
| 지도·다국어 | ![Google Maps](https://img.shields.io/badge/Google_Maps-4285F4?style=flat-square&logo=googlemaps&logoColor=white) ![TMAP](https://img.shields.io/badge/TMAP-EE2C2C?style=flat-square&logoColor=white) ![i18next](https://img.shields.io/badge/i18next-26A69A?style=flat-square&logo=i18next&logoColor=white) |
| 웹 | ![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-000000?style=flat-square&logo=shadcnui&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) |
| 도구 | ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white) |

---

## 경력에서 만든 것

### 🍩 HeloDonut · 소셜 커머스 앱
> 지인 연결 위에서 실시간 채팅, 동영상 피드, 결제를 함께 제공하는 소셜 커머스 앱

프론트엔드를 단독으로 맡아 앱 전체를 설계·개발·출시·운영했습니다.

- **오프라인 우선 채팅**: STOMP/WebSocket 연결과 재연결, MMKV 기반 메시지 보관으로 네트워크가 끊겨도 대화가 이어지게 설계
- **주문·딥링크 구조**: 다양한 주문 상태와 앱 스킴을 한곳에서 관리하는 구조 설계
- **결제**: NICE Pay PG 연동과 카드사·간편결제 외부 앱 딥링크 처리
- **동영상 피드**: LegendList 기반 세로 스와이프 피드
- **다국어**: i18next로 한·영·일·이탈리아어 지원
- **New Architecture**(Fabric·TurboModules) 환경에서 출시·운영, 웹 CMS(React + Vite + shadcn/ui) 개발 병행

`React Native` `TypeScript` `Zustand` `TanStack Query` `STOMP` `MMKV` `Firebase`

### 🏖️ 고고양양 · 양양 관광 플랫폼
> 양양군 공식 스마트 관광 플랫폼

프론트엔드 팀원으로 메인 화면과 지도·길안내를 맡았습니다.

- 메인 화면 인터랙티브 UI
- 광역 지도와 POI 리스트, 바텀시트를 함께 움직이는 화면과 그 성능 최적화
- TMAP API 기반 도보·차량 턴바이턴 길안내

`React Native` `TypeScript` `Recoil` `Google Maps` `TMAP`

### 🏯 대구트립 · 대구 관광 플랫폼
> 대구 수성구 통합 관광 체험 플랫폼, 한·영·중(간체·번체)·일 지원

팀의 첫 React Native 프로젝트에서 프론트엔드 팀원으로 초기 구조와 컨벤션을 함께 잡았습니다.

- Recoil 도입, 공통 컴포넌트, 폴더 구조 설계
- Kakao·Naver·Google·Apple 소셜 로그인 WebView 통합
- Firebase Dynamic Link로 웹에서 앱의 음성 가이드를 바로 재생

`React Native` `TypeScript` `Recoil` `Firebase Dynamic Link` `i18next`

---

## 개인 프로젝트

### 📱 모바일 앱

#### 🎲 [lotto-stats](https://github.com/JunKwon91/lotto-stats) — 로또 6/45 통계·추천 앱

> 당첨을 "예측"하지 않고, 지난 회차 데이터를 집계해 보여 주는 **통계 분석 앱**

- 회차별 당첨 번호와 등수별 당첨금 조회
- 출현 빈도·홀짝·구간 분포 등 통계를 기간별로 확인
- 통계 경향을 반영한 번호 조합 추천
- 즐겨찾기한 조합을 다음 추첨 결과와 자동 비교
- 📄 [기획서](https://junkwon91.github.io/lotto-stats/) · [결과 보고서](https://junkwon91.github.io/lotto-stats/report.html)

`React Native` `TypeScript` `Zustand` `TanStack Query` `MMKV` `FlashList`

#### 💬 expo-ai-chat — AI 채팅 앱 (개발 중)

> 텍스트와 사진으로 질문하면 AI의 답이 실시간으로 이어져 나타나는 Expo 채팅 앱

- 답변이 도착하는 대로 말풍선에 이어 붙는 스트리밍 응답과 응답 중단
- 갤러리 사진을 첨부해 사진에 대해 질문
- API 키는 앱이 아닌 서버(Expo API Route)에만 두는 구조
- EAS Build·EAS Update(OTA)까지 Expo 배포 흐름을 직접 다루는 것이 목표

`Expo` `Expo Router` `React Native` `TypeScript`

### 🧩 React Native 라이브러리

#### 🎨 [rn-design-system](https://github.com/JunKwon91/rn-design-system) — React Native 디자인 시스템 라이브러리

> 여러 React Native 앱에서 같은 디자인과 동작을 쓰기 위해 만든 UI 컴포넌트 라이브러리

- 라이트·다크 테마 토큰으로 색·글자·간격을 한 번에 관리
- 버튼·입력·리스트·피드백 등 앱에서 자주 쓰는 컴포넌트 제공
- Toast · Dialog · BottomSheet를 어디서든 함수 호출로 띄우는 전역 API
- 📄 [기획서](https://junkwon91.github.io/rn-design-system/) · [결과 보고서](https://junkwon91.github.io/rn-design-system/report.html)

`TypeScript` `React Native` `styled-components` `builder-bob`

#### 📳 [rn-haptics](https://github.com/JunKwon91/rn-haptics) — React Native 햅틱 라이브러리

> New Architecture(TurboModule) 기반으로 iOS·Android 네이티브 코드를 직접 작성한 햅틱 라이브러리

- `trigger('success')`처럼 함수 하나로 진동 피드백 요청
- iOS는 Core Haptics(Objective-C++), Android는 Vibrator(Kotlin)로 구현
- 📄 [기획서](https://junkwon91.github.io/rn-haptics/) · [결과 보고서](https://junkwon91.github.io/rn-haptics/report.html)

`React Native` `TurboModule` `Objective-C++` `Kotlin`

### 🗂️ 데이터 파이프라인

#### ⚙️ [lotto-data](https://github.com/JunKwon91/lotto-data) — 로또 당첨 데이터셋

> lotto-stats 앱이 서버 없이 쓰는 데이터 저장소

- 전 회차 당첨 번호와 회차 상세를 JSON 파일 하나로 제공
- GitHub Actions가 매주 새 회차를 수집해 자동으로 커밋
- 수집에 실패하면 이슈를 자동으로 만들어 알림

`JavaScript` `GitHub Actions` `Playwright`
