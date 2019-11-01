## TL;DR

- feature에서 develop으로 merge는 깃헙으로 squash merge를 합니다.
- develop에서 master로 merge는 git cli로 그냥 merge 합니다.

## WHY?

- feature를 develop으로 merge할 때는 develop상의 커밋 1개가 유의미한 기능단위를 갖게하기 위해 + log를 깔끔하게 관리하기 위해 squash merge를 합니다.
- develop을 master로 merge할 때는 '달라진 부분'만 합치기 위해 그냥 merge합니다.
  - git의 merge는 3-way-merge입니다.
  - 3-way-merge는 **공통된 커밋을 찾고 그 이후에 달라진 부분을 비교하고 합쳐줍니다.**
  - 그냥 merge해서 생긴 master의 merge 커밋은 두 개의 부모커밋을 갖습니다.
  - master에 develop을 merge하면 master는 develop을 부모커밋으로 참조합니다.
  - <img width="491" alt="1  부모커밋 참조" src="https://user-images.githubusercontent.com/42905468/68013161-8b7a7900-fccf-11e9-8f64-ec98dad740ad.png">
  - 이후에 develop에 쌓인 커밋을 master로 merge하면, master와 develop의 공통 커밋은 이전 merge시점의 커밋이므로 이후의 커밋만 합쳐줍니다.
  - github의 squash merge는 브랜치 전체 내용을 새로운 1개의 커밋으로 만들기 때문에 공통 커밋이 initial commmit이 되어 버립니다.
  - 따라서 추가로 수정한 내용만 합치기에는 적합하지 않습니다.

## 과정

- develop에서 feature브랜치 따서 개발합니다.
- feature 구현 완료 시 develop에 PR 보내서 코드 리뷰 후 merge합니다.
- 배포 할 때는 develop에서 yml파일 수정 등등 필요한 작업 후 master로 --no-ff 옵션을 주어 merge 합니다.
  - (develop에서) git checkout master
  - (master에서) git merge --no-ff develop
  - --no-ff옵션은 첫 배포시에만 필요한 것 같아요. 이후에는 굳이 안해도 fast forward되지 않을 듯.
- master에 merge되어 트래비스를 거쳐 s3로 배포가 잘 되는지 확인합니다.
- 트래비스에서 빌드 중 문제가 발생한 경우 develop 브랜치에서 문제점을 수정하고 커밋합니다.
- 커밋 메시지의 제목에는 릴리즈 버전을 포함하고 메시지 본문에 작업 내용을 적습니다.
  - (master에서) git checkout develop
  - (develop에서) git commit -am 'v0.1.1 update travis.yml'

- 커밋은 원래 '버그없이 동작하는 상태'를 지향해야하지만 squash까지 하기에는 과한 것 같으니 과감하게 그냥 합니다.
- 수정한 커밋을 다시 master로 merge 합니다.
  - git checkout master
  - git merge develop

- 빌드 & 배포가 잘 되는지 확인합니다.

- 이상이 없다면 배포버전 tag를 달아줍니다.

  - (master에서) git tag v0.1.1

* 대략 다음과 같은 모습이 목표입니다.

<img width="358" alt="스크린샷 2019-10-31 오후 7 24 12" src="https://user-images.githubusercontent.com/42905468/67939025-08e0b380-fc14-11e9-99c6-b06d281bd4cc.png">

## Release 브랜치 안 쓰는 이유

- 테스트 서버가 없기 때문..
- 테스트 서버가 있다면 release브랜치를 테스트 서버와 연결하고 수정 커밋을 해가면서 테스트를 진행할테지만 우린 서버가 하나니까 :)
- 그렇다고 master 브랜치에서 수정 커밋해가면서 테스트 진행하기에는 커밋 그래프가 이상해지기 때문에 develop에서 커밋하고 master로 merge하는 형태를 유지합니다.

---

## 첫 배포 시에 커밋 충돌이 잦았던 이유

### develop에서 master로 merge할 때 squash merge를 통해 매번 새로운 커밋을 만들었기 때문이었어요.

1) develop에서 현재까지의 작업커밋을 합쳐서 새 커밋을 만들고 master로 merge했지요.(squash merge)
2) 배포 확인 후 문제 발생 시 develop에서 수정하여 fix커밋 후 또 **develop 브랜치의 작업내역을 squash merge** 했지요.
3) 이 때 2)에서 생성된 squash 커밋은 initial 커밋부터 fix커밋까지의 내역을 다 담고 있어요.
4) 그런데 master 브랜치에는 이미 initial 커밋부터 fix커밋 직전의 작업내역은 존재하지요.
5) 그래서 3)과 4)를 merge하려 했을 때 충돌이 발생했던 거였어요. 두 커밋이 같은 부분을 수정하고 있고, 히스토리가 같다는 사실을 깃은 모르니까.(공통 커밋이 initial 커밋이니까..)

### 해결방법

두가지 해결 방법이 있어요.

1) master로 merge할 때 squash merge 대신 그냥 merge를 한다.

  - develop이 master의 공통 커밋이라고 알려주는 방법이에요.
  - diff 비교를 git에게 맡길 수 있어요.
  - 그래프도 깔끔해요.
  - 위에 적어둔 과정이 이 방법이에요.

2) master에서 변경사항만 cherry-pick한다.

  - diff 비교를 개발자가 하는 방법이에요.
  - 어디까지 master에 배포했는지 개발자가 찾아서 그 이후 develop 커밋만 master로 가져와야해요.
  - 그래프는 훨씬 더 깔끔하긴 한데 merge 시점을 그래프 상으로 확인하기엔 어려워요.
  - tag를 활용해서 develop상에 merge 시점을 구분해둬야해요.
  - 귀찮을 것 같아요.

브랜치 전략이 충돌을 줄이기 위해서라고 생각했는데, 브랜치를 잘 쓰는 것보다 작업할 파일을 잘 구분하는게 충돌을 줄이는데에 더 중요한 것 같아요.  
브랜치 전략은 뭐 때문에 필요한걸까요.. 좀 더 고민해보아야겠어요.