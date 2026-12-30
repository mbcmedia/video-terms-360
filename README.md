# 영상 제작 용어 360가지

움직임부터 연출까지, 영상 제작 용어 10개 분야 × 36가지 = 총 360개를 정리한 정적 웹페이지입니다.
각 용어마다 뜻과 영어 프롬프트 예시가 있고, 검색·분야 필터·프롬프트 복사 버튼과, 시점·구도·움직임·렌즈·조명·색보정을 골라 한 줄 프롬프트로 합치는 조합기를 제공합니다.

## 구성

- `index.html` — 페이지 전체 (용어 데이터 포함)
- `images/` — 용어별 효과 이미지 360장 (분야별 폴더, 레퍼런스 영상에서 추출)
- `.nojekyll` — GitHub Pages가 Jekyll 처리를 건너뛰게 하는 파일

## GitHub Pages 배포

```bash
git init
git add .
git commit -m "영상 제작 용어 360가지"
git branch -M main
git remote add origin https://github.com/<사용자명>/<저장소명>.git
git push -u origin main
```

그다음 GitHub 저장소에서 **Settings → Pages → Branch: main / (root)** 를 선택하면
`https://<사용자명>.github.io/<저장소명>/` 주소로 배포됩니다.
