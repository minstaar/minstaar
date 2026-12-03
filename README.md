# 박민성 · Minseong Park

Undergraduate at Sogang University · Philosophy & Computer Science and Engineering

[Graph RAG](#graph-rag) · [Persona Studio](#persona-studio) · [Streetscape Sensing](#streetscape-sensing) · [Lecture Study Agent](#lecture-study-agent) · [Gravitask](#gravitask)

## Selected Projects

### Graph RAG

**같은 검색 근거라도 표현 방식이나 배열 순서가 달라지면 정답률이 바뀔까?**

AI@Sogang 팀은 정답이 있는 세션을 이미 찾았다고 가정하고, LongMemEval Oracle 500문항의 정답 세션에서 발화를 주어·관계·목적어 트리플로 구조화했습니다. 그중 180문항에서 근거를 고정하고, 트리플·자연어 표현과 원문 발화 제공 여부에 따라 1–4B급 모델 4종의 정답률을 비교했습니다.

저는 **Batch 2의 30문항에서 추출된 트리플 후보를 검수**했습니다. 이후 같은 트리플을 **검색 유사도순·시간순·무작위순으로 제시하는 실험**을 설계·구현하고, 세 조건의 근거가 동일한지 자동 검사했습니다.

팀 실험에서 원문 발화에 트리플을 함께 제공했을 때 **4개 모델 평균 정답률이 42.6%에서 54.0%로 올랐습니다.** 제가 맡은 순서 비교에서는 정확한 날짜를 표시한 조건에서 시간순 제시가 모델 전반의 정답률을 일관되게 높이지는 않았습니다. [실험 설계와 결과표](docs/graph-rag.md)

### Persona Studio

**과거 대화와 캐릭터의 성격을 답변에 어떻게 반영할까?**

AI@Sogang 팀은 LLM API로 캐릭터와의 1:1 채팅을 만들었습니다. 저는 **PersMem을 참고한 기억 검색과 Persona-CAPS를 참고한 행동 규칙을 한 대화 턴에 연결했습니다.** 현재 대화와 관련된 기억을 찾아서 답변에 반영하고, 캐릭터의 성격과 상황에 맞는 규칙을 골라 말투와 행동에 반영했습니다.

LLM API를 사용한 합성 대화에서 저장된 노트 회상, 모임 상황에 맞는 규칙 선택, 적용 근거 기록을 확인했습니다. 여러 시청자가 참여하는 실시간 방송 대화는 확장 방식을 검토하는 단계입니다. [구현과 검증 · PR #32](https://github.com/AI-SOGANG-HGHG/Open-LLM-VTuber/pull/32)

### Streetscape Sensing

**거리 이미지만으로 상권의 어떤 특성을 파악할 수 있을까?**

처음에는 여러 시점의 로드뷰로 상권의 성장과 쇠퇴를 예측하려 했습니다. 코로나19 전후로 상권 지표가 크게 변했고, 시계열 모델의 예측 성능은 상권별 과거 평균보다 낮았습니다. 그래서 **한 시점의 거리 이미지로 어떤 상권 지표를 파악할 수 있는지**로 질문을 바꿨습니다.

저는 **점포를 향하는 촬영 방향을 좌표로 계산하는 수집 파이프라인**을 구현해 서울 825개 상권의 Google Street View 이미지 14,284장을 확보했습니다. 이미지의 DINOv2 임베딩을 상권별로 평균해 예측에 쓰고, SegFormer로 건물·도로·녹지가 차지하는 면적 비율을 계산해 경관 특성과 상권 지표의 연관성을 살폈습니다.

상권 단위 교차검증에서 **이미지 단독 예측 R²는 로그 직장인구 0.55, 유동인구 0.17**이었습니다. 발달·골목상권 분류 ROC-AUC는 0.94였습니다. [결과표와 수집·분석 코드](https://github.com/minstaar/streetscape-sensing-capability)

## Independent Projects

### Lecture Study Agent

강의 오디오와 슬라이드를 연결해 원문 인용과 시간이 붙은 노트를 만드는 로컬 MCP 도구입니다. 오디오를 전사해 PDF 슬라이드와 맞추고, Claude Code나 Codex에서 필요한 구간을 다시 전사하거나 노트로 정리할 수 있게 만들었습니다.

공개 MIT 강의의 기준 슬라이드를 영상 프레임과 대조해 검증했습니다. 약 16분 중 평가한 45개 구간에서 슬라이드를 올바르게 연결한 구간이 **자동 32개에서 에이전트 수정 후 43개**로 늘었습니다. [공개 데모 · 완성 노트와 평가 결과](https://github.com/minstaar/lecture-study-agent/blob/main/docs/demo/ocw-6.0001-lec01/README.md)

### Gravitask

업무·학업·생활의 마감을 같은 시간축에서 보는 Windows 바탕화면 위젯입니다. `서류 제출 내일 오후 6시`처럼 적으면 제목과 마감을 나눠 카드로 표시합니다.

한국어 날짜 입력과 반복 일정을 시간축에 연결하고, iCal 구독 일정도 함께 표시합니다. Tauri와 Svelte로 만든 Windows x64 앱을 GitHub Releases에 배포했습니다. [위젯 화면과 Windows 다운로드](https://github.com/minstaar/gravitask)
