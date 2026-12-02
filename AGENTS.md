# dcinside-deep-search 작업 지침

## 푸시·머지 시 지침 갱신과 저장소 구조 확인

푸시하거나 PR을 머지하기 전에 변경 내역과 `AGENTS.md`를 대조한다. 진입점, 빌드·테스트 명령, 주요 구성 요소의 역할, 다음 작업자가 지켜야 할 절차가 달라졌으면 같은 변경에서 해당 설명을 갱신한다. GitHub에서 먼저 머지했다면 다음에 기본 브랜치를 동기화할 때 머지된 변경과 지침을 대조하고 빠진 부분을 후속 변경에 반영한다. 기존 설명이 여전히 정확하면 문서만을 위한 커밋은 생략한다.

전체 파일 구조는 [repomix-output.xml](repomix-output.xml)의 `<directory_structure>`에서 확인한다. 여기에는 Repomix의 제외 규칙을 적용한 경로가 들어 있다. 구현 세부 사항은 원본 파일에서 확인한다.

파일을 추가·이동·삭제하면 해당 변경만 들어 있는 작업 트리에서 아래 명령을 실행하고, 갱신한 XML을 같은 변경에 포함한다. 저장소 루트에서 실행하며 Node.js 22 이상이 필요하다.

```sh
npx --yes repomix@1.19.0 --style xml --parsable-style --no-files --no-file-summary --ignore repomix-output.xml --output repomix-output.xml
```
