# Claude 작업 규칙 (이 레포)

- 공모전 아이디어 파이프라인 규칙은 [PIPELINE.md](PIPELINE.md)를 따른다. 구리시 공모전 채점 기준은 `guri-policy-2026-02/evaluation/README.md`.
- **main 브랜치 직접 push 허용** (사용자 결정, 2026-12-25). 평가 결과(`guri-policy-2026-02/evaluation/`)는 작업 브랜치와 함께 main에도 push한다.
  - push 전에 `origin/main`을 fetch·병합한다. 거절되면 다시 병합 후 재시도. force push 금지.
  - GPT가 올린 후보 파일(`guri-policy-2026-02/YYYY-MM-DD-HHMM.md`)은 수정하지 않는다.
