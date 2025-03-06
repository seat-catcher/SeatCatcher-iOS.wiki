# 브랜치 전략
### Git flow 차용
`master`, `release`, `hotfix`, `develop`, `feature` 브랜치를 운용합니다.
<p align="left">
    <img src="https://github.com/user-attachments/assets/7b3bd114-ff2e-4bfe-b8db-112a808d83b4" width="600">
</p>

### develop / feature
기능 개발 시 `develop` -> `feature/#[이슈 번호]`로 분기하여, 개발 완료 후 `develop`으로 **rebase and merge**합니다.

개별 이슈 단위가 작고 커밋이 많은 경우에는 **squash and merge**합니다.
### release / master
배포 버전에 포함될 기능 개발이 완료되면, `develop` -> `release/#[이슈 번호]/[버전 번호]`로 분기합니다.

QA 진행 후, `develop`으로 **squash and merge** 및 `master`로 **merge**한 뒤, `master`를 배포하고 태그를 작성합니다.
### hotfix
배포 버전에서 버그 발견 시, `master` -> `hotfix/#[이슈 번호]/[버전 번호]`로 분기합니다.

버그 픽스 후, `develop`으로 **squash and merge** 및 `master`로 **merge**한 뒤, `master`를 배포하고 태그를 작성합니다.
# 이슈 제목
```
[label] 이슈 제목
ex> [feat] 온보딩 UI 구현 
```
# PR 제목
```
[#이슈 번호] PR 제목
ex> [#6] 온보딩 UI 구현
```
# 커밋 메시지
```
[#이슈 번호] 커밋 메시지
ex> [#6] 온보딩 UI 구현
```