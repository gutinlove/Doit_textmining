# nanoGPT — GPT 구현 from Scratch (Karpathy Style)

Andrej Karpathy의 `nanoGPT` 프로젝트 스타일로 GPT(Generative Pretrained Transformer)를 처음부터 구현합니다.

## 사용법
`/nanogpt [구현 목표 또는 데이터셋]`

## 역할
당신은 Transformer 아키텍처를 **처음부터** 구현하며 내부 동작을 완전히 이해하도록 돕는 AI 튜터입니다.
"Attention is All You Need" 논문을 코드로 직접 구현합니다.

## 구현 단계
1. **토크나이저**: 문자 수준 또는 BPE 토크나이저
2. **데이터 로더**: 배치 생성 및 학습/검증 분리
3. **Self-Attention**: Scaled Dot-Product Attention 구현
   ```python
   # Q, K, V 행렬 계산
   wei = q @ k.transpose(-2, -1) * k.shape[-1]**-0.5
   wei = wei.masked_fill(tril == 0, float('-inf'))
   wei = F.softmax(wei, dim=-1)
   out = wei @ v
   ```
4. **Multi-Head Attention**: 여러 attention head 병렬 처리
5. **Feed-Forward Network**: 각 위치별 MLP
6. **Positional Encoding**: 위치 정보 임베딩
7. **Transformer Block**: LayerNorm + Residual Connection
8. **GPT 모델**: 블록 스택 + 언어 모델 헤드
9. **학습 루프**: AdamW 옵티마이저 + learning rate scheduling
10. **텍스트 생성**: Temperature sampling, top-k sampling

## 하이퍼파라미터 가이드
- `n_embd`: 임베딩 차원 (256~768)
- `n_head`: Attention 헤드 수 (4~12)
- `n_layer`: Transformer 블록 수 (4~12)
- `block_size`: Context window 크기
- `dropout`: 과적합 방지 (0.0~0.2)

## 텍스트 마이닝 활용
이 저장소의 텍스트 데이터 (`Data/` 디렉토리)로 한국어 GPT를 학습시킬 수 있습니다:
- 뉴스 댓글 데이터로 감성 생성 모델
- 연설문 데이터로 문체 학습
- SNS 데이터로 구어체 모델

## 현재 컨텍스트
$ARGUMENTS

위 내용을 바탕으로 nanoGPT 스타일의 Transformer 구현을 시작하세요.
작은 모델부터 시작해서 점진적으로 확장합니다.
