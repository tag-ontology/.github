<p align="center">
  <a href="https://tag-ontology.github.io/?lang=ko">
    <img src="https://tag-ontology.github.io/assets/banner.png" alt="Tag Ontology — 사람과 AI가 같은 색인으로, 답 조각이 아니라 읽을 책을 찾습니다." width="100%">
  </a>
</p>

<p align="center">
  <a href="https://github.com/tag-ontology/.github/blob/main/profile/README.md">English</a> | <strong>한국어</strong>
</p>

<p align="center">
  <a href="https://tag-ontology.github.io/?lang=ko">공식 사이트</a> ·
  <a href="https://tag-ontology.github.io/docs/?lang=ko">통합 문서</a> ·
  <a href="https://tag-ontology.github.io/docs/philosophy/?lang=ko">철학</a> ·
  <a href="https://tag-ontology.github.io/stats/?lang=ko">배포 통계</a>
</p>

# Tag Ontology

> **사람과 AI가 같은 색인으로, 답 조각이 아니라 읽을 책을 찾습니다.**
>
> 문서 본문을 청크로 잘라 임베딩하는 대신 개념 태그·별칭·설명·계층이라는 **지도**만 일반 JSON 사전에 색인합니다. 사람과 AI 에이전트가 같은 지도를 따라 원문을 그대로 탐색합니다.

---

## 생태계 저장소

생태계의 모든 도구는 하나의 일반 JSON 사전(Obsidian 볼트의 `tow/tag-dictionary.json`, 코드 저장소의 `.tow/tag-dictionary.json`)을 읽고 동일한 결정론적 `tag-ontology` 코어를 공유합니다.

| 저장소 | 역할 | 배포처 |
| --- | --- | --- |
| [`obsidian-tag-ontology`](https://github.com/tag-ontology/obsidian-tag-ontology) | Obsidian 플러그인 (데스크톱·모바일) — 시각적 태그 사전 사이드바 및 6가지 인터랙티브 그래프 뷰 | [Obsidian 커뮤니티 플러그인](https://community.obsidian.md/plugins/tag-ontology) |
| [`vscode-tag-ontology`](https://github.com/tag-ontology/vscode-tag-ontology) | VS Code / Cursor 확장 — 프로젝트 문서 및 연결된 Obsidian 볼트 탐색 | [Open VSX](https://open-vsx.org/extension/namhyeonko/tag-ontology) · [VS Marketplace](https://marketplace.visualstudio.com/items?itemName=namhyeonko.tag-ontology) |
| [`tag-ontology`](https://github.com/tag-ontology/tag-ontology) | 공유 코어 라이브러리, 결정론적 CLI (`tag-ontology`), 브라우저 그래프 엔진 (`@tag-ontology/ui`) | [npm `tag-ontology`](https://www.npmjs.com/package/tag-ontology) · [`@tag-ontology/ui`](https://www.npmjs.com/package/@tag-ontology/ui) |
| [`tag-ontology-wiki`](https://github.com/tag-ontology/tag-ontology-wiki) | **TOW** — Claude Code · Codex · Google Antigravity에서 노트의 태그와 frontmatter를 관리하는 스킬과 `tow` 명령 | [설치 가이드](https://tag-ontology.github.io/docs/tow/installation/?lang=ko) |
| [`tag-ontology.github.io`](https://github.com/tag-ontology/tag-ontology.github.io) | 공식 생태계 웹사이트, 통합 문서 허브, 배포 추세 대시보드 | [tag-ontology.github.io](https://tag-ontology.github.io/?lang=ko) |

---

## 철학

### 1. 문제: RAG는 조각을 꺼내지만 구조를 잃습니다

기존 RAG는 문서를 청크로 잘라 문단마다 임베딩하고 질문과 비슷한 조각을 한 번에 꺼냅니다. 하지만 청크로 자르는 순간 *이 문서가 무엇에 관한 것인지*라는 문서 단위의 요지와 개념 간 관계가 사라집니다. Contextual Retrieval, Parent/Child 청크, 커뮤니티 요약, 엔티티 그래프 같은 후속 기법 대부분은 잃어버린 구조를 되살리려는 패치입니다.

Agentic RAG는 반복 탐색과 원문 열기라는 올바른 방향으로 움직이지만, 여전히 임베딩 유사도 검색이나 단어를 추측해야 하는 `grep`에 의존합니다.

### 2. 원리: 교과서의 찾아보기와 목차처럼

사람은 교과서에서 내용을 찾을 때 본문 전체를 외우지 않습니다. 목차로 구조를 살피고, 책 뒤의 **찾아보기(색인)**에서 개념을 찾아 해당 쪽을 펼칩니다. 색인만 잘 되어 있으면 대부분 바로 찾고, 아주 지엽적인 내용만 본문을 훑습니다.

| 교과서 | Tag Ontology | 역할 |
| --- | --- | --- |
| 뒤쪽 찾아보기(색인) | **개념 태그 + 태그 사전** | 개념과 문서를 연결하며, `broader` · `related` 링크가 *"참고"* 역할을 합니다. |
| 목차 | **설명과 헤딩** | 본문 전체를 열기 전에 관련성을 먼저 판단합니다. |
| 본문 페이지 | **원본 Markdown과 코드** | 청크로 자르거나 덮어쓰지 않고 원문 그대로 읽습니다. |
| 본문 훑기 | **본문 검색 (`rg`, Obsidian 검색)** | 색인에 없는 지엽적 세부 내용을 찾는 상시 폴백입니다. |

지도만 색인하면 볼트나 저장소가 커져도 색인은 작고 결정론적이며, 사람이 직접 읽고 고칠 수 있는 텍스트로 남습니다.

### 3. 사람과 AI 에이전트가 공유하는 하나의 지도

세컨드 브레인과 RAG의 차이는 **누가 색인을 만들고 읽느냐**뿐입니다. 태그 사전이 SKOS 스타일 관계(`broader`, `related`, `aliases`, `facet`)를 담은 일반 JSON 파일이기 때문에 사람과 AI 에이전트가 완전히 같은 지도를 공유합니다.

- **사람**은 [Obsidian](https://github.com/tag-ontology/obsidian-tag-ontology)과 [VS Code](https://github.com/tag-ontology/vscode-tag-ontology)에서 개념 계층을 시각적으로 탐색하고 편집합니다.
- **AI 에이전트**는 [TOW (`tag-ontology-wiki`)](https://github.com/tag-ontology/tag-ontology-wiki)를 통해 태그 카탈로그를 읽고, 하위 포함과 `AND`/`OR`/`NOT` 결정론적 질의를 실행한 뒤 후보 메타데이터를 확인하고 필요한 원문만 통째로 엽니다.

### 4. 다섯 가지 설계 원칙

1. **원문은 건드리지 않습니다.** 색인은 메타데이터와 사전 JSON에만 남습니다. 프로젝트 원문을 건드리고 싶지 않다면 `.tow/` 오버레이로 같은 일을 합니다.
2. **집합 연산은 결정론적 엔진이 합니다.** 모델은 개념을 고르고 제안할 뿐, 하위 포함과 불리언 질의 결과는 코드가 정확히 결정합니다.
3. **어휘의 주인은 사람입니다.** AI가 태그와 사전 수정을 제안하고, 사람은 시각적 그래프 도구를 통해 검토하고 승인합니다.
4. **같은 질의는 어디서나 같은 결과를 냅니다.** Obsidian, VS Code, CLI, TOW가 모두 하나의 [`tag-ontology`](https://github.com/tag-ontology/tag-ontology) 코어를 써서 결과가 달라지지 않습니다.
5. **본문 검색 폴백과 공존합니다.** 개념 지도가 1차 탐색 경로가 되고, 지엽적인 사실은 기존 본문 검색(`rg`, BM25, 기본 검색)으로 언제든 찾을 수 있습니다.

---

Maintained by [@NamhyeonKo](https://github.com/NamhyeonKo) · Licensed under [Apache-2.0](https://github.com/tag-ontology/.github/blob/main/LICENSE).
