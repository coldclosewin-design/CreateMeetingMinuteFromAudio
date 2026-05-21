# Meeting Minute Generator (GitHub Copilot Agent)

Teams 회의 transcript에서 표준 양식의 회의록을 생성하는 GitHub Copilot 자산 모음.

회의록 작성자마다 양식·디테일이 들쭉날쭉해지는 문제를 해결하기 위해, **Copilot Custom Instructions + 표준 템플릿 + 슬래시 프롬프트**를 repo에 두고 매번 동일한 결과물이 나오도록 강제한다.

---

## 🚀 사용 절차 (회사 PC)

### 1. Teams transcript 다운로드
1. 회의 종료 후 Teams 회의 채팅 또는 Stream에서 transcript 다운로드
2. `.vtt` 또는 `.docx` 형식 선택

### 2. 파일 배치
```
transcripts/2026-05-21_프로젝트킥오프.vtt
```
- 파일명 규칙: `YYYY-MM-DD_{회의명}.vtt`
- `transcripts/` 폴더는 `.gitignore`되어 있으므로 회의 데이터가 외부로 새지 않음

### 3. VS Code에서 Copilot Chat 실행
- 해당 transcript 파일을 VS Code에서 열기
- Copilot Chat 패널 오픈 (Ctrl+Alt+I)
- **Agent 모드**로 전환

### 4. 회의록 생성
다음 중 하나를 선택:

**(A) 슬래시 프롬프트 사용 (권장)**
```
/generate-minutes #file:transcripts/2026-05-21_프로젝트킥오프.vtt
```

**(B) 자연어 입력**
```
#file:transcripts/2026-05-21_프로젝트킥오프.vtt 이 transcript로 표준 회의록을 작성하고 minutes/ 폴더에 같은 이름의 .md로 저장해줘
```

### 5. 검토 & 공유
- 생성된 `minutes/YYYY-MM-DD_{회의명}.md` 검토
- `미확인` 또는 `(TBD)`로 표시된 항목은 작성자가 수동으로 보완
- 최종본을 사내 협업 도구(Confluence/SharePoint 등)에 업로드

---

## 📂 폴더 구조

| 경로 | 용도 | git 추적 |
|------|------|-----------|
| `.github/copilot-instructions.md` | Copilot 시스템 지침 (항상 자동 주입) | ✅ |
| `.vscode/settings.json` | Copilot 지침/프롬프트 파일 활성화 | ✅ |
| `templates/meeting-minutes.template.md` | 표준 회의록 양식 | ✅ |
| `prompts/*.prompt.md` | 슬래시 프롬프트 (generate / actions / translate) | ✅ |
| `examples/sample-transcript.vtt` + `sample-minutes.md` | few-shot 학습용 예시 | ✅ |
| `transcripts/` | **실제 회의 transcript 입력** | ❌ (.gitignore) |
| `minutes/` | **생성된 회의록 출력** | ❌ (.gitignore) |

---

## 🧪 추가 프롬프트

| 프롬프트 | 용도 |
|----------|------|
| `/generate-minutes` | transcript에서 전체 회의록 생성 |
| `/summarize-actions` | 액션 아이템만 추출해 표로 정리 |
| `/translate-summary` | 기존 회의록의 Executive Summary만 영문 재작성 |

---

## ⚠️ 민감정보 주의사항

- `transcripts/`, `minutes/` 폴더는 **절대 git에 커밋되지 않도록** `.gitignore` 설정됨
- 그래도 다음을 확인할 것:
  - `git status` 시 회의 데이터 파일이 untracked로도 보이지 않는지
  - 사내 보안 정책상 transcript의 외부 저장(클라우드 동기화 등) 허용 여부
- 회사 PC와 로컬 PC 간 데이터 동기화 시 `transcripts/`, `minutes/`는 제외

---

## 🔧 검증 방법

1. **양식 일관성**
   ```
   /generate-minutes #file:examples/sample-transcript.vtt
   ```
   출력의 섹션 구조가 `examples/sample-minutes.md`와 일치하는지 확인. 3회 반복해 동일성 검증.

2. **환각 방지**
   샘플 transcript에 없는 정보(예: "이상호님 직책이 뭐죠?")를 물었을 때 `미확인`을 답해야 함.

3. **실제 회의 1건 end-to-end**
   다음 정기 회의 transcript로 한 번 돌려보고:
   - 모든 안건 누락 여부
   - 액션 아이템의 담당자·마감일 근거 확인
   - 영문 요약과 본문 일치 여부
