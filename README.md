# 박준권

**React Native 개발자 · 4년차** &nbsp;[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:gusals3078@gmail.com)

사용자가 매일 손으로 만지는 모바일 기능을 만듭니다.

- 실시간 채팅, 동영상 피드, 결제, 지도 길안내를 개발해 출시했습니다
- 설계부터 출시와 운영까지 맡아 왔습니다
- 요즘은 디자인 시스템과 네이티브 모듈처럼 여러 앱이 함께 쓰는 기반을 만듭니다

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

**프론트엔드 단독** · [Google Play](https://play.google.com/store/apps/details?id=com.thirteen.helodonut) · [App Store](https://apps.apple.com/kr/app/helo-donut/id6747997311)

지인 기반 채팅, 소셜 피드, 동영상, 결제를 한 앱에 담은 소셜 커머스 앱입니다.
프론트엔드를 혼자 맡아 구조 설계부터 양 스토어 출시와 운영까지 책임졌습니다.

**끊겨도 멈추지 않는 채팅**
- STOMP/WebSocket 채널을 기능별로 나누고, 재연결과 전송 대기 큐로 연결이 끊겨도 메시지가 사라지지 않게 설계
- 메시지를 MMKV에 보관해 채팅방을 열면 저장된 대화부터 바로 표시

**세로 스와이프 동영상 피드**
- LegendList로 스와이프 피드를 만들고 화면에 보이는 영상만 재생
- 업로드, 압축, 썸네일을 하나의 흐름으로 연결

**주문·결제**
- 결제와 배송 예외를 주문 상태 모델로 정리해 앱과 백오피스 웹이 같은 정의를 사용
- NICE Pay PG 결제와 카드사·간편결제 앱 딥링크 처리

**위치·보안**
- 정확도가 필요한 곳과 배터리를 아껴야 하는 곳의 위치 취득 방식을 나누고, 네이버·구글 지도 사용
- 채팅 저장소 암호화(키는 Keychain)와 개인정보 API 암호화를 나눠 적용

**그 외** · New Architecture(Fabric·TurboModules) · 한·영·일·이탈리아어 다국어 · 웹 CMS(React + Vite + shadcn/ui) 병행 개발

`React Native` `TypeScript` `Zustand` `TanStack Query` `STOMP` `MMKV` `Firebase`

### 🏖️ 고고양양 · 양양 관광 플랫폼

**프론트엔드 팀원** · [Google Play](https://play.google.com/store/apps/details?id=com.ezpmp.gogoyangyang)

서핑숍, 관광 스팟, 예약, 콜택시, AR 게임을 한 앱에 담은 양양 스마트 관광 플랫폼입니다.
메인 화면, 지도와 길안내, 스탬프투어와 웨이팅, 검색을 맡았습니다.

**광역 지도와 마커**
- 화면마다 흩어져 있던 마커 제어 로직을 POI 마커 컴포넌트 하나로 모아 렌더링을 일정하게 유지
- 지도를 움직이면 아래 리스트가 바로 바뀌고, 바텀시트 애니메이션은 지도 제스처와 충돌하지 않게 분리

**현장 QR**
- 스탬프투어 적립, 웨이팅 등록, 서핑 인증, 주문에 같은 스캔 흐름을 적용하고 서버 검증으로 판정
- 화면이 보일 때만 카메라를 켜고 중복 스캔을 차단

**길안내**
- TMAP 경로를 지도에 경로선으로 표시하고 차량 네비게이션 사이드바 구현

**그 외** · 메인 화면 인터랙션 · 검색·알림 · 한·영·중 다국어

`React Native` `TypeScript` `Recoil` `React Query` `Google Maps` `TMAP` `i18next`

### 🏯 대구트립 · 대구 관광 플랫폼

**프론트엔드 팀원** · 팀의 첫 React Native 프로젝트 · 서비스 종료

대구 수성못을 중심으로 관광지 소개, 길안내, 숙박·맛집·체험 예약, 축제 정보를 한 앱에서 제공한 관광 플랫폼입니다.
한·영·중(간체·번체)·일 다국어로 해외 관광객까지 지원했고, 초기 구조와 회원가입, 지도와 길안내, 오디오 가이드, 푸시 알림을 맡았습니다.

**초기 구조와 컨벤션**
- Atomic Design 기반 공통 컴포넌트와 파일 이름 규칙을 정착시켜 팀 전체가 같은 방식으로 개발
- 상태 관리로 Recoil을 직접 골라 도입했고, 이 구조는 다음 프로젝트인 고고양양에서도 재사용

**웹에서 앱으로 이어지는 오디오 가이드**
- 웹 링크나 QR로 앱을 열면 해당 관광지 화면으로 이동해 가이드 오디오가 자동으로 재생되도록 링크 해석, 화면 이동, 재생을 하나로 연결

**이동 수단별 길안내**
- 대중교통은 Google Directions, 도보와 차량은 TMAP으로 경로를 받아 지도에 표시

**회원가입·로그인**
- 내국인 본인인증과 외국인 휴대폰·이메일 인증을 나눠 처리
- Kakao, Naver, Google, Apple 소셜 로그인

**그 외** · 푸시 알림(FCM) · 다국어 동적 전환

`React Native` `TypeScript` `Recoil` `Google Maps` `TMAP` `Firebase` `i18next`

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
