## Github Flow

- **main 브랜치**: 항상 배포 가능한 상태를 유지합니다.
- **develop 브랜치**: 다음 배포를 위해 개발 중인 코드가 병합되는 곳입니다.
- **feature 브랜치**: 기능을 개발할 때 사용되며, develop에서 분기합니다.

> ### 작업 가이드
 1. #### develop 브랜치는 항상 최신으로 유지

- 깃허브에서 포크한 레포지토리(origin)의 develop 브랜치를 선택한다.
- 기존 레포지토리(upstream)와 싱크를 맞춘다. (Sync fork - Update branch 클릭)

 2. #### 새로운 기능이나 버그 수정을 위해 feature 브랜치를 분기
```
# develop 브랜치로 이동
git checkout develop

# 최신 상태로 업데이트
git pull origin develop

# feature 브랜치 생성
git checkout -b feature/component
```

 3. #### feature 브랜치에서 작업
feature 브랜치에서 필요한 작업(코딩, 수정 등)을 수행합니다.
```
# 작업 파일 추가
git add .

# 작업 내용 커밋
git commit -m "commit message"
```

 4. #### feature 브랜치를 원격 저장소에 푸시
작업이 완료되면 feature 브랜치를 원격 저장소에 푸시합니다.
```
# 원격 저장소에 feature 브랜치 푸시
git push origin feature/component
```

 5. #### PR 생성
GitHub 웹사이트에서 원격 저장소에 푸시한 feature 브랜치를 기준으로 main 브랜치에 병합하기 위한 PR을 생성합니다.

  > 1. GitHub 저장소 페이지로 이동합니다.
  > 2. "Compare & pull request" 버튼을 클릭합니다.
  > 3. PR 제목과 설명을 작성하고, 리뷰어를 지정합니다.
  > 4. PR을 생성합니다.

6. #### 코드 리뷰 및 피드백
팀원들이 PR을 검토하고 피드백을 제공합니다. 필요한 경우 수정 사항을 feature 브랜치에 추가하고 다시 푸시합니다.
```
# 코드 리뷰에 따른 수정 작업
git add .

# 작업 내용 커밋
git commit -m "commit message"

# 원격 저장소에 feature 브랜치 푸시
git push origin feature/component
```

7. #### PR 승인 및 병합
PR이 승인되면 feature 브랜치를 develop 브랜치에 병합합니다. GitHub 웹사이트에서 "Merge pull request" 버튼을 클릭하고, "Confirm merge"를 눌러 병합합니다.

8. #### 로컬 develop 브랜치 업데이트
병합이 완료되면 로컬 develop 브랜치를 최신 상태로 업데이트합니다.
```
# develop 브랜치로 이동
git checkout develop

# 최신 상태로 업데이트
git pull origin develop
```

9. #### (선택 사항)feature 브랜치 삭제

병합이 완료되고 작업이 끝난 feature 브랜치는 더 이상 필요하지 않다면 삭제할 수 있습니다.
```
# 로컬 feature 브랜치 삭제
git branch -d feature/component

# 원격 feature 브랜치 삭제
git push origin -d feature/component
```