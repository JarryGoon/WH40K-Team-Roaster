# 워해머 팀전 로스터

워해머 40K 팀전 중부권팀의 로스터를 보는 웹앱입니다. 크롬에서 열고 "앱 설치"를 누르면 휴대폰이나 PC에 앱처럼 설치됩니다.

## 배포 (GitHub Pages)

1. 저장소 Settings → Pages
2. Source: **Deploy from a branch**, Branch: **main** / **(root)** → Save
3. 1~2분 뒤 `https://jarrygoon.github.io/WH40K-Team-Roaster/` 에서 열립니다.

## 설치

- 안드로이드 크롬: 페이지를 열고 메뉴(⋮) → **앱 설치** (또는 홈 화면에 추가)
- PC 크롬: 주소창 오른쪽의 설치 아이콘
- 아이폰 사파리: 공유 → **홈 화면에 추가**

## 로스터 수정

로스터 데이터는 `index.html` 안의 `const P=[...]` 에 있습니다. 내용을 바꾼 뒤 `sw.js`의 `VERSION` 값을 올려야 설치된 앱도 새 내용으로 바뀝니다.
