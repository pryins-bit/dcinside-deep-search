# dcinside-deep-search 작업 지침

## 푸시·머지 시 지침 갱신과 저장소 구조 확인

푸시하거나 PR을 머지하기 전에 변경 내역과 `AGENTS.md`를 대조한다. 진입점, 빌드·테스트 명령, 주요 구성 요소의 역할, 다음 작업자가 지켜야 할 절차가 달라졌으면 같은 변경에서 해당 설명을 갱신한다. GitHub에서 먼저 머지했다면 다음에 기본 브랜치를 동기화할 때 머지된 변경과 지침을 대조하고 빠진 부분을 후속 변경에 반영한다. 기존 설명이 여전히 정확하면 문서만을 위한 커밋은 생략한다.

저장소 전체 구조는 로컬 Repomix 출력의 `<directory_structure>`에서 확인한다. 처음 확인할 때와 파일 추가·이동·삭제 후에는 저장소 루트에서 현재 체크아웃 기준으로 다시 생성한다(Node.js 22 이상).

```sh
npx --yes repomix@1.19.0 --style xml --no-files --no-file-summary --output "$(git rev-parse --git-path repomix-output.xml)"
```

`git rev-parse --git-path repomix-output.xml`이 출력하는 경로에서 결과를 연다. 트리에는 Repomix의 제외 규칙을 적용한 파일 경로가 들어간다. 구현 세부 사항은 원본 파일에서 확인한다.
