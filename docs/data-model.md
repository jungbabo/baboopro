## Performance Radar Scores

일부 스노우보드 브랜드는 데크의 성향을
레이더(스파이더) 차트 형태로 제공한다.

본 프로젝트에서는 이러한 시각적 정보를
추천 로직에 활용하기 위해 정규화된 점수로 변환한다.

---

### Radar Axes Definition

레이더 차트의 각 축은 다음과 같은 의미를 가진다.

| Axis | Description |
|------|------------|
| lightness | 가벼움, 조작성, 반응성 |
| pop | 반발력, 점프 시 튀어 오르는 성향 |
| stability | 라이딩 시 안정감, 직진성 |
| carving | 카빙 및 엣지 그립 성능 |
| powder | 파우더 및 부드러운 설면 대응력 |
| kicker | 키커(점프) 대응력 (소~중 기준) |

---

### Score Normalization

- 각 축의 점수는 1~5 범위로 정규화한다.
- 점수는 절대적인 성능 수치가 아닌,
  동일 브랜드 또는 유사 카테고리 내에서의
  상대적인 성향을 나타낸다.
- 제조사 제공 이미지의 면적과 강조 정도를 기준으로
  주관적이지만 일관된 기준으로 점수를 부여한다.

---

### Example (PLUTONIUM IMAGINATION)

아래는 제조사 레이더 차트를 기반으로
정규화한 예시 데이터이다.

```json
{
  "performance_scores": {
    "lightness": 4,
    "pop": 5,
    "stability": 4,
    "carving": 3,
    "powder": 2,
    "kicker": 4
  }
}
