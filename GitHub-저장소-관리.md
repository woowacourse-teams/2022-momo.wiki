### **Git Repo 사용 전략**

- Git projects 탭을 이용해서 일정과 이슈 관리
- 위키 페이지 적극 활용하기
- 팀만의 [기술 블로그](https://2022-momo.github.io/) 운영하기

### **Git commit 컨벤션**

- 커밋 메시지가 한 줄로 설명되지 않으면, body에 적절한 설명을 추가한다.
    
    `feat: 기능 구현`
    

### **Git branch 전략**

- 기본적으로 Git Flow전략을 사용한다.
- branch명은 아래의 컨벤션을 맞춘다.
    
    `master`
    `develop-fe`
    `develop-be`
    `release-*`
    `hotfix-*`
    `feature-{issue번호}`
    

### **Issue 컨벤션**

- 이슈 제목 앞에 `[FE]`, `[BE]`, `[ALL]`을 붙이기
- 라벨 종류
    - `🕹 feature`, `🐞 bug`, `🍋 front-end`, `🕋 back-end`, `🛠 refactor`, `🎁 optional`, `⚙️ infra`, `🍑 UI`, `⛑ test`, `🐶 docs`, `🌈 release`
- 이슈 내용 템플릿
- feature, refactor, infra..
    
```
## 기능 상세

## 추가 설명 (Optional)

  - [ ] 기능
```
    
- **bug**
    
```
## 버그가 발생한 기능

## 버그 상황 재현

## 추가 설명
```
    

### **Project (칸반보드)**

- Todo, In progress, Done 로 나누어 태스크들을 관리