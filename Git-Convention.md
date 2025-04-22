<br />

# 브랜치 관리

- `main` 최종 배포되는 브랜치 (직접 커밋 X)
- `develop` 개발한 내용이 머지되는 브랜치 (직접 커밋 X)
- `story/#12` 스토리 단위의 브랜치 | `task/#13` 태스크 단위의 브랜치
- `feature/#12` 하위 이슈 브랜치
- feature / fix / hotfix / refactor / design / style / chore

<br/>

# 이슈

### 태그

`✨ feature` `🐛 bug` `📝 docs` `♻️ refactor` `🎨 design` `💄 style`

### 버그 제보 템플릿

- 제목: `[Bug/groomer] 버그 제목`
- 본문
   ```markdown
   ## 어떤 문제인가요?
   - 로그인 과정에서 토큰이 재발급되지 않습니다.
    
   ## 무엇을 해결해야 하나요?
   - [ ] 로그인 페이지 화면 구현
   - [ ] 로그인 api 연동
   ```
    

### 기능 추가 템플릿

- 제목
   - 스토리인 경우 `[Story/groomer] 기능 제목`
   - 태스크인 경우 `[Task/admin] 기능 제목`
   - 하위이슈인 경우 `[Feature/deangle] 기능 제목`
- 본문
    
    ```markdown
    ## 어떤 기능인가요?
    - 로그인 기능이 필요합니다.
    
    ## 무엇을 구현해야 하나요?
    - [ ] 로그인 페이지 화면 구현
    - [ ] 로그인 api 연동
    ```

<br />

# PR

### 태그

`✨ feature` `🐛 bug` `📝 docs` `♻️ refactor` `🎨 design` `🧹 style`

### 템플릿

- 제목 `[Refactor/groomer] 프로젝트 구조 변경 #12`  `[Story/groomer] 사용자는 로그인을 할 수 있다 #43`
    - key: Feature / Fix / Hotfix / Refactor / Design / Style / Chore | **Story** | **Task**
- 본문
    
    ```markdown
    ## 📝 관련 문서 레퍼런스
       ```
       - [Slack] : 
       - [Notion] : 
       ```
    
    <br/>
    
    ## 💻 주요 변경 사항은 무엇인가요?
       ```
       -
       ```
       
    <br/>
    
    ## 📚 추가된 라이브러리
       ```
       - [추가] : YES | NO
       ```
    
    <br/>
    
    ## 📱 결과 화면 (선택)
    
      
    <br/>
    
    ## 🙇 코드 리뷰 중점사항, 예상되는 문제점 (선택)
       ```
       -
       ```
    ```
    

<br />

# 커밋 메시지

- `key(변경된부분): title`
    - `key` feat / fix / hotfix / refactor / …
    - `변경된부분`
        - apps - daengle, groomer, admin, vet, storybook
        - packages - eslint-config, typescript-config, ui
        
        `feat(daengle): 로그인 기능 구현`
        
        `feat(groomer): 견적서 폼 구현`

<br /> 

# 머지 방식

- PR을 머지할 때 - Squash merge
- 원격 브랜치의 내용을 반영할 때 - Rebase

<br /> 