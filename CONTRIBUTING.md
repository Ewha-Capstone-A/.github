# Feelit Contribution Guide

## 1. Label Convention

| Type     | Description                    |
| -------- | ------------------------------ |
| feat     | 새로운 기능 구현               |
| fix      | 버그 및 오류 수정              |
| refactor | 기능 변경 없는 코드 구조 개선  |
| docs     | 문서 작성 및 수정              |
| test     | 테스트 코드 작성 및 수정       |
| chore    | 개발 환경, 빌드 및 의존성 설정 |
| style    | 코드 포맷팅 및 스타일 수정     |
| perf     | 성능 개선                      |
| ci       | CI/CD 및 자동화 설정           |
<img width="369" height="35" alt="image" src="https://github.com/user-attachments/assets/87498195-ce18-47d3-bdcf-02411477bcf6" />


## 2. Issue Convention

- 작업을 시작하기 전에 Issue를 생성한다.
- 공통 Issue 템플릿을 사용한다.
- 작업 유형에 맞는 Label과 Assignee를 지정한다.

### Format

`[Type] 작업 내용`

### Example

- [Feat] 카카오 로그인 구현
- [Fix] 소비 기록 조회 오류 수정
- [Chore] 개발 환경 구성

## 3. Branch Convention

### Branch Strategy

- `main`: 배포 및 안정 버전 관리
- `develop`: 개발 결과 통합
- 작업 브랜치: 기능 개발 및 수정

작업 브랜치는 develop에서 분기한다.

### Format

`type/issue-number-task-name`

### Example

- feat/12-kakao-login
- fix/15-consumption-error
- chore/18-docker-setup

작업명은 영문 소문자와 하이픈(-)을 사용한다.

## 4. Commit Convention

### Format

`type: 작업 내용`

### Example

- feat: 카카오 로그인 구현
- fix: 소비 기록 조회 오류 수정
- docs: API 명세서 수정
- chore: MySQL 개발 환경 구성

커밋 메시지는 변경 내용을 명확하고 간결하게 작성한다.
하나의 커밋에는 가능한 한 하나의 작업 단위를 포함한다.

## 5. Pull Request Convention

- 공통 PR 템플릿을 사용한다.
- 작업 브랜치에서 develop으로 PR을 생성한다.
- 관련 Issue 번호를 명시한다.
- 작업 유형에 맞는 Label을 지정한다.
- 변경 사항 및 테스트 결과를 작성한다.

### Format

`[Type] 작업 내용`

### Example

- [Feat] 카카오 로그인 구현
- [Fix] 소비 기록 조회 오류 수정

## 6. Review & Merge

- 각 담당자는 변경 사항과 테스트 결과를 확인한 후 Merge한다.
- Code Review는 필수로 하지 않으며 필요한 경우 팀원에게 요청한다.
- 다른 파트에 영향을 주는 변경 사항은 관련 팀원과 사전에 공유한다.
- API 명세, 요청 및 응답 형식 등 연동 관련 변경 사항은 문서에도 반영한다.
- develop에 Merge한 후 완료된 Issue를 종료한다.
- 사용이 완료된 작업 브랜치는 삭제한다.
- main 브랜치는 배포 및 안정 버전 관리 목적으로 사용한다.

## 7. Security

- .env 파일, API Key, 비밀번호, 토큰 등의 민감한 정보를 커밋하지 않는다.
- 민감한 정보가 포함된 로그 및 테스트 데이터를 공유하지 않는다.
