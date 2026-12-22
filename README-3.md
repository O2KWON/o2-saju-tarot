# O2사주타로 · 오투운세

`O2 Fortune · 오투운세`의 무료 체험용 정적 홈페이지입니다.
`index.html` 파일 하나로 동작하며, 외부 서버·CDN·외부 스크립트에 의존하지 않습니다.

## 고객용 화면 구성
- **🎴 오늘의 타로** — 메이저 아르카나 22장(정/역방향·키워드·힐링 조언·오늘의 실천 팁), 연애·일·금전·마음 주제 4종, 카드 뒤집기, 다시 뽑기. 뽑은 카드와 주제는 브라우저 `localStorage`에만 저장됩니다.
- **☯️ 사주·오행** — 양력 생년월일·출생시간으로 연주·월주·일주·시주와 오행 분포(목·화·토·금·수), 일간 성향을 브라우저 JS에서 계산합니다. 입력값은 서버로 보내지 않고 어디에도 저장하지 않습니다. (간이 양력 기준 — 음력·절입 경계·23시 이후 일주 처리는 단순화)
- **하단 안내 카드** — 더 깊은 맞춤 리포트 안내. 정밀 맞춤 PDF 리포트는 순차 오픈 예정이며, 공개 링크 허브 `https://litt.ly/o2book`으로 연결합니다.

## 참고
- 타로·사주 결과는 모두 엔터테인먼트·힐링 목적의 콘텐츠이며, 미래를 단정하거나 불안을 조장하지 않습니다.
- 폰트는 `Hahmlet`·`Pretendard`를 이름으로만 지정합니다. 일반 브라우저에서는 시스템 폰트로 대체됩니다.
- 브라우저 저장 키: `o2fortune.tarot.card`, `o2fortune.tarot.theme`, `o2fortune.tab`(sessionStorage)

## GitHub Pages 배포 (승인 후)
이 폴더의 `index.html`, `README.md`를 새 저장소 `o2-saju-tarot` 루트에 올린 뒤 Pages를 `main / (root)`로 설정하면 됩니다.

```bash
git init
git add index.html README.md
git commit -m "feat: O2사주타로 고객용 홈페이지"
git branch -M main
git remote add origin https://github.com/O2KWON/o2-saju-tarot.git
git push -u origin main
```

배포 주소(제안): `https://o2kwon.github.io/o2-saju-tarot/`
