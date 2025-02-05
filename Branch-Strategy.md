## 브랜치 생성 및 종료
1. 이슈 생성
2. 브랜치 생성
3. 작업 완료 후 PR 생성
4. 리뷰 후 머지
5. 브랜치 삭제

<br>

## 브랜치 구조
main(master) - develop - feature 브랜치 전략을 사용합니다.

```
main(master)
    └── develop
         ├── feature/123-login
         ├── feature/124-signup
         └── feature/125-my-page
```

## 브랜치 네이밍
기본형식: `{타입}/{이슈번호}-{기능명}`

```
feature/123-login
hotfix/128-password-bug
```

### 브랜치 종류
- `main`: 배포 가능한 상태의 결과물
- `develop`: 다음 배포를 위한 개발 진행
- `feature/{이슈번호}-{기능명}`: 기능 개발
- `hotfix/{이슈번호}-{버그명}`: 긴급 버그 수정