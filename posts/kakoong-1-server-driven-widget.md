---
title: "위젯 화면을 서버가 그리게 만들기 (Server-Driven UI)"
subtitle: "앱을 열지 않고 위젯과 잠금화면에서 기록하기, 그리고 앱 배포 없이 위젯을 바꾸는 법"
tags:
    - ux
    - android
    - ios
    - typescript,javascript
date: 2026-12-16
image: https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-1-server-driven-widget-thumbnail.png
---

가족 사진 앨범 겸 육아 기록 앱 까꿍([App Store](https://apps.apple.com/kr/app/id6797145217), [Google Play](https://play.google.com/store/apps/details?id=com.siner.kakoong))을 만들며 남기는 연재의 첫 글입니다.

**까꿍을 만들며 쓴 글**

- 위젯 화면을 서버가 그리게 만들기 (이 글)
- [가족 앨범을 더 싼 값에 제공하기](https://blog.siner.io/2026/12/17/kakoong-2-cheaper-storage)
- [25분 걸리던 검증을 10분으로 줄이기](https://blog.siner.io/2026/12/17/kakoong-3-fast-verify-deploy)
- [엄마가 재우고 아빠가 깨운 기록, 가족 폰에 바로 맞추기](https://blog.siner.io/2026/12/18/kakoong-4-family-live-sync)

# 서론

> 네 번 눌러야 하던 기저귀·잠 기록을 위젯에서 한 번으로 줄였습니다. 위젯 배치는 이제 앱 출시 없이 서버 배포만으로 바꿉니다. 바꾼 것은 두 가지입니다. 기록 버튼을 앱 밖으로 꺼냈고, 위젯 화면을 서버가 그려 보내게 했습니다.

까꿍에는 수유·기저귀·잠 같은 육아 기록 기능이 있습니다. 이 기록을 앱 밖으로 꺼내 홈 화면 위젯은 한 번, 잠금화면은 잠금을 풀지 않고 누를 수 있게 만들었습니다. 그리고 위젯 화면을 서버가 그려 보내게 바꿔서, 위젯 모양을 바꿀 때 앱을 새로 내지 않아도 되게 했습니다.

# 기록 한 번에 네 번을 눌러야 해서 바쁠 때는 기록을 건너뛴다

기저귀와 잠은 "지금 했다"만 남기면 되는 기록인데, 앱에서는 잠금을 푼 뒤 앱 아이콘 → 기록 탭 → 종류 → 저장까지 네 번을 눌러야 했습니다. 기저귀만 하루 열 번 가까이 갈고, 그때는 대개 한 손으로 아이를 안고 있습니다. 네 번이 귀찮아 기록을 미루면 그 기록은 결국 빠집니다.

![앱에서 기저귀와 잠을 기록하는 화면](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-1/01-app-diaper-sleep.png)

| | 방법 | 걸리는 점 |
| --- | --- | --- |
| A | 앱 아이콘을 길게 누르는 바로가기 | 결국 앱이 열리고 한두 번 더 눌러야 함 |
| B | 홈 화면 위젯에 기록 버튼을 두기 | 위젯이 서버에 직접 써야 해서 인증을 새로 설계해야 함 |
| C | 제어 센터·잠금화면 버튼 | 플랫폼마다 지원 범위가 다르고 자리가 좁음 |

B를 골랐습니다. iOS 17부터 위젯 안에서 App Intent를 실행할 수 있고, Android 위젯 버튼은 브로드캐스트를 보낼 수 있어서 앱을 열지 않고 기록이 끝납니다. 위젯용 토큰은 정해 둔 기록만 쓸 수 있게 범위를 좁혔습니다.

![위젯에서는 한 번 누르면 기록된다](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-1/01b-widget-one-tap.png)

네 번이 한 번이 됐습니다. 누른 뒤 1분 동안은 "소변 기록했어요 · 취소"가 떠서 잘못 눌러도 위젯에서 되돌릴 수 있습니다.

# 위젯을 고칠 때마다 사용자에게 닿기까지 며칠이 걸린다

위젯을 직접 써 보니 고칠 점이 계속 나왔습니다. 버튼마다 "N분 전"을 적고, 큰 위젯에는 최근 기록 목록을 넣고, 가족이 만든 기록 종류도 보여 줘야 했습니다.

![처음 만든 위젯과 며칠 써 보며 다듬은 모양](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-1/02-widget-evolution.png)

그런데 위젯은 앱 안에 들어 있어서, 하나를 고칠 때마다 두 플랫폼 앱을 빌드하고 스토어 심사를 기다려야 합니다. 사용자가 업데이트하지 않으면 그마저도 닿지 않습니다.

| | 방법 | 서버만 바꿔서 되는 것 |
| --- | --- | --- |
| A | 매번 앱 배포 | 없음 |
| B | 원격 설정 플래그 | 미리 만들어 둔 분기 |
| C | 라벨·색·아이콘 같은 값만 서버가 정하기 | 문구와 색. 배치는 앱이 고정 |
| D | 화면 전체를 서버가 컴포넌트 트리로 보내기(서버 주도 UI) | 배치까지 거의 전부 |

가장 작은 C부터 만들었습니다(layoutVersion 1). 서버가 버튼마다 이름, 색, 아이콘, 마지막 기록 시각을 보내면 앱이 정해 둔 자리에 채웁니다.

![layoutVersion 1 응답의 값이 위젯의 어느 부분이 되는지](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-1/03a-v1-json-map.png)

# 값만 서버로 옮겨서는 배치를 바꿀 때 또 앱을 내야 한다

C를 만들고 고칠 목록을 다시 보니 대부분이 배치였습니다. 버튼 높이, 목록을 넣을지, 버튼을 두 줄로 할지. 그래서 C는 내보내기 전에 접고 D로 넘어갔습니다.

Airbnb와 Lyft의 서버 주도 UI, [Adaptive Cards](https://adaptivecards.io/)의 `fallback`, Jetpack Glance와 SwiftUI 위젯의 행·열 배치를 참고했습니다. 위젯은 스크롤이 없고 쓸 수 있는 뷰도 정해져 있어서, 범용 UI 언어 대신 위젯에 필요한 노드 열 개(`column`, `row`, `text`, `icon`, `timer`, `ago`, `clock`, `list`, `spacer`, `noteSlot`)만 만들었습니다.

먼저 화면을 하나도 바꾸지 않고, 앱이 그리던 화면을 서버가 보낸 트리로 똑같이 그리는지 확인했습니다. iOS는 분 숫자 말고는 픽셀이 같았고, Android는 한 줄이 1dp 내려간 것이 전부였습니다.

![왼쪽은 앱이 직접 그린 화면, 오른쪽은 서버가 보낸 컴포넌트 트리를 그린 화면 (iOS)](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-1/04-v2-same-ios.png)

![같은 비교 (Android)](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-1/04-v2-same-android.png)

버튼 하나는 이런 트리입니다. v1에서는 앱이 정하던 "아이콘 아래 이름, 그 아래 시간"이라는 배치까지 이제 서버가 보냅니다.

![layoutVersion 2의 버튼 노드](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-1/03b-v2-tree-map.png)

트리를 서버로 옮기며 정한 것은 이렇습니다.

| 질문 | 고른 방법 | 이유 |
| --- | --- | --- |
| 트리를 모르는 예전 앱은? | 앱이 `X-Kakoong-Widget: 2; platform=ios; record` 헤더로 그릴 수 있는 것을 알림 | 앱 버전별 기능 표를 서버가 외우지 않아도 됨 |
| 누르면 할 일은 어디에? | 액션을 따로 모으고 노드에는 id만. `open`은 앱 안 경로만 허용 | 위젯 버튼에는 짧은 값 하나가 편하고, 앱 밖 링크를 막음 |
| "3분 전" 글자는 누가? | 서버는 기준 시각만, 글자는 앱이 그릴 때 | 위젯은 15~30분마다 갱신되므로 서버가 만든 글자는 금방 틀림 |
| 색과 글자 크기는? | `sky`, `label` 같은 이름만 보내고 값은 앱이 | 앱과 다른 색이 나오지 않고 다크 모드는 앱이 맡음 |
| 서버가 잘못 보내면? | 노드 240개·깊이 10 등을 넘으면 앱 내장 화면, 모르는 노드는 `fallback` | 깨진 위젯은 사용자가 고칠 방법이 없음 |

```json
{
  "layoutVersion": 2,
  "widget": {
    "actions": {
      "r0_pee": { "type": "record", "child": "<childId>", "record": "pee", "note": "소변 기록했어요", "undoable": true },
      "open0": { "type": "open", "path": "/baby-log?child=<childId>" }
    },
    "screens": { "medium": { "type": "column", "children": [] }, "large": { "type": "column", "children": [] } }
  }
}
```

다 만든 뒤 서버 코드만 고쳐 큰 위젯의 버튼 다섯 개를 두 줄로 바꿔 봤습니다. 두 플랫폼 모두 앱을 다시 설치하지 않고 바뀌었습니다.

![서버 코드만 고친 전후 (iOS)](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-1/05-server-only-ios.png)

![같은 서버 변경 (Android)](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-1/05-server-only-android.png)

이제 버튼 순서·개수·색, 줄 나누기, 간격, 문구는 서버만 배포해서 바꿉니다. 새 노드 종류나 새 아이콘 파일만 앱 배포가 필요합니다. 모유 쪽이나 분유 양을 고르는 상세 화면도 헤더에 `; state`를 붙인 앱에만 보내는 식으로, 스키마 버전을 올리지 않고 더했습니다.

![분유나 모유를 누르면 위젯 전체가 상세 화면으로 바뀐다](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-1/07-detail-pages.png)

대가도 있습니다. 응답이 약 0.9KB에서 7.8KB로 커졌고(위젯은 하루 몇십 번만 묻습니다), 노드를 하나 늘릴 때마다 SwiftUI와 RemoteViews 렌더러를 둘 다 고쳐야 합니다. 노드 종류를 일부러 적게 두는 이유입니다.

# 재는 중인 시간을 보려면 잠금을 풀어야 한다

잠과 수유는 누른 순간이 시작일 뿐이라, 재우거나 먹이는 동안 "몇 분째지?"를 자주 봅니다. 그때 폰은 대개 잠겨 있어서, 아이를 안은 채 잠금을 풀고 홈 화면까지 가야 했습니다.

| | 방법 | 걸리는 점 |
|---|---|---|
| A | 재는 동안 화면을 켜 두기 | 앱이 떠 있을 때만, 배터리 |
| B | 시작할 때 알림 하나 보내기 | 시간이 흐르지 않음 |
| C | 잠금화면에 흐르는 시계 (iOS 실시간 현황, Android 진행 중 알림) | 두 플랫폼을 따로 만들어야 함 |

C를 골랐습니다. 초는 기기가 시작 시각으로 직접 세므로 앱은 시작·멈춤·끝만 알리면 됩니다. 실시간 현황은 모양이 SwiftUI로 정해져 있어 서버 트리를 쓸 수 없고, 모양을 바꾸려면 앱을 내야 합니다.

![위젯에서 잠을 누른 뒤 잠금화면과 다이나믹 아일랜드](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-1/08-lock-island-sleep.png)

# 기록을 끝내려면 결국 잠금을 풀고 앱을 연다

시간은 보이게 됐지만, 모유를 반대쪽으로 바꾸거나 잠을 끝낼 때는 여전히 앱을 열어야 했습니다.

앱을 여는 대신 잠금화면에 버튼을 뒀습니다. iOS 17부터 실시간 현황 안의 버튼이 앱을 열지 않고 코드를 실행할 수 있고(LiveActivityIntent), Android는 알림 버튼이 같은 일을 합니다. 잠의 "깼어요"는 위젯과 같은 토큰으로 서버에 끝을 적습니다.

![잠금화면과 다이나믹 아일랜드에서 바로 누르기](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-1/09-lock-buttons.png)

# 가족 폰에는 아이가 자는지 보이지 않고, 끝난 잠의 시간이 계속 흐른다

육아 기록은 가족이 함께 씁니다. 그런데 한 사람이 아이를 재우기 시작해도 다른 가족의 잠금화면에는 아무것도 없어서, 아이가 자는지 언제 잠들었는지 알 수 없었습니다. 다른 폰에서 "깼어요"를 눌러도 내 잠금화면은 계속 시간이 흘러 틀린 정보를 보여 줬습니다.

| | 방법 | 걸리는 점 |
|---|---|---|
| A | 앱을 열 때 서버에 물어 맞추기 | 앱을 열기 전까지 틀린 시간이 보임 |
| B | 백그라운드에서 주기적으로 묻기 | 두 OS 모두 백그라운드 실행을 엄격히 막음 |
| C | 서버가 푸시로 시작·끝을 알리기 | 서버와 두 앱을 모두 고쳐야 함 |

C를 골랐습니다. 이미 쓰던 FCM으로 보내므로 비용이 늘지 않습니다. iOS는 17.2부터 푸시로 실시간 현황을 띄울 수 있고(push-to-start), Android는 데이터 메시지로 진행 중 알림을 띄웁니다. 다만 iOS 실시간 현황은 8시간 뒤 시스템이 내리므로 긴 밤잠은 끝까지 따라가지 못합니다.

![한 폰에서 잠을 시작하면 가족 폰에도 바로 뜬다](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-1/10-family-push.png)

# 아이가 자라면 위젯이 안 쓰는 버튼으로 채워진다

위젯 버튼은 소변·대변·모유·분유·잠 다섯 개로 고정돼 있었습니다. 이유식을 시작하면 모유나 분유를 안 먹기도 하고, 터미타임 시기도 지나갑니다. 자주 쓰는 기록이 위젯에 없으니 다시 앱을 열어야 했습니다.

| | 방법 | 걸리는 점 |
|---|---|---|
| A | 시스템 위젯 편집에서 버튼 고르기 | 앱을 새로 내야 하고, 편집 화면이 어르신들께 낯섦 |
| B | 앱 설정에서 고르고, 서버가 고른 버튼으로 트리를 그려 보내기 | 고른 구성을 서버에 저장해야 함 |
| C | 버튼을 늘려 다 넣기 | 버튼이 너무 작아짐 |

B를 골랐습니다. 앞에서 위젯을 서버가 그리게 해 둔 덕분에, 버튼을 바꾸는 일은 서버가 보내는 트리의 자식 노드를 바꾸는 일이 됐습니다. 이미 깔린 앱에서도 업데이트 없이 적용됩니다.

![설정에서 버튼을 고르면 위젯이 그 구성으로 다시 그려진다](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-1/11-pick-buttons.png)

가족마다 1~5개를 고르고 끌어서 순서를 바꿉니다. 체온처럼 값을 적어야 하는 기록은 한 번에 누를 수 없어 뺐습니다.

![같은 앱, 다른 가족의 위젯](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-1/12-two-families.png)

설정이 늘어 사진 위젯과 기록 위젯 설정을 두 화면으로 나눴습니다.

![위젯 종류마다 설정 화면 나누기](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-1/13-settings-split.png)

# 정리

- 기저귀는 위젯에서 한 번, 잠은 위젯에서 시작해 잠금화면에서 끝내게 됐습니다.
- 위젯 화면을 서버가 그리게 해서 배치까지 서버 배포만으로 바꾸고, 가족마다 버튼을 고르는 기능도 앱 출시 없이 넣었습니다.
- 잠금화면과 다이나믹 아일랜드는 아직 앱을 내야 바뀌고, 노드를 늘릴 때마다 렌더러 두 개를 고쳐야 합니다.

다음 글에서는 사진을 더 싼 값에 보관하려고 사진 크기를 줄이고 저장 등급을 나눈 이야기를 쓰겠습니다.

# references

- [Adaptive Cards](https://adaptivecards.io/explorer/)
- [Jetpack Glance](https://developer.android.com/develop/ui/compose/glance)
- [WidgetKit](https://developer.apple.com/documentation/widgetkit)
- [ActivityKit](https://developer.apple.com/documentation/activitykit)
- [Firebase: Live Activity 메시지](https://firebase.google.com/docs/cloud-messaging/customize-messages/live-activity)
- [A Deep Dive into Airbnb's Server-Driven UI System](https://medium.com/airbnb-engineering/a-deep-dive-into-airbnbs-server-driven-ui-system-842244c5f5)
