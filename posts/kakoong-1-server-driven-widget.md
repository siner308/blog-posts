---
title: "까꿍 제작기 #1 - 위젯 화면을 서버가 그리게 만들기 (Server-Driven UI)"
subtitle: "앱을 열지 않고 위젯과 잠금화면에서 기록하기, 그리고 앱 배포 없이 위젯을 바꾸는 법"
tags:
    - ux
    - android
    - ios
    - typescript,javascript
date: 2026-12-16
image: https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-1-server-driven-widget-thumbnail.png
---

이 글은 가족 사진 앨범 겸 육아 기록 앱 까꿍([App Store](https://apps.apple.com/kr/app/id6797145217), [Google Play](https://play.google.com/store/apps/details?id=com.siner.kakoong))을 만들며 남기는 연재의 첫 글입니다.


# 서론

까꿍에는 수유·기저귀·잠 같은 육아 기록 기능이 있습니다. 기록은 앱에서 할 수 있지만, 새벽에 한 손으로 아이를 안고 앱을 여는 일은 생각보다 번거로웠습니다. 그래서 기록을 홈 화면 위젯으로 뺐고, 위젯을 다듬다 보니 위젯 화면 자체를 서버가 그리게 됐습니다. 잠이나 수유처럼 시간을 재는 기록은 잠금화면과 다이나믹 아일랜드까지 꺼냈습니다.

이 글은 그 과정에서 부딪힌 문제와, 그때마다 놓고 고민한 선택지와, 고른 것을 순서대로 적은 기록입니다.

# 문제 1. 한 번이면 될 기록에 앱을 열어야 한다

육아 기록 중에는 양이나 메모를 적어야 하는 것도 있지만, 기저귀와 잠처럼 "지금 했다"만 남기면 되는 것이 훨씬 자주 생깁니다. 그런데 앱에서는 이런 기록도 똑같이 앱을 열고 들어가야 했습니다.

![앱에서 기저귀와 잠을 기록하는 화면. 앱을 열고 기록 탭으로 간 뒤 종류를 고른다](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-1/01-app-diaper-sleep.png)

잠금을 푼 뒤 센 터치 수는 이렇습니다.

| 기록 | 앱에서 | 터치 |
| --- | --- | --- |
| 기저귀(소변) | 앱 아이콘 → 기록 탭 → 기저귀 → 소변 | 4번 |
| 잠들었어요 | 앱 아이콘 → 기록 탭 → 잠 → 저장 | 4번 |
| 깼어요 | 앱 아이콘 → 기록 탭 → 자는 중인 잠 → 저장 | 4번 |

하루에 기저귀만 열 번 가까이 갈고, 잠은 낮잠까지 하루 여러 번 시작하고 끝납니다. 아이를 한 손으로 안고 있거나 졸린 새벽에는 이 네 번이 기록을 건너뛰게 만듭니다.

## 선택지

| | 방법 | 좋은 점 | 아쉬운 점 |
| --- | --- | --- | --- |
| A | 앱 아이콘을 길게 누르는 바로가기(Quick Action, App Shortcut) | 앱 쪽 작업만 하면 됨 | 결국 앱이 열리고 한두 번 더 눌러야 함 |
| B | 홈 화면 위젯에 기록 버튼을 두고 누르면 바로 기록 | 한 번 누르면 끝. 마지막 기록 시각도 같이 보임 | 위젯이 서버에 직접 써야 해서 인증과 권한을 새로 설계해야 함 |
| C | 제어 센터·잠금화면 버튼 | 화면이 꺼져 있어도 됨 | 플랫폼마다 지원 범위가 다르고 자리가 좁음 |

해외 육아 앱 몇 곳은 이미 위젯 칸을 누르면 바로 기록되는 방식을 쓰고 있었습니다. 앱을 열지 않고 끝나는 기록이 실제로 쓸 만하다는 근거로 봤습니다.

## 선택: B

한 번 누르면 끝나는 것이 목표였기 때문에 B를 골랐습니다. iOS 17부터 위젯 안에서 App Intent를 실행할 수 있고, Android는 위젯 버튼이 브로드캐스트를 보낼 수 있습니다. 위젯용 토큰은 정해 둔 기록 몇 가지만 쓸 수 있게 범위를 좁혔습니다(인증 이야기는 다음 글에서 다룹니다). C의 잠금화면은 스톱워치처럼 시간이 흐르는 기록에 따로 붙였습니다.

![위젯에서는 소변도 잠도 한 번 누르면 기록된다. 잠은 누른 순간부터 위젯에서 시간이 올라간다](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-1/01b-widget-one-tap.png)

| 기록 | 앱에서 | 위젯에서 |
| --- | --- | --- |
| 기저귀(소변) | 4번 | 1번 |
| 잠들었어요 | 4번 | 1번 |
| 깼어요 | 4번 | 1번 |

누른 뒤 1분 동안은 "소변 기록했어요 · 취소"가 떠서, 잘못 눌러도 위젯에서 바로 되돌릴 수 있습니다. 잠은 누르는 순간부터 버튼에서 시간이 올라가므로 "지금 자는 중"이라는 것도 홈 화면에서 바로 보입니다.

# 문제 2. 위젯을 다듬을 때마다 앱을 내야 한다

위젯을 며칠 직접 써 보니 더 나은 모양이 계속 보였습니다.

![처음 만든 버튼 위젯과, 며칠 써 보며 다듬은 모양](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-1/02-widget-evolution.png)

- 버튼이 있으니 위의 요약 세 줄은 필요 없다. 대신 버튼마다 마지막 기록부터 "N분 전"을 적자
- 큰 위젯은 남는 자리에 최근 기록 목록을 보여 주자
- 가족이 직접 만든 기록 종류도 이름과 색으로 보여 주자
- 버튼을 몇 개 둘지, 두 줄로 할지는 써 보면서 정하자

문제는 위젯이 앱 바이너리 안에 들어 있다는 것입니다. 하나를 바꿀 때마다 두 플랫폼 앱을 다시 빌드하고 스토어 심사를 기다려야 하고, 사용자가 업데이트를 하지 않으면 그마저도 닿지 않습니다. 위젯을 다듬는 속도를 앱 출시 주기가 따라가지 못했습니다.

## 선택지

| | 방법 | 서버만 바꿔서 되는 것 | 비용 |
| --- | --- | --- | --- |
| A | 지금처럼 매번 앱 배포 | 없음 | 수정마다 심사 며칠 |
| B | 원격 설정 플래그(on/off, 숫자 몇 개) | 미리 만들어 둔 분기 | 분기를 미리 다 만들어 둬야 함 |
| C | 값만 서버가 정하기: 버튼의 라벨·색·아이콘 이름·안내 문구 | 문구와 색, 버튼 종류 | 배치는 그대로 앱이 고정 |
| D | 화면 전체를 서버가 컴포넌트 트리로 보내기(서버 주도 UI) | 배치까지 거의 전부 | 두 플랫폼에 렌더러를 만들어야 함 |

## 선택: 우선 C (layoutVersion 1)

가장 작게 시작했습니다. 배치는 앱이 갖고, 값은 서버가 기기 언어에 맞춰 채웁니다.

![layoutVersion 1 응답의 값이 위젯 버튼의 어느 부분이 되는지. 번호가 같은 것끼리 짝입니다](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-1/03a-v1-json-map.png)

버튼 하나에 이름(2), 색(5), 아이콘(1), 마지막 기록 시각(3)을 보내면 앱이 미리 정해 둔 자리에 채워 넣습니다. "2일 전"이라는 글자는 앱이 시각을 보고 만듭니다.

이것만으로 문구, 색, 가족이 만든 기록 종류의 이름은 서버에서 바꿀 수 있게 됐습니다.

# 문제 3. 값만으로는 배치를 못 바꾼다

C를 만들고 나서 위의 목록을 다시 보니 대부분이 배치 이야기였습니다. 버튼 높이, 버튼 아래에 무엇을 넣을지, 목록을 넣을지 말지, 큰 위젯에서 버튼을 두 줄로 할지. 값만 서버로 옮겨서는 결국 또 앱을 내야 했습니다.

그래서 C는 내보내기 전에 버리고 D로 넘어갔습니다. 서버 주도 UI는 새로운 아이디어가 아니라서 이미 쓰이는 방식부터 봤습니다.

- Airbnb Ghost Platform, Lyft의 서버 주도 화면: 작은 컴포넌트 묶음과, 누르면 일어날 일을 따로 모은 액션 목록
- [Adaptive Cards](https://adaptivecards.io/): 노드마다 `fallback`을 둬서 클라이언트가 모르는 요소를 만나면 대신 보여 줄 것을 정함
- Jetpack Glance, SwiftUI 위젯: 행·열·간격·정렬·grow만으로 배치

위젯은 일반 화면보다 제약이 많습니다. 스크롤이 없고, Android RemoteViews는 쓸 수 있는 뷰가 정해져 있고, iOS 위젯은 미리 그려 둔 타임라인을 보여 줄 뿐입니다. 그래서 범용 UI 언어를 만들지 않고 위젯에 필요한 만큼만 노드를 열 개로 묶었습니다.

| 종류 | 그리는 것 |
| --- | --- |
| `column` / `row` | 세로·가로 묶음. 간격, 여백, 정렬, 배경색, 테두리, 모서리, `action`(있으면 버튼) |
| `text` | 한 줄 글자 |
| `icon` | 기록 종류 아이콘 |
| `timer` | 재는 중인 시간이 올라감 |
| `ago` | "2시간 10분 전" |
| `clock` | 기기 시간대의 시각 |
| `list` | 들어가는 줄만, 반 줄 없이 |
| `spacer` | 남는 자리 |
| `noteSlot` | 버튼을 누른 뒤 1분은 "소변 기록했어요 · 취소", 그 밖에는 원래 내용 |

첫 목표는 화면을 하나도 바꾸지 않는 것이었습니다. 앱이 직접 그리던 화면을 서버가 컴포넌트 트리로 보내고 앱은 받은 대로 그리게 바꾼 다음, 둘이 똑같이 나오는지부터 확인했습니다.

![왼쪽은 앱이 직접 그린 화면, 오른쪽은 서버가 보낸 컴포넌트 트리를 그린 화면 (iOS)](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-1/04-v2-same-ios.png)

![같은 비교 (Android)](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-1/04-v2-same-android.png)

iOS는 픽셀 비교에서 분 숫자 말고는 같았고, Android는 "몇 분 전" 줄이 1dp 내려간 것이 전부였습니다.

컴포넌트 트리를 서버로 옮기는 동안 작은 결정이 몇 번 더 필요했습니다. 모두 같은 순서로 정했습니다.

## 3-1. 이미 깔린 예전 앱은 어떻게 하나

서버가 아무 앱에게나 컴포넌트 트리를 보내면 그걸 모르는 예전 앱이 깨집니다.

- 선택지: URL에 버전을 넣기(`/v2/widget`) / User-Agent의 앱 버전으로 판단하기 / 앱이 그릴 수 있는 것을 헤더로 알리기
- 선택: 헤더. 앱 버전으로 판단하면 "이 버전부터 이 기능"이라는 표를 서버가 계속 들고 있어야 합니다. 헤더는 앱이 스스로 할 수 있는 일을 말하므로 서버가 외울 것이 없습니다.

```http
X-Kakoong-Widget: 2; platform=ios; record
```

`2`는 앱이 이해하는 스키마 버전, `platform`은 크기 기준이 다른 플랫폼, `record`는 위젯에서 버튼을 누를 수 있는 기기(iOS 17 이상, Android)라는 뜻입니다. 헤더가 없는 앱에는 예전 필드만 보냅니다.

```ts
/** X-Kakoong-Widget: "2; platform=ios; record". 없거나 2보다 낮으면 컴포넌트 트리를 보내지 않는다. */
export function widgetClient(header: string | null | undefined): WidgetClient | null {
  if (!header) return null
  const parts = header.split(';').map((part) => part.trim().toLowerCase())
  const version = Number.parseInt(parts[0] ?? '', 10)
  if (!Number.isFinite(version) || version < 2) return null
  const platform = parts.includes('platform=android') ? 'android' : 'ios'
  const record = parts.includes('record')
  return { version, platform, record, state: record && parts.includes('state') }
}
```

## 3-2. 버튼을 누르면 무엇을 할지 어디에 정의하나

- 선택지: 노드 안에 요청 URL과 본문을 그대로 적기 / 액션을 따로 모으고 노드에는 id만 적기
- 선택: id만. iOS App Intent와 Android 브로드캐스트에는 짧은 값 하나만 싣는 게 편합니다. 버튼에는 `r0_pee` 같은 id만 싣고, 눌렸을 때 앱이 저장해 둔 마지막 응답에서 그 액션을 찾습니다. 액션 종류도 `record`와 `open` 둘뿐이고, `open`은 `/`로 시작하는 앱 안 경로만 받습니다(`//`, `https:`, `javascript:`는 버림). 서버가 보낸 값이라도 앱 밖으로 나가는 링크가 되지 않게 하기 위해서입니다.

```json
{
  "layoutVersion": 2,
  "widget": {
    "version": 2,
    // 위젯 안 문구. 기기 언어에 맞춰 서버가 채운다
    "texts": { "saving": "기록하는 중이에요", "undo": "취소", "agoSuffix": " 전", "justNow": "방금 전" },
    // 버튼을 누르면 할 일. 노드에는 이 id("r0_pee")만 적힌다
    "actions": {
      // 소변 버튼: 이 아이의 소변을 기록하고 1분 동안 "소변 기록했어요 · 취소"를 보인다
      "r0_pee": { "type": "record", "child": "<childId>", "record": "pee", "note": "소변 기록했어요", "undoable": true },
      // 이름을 누르면: 앱의 기록 탭을 연다 (앱 안 경로만)
      "open0": { "type": "open", "path": "/baby-log?child=<childId>" }
    },
    // 위젯 크기별 화면. 각각이 위 그림 같은 노드 트리다
    "screens": { "medium": { "type": "column", "children": [] }, "large": { "type": "column", "children": [] } }
  }
}
```

## 3-3. "3분 전" 같은 글자는 누가 만드나

위젯은 서버에 자주 묻지 않습니다(iOS 15분쯤, Android 30분쯤). 서버가 "3분 전"이라는 글자를 만들어 보내면 다음 갱신까지 계속 "3분 전"으로 남습니다.

- 선택지: 서버가 글자를 만들고 위젯을 자주 갱신 / 서버는 기준 시각만 보내고 앱이 그릴 때 글자를 만들기
- 선택: 기준 시각만. 그래서 `timer`, `ago`, `clock`처럼 시간을 다루는 노드를 따로 뒀습니다. 문제 1에서 본 재는 중인 잠 버튼도 서버는 시작 시각만 보내고, 위젯이 스스로 시간을 올립니다.

버튼 하나는 이런 컴포넌트 트리입니다. 서버 코드(`widget-ui.ts`)에서 조금 줄였습니다.

```ts
function buttonNode(button: WidgetButton, actionId: string): WidgetNode {
  const running = button.runningSince !== null
  return {
    type: 'column',
    action: actionId,
    grow: true,
    align: 'center',
    justify: 'center',
    gap: 2,
    bg: running ? `${button.color}.mid` : button.color,
    ...(running ? { border: `${button.color}.strong` } : {}),
    radius: 'button',
    children: [
      { type: 'icon', name: button.icon, size: 'm' },
      { type: 'text', text: button.label, style: 'label' },
      running
        ? { type: 'timer', since: button.runningSince!, style: 'timer' }
        : { type: 'ago', from: button.agoFrom, style: 'caption' },
    ],
  }
}
```

이 함수가 만드는 JSON을 화면과 나란히 놓으면 이렇습니다. 앞의 v1에서는 앱이 정하던 "아이콘 아래 이름, 그 아래 시간"이라는 순서와 배치까지 이제 서버가 보냅니다.

![layoutVersion 2의 버튼 노드. 버튼 전체(4)가 column 하나이고 아이콘(1)·이름(2)·시간(3)이 자식 노드입니다](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-1/03b-v2-tree-map.png)

## 3-4. 색과 글자 크기는 어디까지 서버가 정하나

- 선택지: 서버가 `#F7E9A0` 같은 색 값과 글자 크기를 직접 보내기 / 이름만 보내고 실제 값은 앱이 정하기
- 선택: 이름만. 앱의 기록 종류 색 22가지(`yellow`, `sky`, `mint` ...)와 진한 색(`.strong`), 중간 색(`.mid`), 그리고 `ink`, `muted`, `paper`, `accent` 같은 이름만 받습니다. 글자도 `title`, `label`, `caption` 같은 이름입니다. 서버가 화면을 아무리 바꿔도 앱과 다른 색이 나오지 않고, 다크 모드나 큰 글씨 대응은 앱이 맡습니다. Android는 흰색 모양 하나를 그 색으로 칠해서(`setColorFilter`) 그리기 때문에 색마다 아이콘 파일을 둘 필요도 없었습니다.

## 3-5. 서버가 잘못 보내면

위젯은 깨지면 사용자가 할 수 있는 게 없습니다. 앱처럼 다시 열 수도 없습니다.

- 선택지: 서버를 믿고 그대로 그리기 / 앱이 받기 전에 검사하고, 못 그리는 부분은 대신할 것을 그리기
- 선택: 검사와 대체. 노드 240개, 깊이 10, 글 80자, 액션 32개, 목록 16줄을 넘으면 그 화면을 버리고 앱에 내장된 기본 화면을 그립니다. 모르는 노드를 만나면 그 노드의 `fallback`을 그립니다.

```json
// 앱이 chart를 모르면 fallback의 text 노드("어제보다 2번 더")를 대신 그린다
{ "type": "chart", "points": [], "fallback": { "type": "text", "text": "어제보다 2번 더", "style": "caption" } }
```

`fallback`은 노드 종류를 늘릴 때를 위한 장치입니다. 새 노드에 `fallback`을 달아 두면, 그 노드를 모르는 이전 앱은 대신할 것을 그리고 새 앱만 새 노드를 그립니다.

## 3-6. 크기는 플랫폼마다 다르다

iOS는 small·medium·large가 위젯 종류로 정해져 있고, Android는 사용자가 위젯을 자유롭게 늘립니다. Android는 실제 너비 240dp, 높이 260dp를 기준으로 셋 중 하나를 고르게 했습니다.

레이아웃 규칙도 달랐습니다. iOS에서는 바깥의 고정 높이(`.frame(height:)`)가 `grow`보다 이겨서 늘어나야 할 칸이 늘어나지 않았습니다. 그래서 iOS에 보내는 화면은 늘릴 칸에 고정 높이 대신 `grow`와 `minHeight`를 함께 보냅니다. 서버가 `platform`을 알아야 하는 이유입니다.

# 결과: 서버만 고쳐서 두 줄로

다 만든 뒤 서버의 `widget-ui.ts`만 고쳐서 큰 위젯의 버튼 다섯 개를 3개·2개 두 줄로 바꿔 봤습니다.

![서버 코드만 고친 전후 (iOS). 앱은 다시 설치하지 않았다](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-1/05-server-only-ios.png)

![같은 서버 변경 (Android)](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-1/05-server-only-android.png)

두 플랫폼 모두 앱을 다시 설치하지 않고 두 줄로 그렸고, 목록은 남는 자리만큼 저절로 줄었습니다. 확인한 뒤 서버 코드는 되돌렸습니다.

이후 요청 몇 가지는 실제로 서버만 배포해서 끝냈습니다. 진행 중인 잠 버튼에서 "깼어요"가 시간과 붙어 "깬 지 28분"으로 읽히던 것을, 아이콘과 이름은 그대로 두고 시간만 굵게 올리도록 바꾼 수정이 그랬습니다.

지금은 이렇게 나뉩니다.

- 서버만: 버튼 순서·개수·라벨·색·아이콘, 줄 나누기, 목록을 빼거나 넣기, 간격·여백·크기, 크기별로 무엇을 보일지, 안내 문구, 새 기록 액션
- 앱 배포: 새 노드 종류, 새 텍스트 스타일, 새 아이콘 파일, 새 색 이름, 스키마 버전 3

# 치른 값

응답이 커졌습니다. 아이 하나에 최근 기록 5개일 때 약 7.8KB이고 그중 컴포넌트 트리가 6.9KB입니다. 예전 응답은 약 0.9KB였으니 8배쯤입니다. 위젯은 하루에 몇십 번만 묻기 때문에 괜찮다고 봤고, 서버 테스트에서 16KB를 넘지 않는지 확인합니다.

코드도 늘었습니다. 같은 컴포넌트 트리를 SwiftUI와 RemoteViews 렌더러가 똑같이 그려야 해서, 노드를 하나 늘릴 때마다 렌더러 두 개와 서버 타입, 검사 규칙을 모두 고쳐야 합니다. 노드 종류를 일부러 적게 두는 이유입니다.

# 그다음 문제: 모유는 왼쪽인지 오른쪽인지

이 구조 위에서 다음 요청이 왔습니다. 모유는 어느 쪽인지, 분유는 몇 ml인지 위젯에서 고를 수 없다는 것이었습니다.

- 선택지: 앱을 열어 입력 창을 띄우기 / 위젯 전체를 그 기록의 상세 화면으로 바꾸기
- 선택: 상세 화면. 화면을 바꾸는 것은 네트워크 없이 기기 안에서만 일어나야 해서 `switch` 노드와 위젯 상태(`state`)를 더했습니다. 이걸 아는 앱은 헤더에 `; state`를 붙이고, 서버는 그 앱에만 상세 화면을 보냅니다. 스키마 버전을 올리지 않고 기능 단위로 맞출 수 있었던 건 3-1에서 헤더로 자기소개를 하게 한 덕분이었습니다.

![평소 화면에서 분유나 모유를 누르면 위젯 전체가 상세 화면으로 바뀐다](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-1/07-detail-pages.png)

# 문제 4. 재는 기록은 누른 뒤에도 봐야 한다

위젯으로 소변과 대변은 한 번에 끝났습니다. 그런데 잠과 수유는 누른 순간이 시작일 뿐입니다. 아이를 재우거나 먹이는 동안 "지금 몇 분째지?"가 궁금한데, 그때 폰은 대개 잠겨 있습니다. 잠금을 풀고 홈 화면으로 가서 위젯을 봐야 했습니다.

| 선택지 | 좋은 점 | 걸리는 점 |
|---|---|---|
| A. 재는 동안 화면을 켜 두기 | 만들기 쉬움 | 앱이 화면에 떠 있을 때만, 배터리 |
| B. 시작할 때 알림을 하나 보내기 | 어느 기기에서나 됨 | 시간이 흐르지 않는 글자뿐 |
| C. 잠금화면에 흐르는 시계 띄우기 (iOS 실시간 현황, Android 진행 중 알림) | 잠금을 풀지 않고 시간을 봄 | 두 플랫폼을 따로 만들어야 함 |

C를 골랐고, A는 앱 안 스톱워치가 재는 동안에만 더했습니다. 아이폰은 실시간 현황(Live Activity)으로 잠금화면과 다이나믹 아일랜드에, 안드로이드는 크로노미터가 들어간 진행 중 알림으로 잠금화면과 알림창에 띄웁니다. 초는 기기가 시작 시각으로 직접 세므로, 앱은 시작·멈춤·끝날 때만 알려 주면 됩니다.

![위젯에서 잠을 누른 뒤 잠금화면과 다이나믹 아일랜드](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-1/08-lock-island-sleep.png)

여기는 서버가 화면을 그리지 않습니다. 실시간 현황은 위젯 확장 안의 SwiftUI로 모양이 정해지고 바뀌는 값만 받기 때문에, 앞에서 만든 컴포넌트 트리를 그대로 쓸 수 없었습니다. 잠금화면 모양을 바꾸려면 앱을 다시 내야 합니다.

# 문제 5. 보기만 하면 결국 앱을 연다

잠금화면에 시간이 보이자 다음 불편이 바로 보였습니다. 모유는 왼쪽을 먹이다 오른쪽으로 넘어가고, 잠은 깨면 끝내야 하는데, 그때마다 잠금을 풀고 앱을 열어야 했습니다.

- 선택지: 누르면 앱의 그 기록 창을 열기 / 잠금화면에 버튼을 두기
- 선택: 버튼. 아이폰은 iOS 17부터 실시간 현황 안의 버튼이 앱을 열지 않고 코드를 실행할 수 있고(LiveActivityIntent), 안드로이드는 알림 버튼이 같은 일을 합니다.

![잠금화면과 다이나믹 아일랜드에서 바로 누르기](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-1/09-lock-buttons.png)

버튼이 하는 일은 기록마다 다릅니다. 모유 스톱워치는 이 기기에만 있는 값이라, 앱이 꺼져 있어도 셸이 화면을 먼저 바꾸고 누른 쪽과 시각을 쌓아 둡니다. 앱이 다시 열리면 웹이 그 시각 그대로 받아 반영합니다. 잠은 서버에 남는 기록이라 "깼어요"를 누르면 위젯과 같은 토큰으로 서버에 끝을 적습니다.

# 문제 6. 내 폰에만 뜬다

육아 기록은 가족이 함께 씁니다. 한 사람이 아이를 재우기 시작해도 다른 가족의 잠금화면에는 아무것도 없었고, 반대로 다른 폰에서 "깼어요"를 눌러도 내 잠금화면의 시계는 계속 흘렀습니다.

| 선택지 | 걸리는 점 |
|---|---|
| A. 앱을 열 때 서버에 물어 맞추기 | 앱을 열기 전까지 틀린 시간이 보임 |
| B. 백그라운드에서 주기적으로 묻기 | 두 OS 모두 백그라운드 실행을 엄격히 막음 |
| C. 서버가 푸시로 시작·끝을 알리기 | 서버와 두 앱 모두 고쳐야 함 |

C를 골랐습니다. 알림에 이미 쓰던 FCM으로 보내므로 비용은 늘지 않았습니다. 잠·수유를 시작하면 그 기록을 고칠 수 있는 가족의 기기에 시작을, 끝내거나 고치면 끝과 수정을 보냅니다. 아이폰은 iOS 17.2부터 푸시로 실시간 현황을 새로 띄울 수 있고(push-to-start), 안드로이드는 데이터 메시지를 받아 앱이 꺼져 있어도 진행 중 알림을 띄웁니다.

![한 폰에서 잠을 시작하면 가족 폰에도 바로 뜬다](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-1/10-family-push.png)

한계도 있습니다. 아이폰 실시간 현황은 시스템이 8시간 뒤 내리므로 긴 밤잠은 끝까지 따라가지 못하고, 알림을 허용하지 않은 기기에는 뜨지 않습니다.

# 정리

기록을 앱 밖으로 꺼낸 것은 잘한 선택이었다고 생각합니다. 기저귀는 위젯에서 한 번, 잠은 위젯에서 시작해 잠금화면에서 끝내는 데까지 왔고, 위젯 모양은 서버만 배포해서 바꿀 수 있게 됐습니다. 다만 잠금화면과 다이나믹 아일랜드는 아직 앱을 내야 바뀌고, 노드를 하나 늘릴 때마다 렌더러 두 개를 함께 고쳐야 합니다.

다음 글에서는 앨범 화면을 아이폰 사진 앱처럼 두 손가락으로 줄이고 늘리게 만든 이야기를 쓰겠습니다.

# references

- [Adaptive Cards](https://adaptivecards.io/explorer/)
- [Jetpack Glance](https://developer.android.com/develop/ui/compose/glance)
- [WidgetKit](https://developer.apple.com/documentation/widgetkit)
- [ActivityKit](https://developer.apple.com/documentation/activitykit)
- [Firebase: Live Activity 메시지](https://firebase.google.com/docs/cloud-messaging/customize-messages/live-activity)
- [A Deep Dive into Airbnb's Server-Driven UI System](https://medium.com/airbnb-engineering/a-deep-dive-into-airbnbs-server-driven-ui-system-842244c5f5)
