## 브랜치 생성 및 종료
1. 이슈 생성
2. 브랜치 생성
3. 작업 완료 후 PR 생성
4. 리뷰 후 머지
5. 브랜치 삭제

<br>

## 브랜치 구조
main(master) - release - develop - feature 브랜치 전략을 사용합니다.

```
main(master)
    ├── release
    │    ├── hotfix/128-password-bug
    │    └── hotfix/129-api-timeout
    ├── develop
    │    ├── feature/123-login
    │    ├── feature/124-signup
    │    ├── feature/125-my-page
    │    └── feature/126-order

```
<br>

## 브랜치 네이밍
기본형식: `{타입}/{이슈번호}-{기능명}`

<br>

### 브랜치 종류
| 브랜치 | 설명 |
|--------|------|
| `main` | 최종 배포 버전 |
| `release` | 배포 후보 브랜치, QA 후 main으로 머지 |
| `develop` | 다음 배포를 위한 개발 진행 |
| `feature/{이슈번호}-{기능명}` | 기능 개발 |
| `hotfix/{이슈번호}-{버그명}` | 긴급 버그 수정 |

<br>

## 브랜치 생성 및 머지 규칙

1. `feature/*` 브랜치는 `develop`에서 생성하여 작업 후 `develop`으로 PR
2. `develop`이 배포 준비가 되면 `release/*` 브랜치를 생성
3. QA 및 테스트 후 `release/*` 브랜치를 `main`으로 병합
4. 긴급 버그는 `release/*`에서 `hotfix/*` 브랜치를 생성하여 수정 후 `release` → `main`으로 반영
5. `feature/*`, `hotfix/*` 브랜치는 머지 후 삭제

<br>

## 브랜치 사용 예시
```
feature/123-login 
hotfix/128-password-bug  
 release/1.0.0
```

<br>

### 기능 개발
1. `develop`에서 `feature/123-login` 브랜치 생성
2. 개발 후 `develop`으로 PR
3. 코드 리뷰 후 머지

<br>

### 배포 준비
1. `develop`에서 `release/1.0.0` 브랜치 생성
2. QA 및 테스트 진행
3. 버그 수정 시 `hotfix/*` 브랜치에서 해결 후 `release/*`로 반영
4. 테스트 완료 후 `release/1.0.0`을 `main`으로 머지

<br>

### 긴급 수정
1. `release/*`에서 `hotfix/128-password-bug` 브랜치 생성
2. 수정 후 `release/*`로 머지
3. `release/*`가 배포되면 `main`에도 반영
