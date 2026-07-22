# git-branch-flow

로컬 브랜치를 원격과 비교해 **push / 동기화 / 정리**를 인터랙티브하게 처리하는 CLI입니다.

`git branch -a`로는 안 보이는 것들을 보여줍니다 — 어디서 갈라졌는지, rebase로 SHA만 바뀐 건지 진짜 새 작업인지, 지워도 되는 브랜치인지.

```
== 전체 로컬 브랜치 ==
  chore/api-skill              ✅ 동기화됨
  chore/storybook-packages     🔀 ahead 1, behind 62 (upstream 미설정)  → 삭제 후보
* feat/deposit-modal           ✅ 동기화됨
  main                         ⬇️  behind 5
```

## 설치

```bash
npx git-branch-flow          # 설치 없이 바로 실행
npm i -g git-branch-flow     # 상시 사용
```

`git-branch-flow` 또는 git 서브커맨드로 `git branch-flow` 둘 다 동작합니다.

**요구 환경:** bash 3.2+, git, [fzf](https://github.com/junegunn/fzf) (`brew install fzf`). macOS / Linux 전용입니다.

## 무엇을 해주나

**1. 상태 판정이 정확합니다.** upstream이 설정돼 있지 않아도 동명 원격 브랜치가 있으면 그것과 직접 비교합니다. `git status`가 "한 번도 push 안 됨"이라고 말하는 브랜치가 사실은 62커밋 뒤처져 있는 상황을 잡아냅니다.

**2. 분기 양상을 그려줍니다.**

```
━━ 분기 양상 ━━
  ●  origin/develop (트렁크 최신)
  ⋮  104개
  │  ●  5bb05105d  origin/chore/storybook  ⬇ 1개  2026-07-16
  ├──┘
  ●  15b943a70  원격 분기점  2026-07-15
  ⋮  61개
  │  ●  aa0cb083f  chore/storybook  ⬆ 1개  2026-07-13
  ├──┘
  ●  aca389303  로컬 분기점  2026-07-10
```

같은 develop에서 갈라졌지만 분기 시점이 다르다는 것, 원격이 더 최신이라는 것이 한눈에 보입니다.

**3. rebase / squash 머지를 인식합니다.** GitHub의 "Squash and merge"나 "Rebase and merge"는 새 커밋을 만들어 SHA가 바뀝니다. 그래서 `git branch -d`는 "not fully merged"라며 거부하고, 조상 그래프 기반 도구들은 전부 "머지 안 됨"이라고 말합니다.

이 도구는 patch-id를 비교해 **내용이 같은지**를 봅니다:

```
── 로컬 커밋 (origin/develop 이후) ──
   ≡ 동일   1044a96f2  feat: 세금 목록 테이블에 확정액 컬럼 추가
   + 고유   ced37b482  feat: 레거시 Icon 대체용 컴포넌트 추가
   ≡ 동일   2cf1e0d43  test(tooltip): Tooltip 스토리 추가
```

"머지는 됐는데 딱 하나가 안 딸려갔다"를 바로 알 수 있습니다.

**4. 상태에 맞는 액션만 제안합니다.**

| 상태 | 제안 |
|---|---|
| ahead | Push / Force push |
| behind | Fast-forward |
| diverged | Force push / Reset to remote |
| upstream 미설정 | Set upstream |
| 머지 완료 · 원격 삭제됨 | Delete (로컬만) |

## 안전 장치

- **확인 없이는 아무것도 실행하지 않습니다.** 모든 선택을 마친 뒤 실행 계획을 요약해서 보여주고, `y`를 입력해야 진행합니다.
- **Force push는 항상 `--force-with-lease --force-if-includes`.** 이 도구는 시작할 때 항상 `fetch`를 하는데, 그러면 `--force-with-lease`만으로는 방어가 무력화됩니다(remote-tracking ref가 이미 갱신되므로). `--force-if-includes`가 "원격의 현재 tip을 실제로 통합했는가"를 추가로 요구해서, 남이 올린 커밋을 모르고 덮어쓰는 사고를 막습니다.
- **원격 브랜치는 삭제하지 않습니다.** 삭제는 로컬 브랜치만 대상입니다.
- **현재 브랜치 reset은 워킹트리가 깨끗할 때만.** 커밋되지 않은 변경이 있으면 실행하지 않고 건너뜁니다.
- 체크아웃되지 않은 브랜치의 동기화는 `git branch -f`를 써서 워킹트리를 전혀 건드리지 않습니다.

## 조작

순차 모드로 후보를 하나씩 훑는 것이 기본이고, 액션 메뉴의 `← 뒤로`를 고르면 목록에서 원하는 브랜치만 직접 골라 처리할 수 있습니다. 목록에는 지금까지 고른 액션이 함께 표시됩니다.

- `ESC` (순차 모드) — Skip
- `ESC` (목록 모드) — 기존 선택을 유지한 채 돌아가기

## 설정

기본값은 `origin/develop` → `origin/main` → `origin/master` 중 존재하는 첫 번째를 트렁크로 씁니다.

| 환경 변수 | 기본값 | 설명 |
|---|---|---|
| `GBF_REMOTE` | `origin` | 원격 이름 |
| `GBF_BASE` | 자동 감지 | 트렁크 ref |
| `GBF_MAINLINES` | `origin/develop origin/main origin/master` | 머지 판정 기준 (공백 구분) |
| `GBF_PROTECTED` | `develop main master` | 삭제 금지 브랜치 (공백 구분) |

```bash
GBF_BASE=origin/main git-branch-flow
```

## 개인정보

이 도구는 **어떤 데이터도 수집하거나 외부로 전송하지 않습니다.** 네트워크 접근은 `git fetch`와 `git push` 뿐이며, 전부 사용자의 원격 저장소를 향합니다.

## License

MIT
