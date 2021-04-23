## Git Flow
### local
 - `git checkout -b feature` - feature 브랜치에서 개발
 - `git add`, `git commit` - feature 브랜치에서 add & commit ([링크 참조하여 커밋 메시지 작성](https://blog.ull.im/engineering/2019/03/10/logs-on-git.html))
 - `git checkout dev` - commit 후 dev로 이동
 - `git merge feature` - dev에서 feature merge
 - `git push origin dev` - dev에 업로드

### code review
 - `Pull Request` - origin dev에서 codestates dev로 PR
 - `merge` - codestates에서 merge
 - `git pull upstream dev` - 코드 최신화


## PR 및 Commit 형식

- 기능 추가 : [그룹] / #이슈번호 / feature: 설명
  *ex) `[client] / #88 / feature: client component init`*
- 버그 수정 : [그룹] / #이슈번호 / bugfix: 설명
  *ex) `[server] / #88 / bugfix: server skeleton init`*
- 기타 수정 : [그룹] / edit: 설명
  *ex) `[client] edit: applicant list`*
- Commit Message
  - [참고 링크](https://blog.ull.im/engineering/2019/03/10/logs-on-git.html)
  - 제목과 본문을 한 줄 띄워 분리하기
  - 제목은 영문 기준 50자 이내로
  - 제목 첫글자를 대문자로
  - 제목 끝에 . 금지
  - 제목은 명령조로
  - 본문은 영문 기준 72자마다 줄 바꾸기
  - 본문은 어떻게보다 무엇을, 왜에 맞춰 작성하기

## Issue 형식
- [그룹] 타입 / [컴포넌트] / 내용  
  _ex) `[client] feature / MainPage /  작업환경 구성`_  
  _ex) `[server] bugfix / API 호출 오류 수정`_
<details>
<summary>Issue Card 예시</summary>

```
---
name: Task card
about: Task card
title: ''
labels: ''
assignees: ''

---

### ISSUE
- Group:  `client`, `server`, `sr`
- Type: `bug`, `feature`, `delete`
- Detail: fix actions from client redux

### TODO
1. [ ] Job1
2. [ ] Job2
3. [ ] Job3

### Estimated time
> Pick one
### `0.5h`
### `1h`
### `1.5h`
### `2h`
### `2.5h`
### `3h`

### Labels
- Estimated time: `E: 1h`
- Group : `client`, `server`
- Sprint: `Sprint__NUMBER__`
- Urgency: `High`, `Middle`, `Low`
```
</details>

## Branch 이름 형식
- Front : 타입/#이슈번호/내용  
  _ex) `feature/#88/login`_
- Back : 타입/#이슈번호/내용   
  _ex) `bugfix/#88/fix-API-bug`_


## 변수 이름 규칙 - 카멜 케이스

- 단어의 첫 글자는 소문자로, 이후 연결된 단어들의 첫 글자는 대문자로 표기
- *ex) **c**amel**C**ase*

## 파일 & 생성자 이름 - 파스칼 케이스

- 전체 이름의 첫 문자를 포함한 각 단어의 첫 문자를 대문자로 표시
- *ex) **P**ascal**C**ase*

## Node & NPM 버전

- Node : v14.16.0(LTS)
- NPM : v7.6.3

## Lint

- ESLint & Prettier, Airbnb Style
- [참고링크 1](https://velog.io/@_jouz_ryul/ESLint-Prettier-Airbnb-Style-Guide로-설정하기)
- [참고링크 2](https://velog.io/@cookncoding/ESLint-Prettier-Airbnb-Style-Guide로-프로젝트-세팅하기)

## Work Time

- 50분 열코딩
- 10분 휴식
- Take a walk every day(건강 관리)