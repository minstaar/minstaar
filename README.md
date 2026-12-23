# 박민성 · Minseong Park

Undergraduate at Sogang University · Philosophy & Computer Science and Engineering

## Selected Projects

### Persona Studio

캐릭터의 성격과 말투가 1:1 채팅, 방송, 게임에서도 이어지는 AI 캐릭터를 만드는 프로젝트입니다. 치지직 채팅을 연결한 방송 대화실을 추가했고, 여러 시청자가 참여하는 실시간 대화에 캐릭터의 기억을 적용하는 방식은 검토 중입니다. [1:1 대화 설계와 검증](docs/persona-studio.md)

<details>
<summary>기억 검색과 행동 규칙</summary>

저는 별도 파인튜닝 없이 **LLM API로 구동하는 1:1 캐릭터 채팅**을 구현하고, 장기 기억 검색과 상황별 행동 규칙을 답변 생성에 연결했습니다. **PersMem**을 참고해 현재 대화와 관련된 캐릭터의 기억을 검색하고, **Persona-CAPS**를 참고해 사전 설정한 성격과 현재 상황에 맞는 행동 규칙을 골라 답변과 말투에 반영했습니다.

</details>

<a name="graph-rag"></a>

### Graph RAG 근거 제시 방식 비교

Graph RAG에서 **검색된 근거를 답변 생성용 프롬프트에 넣는 방식**이 정답률에 미치는 영향을 살폈습니다. [실험 결과표](docs/graph-rag.md)

<details>
<summary>실험 설계와 결과</summary>

정답이 담긴 대화 세션을 이미 찾았다는 가정 아래, LongMemEval Oracle 500문항의 정답 세션에서 근거 발화를 주어·관계·목적어 트리플로 구조화했습니다. 그중 180문항에서 문항별 검색 결과를 고정하고, 1–4B급 소형 언어 모델 4종의 정답률을 비교했습니다.

- **표현 형식** · 트리플의 관계 이름을 정해 둔 동사구로 바꾸고 주어·목적어와 이어 문장 하나를 만들었습니다. 같은 근거를 트리플 그대로 제시한 조건과 비교했습니다.
- **대화 원문과 트리플** · 과거 대화를 주지 않거나, 답의 근거가 되는 문장만 주거나, 그 문장이 들어 있는 메시지 전체를 줬습니다. 각 조건에서 트리플을 함께 준 경우와 생략한 경우를 비교했습니다.
- **제시 순서** · 같은 트리플을 검색 유사도순, 시간순, 무작위순으로 배열해 순서에 따른 차이를 비교했습니다.

저는 같은 근거라도 제시 순서에 따라 정답률이 달라지는지 비교하는 실험을 설계했습니다. 데이터 준비 과정에서 30문항의 트리플 후보를 검수했습니다. 문항별로 검색된 트리플을 고정하고, 검색 유사도순·시간순·무작위순으로 배열만 바꾸는 코드를 구현했습니다.

팀의 **표현 형식 비교**에서는 트리플을 규칙 기반 자연어 문장으로 바꿨을 때 **평가한 3–4B급 두 모델의 정답률은 올랐고 1–1.7B급 두 모델의 정답률은 내려갔습니다.** Qwen3 4B는 **58.9%에서 65.6%로** 올랐고, Llama 3.2 1B는 **28.9%에서 15.0%로** 내려갔습니다.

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

강의 녹음과 PDF 슬라이드를 연결해 **발화 시각과 원문 인용이 붙은 복습 노트**를 만드는 로컬 MCP 도구입니다. [완성 노트](https://github.com/minstaar/lecture-study-agent/blob/main/docs/demo/ocw-6.0001-lec01/study_notes.md) · [프로젝트 README](https://github.com/minstaar/lecture-study-agent)

<details>
<summary>자동 정렬과 에이전트 보정</summary>

Whisper 전사를 약 20초씩 나누고 각 구간과 슬라이드 텍스트의 유사도를 계산합니다. 여러 장을 건너뛰거나 이전 장으로 돌아가는 연결에 비용을 주고, Viterbi 방식의 동적 계획법으로 강의 전체에서 점수가 가장 높은 슬라이드 순서를 찾습니다. MIT OCW 3개 강의의 385개 구간에서 기준 라벨과 일치한 비율은 구간별 유사도만 썼을 때 **56.1%**, 진행 순서를 반영했을 때 **76.4%**였습니다. [자동 정렬 평가](https://github.com/minstaar/lecture-study-agent/blob/main/docs/results/align.md)

Claude Code나 Codex는 로컬 MCP 도구로 전사와 슬라이드를 읽고, 어긋난 연결이나 구간 경계를 고친 뒤 노트를 작성합니다. MCP 서버는 인용이 전사문에 있는지 확인합니다. 공개 데모에서 영상으로 슬라이드를 확인한 15개 구간 중 올바르게 연결된 구간은 자동 정렬 **6개**에서 두 에이전트가 각각 보정한 뒤 **14개**로 늘었습니다. [공개 데모와 실행 기록](https://github.com/minstaar/lecture-study-agent/blob/main/docs/demo/ocw-6.0001-lec01/README.md)

</details>

### GravityDue

업무·학업·생활처럼 주제별로 나눈 할 일을 **하나의 시간축에 마감 순서대로 표시하는 Windows 바탕화면 위젯**입니다. 마감이 다가오면 카드가 공통 마감선 쪽으로 내려오고, 기한이 지나면 선 아래에 표시됩니다.

[Microsoft Store에서 무료 설치](https://apps.microsoft.com/detail/9p6pjjl1zndd?hl=ko-KR&gl=KR) · [GitHub 저장소](https://github.com/minstaar/gravitydue)

<details>
<summary>한국어 입력과 일정 연동</summary>

`서류 제출 내일 오후 6시`처럼 한 줄을 입력하면 제목과 마감 시각을 나눠 카드로 만듭니다. `매주 금요일 오전 9시 세차`나 `매월 1일 월세`처럼 적으면 반복 할 일의 다음 회차가 표시됩니다. Google 캘린더나 iCloud 캘린더의 iCal(ICS) 주소를 추가하면, 해당 캘린더에 등록한 수업이나 회의도 직접 입력한 할 일과 함께 볼 수 있습니다.

[설계 노트](https://github.com/minstaar/gravitydue/blob/main/DESIGN.md) · [Windows 릴리스](https://github.com/minstaar/gravitydue/releases/latest)

</details>
