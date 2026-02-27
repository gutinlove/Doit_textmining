# CLAUDE.md — Doit 텍스트 마이닝 프로젝트

이 저장소는 "Do it! 쉽게 배우는 R 텍스트 마이닝" 교재의 예제 코드와 데이터를 포함합니다.

## 프로젝트 구조

```
Doit_textmining/
├── Data/       # 실습 데이터 (CSV, TXT)
├── Script/     # R 스크립트 (Part 01~08)
├── Quiz/       # 퀴즈 정답
├── docs/       # 슬라이드 (Rmd, HTML)
└── FAQ/        # 자주 묻는 질문
```

## Andrej Karpathy Skills

Claude Code에서 다음 슬래시 커맨드를 사용할 수 있습니다:

| 커맨드 | 설명 |
|--------|------|
| `/makemore` | 문자/단어 수준 언어 모델을 처음부터 구현 |
| `/micrograd` | Autograd 엔진과 역전파를 처음부터 구현 |
| `/nanogpt` | GPT/Transformer 아키텍처를 처음부터 구현 |
| `/karpathy` | Zero to Hero 스타일로 딥러닝 개념 학습 |

### 사용 예시
```
/makemore 한국어 댓글 데이터로 문자 수준 언어 모델 만들기
/micrograd 이진 분류 신경망의 역전파 직접 계산
/nanogpt 감성 분석을 위한 Transformer 구현
/karpathy Attention 메커니즘 설명해줘
```

## 개발 환경

- R + RStudio (텍스트 마이닝 메인)
- Python (딥러닝 구현 시)
- 패키지: KoNLP, tidytext, ggplot2
