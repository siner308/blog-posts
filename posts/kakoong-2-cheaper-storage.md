---
title: "가족 앨범을 더 싼 값에 제공하기 (Cloudflare R2)"
subtitle: "사진 크기 줄이기와 저장 원가 낮추기"
tags:
    - cloudflare
    - typescript,javascript
    - infra
date: 2026-12-17
image: https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-2-cheaper-storage-thumbnail.png
---

가족 사진 앨범 겸 육아 기록 앱 까꿍([App Store](https://apps.apple.com/kr/app/id6797145217), [Google Play](https://play.google.com/store/apps/details?id=com.siner.kakoong))을 만들며 남기는 연재의 두 번째 글입니다.

**까꿍을 만들며 쓴 글**

- [위젯 화면을 서버가 그리게 만들기](https://blog.siner.io/2026/12/16/kakoong-1-server-driven-widget)
- 가족 앨범을 더 싼 값에 제공하기 (이 글)
- [25분 걸리던 검증을 10분으로 줄이기](https://blog.siner.io/2026/12/17/kakoong-3-fast-verify-deploy)
- [엄마가 재우고 아빠가 깨운 기록, 가족 폰에 바로 맞추기](https://blog.siner.io/2026/12/18/kakoong-4-family-live-sync)

# 서론

> 앨범 격자는 원본 대신 작은 썸네일을 받고, 30일이 지난 사진 원본은 보관 원가가 약 46% 낮은 등급으로 옮길 수 있게 만들었습니다. 두 가지는 이어져 있습니다. 사본을 만들어 두자 원본이 거의 읽히지 않게 됐고, 그래서 원본을 싼 등급으로 옮길 수 있었습니다.

사진 앨범은 한 번 받은 사진을 계속 보관해야 해서, 서버 비용 대부분이 달마다 다시 나가는 저장 비용입니다. 고객에게 같은 앨범을 더 싼 값에 주려면 이 비용부터 낮춰야 했습니다.

이 글은 그 문제를 푼 기록입니다. 올릴 때 사진을 한 번만 줄여 앨범 화면에서 받는 양을 크게 줄였고, 거의 꺼내지 않는 사진 원본을 보관 원가가 약 46% 낮은 저장 등급으로 옮기는 방법도 만들었습니다. 다만 그 등급은 비용 체계가 달라서, 쓸 때 주의할 점도 함께 적었습니다. 가격은 2026년 12월 기준입니다.

# 아키텍처

API는 Cloudflare Workers, 사진 정보와 육아 기록은 D1(SQLite), 사진과 동영상 파일은 R2에 둡니다.

![아키텍처](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-2/01-architecture.png)

R2를 고른 이유는 내보내는 전송비(egress)가 0원이기 때문입니다. 가족 앨범은 한 사람이 올린 사진을 여러 가족이 몇 번이고 다시 봅니다. 전송비를 받는 저장소였다면 많이 볼수록 비용이 늘었을 것입니다. 업로드는 앱이 서명된 주소(presigned URL)를 받아 R2에 바로 올립니다.

# 앨범을 열 때마다 원본 수십 MB를 받아, 오래 기다리고 데이터를 많이 쓴다

앨범 첫 화면에는 사진이 수십 장 깔립니다. 사진은 장당 3MB 안팎인데, 손톱만 한 격자 칸에 원본을 그대로 내려보내면 화면 한 번에 수십 MB를 받습니다. 사용자는 긴 로딩 시간을 기다려야 하고 휴대폰 데이터도 많이 써야 합니다.

| | 방법 | 걸리는 점 |
|---|---|---|
| A | 원본을 그대로 보여 주기 | 느리고 데이터를 많이 씀 |
| B | 볼 때마다 이미지 변환 서비스로 줄이기 | 볼수록 변환 요금이 늘어남 |
| C | 올릴 때 한 번 줄여 작은 사본을 같이 저장 | 저장 공간이 조금 더 듦 |

C를 골랐습니다. 변환을 사진마다 한 번만 하고, 늘어나는 저장 공간은 원본보다 훨씬 작습니다. 업로드가 끝나면 Workers가 긴 변 2048px 보기용과 512px 썸네일을 만들어 함께 저장합니다. 격자는 썸네일, 한 장 보기는 보기용을 읽고, 원본은 내려받거나 크게 확대할 때만 읽습니다.

![같은 사진 세 벌](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-2/02-three-copies.png)

![격자 30장을 그릴 때 받는 양](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-2/03-grid-bytes.png)

사본은 우리가 화면을 빠르게 하려고 만든 것이라 사용량에서 뺍니다. Workers는 메모리가 128MB라 48MP 사진은 변환 중에 메모리가 모자라서, 앱이 올리기 전에 24MP 이하로 줄입니다.

# 원본이 쌓일수록 보관 비용이 달마다 늘어 가격을 낮출 수 없다

화면은 가벼워졌지만 원본은 계속 쌓이고, 그 보관 비용은 달마다 나갑니다. 가격을 낮추려면 GB당 보관 원가를 낮춰야 했습니다.

![1TB를 한 달 보관하는 값](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-2/04-storage-price.png)

| | 방법 | 걸리는 점 |
|---|---|---|
| A | 전부 R2 Standard에 두기 | 원가가 가장 높음 |
| B | 오래된 원본을 Backblaze B2로 옮기기 | 아시아 리전이 없어 원본을 열 때 느려짐. 두 저장소를 직접 엮어야 함 |
| C | 오래된 사진 원본만 R2 Infrequent Access로 | 꺼낼 때 GB당 요금, 최소 30일 보관 |

B는 원가가 R2 Standard의 40% 정도이고 Cloudflare를 거치면 전송비도 없습니다. 하지만 리전이 미국·캐나다·네덜란드뿐이라, 한국에서 원본을 처음 열 때 0.3~1초쯤 늦어질 것으로 어림했습니다(실측이 아닌 거리 기준). 실제 데이터는 [해저 케이블](https://www.submarinecablemap.com/)을 따라 지도의 직선보다 더 먼 길을 갑니다. 두 저장소 사이를 옮기고 맞추는 일도 직접 만들어야 해서 미뤘습니다.

![B2 리전과 한국 사이의 거리](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-2/07-b2-regions.png)

C를 골랐습니다. 같은 버킷 안에서 파일의 저장 등급만 바꾸므로 주소도 앱도 그대로이고, 보관 원가는 Standard보다 약 46% 낮습니다. 대신 꺼낼 때마다 요금이 붙으니 거의 꺼내지 않는 파일만 옮겨야 합니다. 앞에서 만든 사본 덕분에 사진 원본이 바로 그런 파일이 됐습니다.

![Infrequent Access로 옮기는 기준](https://raw.githubusercontent.com/siner308/blog-posts/master/assets/kakoong-2/05-ia-lifecycle.png)

- 사진 원본: 30일이 지나면 옮깁니다. 내려받거나 크게 확대할 때만 읽습니다.
- 동영상 원본: 재생할 때마다 읽으므로 옮기지 않습니다.
- 썸네일·보기용: 가장 자주 읽으므로 옮기지 않습니다.
- 휴지통의 사진: 곧 지워지므로 옮기지 않습니다.

한 시간마다 도는 Workers 크론이 대상 사진을 골라, S3 호환 API의 CopyObject로 같은 위치에 `STANDARD_IA` 등급으로 복사합니다.

```typescript
// 같은 키에 자기 자신을 복사하면서 저장 등급만 바꿉니다.
const res = await client.fetch(`${endpoint}/${bucket}/${key}`, {
  method: 'PUT',
  headers: {
    'x-amz-copy-source': `/${bucket}/${key}`,
    'x-amz-metadata-directive': 'COPY',
    'x-amz-storage-class': 'STANDARD_IA',
  },
})
```

옮긴 시각은 D1에 남겨 두 번 옮기지 않게 했습니다.

IA의 장점은 이렇습니다.

- 보관 원가가 Standard보다 약 46% 낮습니다.
- 같은 버킷에서 등급만 바꾸므로 주소도 앱도 그대로입니다.
- 내보내는 전송비는 IA에서도 0원입니다.

**다만 IA는 비용 체계가 Standard와 달라서, 쓰기 전에 저장 규모를 따져 봐야 합니다.**

- 무료 사용량이 없습니다. Standard에 주는 무료 요청량이 IA에는 적용되지 않아, 옮기고 읽는 요청이 첫 건부터 청구됩니다.
- 요청 요금은 100만 건 단위로 올림합니다. 한 달에 몇 건만 옮겨도 100만 건분이 청구됩니다.
- 꺼낼 때(읽거나 복사할 때) GB당 요금이 붙고, 30일 안에 지우거나 옮겨도 30일치 보관료가 청구됩니다.

까꿍은 아직 저장량이 크지 않아서, 보관료에서 아끼는 돈보다 매달 나가는 요청 요금이 더 컸습니다. 그래서 IA로 옮기는 작업은 꺼 두었고, 저장량이 몇 TB 규모로 커지면 다시 켤 계획입니다.

# 정리

- 올릴 때 한 번 줄인 사본으로 앨범 화면에서 받는 양을 줄였습니다.
- 사본 덕분에 원본이 거의 읽히지 않게 됐고, 그래서 사진 원본을 보관 원가가 약 46% 낮은 IA 등급으로 옮길 수 있게 됐습니다.
- IA는 요청 요금이 100만 건 단위로 올림되고 무료 사용량이 없어, 저장량이 작을 때는 오히려 비쌉니다. 지금은 꺼 두었고, 저장량이 커지면 IA와 B2 같은 저장소를 다시 보겠습니다.

# references

- [Cloudflare R2 pricing](https://developers.cloudflare.com/r2/pricing/)
- [Cloudflare R2 storage classes](https://developers.cloudflare.com/r2/buckets/storage-classes/)
- [Backblaze B2 pricing](https://www.backblaze.com/cloud-storage/pricing)
- [Backblaze B2 data regions](https://www.backblaze.com/docs/en/cloud-storage-data-regions)
- [Submarine Cable Map](https://www.submarinecablemap.com/)
