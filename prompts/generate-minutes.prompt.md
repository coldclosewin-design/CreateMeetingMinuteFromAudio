---
mode: agent
description: Teams transcript에서 표준 양식의 회의록을 생성한다.
---

# Generate Meeting Minutes

선택된 transcript 파일을 입력으로 받아 표준 양식의 회의록을 작성하세요.

## 입력
- `#file:` 으로 지정된 Teams transcript (.vtt 또는 .docx)
- 입력이 없으면 사용자에게 어느 transcript를 처리할지 물어보세요.

## 작업
1. transcript 전체를 읽고 회의 흐름을 파악합니다.
2. `templates/meeting-minutes.template.md`의 모든 섹션을 채웁니다.
3. `examples/sample-minutes.md`의 톤과 디테일 수준을 따릅니다.
4. `.github/copilot-instructions.md`의 환각 방지 규칙을 엄격히 따릅니다.
5. 결과물을 `minutes/YYYY-MM-DD_{회의명}.md` 경로에 저장합니다. 회의 일시는 transcript에서 추출하고, 없으면 사용자에게 확인합니다.

## 출력
- raw 마크다운 (코드블록으로 감싸지 말 것)
- 본문 한국어 + Executive Summary 영어
- 비어있는 섹션은 `해당 없음` 또는 `미확인`으로 채움

## 완료 후
저장 경로를 사용자에게 알리고, 검토가 필요한 부분(미확인 항목, TBD 마감일 등)이 있다면 따로 안내하세요.
