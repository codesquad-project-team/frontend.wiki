# git 브랜치 전략

- develop에서 feature브랜치 따서 개발합니다.

- feature 구현 완료 시 develop에 PR 보내서 코드 리뷰 후 merge합니다.
- 배포 할 때는 develop에서 release-{배포버전} 브랜치를 땁니다.
- yml파일 수정 등등 필요한 작업 후 master로 --no-ff 옵션을 주어 merge 합니다.
  - (release에서) git checkout master
  - (master에서) git merge --no-ff release-0.1
  - --no-ff옵션은 첫 배포시에만 필요한 것 같아요. 이후에는 굳이 안해도 fast forward되지 않을 듯?
- master에 merge되어 트래비스를 거쳐 s3로 배포가 잘 되는지 확인합니다.
- 트래비스 빌드 중 문제가 발생한 경우 master를 원래대로 리셋합니다.
  - (master에서) git reset --hard HEAD^

- release브랜치에서 문제점을 수정하고 커밋합니다.
  - (master에서) git checkout release-0.1
  - (release에서) git commit -am 'update travis.yml'

* 수정 커밋이 2개 이상이라면 release 브랜치의 커밋을 rebase -i 을 통해 squash합니다.
  * (release에서) git rebase -i HEAD~{합칠 커밋 개수}
  * 커밋 메시지를 커밋 전체 내용을 포함할만한 내용으로 적어줍니다.
    (그냥 release 버전으로 해도 나쁘진 않을지도)
  * 커밋을 합치는 이유는 develop에 합칠 때 커밋로그를 깔끔하게 관리하기 위해서 &
    현업에서 커밋하나는 '버그 없이 동작 가능한 상태'를 의미한다고 하므로 버그있는 커밋은 합쳐줍니다.

* 합친 커밋을 다시 master에 merge합니다.

  * git checkout master
  * git merge --no-ff release-0.1

* 빌드 & 배포가 잘 되는지 확인합니다.

* 이상이 없다면 배포버전 tag를 달아줍니다.

  * git tag v0.1.0

* release브랜치를 develop에 merge합니다.

  * git checkout develop
  * git merge release-0.1
  * fast-forward관계이므로 그래프가 깔끔하게 정리됩니다.

* 대략 다음과 같은 모습이 목표입니다.
<img width="474" alt="reset과 squash, merge를 활용한 브랜치 전략" src="https://user-images.githubusercontent.com/42905468/67774148-31e03780-faa0-11e9-88d5-760705089da8.png">