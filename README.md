# LGMpr.github.io — 발표자 개인 페이지 & 제6회 국방로봇학회 P1-03 연계 웹

이 저장소는 GitHub Pages(`https://lgmpr.github.io/`) 정적 호스팅 저장소입니다.  
**포스터 및 오랄 발표자료에 인쇄된 3개의 QR 코드가 아래 고정 URL로 연결되어 있으므로, 폴더 경로와 파일명을 임의로 바꾸지 마세요.**

## 1. QR 코드 ↔ 고정 URL ↔ 파일 대응표 (총 3종)

| 용도 | QR 배치 위치 | 고정 URL | 소스 파일 |
| :--- | :--- | :--- | :--- |
| **① 발표자 개인 페이지 (초안)** | A0 포스터 우측 상단 | `https://lgmpr.github.io/` | `index.html` |
| **② 참고문헌·시험조건 별지** | A0 포스터 우측 상단 | `https://lgmpr.github.io/mrs2026-p1-03/` | `mrs2026-p1-03/index.html` (+ `P1-03_references_5p.pdf`, `P1-03_references_4p.pdf`) |
| **③ A0 포스터 보기·다운로드** | 오랄 발표 슬라이드 | `https://lgmpr.github.io/mrs2026-p1-03/poster/` | `mrs2026-p1-03/poster/index.html` (+ `P1-03_poster_A0.pdf`, `P1-03_poster_preview.png`) |

## 2. 웹 LLM(ChatGPT · Claude · Gemini)으로 페이지 수정하는 법

- **개인 페이지(`index.html`) 수정:**  
  이 저장소의 `index.html` 전문을 웹 LLM에 붙여넣고 원하는 수정 사항(이메일, 영문명, 학력·경력, 논문 목록, 프로젝트 등)을 지시한 뒤, 생성된 HTML을 GitHub 웹 화면(`index.html` → 연필 아이콘 Edit → Commit changes)에 그대로 덮어쓰면 1분 안에 자동 반영됩니다.
- **포스터 최종 수정 후 업데이트:**  
  포스터 문구 수정·재렌더링이 끝나면 아래 두 파일만 새 파일로 교체 커밋하면 **오랄 슬라이드의 포스터 QR 링크가 자동으로 최신 포스터를 보여줍니다.**
  - `mrs2026-p1-03/poster/P1-03_poster_A0.pdf`
  - `mrs2026-p1-03/poster/P1-03_poster_preview.png`
- **별지 수정 후 업데이트:**  
  `mrs2026-p1-03/index.html`, `P1-03_references_5p.pdf`, `P1-03_references_4p.pdf`를 교체 커밋하면 됩니다.

## 3. 주의 사항
- 이 저장소는 **공개(Public)** 저장소입니다. 내부 연구 메모, 비공개 과제 정보, 전화번호 등 공개하지 않을 정보는 올리지 마세요.
- `.nojekyll` 파일은 정적 HTML/PDF를 그대로 빠르게 배포하기 위한 설정이므로 유지하세요.
