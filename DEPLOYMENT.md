# mes.jisong.dev deployment

## 현재 배포 구조

- 저장소: `https://github.com/jsbang01357/mes.jisong.dev`
- 기준 브랜치: `main`
- Cloudflare Worker(정적 자산): `mes-jisong-dev` · 설정 `wrangler.jsonc`
- workers.dev URL: `https://mes-jisong-dev.jsbang01357.workers.dev`
- 커스텀 도메인: `mes.jisong.dev`

이 Worker는 Git과 연결되어 있지 않습니다. `main` 푸시는 저장소만 갱신하며 사이트를 자동 배포하지 않습니다.

이전 주소 `mes.medicalframe.ai`(Pages 프로젝트 `mes-medicalframe-ai`)는 2026-12-21 폐기했습니다(도메인·DNS·Pages 프로젝트 모두 삭제).

## 정적 배포 산출물

`downloads/MESbook.pdf`는 약 16MB로 Cloudflare 정적 자산 파일 한도(25MiB) 안이라 사이트에서 직접 제공합니다.

```bash
rm -rf tmp/site-dist && mkdir -p tmp/site-dist/assets tmp/site-dist/downloads
cp index.html styles.css booksite.js .nojekyll tmp/site-dist/
cp downloads/MESbook.pdf tmp/site-dist/downloads/
cp assets/mesbook-cover.jpg assets/favicon.png assets/cover.webp assets/cover-back.webp assets/jisong.webp assets/booksite-sans.woff2 assets/booksite-sans-LICENSE.txt tmp/site-dist/assets/
```

## 배포

```bash
wrangler deploy
```

## 검증

```bash
curl -I https://mes.jisong.dev/
curl -IL https://mes.jisong.dev/downloads/MESbook.pdf
```
