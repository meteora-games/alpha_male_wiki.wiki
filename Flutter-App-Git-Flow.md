# Flutter App Git Flow

Created By: David/변동언
Created: 2023년 10월 6일 오후 8:40

# 1.  브랜치 전략

![스크린샷 2023-11-22 오전 11.59.51.png](Flutter%20App%20Git%20Flow%2068ef205c0aef466f8491b2d688a4a2e0/%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2023-11-22_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%258C%25E1%2585%25A5%25E1%2586%25AB_11.59.51.png)

## 1-1. main

product 브랜치

qa가 완료된 release 브랜치는 main에 marge된다.

release 브랜치가 merge 되면 main 브랜치에 버전 tag를 붙인다.

출시를 위해 빌드한다. (2-4 항목 참고)

hotfix 브랜치는 main 브랜치를 기반으로 생성되며, 수정 후 main 브랜치에 merge 된다.

hotfix에서 수정된 내용이 develop에도 반영이 되어야 하면 develop에도 merge 한다.

모든 hotfix가 merge 된 후 릴리즈 빌드 시점에 버전 tag를 붙인다.

태그와 관련해서는 [https://inpa.tistory.com/entry/GIT-⚡️-태그-기능-및-사용법-tag](https://inpa.tistory.com/entry/GIT-%E2%9A%A1%EF%B8%8F-%ED%83%9C%EA%B7%B8-%EA%B8%B0%EB%8A%A5-%EB%B0%8F-%EC%82%AC%EC%9A%A9%EB%B2%95-tag) 를 참고한다.

## 1-2. develop

개발 브랜치

feature 브랜치는 develop 브랜치를 기반으로 생성되며, 작업 완료 후 develop 브랜치에 merge된다.

작업 완료 후 feature 테스트를 위해 develop 브랜치로부터 ~~test 브랜치를 생성한다~~ 테스트 빌드를 생성한다. 

만약, feature만 따로 빌드해서 테스트할 필요가 있는 경우에는 작업한 브랜치에서 테스트 빌드를 생성한다. (2-2 항목 참고)

## 1-3. feature/PER-xxxx

작업 브랜치

jira 이슈 별로 생성한다.

작업 완료 후 develop에 merge 한다.

## 1-4. release/release-xxx.xxx.xxx

릴리즈 준비를 위한 브랜치

버전 개발 완료 후 develop 브랜치로 부터 생성한다.

브랜치 생성 후 QA를 위해 빌드한다. (2-3 항목 참고)

릴리즈 버전에 문제가 있는 경우 release 브랜치로부터 bugfix를 위한 작업 브랜치를 bugfix/PER-xxxx에 생성한 후, 수정이 완료되면 release 브랜치에 merge한다.

모든 수정사항이 수정된 후 release 브랜치를 main 브랜치에 merge 한다.

릴리즈 브랜치는 main에 merge 후 삭제한다.

## 1-5. bugfix/PER-xxxx

릴리즈 버전의 QA 중 발견된 버그를 수정하기 위한 브랜치

release 브랜치로부터 생성한다.

버그 수정 후 release 브랜치에 merge한다.

## 1-6. hotfix/PER-xxxx

핫픽스 처리를 위한 브랜치

라이브 중인 릴리즈에 긴급히 수정할 사항(핫픽스)가 발생하면 main 브랜치로부터 생성한다.

핫픽스 여부는 결정권자의 결정에 따른다.

핫픽스 수정 완료 후 기본적으로 main 브랜치 및 develop 브랜치에 merge 한다. 다만 develop 브랜치에 merge하지 않아야 할 이유가 있는 경우에는 main에만 merge한다.

**이슈: 현재 hotfix를 테스트 할 수 있는 환경이 없다. staging 환경이 필요하다.**

# 2. 빌드

빌드는 github cli로 진행한다.

기존 push에 따른 github action을 사용했으나 flow가 복잡해지는 관계로 폐기한다.

## 2-1. **GitHub CLI 설치**

```jsx
$ brew install gh
```

## 2-2. 내부 QA용 빌드

작업이 완료되면 feature 브랜치를 develop에 merge한 후 아래 명령어로 빌드한다.

```jsx
$ gh workflow run deploy-dev --ref develop -F version=1.0.5
```

버전은 해당 빌드의 버전을 입력한다.

자신이 작업한 피처만 빌드하고 싶은 경우에는 아래와 같이 참조 브랜치를 feature/[jira 이슈 번호]로 입력한다.

```jsx
$ gh workflow run deploy-dev --ref feature/PER-2206 -F version=1.0.5
```

## 2-3. QA용 빌드

버전이 완료된 후 release 브랜치가 생성되면 아래 명령어로 빌드한다.

```jsx
$ gh workflow run deploy-qa --ref release/release-1.0.5 -F version=1.0.5
```

브랜치 이름은 생성된 release/release-xxx.xxx.xxx 브랜치를 입력한다.

버전은 해당 빌드의 버전을 입력한다.

## 2-4. 릴리즈용 빌드

QA가 완료된 후 release 브랜치를 main에 merge한 후 스토어에 배포하기 위한 빌드를 한다.

```jsx
$ gh workflow run deploy-prod --ref main -F version=1.0.5+78
```

버전은 해당 빌드의 버전을 입력한다.

pubspec.yaml 파일의 version: 에 버전 및 버전코드가 입력되어 있어야 한다.

버전은 pubspec에 입력한 버전과 동일하게 입력한다.

# 3. 출시

릴리즈 빌드의 결과물로 나온 aab 파일을 스토어에 등록한다.

[빌드 업로드 가이드](https://www.google.com)

# 참고

## Github Action 에러

### error code 69

스레드 시간 초과로 인한 에러

잠시 후 다시 액션을 실행하면 해결됨