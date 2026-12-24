name: "기타 작업 (Task)"
description: "리팩토링, 문서, 테스트, 환경 설정 등 기타 작업을 등록합니다."
body:
  - type: dropdown
    id: work-type
    attributes:
      label: 작업 유형
      description: 유형을 선택하고 우측 Labels에도 동일한 라벨을 지정해 주세요. 제목은 [Refactor], [Docs] 등 유형에 맞게 작성해 주세요.
      options:
        - refactor
        - docs
        - test
        - chore
        - style
        - perf
        - ci
    validations:
      required: true
  - type: textarea
    id: summary
    attributes:
      label: 작업 설명
      description: 작업의 목적과 변경할 내용을 작성해 주세요.
    validations:
      required: true
  - type: textarea
    id: tasks
    attributes:
      label: 작업 목록
      description: 완료해야 할 작업을 체크리스트로 작성해 주세요.
      value: |
        - [ ] 
        - [ ] 
    validations:
      required: true
  - type: textarea
    id: references
    attributes:
      label: 참고 사항
      description: 관련 이슈, 문서 또는 협의 사항을 작성해 주세요.
    validations:
      required: false
