# Deck Data Model

본 문서는 baboopro에서 사용하는
스노우보드 데크 데이터 모델 정의를 설명합니다.

---

## Purpose

데크 추천을 위해서는 단순한 상품 정보가 아닌,
라이딩 성향과 직접적으로 연결되는 스펙 구조가 필요합니다.

본 데이터 모델은
- 취향 기반 검색
- 추천 점수 계산
- 확장 가능한 추천 로직
을 고려하여 설계되었습니다.

---

## Core Fields

### Basic Information
| Field | Description |
|------|------------|
| id | 데크 고유 ID |
| brand | 브랜드명 |
| model | 모델명 |
| season | 시즌 연식 (예: 24-25) |
| price_jpy | 일본 판매가 (엔화) |

---

### Riding Characteristics
| Field | Description |
|------|------------|
| riding_style | 파크 / 올마운틴 / 파우더 |
| shape | 트윈 / 디렉셔널 / 디렉셔널 트윈 |
| bend | 캠버 / 록커 / 하이브리드 |
| flex | 플렉스 강도 (1~10) |

---

### Size & Fit
| Field | Description |
|------|------------|
| length_cm | 데크 길이 (cm) |
| recommended_weight | 권장 체중 범위 |

---

### Preference Tags
| Field | Description |
|------|------------|
| color_tags | 컬러/그래픽 취향 태그 |
| skill_level | 초보 / 중급 / 상급 |

---

## Example (JSON)

```json
{
  "id": "deck_001",
  "brand": "FNTC",
  "model": "TNT",
  "season": "24-25",
  "price_jpy": 31900,
  "riding_style": "park",
  "shape": "twin",
  "bend": "camber",
  "flex": 5,
  "length_cm": 151,
  "recommended_weight": "55-75kg",
  "color_tags": ["black", "green"],
  "skill_level": "beginner"
}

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
