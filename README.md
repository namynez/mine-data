# mine-data

MineMedia 가 설치·AI 준비 때 받아 쓰는 데이터.

- `voices.json` — 받을 목소리 목록
- `voices/<id>/voice.json` — 목소리 정보: 조각 파일 이름·크기·sha256, 합친 파일 sha256, 기준 녹음
- `voices/<id>/gpt16.pth.partNN` — 학습한 XTTS v2 GPT 가중치(fp16)를 95MiB 씩 나눈 것. 순서대로 이어 붙이면 `gpt16.pth`
- `voices/<id>/ref.wav` — 기준 녹음 (목소리 특징을 뽑는 데 씀)

받는 쪽(MineMedia AI 도우미)은 raw.githubusercontent.com 에서 조각을 받아 sha256 을 확인하고 합쳐 `%LOCALAPPDATA%\MineMedia\ai\voices\` 에 넣는다.
기본 XTTS v2 를 불러온 뒤 GPT 부분만 이 가중치로 덮어쓴다.

## 라이선스 메모
- 기본 모델 XTTS v2 는 Coqui Public Model License(CPML) — 이 GPT 가중치는 그 파생물이라 CPML 을 따름.
- 학습에 쓴 녹음(8523)의 라이선스는 저장소 주인이 확인함.
