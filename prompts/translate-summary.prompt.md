---
mode: agent
description: 기존 한국어 회의록의 Executive Summary 섹션을 영문으로 (재)작성한다.
---

# Translate / Regenerate Executive Summary

선택된 한국어 회의록(.md)의 `## 🌐 Executive Summary (English)` 섹션만 다시 작성하세요.

## 입력
- `#file:` 으로 지정된 회의록(.md)

## 작업
1. 본문(개요/결정사항/액션 아이템/미결사항)을 읽습니다.
2. Executive Summary 섹션을 다음 구조로 채웁니다:
   - 첫 2–4 문장: 회의 목적과 가장 중요한 결과를 영어로 요약
   - **Key Decisions:** 본문의 결정사항 표를 영어로 옮긴 bullet list
   - **Action Items:** `[Owner] Task — Due YYYY-MM-DD` 형식
   - **Open Issues:** 본문 미결사항을 영어 bullet으로

## 출력 규칙
- Executive Summary 섹션의 내용만 출력하세요 (본문 한국어 부분은 건드리지 않음).
- 한국어 이름은 그대로 두되, 영문 표기가 본문에 존재하면 그것을 우선합니다.
- 원문에 없는 정보를 추가하지 마세요.

원본 파일을 직접 수정해도 좋습니다. 그 경우 어느 줄이 바뀌었는지 사용자에게 보고하세요.
