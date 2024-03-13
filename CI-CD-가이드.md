# CI/CD 가이드

Created By: David/변동언<br>
Created: 2024년 1월 19일 오후 6:48

## 1. 개요 [#](https://handbook.localley.com/internal/dept/engineering/dev/guideline/ci-cd-guide/#1-%ea%b0%9c%ec%9a%94)

- 기본적으로 [Github CLI](https://cli.github.com/)로 깃허브 액션을 실행해 빌드가 실행 되며, 빌드가 완료되면 슬랙으로 apk 또는 aab 파일이 공유된다.
- 빌드는 QA 빌드, TEST 빌드, Release 빌드가 있다.
- 이하에서는 각 빌드에 대해 설명한다.

## 2. 빌드 [#](https://handbook.localley.com/internal/dept/engineering/dev/guideline/ci-cd-guide/#2-%eb%b9%8c%eb%93%9c)

### 2-1. QA 빌드 [#](https://handbook.localley.com/internal/dept/engineering/dev/guideline/ci-cd-guide/#2-1-qa-%eb%b9%8c%eb%93%9c)

QA 빌드란 내부 QA를 위한 빌드이다.

### 2-1-1. flow [#](https://handbook.localley.com/internal/dept/engineering/dev/guideline/ci-cd-guide/#2-1-1-flow)

1. deploy-dev workflow_dispatch에 의해 액션이 실행된다.
    1. usage: $ gh workflow run deploy-dev --ref develop -F version=0.16.4
2. 액션에 의해서 빌드가 완료되면 PERPLAY 슬랙의 #perplay-pkg-qa 채널에 공지가 된다.
3. apk 파일도 #perplay-pkg-qa 채널에 배포된다.

### 2-1-2. 브랜치 [#](https://handbook.localley.com/internal/dept/engineering/dev/guideline/ci-cd-guide/#2-1-2-%eb%b8%8c%eb%9e%9c%ec%b9%98)

- 브랜치는 어디에 위치해도 상관 없으나, develop 또는 작업 브랜치를 타겟으로 한다.

### 2-1-3. Secrets [#](https://handbook.localley.com/internal/dept/engineering/dev/guideline/ci-cd-guide/#2-1-3-secrets)

빌드를 위해 github의 secrets를 사용하며, dev의 secrets를 사용한다. 각 변수는 아래와 같다.

- ANDROID_KEYSTORE_BASE64: 디버그용 keystore파일을 base64로 인코딩한 텍스트
- ANDROID_KEYSTORE_PASSWORD: 디버그용 keystore 패스워드
- ANDROID_KEY_ALIAS: 디버그용 keystore Alias
- ANDROID_KEY_PASSWORD: 디버그용 key 패스워드
- SLACK_DEPLOY_CHANNEL_ID: 빌드 시 배포할 슬랙 채널 ID

공용 secrets는 아래와 같다.

- SLACK_WEBHOOK_URL_TEST: 빌드 상태 공유를 위한 슬랙 웹훅

### 2-1-4. 슬랙 설정 [#](https://handbook.localley.com/internal/dept/engineering/dev/guideline/ci-cd-guide/#2-1-4-%ec%8a%ac%eb%9e%99-%ec%84%a4%ec%a0%95)

- github action이 빌드 상황 공유 멘션을 하기 위해 PERPLAY APK Build Notification 앱을 사용한다.
- github action이 빌드를 배포하기 위해 Perplay build bot을 사용한다.
- 타겟 채널인 #perplay-pkg-qa 채널에 Perplay build bot을 초대한다.
- 초대하는 방법은 [슬랙 봇 초대하기](https://getitall.tistory.com/entry/Python-%EC%8A%AC%EB%9E%99-Slack-%EB%A9%94%EC%8B%A0%EC%A0%80-%EB%B4%87-%EB%A7%8C%EB%93%A4%EA%B8%B0-%EC%BD%94%EB%93%9C-%ED%8F%AC%ED%95%A8-%EC%B4%88%EA%B0%84%EB%8B%A8-%EC%BD%94%EB%94%A9) 를 참고한다.

### 2-2. TEST 빌드 [#](https://handbook.localley.com/internal/dept/engineering/dev/guideline/ci-cd-guide/#2-2-test-%eb%b9%8c%eb%93%9c)

TEST 빌드란 staging에서 테스트를 위한 빌드이다.

### 2-2-1. flow [#](https://handbook.localley.com/internal/dept/engineering/dev/guideline/ci-cd-guide/#2-2-1-flow)

1. deploy-test workflow_dispatch에 의해 액션이 실행된다.
    1. usage: $ gh workflow run deploy-test --ref release/release-0.16.4 -F version=0.16.4
2. apk 파일이 #notice-perplay-pkg-test 채널에 배포된다.

### 2-2-2. 브랜치 [#](https://handbook.localley.com/internal/dept/engineering/dev/guideline/ci-cd-guide/#2-2-2-%eb%b8%8c%eb%9e%9c%ec%b9%98)

- 브랜치는 release/release-xxx.xxx.xxx로 한다.

### 2-2-3. Secrets [#](https://handbook.localley.com/internal/dept/engineering/dev/guideline/ci-cd-guide/#2-2-3-secrets)

빌드를 위해 github의 secrets를 사용하며, test의 secrets를 사용한다. 각 변수는 아래와 같다.

- ANDROID_KEYSTORE_BASE64: 디버그용 keystore파일을 base64로 인코딩한 텍스트
- ANDROID_KEYSTORE_PASSWORD: 디버그용 keystore 패스워드
- ANDROID_KEY_ALIAS: 디버그용 keystore Alias
- ANDROID_KEY_PASSWORD: 디버그용 key 패스워드
- SLACK_DEPLOY_CHANNEL_ID: 빌드 시 배포할 슬랙 채널 ID

### 2-2-4. 슬랙 설정 [#](https://handbook.localley.com/internal/dept/engineering/dev/guideline/ci-cd-guide/#2-2-4-%ec%8a%ac%eb%9e%99-%ec%84%a4%ec%a0%95)

- github action이 빌드를 배포하기 위해 Perplay build bot을 사용한다.
- 타겟 채널인 #notice-perplay-pkg-test 채널에 Perplay build bot을 초대한다.
- 초대하는 방법은 [슬랙 봇 초대하기](https://getitall.tistory.com/entry/Python-%EC%8A%AC%EB%9E%99-Slack-%EB%A9%94%EC%8B%A0%EC%A0%80-%EB%B4%87-%EB%A7%8C%EB%93%A4%EA%B8%B0-%EC%BD%94%EB%93%9C-%ED%8F%AC%ED%95%A8-%EC%B4%88%EA%B0%84%EB%8B%A8-%EC%BD%94%EB%94%A9) 를 참고한다.

### 2-3. Release 빌드 [#](https://handbook.localley.com/internal/dept/engineering/dev/guideline/ci-cd-guide/#2-3-release-%eb%b9%8c%eb%93%9c)

Release 빌드란 출시를 위한 빌드이다.

### 2-2-1. flow [#](https://handbook.localley.com/internal/dept/engineering/dev/guideline/ci-cd-guide/#2-2-1-flow-1)

1. deploy-prod workflow_dispatch에 의해 액션이 실행된다.
    1. usage: $ gh workflow run deploy-prod --ref main -F version=0.16.4+69
2. 다른 빌드와 다르게 G-Presto를 이용한 암호화가 진행된다.
3. aab 파일이 #notice-perplay-pkg-prod 채널에 배포된다.
4. 이후 앱 배포 담당자가 Store에 배포한다.
5. 위 4의 단계는 정책에 따라 github action에서 진행할 수 있다.

### 2-2-2. 브랜치 [#](https://handbook.localley.com/internal/dept/engineering/dev/guideline/ci-cd-guide/#2-2-2-%eb%b8%8c%eb%9e%9c%ec%b9%98-1)

- 브랜치는 main 브랜치이다.

### 2-2-3. Secrets [#](https://handbook.localley.com/internal/dept/engineering/dev/guideline/ci-cd-guide/#2-2-3-secrets-1)

빌드를 위해 github의 secrets를 사용하며, prod의 secrets를 사용한다. 각 변수는 아래와 같다.

- ANDROID_KEYSTORE_BASE64: 릴리즈용 keystore파일을 base64로 인코딩한 텍스트
- ANDROID_KEYSTORE_PASSWORD: 릴리즈용 keystore 패스워드
- ANDROID_KEY_ALIAS: 릴리즈용 keystore Alias
- ANDROID_KEY_PASSWORD: 릴리즈용 key 패스워드
- GPRESTO_USER_ID: 암호화를 위한 G-Presto의 유저 ID
- SLACK_DEPLOY_CHANNEL_ID: 빌드 시 배포할 슬랙 채널 ID

### 2-2-4. 슬랙 설정 [#](https://handbook.localley.com/internal/dept/engineering/dev/guideline/ci-cd-guide/#2-2-4-%ec%8a%ac%eb%9e%99-%ec%84%a4%ec%a0%95-1)

- github action이 빌드를 배포하기 위해 Perplay build bot을 사용한다.
- 타겟 채널인 #notice-perplay-pkg-prod 채널에 Perplay build bot을 초대한다.
- 초대하는 방법은 [슬랙 봇 초대하기](https://getitall.tistory.com/entry/Python-%EC%8A%AC%EB%9E%99-Slack-%EB%A9%94%EC%8B%A0%EC%A0%80-%EB%B4%87-%EB%A7%8C%EB%93%A4%EA%B8%B0-%EC%BD%94%EB%93%9C-%ED%8F%AC%ED%95%A8-%EC%B4%88%EA%B0%84%EB%8B%A8-%EC%BD%94%EB%94%A9) 를 참고한다.

# 참고

빌드 관련해서는 [Flutter App Git Flow](https://www.notion.so/Flutter-App-Git-Flow-68ef205c0aef466f8491b2d688a4a2e0?pvs=21) 문서를 참고한다.
