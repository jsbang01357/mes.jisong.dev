# mes.jisong.dev deployment

## 현재 배포 구조

- 저장소: `https://github.com/jsbang01357/mes.jisong.dev`
- 기준 브랜치: `main`
- Cloudflare Pages 프로젝트: `mes-jisong-dev`
- Pages URL: `https://mes-jisong-dev.pages.dev`
- 커스텀 도메인: `mes.jisong.dev`

Pages 프로젝트는 Git 공급자와 연결되어 있지 않습니다. `main` 푸시는 저장소만 갱신하며 사이트를 자동 배포하지 않습니다.

이전 주소 `mes.medicalframe.ai`(Pages 프로젝트 `mes-medicalframe-ai`)는 2026-12-21 폐기했습니다.

## 정적 배포 산출물

`downloads/MESbook.pdf`는 약 79MB로 Cloudflare Pages 파일 한도(25MiB)를 넘습니다. 그래서 PDF는 올리지 않고 `_redirects`로 GitHub 원본 파일에 연결합니다.

```bash
mkdir -p tmp/pages-dist/assets
cp index.html styles.css _redirects .nojekyll tmp/pages-dist/
cp assets/mesbook-cover.jpg tmp/pages-dist/assets/
```

## 배포

```bash
wrangler pages deploy tmp/pages-dist \
  --project-name mes-jisong-dev \
  --branch main
```

## 검증

```bash
curl -I https://mes.jisong.dev/
curl -IL https://mes.jisong.dev/downloads/MESbook.pdf
```
