# 박민성 · Minseong Park

Undergraduate at Sogang University · Philosophy & Computer Science and Engineering

[Graph RAG](#graph-rag) · [Persona Studio](#persona-studio) · [Streetscape Sensing](#streetscape-sensing) · [Lecture Study Agent](#lecture-study-agent) · [Gravitask](#gravitask)

## Selected Projects

### Graph RAG

Graph RAG에서 **검색된 근거를 답변 생성용 프롬프트에 넣는 방식**이 정답률에 미치는 영향을 살폈습니다. [실험 결과표](docs/graph-rag.md)

<details>
<summary>실험 설계와 결과</summary>

정답이 담긴 대화 세션을 이미 찾았다는 가정 아래, LongMemEval Oracle 500문항의 정답 세션에서 근거 발화를 주어·관계·목적어 트리플로 구조화했습니다. 그중 180문항에서 문항별 검색 결과를 고정하고, 1–4B급 소형 언어 모델 4종의 정답률을 비교했습니다.

- **표현 형식** · 트리플의 관계 이름을 정해 둔 동사구로 바꾸고 주어·목적어와 이어 문장 하나를 만들었습니다. 같은 근거를 트리플 그대로 제시한 조건과 비교했습니다.
- **대화 원문과 트리플** · 과거 대화를 주지 않거나, 답의 근거가 되는 문장만 주거나, 그 문장이 들어 있는 메시지 전체를 줬습니다. 각 조건에서 트리플을 함께 준 경우와 생략한 경우를 비교했습니다.
- **제시 순서** · 같은 트리플을 검색 유사도순, 시간순, 무작위순으로 배열해 순서에 따른 차이를 비교했습니다.

트리플을 규칙 기반 자연어 문장으로 바꾸자, **평가한 3–4B급 두 모델의 정답률은 올랐고 1–1.7B급 두 모델은 내려갔습니다.** Qwen3 4B는 **58.9%에서 65.6%로** 올랐고, Llama 3.2 1B는 **28.9%에서 15.0%로** 내려갔습니다.

</details>

### Persona Studio

캐릭터의 성격과 말투가 1:1 채팅, 방송, 게임에서도 이어지는 AI 캐릭터를 만드는 프로젝트입니다. 치지직 채팅을 연결한 방송 대화실을 추가했고, 여러 시청자가 참여하는 실시간 대화에 캐릭터의 기억을 적용하는 방식은 검토 중입니다. [구현 및 검증 PR #32](https://github.com/AI-SOGANG-HGHG/Open-LLM-VTuber/pull/32)

<details>
<summary>기억 검색과 행동 규칙</summary>

별도 파인튜닝 없이 **LLM API로 구동하는 캐릭터 1:1 채팅**을 구현했습니다. **PersMem**을 참고해 현재 대화와 관련된 캐릭터의 기억을 검색하고, **Persona-CAPS**를 참고해 사전 설정한 성격과 현재 상황에 맞는 행동 규칙을 골라 답변과 말투에 반영했습니다.

합성 대화에서 저장된 기억을 되짚고, 상황에 맞는 규칙을 적용하고, 그 근거가 된 사용자 발화를 기록하는 동작을 확인했습니다.

</details>

### Streetscape Sensing

서울 825개 상권의 거리 이미지 14,284장을 수집했습니다. DINOv2로 추출한 이미지 특징을 상권별로 평균해 직장인구를 예측했고, 로그값 기준 교차검증에서 **R² 0.55**를 기록했습니다. [코드와 결과표](https://github.com/minstaar/streetscape-sensing-capability)

<details>
<summary>수집·분석 과정</summary>

처음에는 여러 시점의 로드뷰로 상권의 성장과 쇠퇴를 예측하려 했습니다. 코로나19 전후로 상권 지표가 크게 변했고, 시계열 모델의 예측 성능은 상권별 과거 평균보다 낮았습니다. 그래서 **한 시점의 거리 이미지로 어떤 상권 지표를 파악할 수 있는지**로 질문을 바꿨습니다.

점포 좌표로 카메라 방향을 계산해 Google Street View 이미지를 모으는 수집 파이프라인을 구현했습니다. 사진마다 추출한 DINOv2 특징을 상권별로 평균하고 PCA로 차원을 줄였습니다. 이 특징을 입력으로, 2019년 상권별 직장인구 통계의 로그값을 예측하도록 LASSO 회귀 모델을 학습했습니다.

SegFormer로 건물·도로·녹지 등이 이미지에서 차지하는 면적 비율을 계산해 경관 특성과 상권 지표의 연관성을 살폈습니다.

상권 단위 교차검증에서 **이미지 단독 예측 R²는 로그 직장인구 0.55, 유동인구 0.17**이었습니다. 발달·골목상권 분류 ROC-AUC는 0.94였습니다.

</details>

## Independent Projects

### Lecture Study Agent

강의 오디오를 슬라이드에 맞춰 노트를 만드는 로컬 MCP 도구입니다. 공개 강의에서 에이전트 보정 후 올바르게 연결된 구간이 **32/45에서 43/45로** 늘었습니다. [공개 데모](https://github.com/minstaar/lecture-study-agent/blob/main/docs/demo/ocw-6.0001-lec01/README.md)

<details>
<summary>노트 생성과 슬라이드 검증</summary>

강의 오디오와 슬라이드를 연결해 원문 인용과 시간이 붙은 노트를 만드는 로컬 MCP 도구입니다. 오디오를 전사해 PDF 슬라이드와 맞추고, Claude Code나 Codex에서 필요한 구간을 다시 전사하거나 노트로 정리할 수 있게 만들었습니다.

공개 MIT 강의의 기준 슬라이드를 영상 프레임과 대조해 검증했습니다. 약 16분 중 평가한 45개 구간에서 슬라이드를 올바르게 연결한 구간이 **자동 32개에서 에이전트 수정 후 43개**로 늘었습니다.

</details>

### Gravitask

마감을 한 줄로 입력하고 같은 시간축에서 확인하는 Windows 바탕화면 위젯입니다. [화면과 다운로드](https://github.com/minstaar/gravitask)

<details>
<summary>한국어 입력과 일정 연동</summary>

`서류 제출 내일 오후 6시`처럼 적으면 제목과 마감을 나눠 카드로 표시합니다.

한국어 날짜 입력과 반복 일정을 시간축에 연결하고, iCal 구독 일정도 함께 표시합니다. Tauri와 Svelte로 만든 Windows x64 앱을 GitHub Releases에 배포했습니다.

</details>
