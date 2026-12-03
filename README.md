# second-brain-toolkit (팀 마켓플레이스)

세컨드 브레인 위키 운영 + AI-readiness 레포 감사 도구를 담은 Claude Code 플러그인 마켓플레이스.

## 설치 (팀원용)

```
/plugin marketplace add hepsibar/second-brain-toolkit
/plugin install second-brain-toolkit@second-brain-toolkit
```

- `hepsibar`는 이 저장소의 GitHub 소유자다. 조직 저장소로 옮기면 `<org>/second-brain-toolkit`으로 바꾼다.
- 저장소가 **공개**이므로 누구나 마켓플레이스 추가·설치가 가능하다(별도 접근 권한 불필요).
- 설치 후 Claude Code를 재시작하면 커맨드가 활성화된다.

## 제공 커맨드

- `/ai-readiness-cartography` — 레포 AI-readiness 감사 + HTML 대시보드
- `/wiki-ingest` — 새 원문을 위키로 컴파일
- `/wiki-lint` — 위키 건강 점검
- `/wiki-query` — 위키 근거 질의응답

자세한 내용은 [`plugins/second-brain-toolkit/README.md`](plugins/second-brain-toolkit/README.md) 참고.

## 구조

```
.claude-plugin/marketplace.json     마켓플레이스 매니페스트
plugins/second-brain-toolkit/       플러그인 (plugin.json · commands/ · skills/)
```
