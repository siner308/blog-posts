---
title: "엄마가 재우고 아빠가 깨운 기록, 가족 폰에 바로 맞추기 (Push)"
subtitle: "앱을 열지 않은 가족의 잠금화면과 위젯까지 같은 기록을 보여 주는 법"
tags:
    - android
    - ios
    - typescript,javascript
date: 2026-12-18
image: https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-4-family-live-sync-thumbnail.png
---

가족 사진 앨범 겸 육아 기록 앱 까꿍([App Store](https://apps.apple.com/kr/app/id6797145217), [Google Play](https://play.google.com/store/apps/details?id=com.siner.kakoong))을 만들며 남기는 글입니다.

**까꿍을 만들며 쓴 글**

- [위젯 화면을 서버가 그리게 만들기](https://blog.siner.io/2026/12/16/kakoong-1-server-driven-widget)
- [가족 앨범을 더 싼 값에 제공하기](https://blog.siner.io/2026/12/17/kakoong-2-cheaper-storage)
- [25분 걸리던 검증을 10분으로 줄이기](https://blog.siner.io/2026/12/17/kakoong-3-fast-verify-deploy)
- 엄마가 재우고 아빠가 깨운 기록, 가족 폰에 바로 맞추기 (이 글)

# 서론

> 엄마가 잠을 시작하면 아빠 폰의 잠금화면에 시계가 뜨고, 아빠가 깼어요를 누르면 엄마 폰의 시계가 바로 내려갑니다. 앱을 열지 않아도 됩니다. 바꾼 것은 세 가지입니다. 시작을 푸시로 알렸고, 끝과 수정도 푸시로 알렸고, 홈 화면 위젯에도 다시 받으라는 푸시를 보냈습니다.

육아 기록은 한 사람이 쓰는 일기가 아니라 가족이 함께 쓰는 기록입니다. 밤 9시에 엄마가 아이를 재우며 잠을 시작하고, 새벽에 아이가 깨면 옆에 있던 아빠가 깼어요를 누릅니다. 이 글은 이 장면에서 두 폰이 같은 기록을 보게 만든 과정입니다.

아래는 엄마 폰을 Android 에뮬레이터, 아빠 폰을 iPhone 시뮬레이터로 두고 함께 녹화한 장면입니다. 엄마가 Android 위젯에서 잠을 누르면 약 1.6초 뒤 아빠 iPhone 잠금화면에 실시간 현황이 뜨고, 아빠가 잠금화면에서 깼어요를 누르면 약 2초 뒤 엄마 위젯의 타이머가 멈춥니다. 왼쪽이 엄마 폰, 오른쪽이 아빠 폰이고, 두 폰 모두 앱을 열지 않았습니다.

![Android에서 잠을 시작하고 iPhone에서 깼어요를 누르는 장면](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-4/04-live-sync.gif)

# 아빠 폰에는 아이가 자는지 보이지 않는다

잠금화면의 시계는 처음에 기록을 시작한 폰에만 떴습니다. 아빠는 아이가 언제 잠들었는지 알려면 잠금을 풀고 앱을 열어야 했고, 그 전까지는 아이가 자는지조차 알 수 없었습니다.

| | 방법 | 걸리는 점 |
|---|---|---|
| A | 앱을 열 때 서버에 묻기 | 앱을 열기 전까지 아무것도 안 보임 |
| B | 백그라운드에서 주기적으로 묻기 | 두 OS 모두 백그라운드 실행을 엄격히 막음 |
| C | 웹소켓처럼 연결을 열어 두기 | 앱이 꺼져 있으면 연결도 없음 |
| D | 서버가 푸시로 시작을 알리기 | 서버와 두 앱을 모두 고쳐야 함 |

고르는 기준은 "앱이 꺼져 있어도 될 것"과 "비용이 늘지 않을 것"이었습니다. 앱이 꺼진 폰을 깨울 수 있는 건 푸시뿐이라 D를 골랐습니다. 알림에 이미 쓰던 FCM으로 보내므로 비용은 늘지 않았습니다.

잠·터미타임·모유를 시작하면, 서버는 그 기록을 고칠 수 있는 가족의 폰에 시작을 보냅니다. 기록을 볼 수만 있는 가족에게는 보내지 않습니다.

- Android: FCM 데이터 메시지를 받으면 앱이 꺼져 있어도 진행 중 알림을 띄웁니다. 초는 기기가 시작 시각으로 직접 셉니다.
- iOS 17.2 이상: 기기가 미리 등록해 둔 push-to-start 토큰으로 실시간 현황(Live Activity)을 새로 띄웁니다. FCM이 이 토큰으로 보내는 기능을 지원합니다.

![엄마가 Android 위젯에서 잠을 시작하자 아빠 iPhone 잠금화면에 바로 뜬다](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-4/01-start-push.png)

잠금을 풀어도 iPhone에서는 다이나믹 아일랜드에 남아 있어서, 길게 누르면 그 자리에서 깼어요를 누를 수 있습니다.

![아빠 iPhone의 다이나믹 아일랜드](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-4/05-dynamic-island.png)

# 아빠가 깼어요를 눌러도 엄마 폰의 시계는 계속 흐른다

시작만 알리면 반쪽입니다. 아빠가 새벽 3시에 깼어요를 눌러도 엄마 폰의 잠금화면은 "6시간째 자는 중"을 계속 보여 줍니다. 틀린 정보는 정보가 없는 것보다 나쁩니다.

끝을 알리려면 서버가 "누구 폰에 무엇을 띄웠는지" 알아야 합니다. 그래서 시작을 보낼 때 받은 기기마다 한 줄씩 남겨 두고, 기록이 끝나거나 지워지면 그 기기들에 끝을, 시작 시각을 고치면 수정을 보냅니다. iOS는 실시간 현황마다 따로 받는 푸시 토큰으로 보내서 바로 내립니다.

![아빠가 iPhone 잠금화면에서 깼어요를 누르자 엄마 Android 위젯이 "잠 1분"으로 바뀐다](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-4/02-lock-end.png)

두 사람이 거의 동시에 누르는 경우도 있습니다. 엄마와 아빠가 같은 순간 깼어요를 누르거나, 아빠가 이미 재우기 시작한 아이를 엄마가 위젯에서 또 시작하는 경우입니다. 그래서 버튼은 자기 화면이 들고 있던 상태가 아니라 누른 순간 서버의 상태를 봅니다. 이미 시작했으면 새로 만들지 않고, 이미 끝났으면 아무것도 하지 않습니다. 화면이 몇 분 늦어도 기록이 두 번 남지 않습니다.

# 홈 화면 위젯은 15분 뒤에야 바뀐다

잠금화면은 맞춰졌지만 홈 화면 위젯은 그대로였습니다. 위젯은 스스로 15분쯤마다 서버에 물어서, 아빠가 깼어요를 눌러도 엄마 폰의 위젯은 한동안 "자는 중"이었습니다.

| | 방법 | 걸리는 점 |
|---|---|---|
| A | 위젯이 더 자주 묻기 | OS가 갱신 횟수를 제한함 |
| B | 앱을 깨우는 조용한 푸시 | iOS가 미루거나 버리고, 앱을 밀어 닫으면 오지 않음 |
| C | 위젯에 직접 보내는 푸시 (iOS 26 WidgetKit 푸시) | iOS 26부터, FCM으로는 보낼 수 없음 |

플랫폼마다 쓸 수 있는 것이 달라서 나눠 골랐습니다.

- iOS 26 이상: C. 위젯이 받은 푸시 토큰을 서버에 등록하고, 서버가 APNs에 직접 "내용이 바뀌었다"를 보냅니다. FCM이 이 종류를 지원하지 않아 APNs를 직접 부릅니다.
- 그 전 iOS: B. 확실하지 않지만 없는 것보다 낫습니다.
- Android: FCM 데이터 메시지로 기록 위젯만 다시 받습니다.

기록을 바꾼 사람의 폰에는 보내지 않습니다. 그 폰은 앱이나 위젯 버튼이 직접 다시 그립니다.

![왼쪽부터 처음 상태, 엄마 폰에서 잠을 시작한 뒤, 아빠 폰에서 깼어요를 누른 뒤의 Android 위젯](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-4/03-widget-android.png)

Android에서는 다른 가족이 기록을 바꾸고 1~6초 뒤 위젯이 바뀌었습니다. iPhone은 잠긴 상태에서도 2~7초 안에 바뀌었지만, 네 번 중 한 번은 바뀌지 않았습니다. 위젯 푸시도 iOS가 정한 횟수 안에서만 처리하기 때문입니다.

# 정리

- 시작, 끝, 위젯 갱신을 모두 서버 푸시로 보내서, 앱을 열지 않은 가족의 잠금화면과 위젯도 같은 기록을 보여 주게 됐습니다. 위젯 푸시는 다음 앱 업데이트부터 적용됩니다.
- 끝을 알리려면 무엇을 어디에 띄웠는지 서버가 기억해야 했고, 동시에 누르는 경우는 누른 순간의 서버 상태를 보는 것으로 막았습니다.
- 한계도 있습니다. 알림을 허용하지 않은 폰에는 오지 않고, iOS 실시간 현황은 8시간 뒤 시스템이 내리며, iOS 위젯 푸시는 횟수 제한에 걸리면 15분 갱신으로 돌아갑니다. 짧은 시간에 여러 번 바뀐 기록을 한 번의 푸시로 묶는 방법을 다음에 살펴보려고 합니다.

# references

- [ActivityKit: Starting and updating Live Activities with push notifications](https://developer.apple.com/documentation/activitykit/starting-and-updating-live-activities-with-activitykit-push-notifications)
- [WidgetKit](https://developer.apple.com/documentation/widgetkit)
- [Firebase: Live Activity 메시지](https://firebase.google.com/docs/cloud-messaging/customize-messages/live-activity)
- [Android: Create a notification](https://developer.android.com/develop/ui/views/notifications/build-notification)
