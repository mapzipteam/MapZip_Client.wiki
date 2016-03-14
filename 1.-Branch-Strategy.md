브랜치 관리 전략에 대해서 서술하도록 합니다.

##Master branch
기본적으로 생성되는 브랜치입니다. 하지만 수정 사항들이 가장 신중히 적용될 브랜치 입니다. 

- 절대 `master`브랜치에 직접 커밋하지 않습니다.
- 절대 `master`브랜치에 직접 push하지 않습니다. 
- Pull request를 통해서만 커밋들을 받습니다.

##Feature Branch
특정 기능을 구현하기 위한 브랜치 입니다.

- `master` 브랜치로부터 가져오며, `master` 브랜치로 병합됩니다.
- **절대 다른 브랜치와는 병합하지 않습니다.**
- 원격 저장소에 올려도 상관없습니다. 하지만 해당 브랜치가 `master`와 병합된 이후에는 삭제합니다.

###Branch Naming

브랜치 이름 짓는법에 대해 설명합니다.

####No fork

현재 메인 저장소 (https://github.com/GDG-SSU/deviewsched-android) 에서 작업하는 경우에 해당합니다.

한 저장소 안에서 여러 브랜치를 만들어가며 작업하는 경우, 브랜치 이름만으로는 이게 누구의 브랜치인지 알기가 어렵습니다.  `yourname/feature` 으로 구분짓습니다.

####Fork

현재 메인 저장소 (https://github.com/GDG-SSU/deviewsched-android) 에서 작업할 권한이 없어, fork를 떠서 작업하는 경우에 해당합니다.

이 프로젝트를 fork 한 이상 그 저장소는 자신의 것이 되므로 이름으로 구분할 필요가 없습니다. 적당한 feature 이름으로 브랜치를 만들어서 작업하고, pull request를 보내주세요.

####Versioning

pull-request가 거절되었을때, 또 다른 PR을 만들어야 하는경우가 생길 수 있습니다. 이때 똑같은 브랜치 이름으로 PR을 보내지 마시고 브랜치 이름 맨 뒤에 '-v숫자' 를 붙여서 지난번 PR과 다르다는점을 명시해 주세요. (예 : `name/feature-v2`, `name/feature-v3`)
