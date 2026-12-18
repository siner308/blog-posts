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

> 엄마가 Android 위젯에서 잠을 시작하면 약 1.6초 뒤 아빠 iPhone 잠금화면에 실시간 현황이 뜨고, 아빠가 깼어요를 누르면 약 2초 뒤 엄마 위젯이 멈춥니다. 두 폰 모두 앱을 열지 않습니다. 바꾼 것은 세 가지입니다. 시작 푸시, 끝 푸시, 위젯 갱신 푸시입니다.

육아 기록은 가족이 함께 씁니다. 엄마가 아이를 재우며 잠을 시작하고, 새벽에 아이가 깨면 아빠가 깼어요를 누릅니다. 이때 두 폰이 같은 기록을 보여야 합니다.

아래 영상은 왼쪽 엄마 폰(Android 에뮬레이터)과 오른쪽 아빠 폰(iPhone 시뮬레이터)을 함께 녹화한 것입니다.

![Android에서 잠을 시작하고 iPhone에서 깼어요를 누르는 장면](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-4/04-live-sync.gif)

# 앱이 꺼진 가족 폰에는 시작을 알릴 방법이 없다

잠금화면의 실시간 현황은 기록을 시작한 폰에만 떴습니다. 아빠는 앱을 열기 전까지 아이가 자는지 알 수 없었습니다.

**앱이 꺼진 폰에 무언가를 띄우려면 서버 푸시를 써야 합니다.** 까꿍은 알림에 이미 쓰던 FCM으로 시작을 보냅니다. 받는 사람은 그 기록을 고칠 수 있는 가족이고, 시작한 사람은 뺍니다.

- Android: FCM 데이터 메시지를 받으면 앱이 꺼져 있어도 진행 중 알림을 띄웁니다. 시간은 기기가 시작 시각으로 직접 셉니다.
- iOS 17.2 이상: 기기가 미리 등록한 push-to-start 토큰으로 실시간 현황(Live Activity)을 새로 띄웁니다. FCM이 이 토큰으로 보내는 기능을 지원합니다.

![엄마가 Android 위젯에서 잠을 시작하자 아빠 iPhone 잠금화면에 바로 뜬다](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-4/01-start-push.png)

잠금을 풀면 iPhone에서는 다이나믹 아일랜드로 옮겨 가고, 길게 누르면 그 자리에서 깼어요를 누를 수 있습니다.

![아빠 iPhone의 다이나믹 아일랜드](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-4/05-dynamic-island.png)

# 끝난 잠의 시간이 다른 폰에서 계속 흐른다

시작만 알리면 아빠가 깼어요를 눌러도 엄마 폰은 "자는 중"을 계속 보여 줍니다. 틀린 정보는 정보가 없는 것보다 나쁩니다.

끝을 알리려면 서버가 어느 폰에 무엇을 띄웠는지 기억해야 합니다. 그래서 시작을 보낼 때 받은 기기를 기록해 두고, 기록이 끝나거나 지워지면 그 기기들에 끝을, 시작 시각을 고치면 수정을 보냅니다. iOS는 실시간 현황마다 받는 푸시 토큰으로 보내 바로 내립니다.

![아빠가 iPhone 잠금화면에서 깼어요를 누르자 엄마 Android 위젯이 "잠 1분"으로 바뀐다](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-4/02-lock-end.png)

엄마와 아빠가 거의 동시에 누를 수도 있습니다. 그래서 버튼은 화면에 보이던 상태가 아니라 누른 순간 서버의 상태를 봅니다. 이미 시작했으면 새로 만들지 않고, 이미 끝났으면 아무것도 하지 않아 기록이 두 번 남지 않습니다.

# 홈 화면 위젯은 15분 뒤에야 바뀐다

위젯은 스스로 15분쯤마다 서버에 묻습니다. 그래서 잠금화면이 맞춰진 뒤에도 엄마 폰의 위젯은 한동안 "자는 중"이었습니다.

위젯도 푸시로 다시 그리게 했습니다. 플랫폼마다 쓸 수 있는 방법이 다릅니다.

- iOS 26 이상: WidgetKit 푸시를 씁니다. 위젯이 받은 토큰을 서버에 등록하고, 서버가 APNs에 "내용이 바뀌었다"를 직접 보냅니다. FCM은 이 종류를 지원하지 않습니다.
- 그 전 iOS: 앱을 깨우는 조용한 푸시를 보냅니다. iOS가 미루거나 버릴 수 있어 확실하지는 않습니다.
- Android: FCM 데이터 메시지로 기록 위젯만 다시 받습니다.

![왼쪽부터 처음 상태, 엄마 폰에서 잠을 시작한 뒤, 아빠 폰에서 깼어요를 누른 뒤의 Android 위젯](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-4/03-widget-android.png)

Android 에뮬레이터에서는 위젯이 1초에서 6초 사이에 바뀌었습니다. 실제 iPhone에서는 잠긴 상태에서도 2초에서 7초 사이에 바뀌었지만, 네 번 중 한 번은 바뀌지 않았습니다. iOS가 위젯 푸시를 정해진 횟수 안에서만 처리하기 때문입니다.

# 정리

- 시작, 끝, 위젯 갱신을 모두 서버 푸시로 보내, 앱을 열지 않은 가족 폰의 잠금화면과 위젯도 같은 기록을 보여 줍니다. 위젯 푸시는 다음 앱 업데이트부터 적용됩니다.
- 끝을 알리려면 서버가 어디에 무엇을 띄웠는지 기억해야 했고, 동시에 누르는 경우는 누른 순간의 서버 상태로 막았습니다.
- 알림을 허용하지 않은 폰에는 오지 않고, iOS 실시간 현황은 8시간 뒤 시스템이 내리며, iOS 위젯 푸시는 횟수를 넘기면 15분 갱신으로 돌아갑니다. 짧은 시간에 여러 번 바뀐 기록을 한 번의 푸시로 묶는 방법을 살펴보려고 합니다.

# references

- [ActivityKit: Starting and updating Live Activities with push notifications](https://developer.apple.com/documentation/activitykit/starting-and-updating-live-activities-with-activitykit-push-notifications)
- [WidgetKit](https://developer.apple.com/documentation/widgetkit)
- [Firebase: Live Activity 메시지](https://firebase.google.com/docs/cloud-messaging/customize-messages/live-activity)
- [Android: Create a notification](https://developer.android.com/develop/ui/views/notifications/build-notification)
