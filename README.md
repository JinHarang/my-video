# my-video

HTML로 만든 영상 여섯 편의 코드입니다. [HyperFrames](https://hyperframes.heygen.com)와 GSAP으로 만들었습니다. **연습용입니다.**

**모아 보기: https://jinharang.github.io/k-skills-test_/#my-video** (소리가 나옵니다)

| 영상 | 크기 | 길이 | 폴더 |
| --- | --- | --- | --- |
| [AI 뉴스 브리핑](https://jinharang.github.io/k-skills-test_/my-video/news.mp4) | 1920×1080 | 24초 | 맨 위 폴더 |
| [분기별 지수 차트](https://jinharang.github.io/k-skills-test_/my-video/chart.mp4) | 1920×1080 | 16초 | `data-chart/` |
| [HTML로 영상 만들기](https://jinharang.github.io/k-skills-test_/my-video/reels.mp4) | 1080×1920 | 15초 | `reels-caption/` |
| [HTML에서 MP4까지](https://jinharang.github.io/k-skills-test_/my-video/cardnews.mp4) | 1080×1080 | 15초 | `cardnews/` |
| [NOVA 가상 이어폰 광고](https://jinharang.github.io/k-skills-test_/my-video/promo.mp4) | 1920×1080 | 15초 | `promo/` |
| [HyperFrames 설치부터 MP4까지](https://jinharang.github.io/k-skills-test_/my-video/explainer.mp4) | 1920×1080 | 20초 | `explainer-slide/` |

뉴스는 2026년 12월 30일 보도(아시아경제, 매일경제, 제민일보)를 정리한 실습용 영상이고 실제 방송이 아닙니다. 차트의 숫자는 예시이고, 이어폰과 할인은 지어낸 것입니다.

## 내 컴퓨터에서 보기

Node.js 22.19 이상과 FFmpeg가 필요합니다. 보려는 영상의 폴더에서 실행합니다.

```bash
npm run dev      # 미리보기
npm run check    # 오류 찾기
npm run render   # MP4로 내보내기
```

## 출처와 라이선스

- **음악과 효과음**: 모두 Freesound의 CC0 음원입니다. 원작자와 주소는 각 폴더 `assets/`의 `sound-LICENSE.txt` 또는 `bgm-LICENSE.txt`에 있습니다.
- **글꼴**: Noto Sans KR, [SIL OFL 1.1](assets/fonts/NotoSansKR-OFL.txt)
- **three.js, Swiper, Magic UI**: MIT. 고지문은 이 코드를 쓴 폴더의 `assets/`에 있습니다.
- **GSAP**: [GreenSock 표준 라이선스](https://gsap.com/standard-license)
- **`compositions/components/`**: [HyperFrames](https://github.com/heygen-com/hyperframes) 레지스트리의 컴포넌트(Apache 2.0)
