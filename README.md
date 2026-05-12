# ConvictionCard — Support Site

GitHub Pages 호스팅용 정적 사이트입니다.

## 페이지 구성

| 경로 | 용도 |
|------|------|
| `/` (index.html) | 앱 소개 및 메인 랜딩 |
| `/support.html` | App Store 지원 URL (Customer Support) |
| `/privacy.html` | App Store 개인정보처리방침 URL (Privacy Policy) |

## 배포 방법 (GitHub Pages)

1. GitHub에서 새 저장소 생성 (예: `convictioncard-site`, Public)
2. 본 폴더의 파일 전체를 저장소 root 에 업로드
3. 저장소 Settings → Pages → Source: `Deploy from a branch`
4. Branch: `main` / 폴더: `/ (root)` 선택 → Save
5. 약 1~2분 후 배포 완료, URL 확인:
   - `https://<username>.github.io/convictioncard-site/`
   - 지원 URL: `https://<username>.github.io/convictioncard-site/support.html`
   - 개인정보처리방침: `https://<username>.github.io/convictioncard-site/privacy.html`

## App Store Connect 입력

- 지원 URL: `https://<username>.github.io/convictioncard-site/support.html`
- 개인정보처리방침 URL: `https://<username>.github.io/convictioncard-site/privacy.html`
- 마케팅 URL(선택): `https://<username>.github.io/convictioncard-site/`
