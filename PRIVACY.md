# M홀맨 공식 봇 개인정보처리방침 (Privacy Policy)

- **서비스명**: M홀맨 공식 봇 (`MHolman Official Bot`)
- **Discord Application ID**: `1586896597483130983`
- **운영자**: M홀맨(MHolman) / MH Music
- **문의 이메일**: omen-deafness-claw@duck.com
- **공식 링크**: https://nextgen.kr/sdwop · https://www.youtube.com/@mholman.5252
- **시행일**: 2026년 12월 28일

> **한 줄 요약**: M홀맨 공식 봇은 일반 사용자의 **메시지 내용이나 개인정보를 수집·저장하지 않습니다.** 서비스 동작에 꼭 필요한 최소한의 서버 설정·상태 값(채널 ID, 마지막으로 감지한 영상 ID, 알림 발송 여부 등)만 `state.json` 파일에 보관하며, 제3자에게 제공하거나 판매하지 않습니다.

---

## 1. 총칙

M홀맨(MHolman) / MH Music(이하 "운영자")은 디스코드 봇 서비스 "M홀맨 공식 봇"(영문명 **MHolman Official Bot**, Discord Application ID `1586896597483130983`, 이하 "봇" 또는 "서비스")을 운영하면서 이용자의 정보를 소중히 다루기 위해 이 개인정보처리방침(이하 "방침")을 수립·공개합니다. 이 방침은 봇이 처리하는 정보의 항목, 목적, 보관 기간, 파기 절차 및 이용자의 권리를 안내합니다.

## 2. 봇이 수집·저장하지 않는 정보

봇은 다음 정보를 **수집하거나 저장하지 않습니다.**

- 일반 사용자의 **채팅 메시지 내용**(서버의 일반 대화, DM 등)
- 일반 사용자의 이름·닉네임·이메일·전화번호·주소 등 개인식별 정보
- 음성 채널의 음성·오디오 데이터
- 사용자의 디스코드 프로필 사진, 상태 메시지, 활동 기록 등 부가 정보

봇은 Discord의 **특권 인텐트(Privileged Intents)**인 "메시지 콘텐츠(Message Content)" 및 "서버 멤버(Members)" 권한을 사용하지 않으므로, 서버의 일반 메시지 내용을 읽을 수 없습니다. 봇은 자신이 호출된 슬래시 명령어와 버튼 상호작용에만 응답합니다.

## 3. 봇이 저장하는 최소한의 정보

봇이 알림을 보내고 중복 알림을 막기 위해 운영 서버의 `state.json` 파일에 보관하는 정보는 아래와 같으며, 모두 서비스 동작에 필요한 최소한의 기술적 데이터입니다.

| 항목 | 내용 | 용도 |
|---|---|---|
| 채널 ID | 알림을 보낼 디스코드 채널 및 알림 역할의 식별 정보(채널·역할 ID, 서버 설정값) | 올바른 채널에 알림을 보내기 위해 |
| 마지막 감지 영상 ID 및 처리 기록 | 유튜브 RSS에서 확인한 최근 영상의 ID·제목·확인 시각·최근 알림 기록 | 새 영상만 골라 한 번씩 알림을 보내기 위해 |
| 알림 발송 여부 | 신곡 D-7·D-3·D-1·D-DAY 알림을 보낸 날짜 및 결과 기록 | 같은 알림이 중복 발송되지 않도록 하기 위해 |
| 등록된 라이브 일정 | 서버 관리자가 `/라이브등록` 명령어로 입력한 방송 제목·일시·링크·소개(최대 30건) | 라이브 일정 공지 및 알림을 위해 |
| 오류·점검 기록 | 마지막 RSS 확인 시각, 마지막 오류 메시지 등 운영 상태 값 | 서비스 상태 확인 및 장애 대응을 위해 |

위 정보에는 일반 이용자의 개인정보가 포함되지 않으며, 봇은 슬래시 명령어를 실행한 사용자의 디스코드 사용자 ID를 **응답을 보내는 순간에만** 사용하고 별도로 저장하지 않습니다.

알림 역할(신곡·영상·라이브·이벤트)은 디스코드의 역할 시스템을 통해 부여·해제되며, 봇은 누가 어떤 역할을 받았는지 별도의 데이터베이스나 파일로 저장하지 않습니다.

## 4. 정보의 이용 목적

- 유튜브 새 영상·쇼츠 업로드 알림 전송
- 신곡 발매 일정 D-Day 알림 전송
- 슬래시 명령어(`/신곡일정`, `/최신영상`, `/공식링크`, `/라이브등록`, `/알림설정`, `/알림상태`, `/도움말`) 응답
- 알림 역할 버튼을 통한 역할 부여·해제
- 중복 알림 방지 및 서비스 오류 점검

위 목적 외로 정보를 이용하지 않으며, 광고·마케팅·프로파일링에 사용하지 않습니다.

## 5. 보관 기간 및 파기

1. 봇이 저장하는 정보는 위 목적을 달성할 때까지, 또는 봇이 해당 서버에서 운영되는 동안 보관됩니다.
2. 다음의 경우 해당 정보는 지체 없이 파기됩니다.
   - 운영자가 서비스 운영을 종료하는 경우
   - 서버 관리자 또는 이용자가 이메일로 삭제를 요청하는 경우
   - 보관 목적이 달성되어 더 이상 필요하지 않은 경우
3. 파기는 `state.json` 파일에서 해당 항목을 삭제하거나 파일 전체를 삭제하는 방법으로 이루어집니다.

## 6. 제3자 제공 및 판매

운영자는 봇이 저장·처리하는 정보를 **제3자에게 제공, 공유, 판매하지 않습니다.** 다만, 법령에 따라 수사기관 등이 적법한 절차로 요구하는 경우에는 관련 법령이 정한 범위에서 대응할 수 있습니다.

## 7. 외부 서비스와의 통신

봇은 기능 수행을 위해 아래 외부 서비스와 통신합니다. 각 서비스가 자체적으로 처리하는 정보에는 해당 서비스의 개인정보처리방침이 적용됩니다.

- **Discord**: 명령어 응답, 알림 메시지 전송, 역할 부여·해제를 위해 Discord API를 사용합니다.
- **YouTube 공개 RSS 피드**: M홀맨 유튜브 채널(`UCfIBQeCox3RrylgMYaWa8oQ`)의 **공개** 피드만 읽어 새 영상 정보를 확인합니다. 로그인·쿠키·개인 정보는 전달하지 않습니다.

봇의 상태 파일은 봇이 실행되는 호스팅 서버(클라우드 서버 등)에 저장될 수 있으며, 이 경우 운영자는 해당 호스팅 환경의 접근 권한을 최소한으로 관리합니다.

## 8. 쿠키 및 자동 수집 도구

이 방침 페이지와 함께 제공되는 공식 안내 웹페이지는 정적(Static) 페이지로, **쿠키·웹 비콘·방문자 분석 도구를 사용하지 않습니다.** 다만 웹페이지가 게시된 호스팅 제공자(예: GitHub Pages)는 자체 정책에 따라 표준 웹 서버 접속 로그(IP 주소, 접속 시각, 브라우저 정보 등)를 기록할 수 있습니다.

## 9. 안전성 확보 조치

- 봇은 디스코드 봇 토큰 등 민감한 인증 정보를 소스 코드에 하드코딩하지 않고 환경 변수로 분리하여 관리합니다.
- 상태 파일(`state.json`)은 봇 실행 서버 내부에만 보관하며, 공개 저장소나 공개 웹에 노출하지 않습니다.
- 봇은 필요한 최소한의 디스코드 권한(메시지 전송, 역할 관리 등)만 요청하며, 관리자 전용 명령어는 서버 관리 권한 보유자만 사용할 수 있도록 제한합니다.

## 10. 아동의 개인정보

봇은 아동을 대상으로 개인정보를 의도적으로 수집하지 않으며, 애초에 일반 이용자의 개인정보를 수집하지 않습니다. 디스코드 서비스 이용에는 디스코드가 정한 최소 연령 요건이 적용됩니다.

## 11. 이용자의 권리 및 행사 방법

이용자와 서버 관리자는 언제든지 아래 방법으로 봇이 보관 중인 정보의 확인·삭제를 요청할 수 있습니다.

- **이메일 요청**: 문의 이메일로 삭제·문의를 접수하면, 운영자는 요청 내용을 확인한 뒤 지체 없이 처리합니다.
- **서버에서 봇 추방**: 서버에서 봇을 추방하면 해당 서버로의 알림이 중단되며, 요청 시 관련 설정 정보를 삭제합니다.

## 12. 방침의 변경

운영자는 관련 법령 또는 서비스 변경에 따라 이 방침을 개정할 수 있으며, 개정 시 시행일 이전에 공개 페이지에 게시하여 안내합니다. 중요한 변경이 있는 경우 디스코드 공지 채널 등을 통해서도 알릴 수 있습니다.

## 13. 문의처

- 운영자: M홀맨(MHolman) / MH Music
- 개인정보·데이터 문의 및 삭제 요청: omen-deafness-claw@duck.com
- 공식 링크: https://nextgen.kr/sdwop · https://www.youtube.com/@mholman.5252

---

## English Summary

> This is a convenience translation. In case of any discrepancy, the Korean version prevails.

**1. Overview.** This Privacy Policy explains how "M홀맨 공식 봇" (MHolman Official Bot, Discord Application ID `1586896597483130983`), operated by M홀맨 (MHolman) / MH Music, handles data.

**2. What We Do NOT Collect.** The bot does **not** collect or store ordinary users' message content, personal identifiers (name, email, phone number, address), voice data, or profile details. It does not use Discord's privileged intents (Message Content, Members) and only responds to slash commands and button interactions directed at it.

**3. What the Bot Stores.** To deliver notifications and avoid duplicates, the bot keeps only minimal technical state in a `state.json` file on its host:

- Discord channel and role IDs used for notifications;
- the last detected YouTube video ID, related titles/timestamps, and a short list of recently notified video IDs;
- whether scheduled song release reminders (D-7, D-3, D-1, D-DAY) have been sent;
- live stream schedules registered by server administrators (title, date/time, link, description; up to 30 entries);
- last check time and error logs for monitoring.

The bot does not store which user ran a command. Notification roles are managed by Discord's own role system; the bot does not keep a separate record of role members.

**4. How We Use It.** Only to send YouTube upload notifications, song release D-Day reminders, respond to slash commands (`/신곡일정`, `/최신영상`, `/공식링크`, `/라이브등록`, `/알림설정`, `/알림상태`, `/도움말`), toggle notification roles via buttons, and prevent duplicate alerts. No advertising, marketing, or profiling.

**5. Retention and Deletion.** State data is kept only while the bot operates the relevant server or until the purpose is fulfilled. It is deleted when the service ends or upon request. To request deletion, email omen-deafness-claw@duck.com.

**6. Sharing.** We do not share, sell, or provide data to third parties, except where required by applicable law.

**7. External Services.** The bot communicates with Discord's API to send messages and manage roles, and reads only the *public* YouTube RSS feed of the channel `UCfIBQeCox3RrylgMYaWa8oQ`. No login credentials or personal data are sent to YouTube. Each external service's own privacy policy applies to its processing.

**8. Cookies and Analytics.** These static web pages use no cookies, web beacons, or analytics tools. The hosting provider (e.g., GitHub Pages) may keep standard server access logs under its own policy.

**9. Security.** Bot credentials are kept in environment variables rather than source code; `state.json` is stored only on the bot's host and never published; the bot requests only the minimum Discord permissions it needs.

**10. Children's Privacy.** The bot does not intentionally collect personal information from children and does not collect personal information from ordinary users at all. Discord's minimum age requirements apply to use of Discord.

**11. Your Rights.** You or a server administrator may request access to or deletion of stored data at any time by emailing omen-deafness-claw@duck.com, or by removing the bot from the server.

**12. Changes.** We may update this Policy; material changes will be posted on this page before they take effect.

**13. Contact.** M홀맨 (MHolman) / MH Music — Email: omen-deafness-claw@duck.com — Links: https://nextgen.kr/sdwop, https://www.youtube.com/@mholman.5252

*Effective date: December 28, 2026.*
