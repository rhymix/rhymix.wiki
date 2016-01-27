# github를 통한 개발 참여
RhymiX 오픈소스 프로젝트에 코드를 기여하기 위한 방법과 몇가지 규칙을 안내합니다.



## 저장소 fork
### GUI를 이용한 방법

1. 저장소 오른쪽 상단의 [Fork] 버튼을 눌러 깃허브 상에 마련된 여러분의 저장소에 복제할 수 있습니다.
2. 복제한 저장소의 코드를 로컬(PC 등)에 복제(clone)합니다. ([Windows 용 Github Desktop은 여기를 눌러서 다운 받으실 수 있습니다.](https://desktop.github.com/))
3. Rhymix 원본 저장소를 remote에 추가합니다.

### CUI를 이용한 방법

```
git clone YOUR-REPOSITORY
git remote add upstream git://github.com/rhymix/rhymix.git
git checkout --branch develop --track upstream/develop
```

## Pull Request
- pull request를 보낼 때는 목적에 맞는 브랜치를 별도 생성해서 사용합니다.
  - 브랜치 이름의 예: `improvement/rhymix-to-great`

```
git branch NEW-FEATURE upstream/develop
```

## 참고사항
- 풀 리퀘스트(Pull request; PR)는 `develop` 브랜치로만 보내주세요.
- PR을 위한 별도의 브랜치를 생성해서 사용해주세요.
- merge commit이 포함되지 않도록 rebase를 이용 `git rebase upstream/develop`
- 새로운 브랜치로 기존 커밋을 골라 가져올 수 있습니다. `git cherry-pick COMMIT-HASH`
- 절대 수정이 필요한 부분 외 coding convention을 변경하지 말아주세요.
- 그 외 자세한 내용은 [안내문](https://github.com/rhymix/rhymix/blob/master/CONTRIBUTING.md)을 참고해주세요.