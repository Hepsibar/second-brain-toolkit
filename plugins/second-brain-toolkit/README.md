# second-brain-toolkit

세컨드 브레인 위키 운영과 AI-readiness 레포 감사를 한데 묶은 팀 플러그인.

## 포함된 커맨드

| 커맨드 | 하는 일 |
| --- | --- |
| `/ai-readiness-cartography` | 레포를 v2 루브릭(100점·7개 카테고리)으로 감사하고 단일 HTML 대시보드 + ROI 액션 리스트 생성 |
| `/wiki-ingest` | `raw/`의 새 원문을 읽어 요약·개념·엔티티·MOC 노트로 컴파일하고 `index.md`·`log.md` 갱신 |
| `/wiki-lint` | 위키 건강 점검(모순·오래된 내용·고아 노트·빠진 상호링크·빈 카테고리) |
| `/wiki-query` | `index.md`와 `wiki/` 노트를 근거로 `[[노트]]` 인용과 함께 질문에 답변 |

각 커맨드는 동명의 번들 스킬을 호출한다. 스킬 설명에 맞는 자연어 요청으로도 자동 트리거된다.

## 구성

```
skills/
  ai-readiness-cartography/   SKILL.md + scripts/score.py + assets/template.html + references/
  wiki-ingest/                SKILL.md
  wiki-lint/                  SKILL.md
  wiki-query/                 SKILL.md
commands/
  ai-readiness-cartography.md
  wiki-ingest.md
  wiki-lint.md
  wiki-query.md
```

## 비고

- `wiki-*` 커맨드는 세컨드 브레인 금고(`raw/`, `wiki/`, `index.md`, `log.md` 구조와 운영 규칙을 담은 `CLAUDE.md`)에서 쓰도록 설계됐다.
- `ai-readiness-cartography`는 Python(`scripts/score.py`)으로 커버리지·드리프트·god file을 자동 감지한다.
