#  🤼‍♀️ **협업 순서**

### 📌 **GitHub 협업 진행 순서**

1. **이슈 역할 정하기** (누가 어떤 기능을 개발할지 결정)
2. **이슈 생성** (GitHub Issues에서 작업할 내용 정리)
3. **브랜치 생성** (각자 기능별 브랜치 만들기)
4. **코드 작성 & 커밋** (작업 후 커밋 메시지에 이슈 번호 연결)
5. **원격 저장소에 푸시** (`git push origin 브랜치명`)
6. **PR 생성** (GitHub에서 Pull Request 생성 & 팀원 리뷰 요청)
7. **코드 리뷰 & 피드백 반영**
8. **PR 병합 (Merge)** (리뷰 완료 후 `main` 브랜치에 병합)
9. **로컬 & 원격 브랜치 삭제** (`git branch -d 브랜치명` & `git push origin --delete 브랜치명`)
10. **이슈 닫기** (PR이 병합되면 해당 이슈 닫기)


## 🧭 **개발 일정**
📅 3.14 <br />
-  컨벤션 작성 및 구현할 ui 정하기 <br />

📅 3.17 ~ 3/19 <br />
- 각종 Component 제작 <br />

📅 3.19 ~ 3/21 <br />
- best-page, my-page, shoppingbag-page, main-page 반응형 UI 구현 <br />
- Component 조립 <br />

📅 3.21 ~ 3.23<br />
- 1차 배포 테스트 <br />
- 버그 및 문서 수정 <br />

📅 3.24 <br />
- 2차 배포 테스트 <br />
- 문서 정리 <br />
- 발표 준비 <br />

📅 03.25 <br />
- 프로젝트 발표 <br />



#  🧷 **컨벤션**

## 📌 **Git Commit**


**커밋 메세지 + #이슈번호**

- init: 초기 설정
- feat: 기능 추가, 변경
- remove : 파일이나 코드 삭제
- fix: 버그, 오류 수정
- docs: [readme.md](http://readme.md/), json 파일 등 수정, 라이브러리 설치 (문서 관련, 코드 수정 없음)
- style: CSS 등 사용자 UI 디자인 변경 (제품 코드 수정 발생, 코드 형식, 정렬, 주석 등의 변경)
- refactor: 코드 리팩토링
- test: 테스트 코드 추가, 삭제, 변경 등 (코드 수정 없음, 테스트 코드에 관련된 모든 변경에 해당)
- ci: npm 모듈 설치 등
- chore: 패키지 매니저 설정할 경우, etc 등

ex ) 어떤 파일을 삭제했을 때 

remove : 로그인페이지 파일 삭제 #이슈번호

## 📌 **Git Branch**

**feat/구현한 페이지 명 or 기능/KJS KJH MSI YJH**

ex ) 사자가 로그인페이지를 만드는 브랜치 : feature/login/lion

## 📌 **파일명 규칙**



- 소문자 사용
- 단어 간 띄어쓰기 시 대시(-) 사용
- 예시 : header-component.css

## 📌 **이슈명**



자기가 만든 브런치/구현한 내용/이름 이니셜

ex) feat/login/로그인 컴포넌트 코드 수정/MSI