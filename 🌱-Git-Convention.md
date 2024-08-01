### ✅ Commit Message
**Jira 티켓번호 [라벨]  #이슈번호 - 변경 내용**
```
FIX : 버그, 오류 해결
	예) [FIX] #10 - callback error
			- 어느 부분이 문제 
			- 어떻게 해결
ADD : Feat 이외의 부수적인 코드 추가
	예) [ADD] #11 - userService.js
FEAT : 새로운 기능 구현
	예) [FEAT] #11 - google login
UPDATE : 기능 수정
DEL : 쓸모없는 코드 삭제
	예) [DEL] #12 - unnecessary import package
DOCS : README나 WIKI 등의 문서 개정
	예) [DOCS] update readme
REFACTOR : 내부 로직은 변경 하지 않고 기존의 코드를 개선하는 리팩토링 시
	예) [REFACTOR] #15 - MVP architecture to MVVM
CHORE : 그 이외의 잡일/ 버전 코드 수정, 패키지 구조 변경, 파일 이동, 가독성이나 변수명, reformat 등
	예) [CHORE] #20 - delete unnecessary import package
TEST : 테스트 코드 추가
SECURITY : 보안적인 기능 추가
```

### ✅ Branch
- 기능 또는 Domain별로 issue 생성해서 관리
    - commit 메시지에 `#issue 번호` 포함할 것
- 기능 또는 Domain별로 branch 생성
    - branch 명에 `#issue 번호` 포함할 것
    - branch 명 앞에 `Jira 티켓번호` 붙이기
    - `Jira 티켓번호`/branch명/`#issue 번호`/설명
- 각 기능, Domain별로 branch에서 작업하고 `develop` 브랜치로 merge
    - `develop`에서 문제 없을 때 `main`으로 Pull requests 하기

### ✅ issue Template
- 기능 요청 issue
```
## 어떤 기능인가요?

> 추가하려는 기능에 대해 간결하게 설명해주세요

## 작업 상세 내용

- [ ] TODO
- [ ] TODO
- [ ] TODO

## 참고할만한 자료(선택)
```

- 버그 리포트 issue
```
## 어떤 버그인가요?

> 어떤 버그인지 간결하게 설명해주세요

## 어떤 상황에서 발생한 버그인가요?

> (가능하면) Given-When-Then 형식으로 서술해주세요

## 예상 결과

> 예상했던 정상적인 결과가 어떤 것이었는지 설명해주세요

## 참고할만한 자료(선택)
```

### ✅ Pull Request Template
```
## 구현내용
### 1. 이걸했습니다
설명
### 2. 이걸했습니다
설명

## 고민사항
### 1. 이게 고민입니다
설명
### 2. 이거도 고민입니다
설명

## 기타
말할거 있으면 추가
```