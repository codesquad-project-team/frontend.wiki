## TL;DR

- master, develop을 기본으로 사용하고, 기능 단위 개발 시 feature 브랜치를 만들어 개발합니다.
- feature에서 develop으로 merge는 깃헙으로 squash merge를 합니다.
- develop에서 master로 merge는 git cli로 그냥 merge 합니다.

## WHY?

- feature를 develop으로 merge할 때는 develop상의 커밋 1개가 유의미한 기능단위를 갖게하기 위해 + log를 깔끔하게 관리하기 위해 squash merge를 합니다.
- develop을 master로 merge할 때는 ***달라진 부분만 자동으로 합치기 위해*** 그냥 merge합니다.
  - 그냥 merge를 하면 master의 커밋이 develop의 커밋과 같은 상태를 갖고, develop의 커밋을 부모커밋으로 참조합니다.
  - <img width="491" alt="1  부모커밋 참조" src="https://user-images.githubusercontent.com/42905468/68013161-8b7a7900-fccf-11e9-8f64-ec98dad740ad.png">
  - 3-way-merge는 **공통된 커밋을 찾고 그 이후에 달라진 부분을 비교하고 합쳐줍니다.**
  - 따라서 이후에 develop에 쌓인 커밋을 master로 merge하려하면, master와 develop의 공통 커밋은 이전 merge시점의 커밋이므로 이후의 커밋만 합쳐줍니다.
  - 이 때, master의 커밋은 이전 merge시점의 develop 커밋과 동일하므로(ca6cd47 = 57f32c4) 이후의 변경사항이 충돌없이 merge됩니다. 

## Why not squash merge?
  - github의 squash merge는 브랜치 전체 내용을 새로운 1개의 커밋으로 만들기 때문에 공통 커밋이 initial commmit이 되어 버립니다.
  - 따라서 추가로 수정한 내용만 합치기에는 적합하지 않습니다.
  - <img width="538" alt="2번째 배포 때 충돌이 난 상황" src="https://user-images.githubusercontent.com/42905468/68064477-5f0e3d80-fd5f-11e9-86e6-1ea144ed0f54.png">
  - 예시) 위 그림에서 master 브랜치가 첫 배포시의 squash 커밋입니다. 1번, 2번 피쳐를 포함하고 있습니다.
  - 이 상황에서 3, 4 피쳐를 develop에서 구현하고 github상에서 PR을 보내면 커밋을 squash해서 1개 커밋을 만듭니다. 그림에서 squashed 브랜치가 가리키고 있는 커밋입니다. 이 커밋은 1~4번 피쳐를 다 담고 있습니다.
  - 이때 git은 merge를 하기 위해서 3개의 커밋을 비교합니다. initial 커밋(4555c22), master 커밋, squashed커밋.
  - 충돌은 3개의 커밋이 모두 다른 부분에서 발생합니다.
  - 1, 2 번 피쳐는 master 커밋과 squashed커밋에 공통적으로 있기 때문에 해당 내용을 자동으로 반영합니다.
  - 문제는 3, 4번 피쳐에서 발생합니다.
  - 공통 커밋인 initial커밋과 비교했을 때, master커밋은 1, 2번 피쳐만 추가됐고, squashed커밋은 1~4번 피쳐가 추가된 셈입니다. 두 커밋 모두 기존과 비교할 때 1, 2가 추가된건 알겠는데, 3, 4번은 원래 있던걸 지운건지, 새로 추가한건지 알 수가 없습니다. 왜냐하면 git은 커밋의 생성 시간이나, 커밋 개수는 비교하지 않기 때문입니다. 오로지 파일 상태만 3-way로 비교합니다.
  - 따라서 develop을 master로 merge할 때는 squash commit을 하지 않습니다.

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

브랜치 전략이 충돌을 줄이기 위해서라고 생각했는데, 브랜치를 잘 쓰는 것보다 작업할 파일을 잘 구분하는게 충돌을 줄이는데에 더 중요한 것 같아요.  
브랜치 전략은 뭐 때문에 필요한걸까요.. 좀 더 고민해보아야겠어요.