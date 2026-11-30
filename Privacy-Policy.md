# 개인정보처리방침 (Privacy Policy)

시행일: 2026년 11월 30일 (앱 버전 1.1부터. 이전 방침은 아래 "6. 변경 이력")

Metchu는 서울대학교 소프트웨어 개발의 원리와 실습(SWPP 2026) 11팀이 수업 프로젝트로 만든 메뉴 추천 앱이에요. 이 방침은 앱이 어떤 정보를 왜 쓰고 얼마나 보관하는지 설명해요. English follows below.

## 1. 쓰는 정보와 목적

| 정보 | 언제 받나요 | 왜 쓰나요 | 얼마나 보관하나요 |
|---|---|---|---|
| 계정 (선택): 아이디, 비밀번호, 로그인 토큰 | 회원가입·로그인할 때 | 로그인, 그룹 방에서 이름 표시 | 계정 삭제를 요청할 때까지. 비밀번호와 토큰은 되돌릴 수 없는 형태(해시)로만 저장해요. |
| Google 계정 연결 (선택): Google 계정 식별자, Google이 확인한 이메일 | Google로 로그인하거나 연결할 때 | Google 로그인 | 계정 삭제를 요청할 때까지 |
| 북마크와 추천 기록 (로그인한 경우만): 저장한 식당, 혼자 추천받을 때 제안된 메뉴(날짜, 식사, 메뉴, 식당) | 식당을 북마크할 때, 로그인한 채로 추천을 받을 때 | 북마크와 기록 화면 | 직접 지우거나 계정 삭제를 요청할 때까지. 기록은 최근 100개만 남아요. 그룹 방은 기록하지 않아요. |
| 위치 (선택, 권한을 허용한 경우) | 지도 화면을 볼 때 | 지도에 내 위치를 표시하고 지도 중심을 잡기 | **휴대폰 안에서만 써요.** 서버나 다른 서비스로 보내지 않고 저장하지도 않아요. 추천할 식당은 위치 대신 사용자가 고른 구역(교내, 서울대입구역, 낙성대역)으로 찾아요. |
| 알러지 선택 | 추천을 시작하거나 그룹 방에 들어갈 때 | 알러지 재료가 들어갈 수 있는 메뉴 제외 | 선택은 휴대폰에 저장돼요. 서버에는 추천이 진행되는 동안만 있고, 아래 이용 기록에는 최대 30일 남을 수 있어요. |
| 질문에 대한 답과 추천 결과 | 추천을 받는 동안 | 메뉴 추천 | 추천이 진행되는 동안 서버 메모리에만 있어요. 이용 기록에는 최대 30일 남을 수 있어요. |
| 앱 사용 통계와 오류 정보 (Firebase) | 앱을 쓰는 동안 | 기능 사용량, 응답 속도, 앱 오류(크래시·응답 없음)를 파악해 앱 개선 | Google Firebase의 보관 정책에 따라요. |

**이용 기록 (서버):** 서비스 개선을 위해 서버가 추천 과정을 기록해요.
- 혼자 추천: 무작위로 만든 세션 번호, 시각, 고른 조건(식사·구역·가격대), 시작할 때의 알러지 선택, 답, 추천 결과(메뉴와 식당 이름), 앱 동작(처음 화면으로 가기, 이전 추천으로 돌아가기, 길찾기, 북마크, 앱을 백그라운드로 보냄)
- 그룹 방: 무작위로 만든 방 번호, 시각, 조건, 인원 수, 라운드별 답한·시간 초과한 인원 수와 걸린 시간, 결과와 결정. 이름, 방 코드, 계정, 알러지, 각 멤버의 답은 기록하지 않아요.
- 위치, IP 주소, 기기 식별자, 계정 정보는 기록하지 않아요. 기록은 30일이 지나면 자동으로 지워져요.

**앱 사용 통계 (Firebase):** 앱은 Google Firebase(Analytics, Crashlytics, Performance Monitoring)로 다음을 보내요.
- 기능 사용 이벤트: 누른 기능, 그리고 앱이 제시한 선택지만(추천 방식, 식사, 구역, 가격대, 답 번호, 로그인 여부, 지도를 연 화면)
- 오류 보고: 오류 종류와 코드 위치(스택), 직전에 쓴 기능 목록
- 응답 시간: 서버 요청의 경로(세션 번호·방 코드는 지운 형태), 응답 코드, 크기, 걸린 시간
- Firebase가 스스로 모으는 것: 앱 설치 ID, 기기 모델과 OS 버전, IP 주소로 추정한 대략적 지역, 앱 사용 시간

식당 이름, 입력한 글, 알러지, 위치, 로그인 토큰은 보내지 않아요. 광고 ID는 쓰지 않고 광고 맞춤 설정도 꺼져 있어요.

**그룹 모드:** 같은 방의 멤버에게는 내 이름(로그인했다면 아이디)과 고른 알러지가 보여요.

## 2. 다른 서비스로 보내는 정보

| 서비스 | 보내는 정보 | 목적 |
|---|---|---|
| OpenRouter (AI 문장 생성) | 질문에 대한 답과 추천 메뉴 정보. 계정 정보는 보내지 않아요. | 추천 이유 문장 만들기 |
| Google Firebase | 위 "앱 사용 통계"의 정보 | 사용 통계, 오류·응답 시간 파악 |
| Google (로그인, 선택) | Google 로그인 정보 | Google 로그인 |
| NAVER Cloud Platform (네이버 지도 SDK) | 지도를 그리는 데 필요한 요청(화면에 보이는 지역의 지도 데이터, 앱 인증 정보). 기기의 위치 좌표는 보내지 않아요. | 지도 표시 |
| ngrok | 앱과 서버 사이의 모든 요청 (중계만 하고 서비스 목적으로 보관하지 않아요) | 서버 연결 |
| 네이버 지도, 카카오맵 | 길찾기나 "지도에서 보기"를 누를 때 도착지(식당 이름과 위치)만. 출발지는 그 앱이 정해요. | 도보 길찾기, 식당 위치 보기 |

판매하거나 광고에 쓰려고 정보를 다른 곳에 제공하지 않아요.

**국외 이전:** 위 서비스 중 일부는 대한민국 밖에서 정보를 처리해요. 앱을 쓰는 동안 인터넷(HTTPS)으로 전송돼요. 위치 정보는 국외로 이전하지 않아요.

| 받는 곳 | 국가 | 항목 | 목적 | 보관 |
|---|---|---|---|---|
| OpenRouter, Inc. | 미국 | 질문에 대한 답, 추천 메뉴 정보 | 추천 이유 문장 만들기 | OpenRouter 정책에 따름 |
| Google LLC | 미국 | Firebase 사용 통계·오류·응답 시간 정보, Google 로그인 정보 | 앱 개선, Google 로그인 | Google 정책에 따름 |
| ngrok, Inc. | 미국 | 앱과 서버 사이의 요청 | 서버 연결 중계 | 중계 후 보관하지 않음 |

## 3. 선택과 권리

- 계정 없이도 앱을 쓸 수 있어요.
- 위치 권한은 허용하지 않아도 모든 기능을 쓸 수 있어요. 지도에 내 위치만 표시되지 않아요. 허용한 뒤에도 휴대폰 설정에서 언제든 끌 수 있어요.
- 북마크는 별을 다시 눌러 지울 수 있고, 북마크와 추천 기록 전체는 설정에서 지울 수 있어요.
- Firebase 사용 통계는 앱 안에서 끄는 메뉴가 없어요. 원하지 않으면 앱을 쓰지 않거나 아래로 문의해 주세요.
- 계정 삭제나 정보 확인을 원하면 아래로 알려 주세요. 확인 후 지체 없이 처리해요.

## 4. 문의

[GitHub Issues](https://github.com/snuhcs-course/swpp-2026-project-team-11/issues)에 남겨 주세요.

## 5. 변경

방침이 바뀌면 이 페이지에 시행일과 함께 알려 드려요.

## 6. 변경 이력

- 2026-11-30 (앱 1.1): 위치는 휴대폰 안에서만 쓰고 보내지 않음. 지도를 Google 지도에서 네이버 지도로 바꿈. Firebase 사용 통계, 북마크와 추천 기록, 서버 이용 기록의 앱 동작과 그룹 방 항목을 추가함.
- 2026-11-21 (앱 1.0): 처음 시행. ONE Store 앱 1.0은 위치 권한이 없었어요.

---

# Privacy Policy (English)

Effective date: 30 November 2026 (from app version 1.1; earlier versions under "6. History")

Metchu is a menu recommendation app made as a course project by Team 11 of Software Development Principles and Practices (SWPP 2026), Seoul National University.

## 1. What we use and why

- **Account (optional):** username, password and login token, to sign you in and show your name in group rooms. Kept until you ask us to delete the account. Passwords and tokens are stored only as one-way hashes.
- **Google account (optional):** the Google account ID and the email Google verified, for Google sign-in. Kept until you ask us to delete the account.
- **Bookmarks and history (signed in only):** the restaurants you save, and the dishes proposed in your solo sessions (date, meal, dish, restaurant), for the Bookmarks and History screens. Kept until you delete them or ask us to delete the account; only the newest 100 history entries are kept. Group rooms are not recorded.
- **Location (optional, only if you allow it):** used **only on your phone**, to show where you are on the map and to centre the map. It is never sent to our server or any other service, and never stored. Restaurants are found by the area you pick (campus, Seoul Nat'l Univ. Station, Nakseongdae Station), not by your location.
- **Allergy choices:** stored on your phone and sent when you start a recommendation or join a room, to leave out dishes that may contain them. Held during the session; may stay in the usage log for up to 30 days.
- **Answers and recommendations:** held in server memory during the session; may stay in the usage log for up to 30 days.
- **App statistics and errors (Firebase):** while you use the app, to see which features are used, how fast replies are, and where the app crashes or stops responding. Kept according to Google Firebase's retention policy.

**Usage log (server):** to improve the service, the server logs:
- solo sessions: a random session ID, time, chosen filters (meal, areas, price ranges), allergy choices at the start, answers, recommendations (dish and restaurant names) and app events (back to the start screen, back to the last session, directions, bookmark, app sent to the background);
- group rooms: a random room ID, time, filters, the number of members, for each round how many answered or timed out and how long it took, the result and the decision. Names, room codes, accounts, allergies and each member's answers are not logged.

It does not log location, IP addresses, device identifiers or account details. Log files are deleted after 30 days.

**App statistics (Firebase):** the app sends to Google Firebase (Analytics, Crashlytics, Performance Monitoring):
- feature events: the feature used, with only choices the app offers (engine, meal, areas, price ranges, answer ID, whether signed in, the screen a map was opened from);
- error reports: the error type and stack, and the features used just before;
- response times: the request path (with session IDs and room codes removed), status code, size and duration;
- what Firebase collects itself: an app installation ID, the device model and OS version, an approximate region from the IP address, and usage time.

Restaurant names, typed text, allergies, location and login tokens are never sent. The advertising ID is not used and ad personalisation is off.

**Group Mode:** members of the same room see your name (or username) and allergy choices.

## 2. Services we send data to

- **OpenRouter** (AI text): your answers and the proposed dish, to write the reason shown with it. No account details.
- **Google Firebase:** the app statistics above.
- **Google** (sign-in, optional): Google sign-in data.
- **NAVER Cloud Platform** (NAVER Maps SDK): the requests needed to draw the map (map data for the area on screen, the app's credentials). Your device's coordinates are not sent.
- **ngrok:** relays every request between the app and our server; it does not keep them for its own service.
- **Naver Map, Kakao Map:** only the destination (the restaurant's name and position) when you tap Directions or Open in maps; the map app picks the start itself.

We do not sell your data or share it for advertising.

**Transfer outside Korea:** OpenRouter, Inc. (USA; answers and the proposed dish), Google LLC (USA; Firebase statistics, error and timing data, Google sign-in) and ngrok, Inc. (USA; requests between the app and the server) process data outside Korea. Data is sent over HTTPS while you use the app. Location is not transferred.

## 3. Your choices

- You can use the app without an account.
- Every feature works without location access; only your position on the map is missing. You can turn it off any time in the phone's settings.
- Remove a bookmark with its star again; delete all bookmarks or all history in Settings.
- There is no in-app switch for Firebase statistics. If you do not want them, do not use the app or contact us.
- To delete your account or ask about your data, contact us below.

## 4. Contact

Please open an issue at [GitHub Issues](https://github.com/snuhcs-course/swpp-2026-project-team-11/issues).

## 5. Changes

Changes to this policy will be posted on this page with a new effective date.

## 6. History

- 2026-11-30 (app 1.1): location stays on the phone and is not sent; maps moved from Google Maps to NAVER Maps; added Firebase statistics, bookmarks and history, and the app events and group rooms in the server's usage log.
- 2026-11-21 (app 1.0): first version. ONE Store app 1.0 had no location permission.
