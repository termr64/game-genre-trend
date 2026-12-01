# 선형회귀_게임장르유행예측

Steam 게임 데이터(2020년 1월 ~ 2026년 11월 출시, 32,414개)로 분기별 장르 리뷰 점유율을 구하고,
선형회귀로 요즘 뜨는 장르와 2027년 4분기 장르 점유율을 예측한 프로젝트입니다.

## 데이터 출처
- Steam Games Dataset (FronkonGames), Hugging Face
  https://huggingface.co/datasets/FronkonGames/steam-games-dataset
- Steam 공식 API + SteamSpy로 수집된 실제 데이터, MIT 라이선스
- 원본 `games.json`(약 1GB)은 용량이 커서 올리지 않고, 전처리한 `steam_games_2020_2026.csv`만 올렸습니다.

## 파일
| 파일 | 설명 |
|---|---|
| `선형회귀_게임장르유행예측.ipynb` | 코랩 코드 (수집 → 전처리 → 분석 → 선형회귀 → 평가) |
| `steam_games_2020_2026.csv` | 전처리한 데이터 (32,414행 × 10열) |
| `genre_share_quarter.csv` | 분기별 장르 리뷰 점유율 표 (25분기 × 8장르) |
| `선형회귀_게임장르유행예측.pptx` | 프로젝트 설명 PPT |

## 분석 방법
1. 전처리: 결측치·중복 삭제, 2020.1~2026.11 출시, 리뷰 10개 이상, 장르 원-핫 인코딩
2. 인기 지표: 리뷰 수(긍정+부정). Steam은 판매량을 공개하지 않아 리뷰 수로 대신함
3. 분기별로 장르 8개(Adventure, Action, Casual, Simulation, RPG, Strategy, Sports, Racing)의 리뷰 점유율(%) 계산
4. 선형회귀 (LinearRegression): X = 분기번호 + 장르 + 장르별 시간 효과, y = 점유율

## 결과
- 평가: MAE 7.96, RMSE 10.29, R² 0.73 (시간만 넣으면 R² −0.06)
- 뜨는 장르(기울기 +): Simulation 0.75, RPG 0.37, Strategy 0.33
- 지는 장르(기울기 −): Action −0.43, Sports −0.14
- 2027년 4분기 예측 점유율: Action 53.0%, Adventure 49.8%, RPG 49.5%, Simulation 37.9%

## 한계
- 2025년 6월 이후 데이터가 적고 2026년은 11월 게임(66개)만 있어 최근 분기 값이 흔들릴 수 있음
- 리뷰 수는 실제 판매량이 아니라 인기를 대신하는 지표임
