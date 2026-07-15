# 지하수 흐름 3D 시각화 (CesiumJS)

> 반투명한 3차원 지형 **아래**를 들여다보며, 실제 USGS 지하수 모델이 계산한
> 지하수면·대수층·유속·입자 흐름을 브라우저에서 동적으로 가시화하는 웹 페이지.

![지하수면과 유선 평면도](blog/assets/planview.png)

<sub>USGS Wards Brook MODFLOW 6 모델의 실제 수리수두(색)·Darcy 유선(선)·양수정(붉은 점).
계곡으로 유선이 수렴하고, 관정 4개가 하천 옆 대수층에 몰려 있다.</sub>

---

## 개요

지하수는 하천처럼 눈에 보이는 물길이 없습니다. 대수층 내부의 공극과
수리수두(hydraulic head) 차이로 느리게 흐르므로, 지하수 "흐름"은 대부분
**계산의 결과**입니다. 이 프로젝트는 그 계산 결과를 3D로 드러냅니다.

- **지형을 반투명하게** 만들어 지하를 들여다보고 (`globe.translucency`)
- 실제 모델의 **수리수두로 지하수면**을 그리고
- 수두 구배(`−∇h`)를 따라 **유속벡터·입자·유선**을 애니메이션합니다.

단일 HTML 파일이며, CesiumJS와 지도 타일만 CDN에서 불러옵니다. `./data/` 폴더에
MODFLOW 추출 결과가 있으면 **실데이터 모드**, 없으면 **합성 개념 모델**로 자동
동작합니다.

> 📖 데이터 출처·가공·구현 과정을 그림과 함께 풀어 쓴 **기술 블로그**:
> [`blog/index.html`](blog/index.html)

| 항목 | 값 |
|---|---|
| 대상지 | Saco River Basin / **Wards Brook valley** (NH & ME) |
| 데이터 | USGS MODFLOW 6 (DOI 10.5066/P1GZFYBK) |
| 격자 | 5층 × 590행 × 524열 = 154만 셀 (활성 52.8만) |
| 해상도 / 좌표계 | 30.48 m · Albers Conic Equal Area |
| 수리수두 범위 | 108.8 – 477.5 m |
| 렌더링 | CesiumJS 1.124 (CDN) · 배경지도 OpenStreetMap (토큰 불필요) |

---

## 특장점

- **지형 아래를 본다** — 반투명 globe + 지하 depth-test 해제로, 지표를 투과해
  지하수면·대수층·입자를 관찰. 카메라를 지하로 진입시킬 수도 있습니다.
- **실데이터 구동** — 합성 함수가 아니라 USGS 모델의 실제 초기수두(STRT)·수리전도도·
  관정·Darcy 유선을 렌더링. `./data/` 유무로 실데이터/합성 모드를 **자동 감지**하며
  같은 코드가 둘 다 처리합니다.
- **지형에 정확히 정렬** — 지하수를 **모델 지표면 격자에 앵커링**하고, 수직 과장을
  지형·지하수에 **동일하게** 적용해 둘이 절대 어긋나지 않습니다. 외부 지형 타일
  로딩 성공 여부와도 무관하게 동작합니다.
- **토큰 없이 3D 지형** — ArcGIS World Elevation을 기본 사용(무토큰). 원하면 Cesium
  ion 토큰으로 Cesium World Terrain으로 전환 가능.
- **경량·무빌드** — 단일 HTML, npm 빌드 없음. 데이터는 가벼운 JSON/GeoJSON.
- **재현 가능한 파이프라인** — 공개 데이터 다운로드부터 프론트 주입까지 3개 Python
  스크립트로 자동화(`../scripts/`).

---

## 실데이터 적용 과정

원천은 브라우저가 못 읽는 바이너리 MODFLOW 격자입니다. 3단계 파이프라인
(`../scripts/`)이 이를 웹용 JSON/GeoJSON으로 바꿉니다.

```
USGS ScienceBase ──▶ 01_download ──▶ 02_extract (FloPy) ──▶ 03_flow_network ──▶ ./data/*.json
   model.zip 427MB      이어받기        head·K·grid·well       Darcy 유속·유선       CesiumJS 로드
```

프론트엔드가 소비하는 파일:

| 파일 | 내용 | 프론트 사용처 |
|---|---|---|
| `model_meta.json` | 도메인 bbox·격자·층 요약 | 도메인 좌표계 설정 |
| `water_table.json` | 지하수면(초기수두) 정규격자 140×150 | 수두 `head(u,v)` 보간 |
| `layers.json` | 지표/기반 표고 격자 | 지표면 앵커링·대수층 |
| `wells.geojson` | 실제 관정 4개 (양수량 포함) | 관정·영향권 |
| `streamlines.geojson` | 함양→배출 유선 160개 | 유선 레이어 |

세 가지 설계 결정이 실데이터 적용의 핵심이었습니다.

**① 4.3GB 출력 대신 초기수두(STRT)** — 전이 시뮬레이션 head는 시나리오당 4.3GB.
대신 모델 입력에 들어 있는 초기수두(보정된 정적 수두면)를 써서 0.4GB 입력만으로
지하수면을 확보했습니다. 전이 head가 필요하면 `03`의 `--hds` 훅으로 교체 가능.

**② 흐름은 Darcy 법칙으로** — 셀 budget도 대용량 출력 안에 있어, 우리가 가진
수두와 K로부터 직접 계산했습니다.

```
q = -K · ∇h        # specific discharge
v =  q / n_e       # 공극 유속 (n_e ≈ 0.2)
```

얻어진 유선은 함양 고지대(수두 455 m)에서 배출 저지대(157 m)로 흘러내립니다 —
물리적으로 올바른 방향입니다.

**③ 지하수를 지표면 격자에 앵커링** — 실데이터 모드에서 수두 값은 곧 지하수면의
표고이므로, `min(head, 지표−2 m)`로 두어 항상 지표 바로 아래에 놓습니다. 이로써
"지형과 따로 노는 지하수"가 아니라 "지형 바로 아래를 따라가는 지하수"가 됩니다.

![수직 단면도](blog/assets/cross_section.png)

<sub>관정 지대를 지나는 남–북 단면. 5개 대수층이 쌓여 있고 지하수면(파란 선)이
지형을 완만히 따라간다.</sub>

### 데이터 갱신

파이프라인 재실행 시 `03` 스크립트가 결과를 이 폴더의 `data/` 로 자동 동기화합니다.

```bash
# 저장소 루트에서
python scripts/02_extract_modflow.py
python scripts/03_build_flow_network.py    # → groundwater-flow-viewer/data/ 자동 복사
```

---

## 실행 방법

CesiumJS·지도 타일은 CDN에서 불러오므로 별도 빌드가 없습니다. 단, `./data/` 를
`fetch` 하려면 **로컬 서버**로 열어야 합니다 (`file://` 는 fetch 차단 가능).

```bash
cd groundwater-flow-viewer
python -m http.server 8777
# 브라우저에서 http://127.0.0.1:8777/  열기
```

좌측 상단에 "실데이터: USGS MODFLOW 6" 가 뜨면 실데이터 모드, 아니면 합성 모드입니다.
코드 수정이 반영되지 않으면 강력 새로고침(Ctrl+F5) 하세요.

---

## 조작

| 컨트롤 | 설명 |
|---|---|
| **레이어 토글** | 대수층 · 지하수면 · 유속벡터 · 입자 흐름 · 유선/하천 · 양수정 |
| **지형 투명도** | 지표면 알파를 낮추면 지형이 투명해져 지하가 드러남 |
| **수직 과장(Z)** | 지형 기복과 지하수 심도를 **동시에** 과장 (얇은 층 강조, 항상 정렬 유지) |
| **입자 속도 / 벡터 밀도** | 애니메이션 속도, 화살표 개수 |
| **지상 뷰 / 지하 집중** | 카메라 프리셋 (지하 집중 시 투명도 자동 하향) |
| **3D 지형(기본 켜짐)** | ArcGIS World Elevation(무토큰). 접힘 메뉴에서 ion 토큰으로 Cesium World Terrain 전환 |
| **객체 클릭** | 관정 / 유속벡터 정보 팝업 |

---

## 아키텍처 (프론트엔드)

- **데이터 프로바이더** — 기동 시 `./data/` 를 fetch. 성공하면 `REAL.on = true` 로
  전환하고 bbox·수두격자·관정·유선을 실데이터로 교체. 실패 시 합성 모델 유지.
- **지하수면·대수층** — 수두/표고 격자를 삼각형 메시(`Primitive`)로 생성, 반투명
  머티리얼로 렌더.
- **입자 이류** — 수백 개 입자를 `−∇h` 방향으로 매 프레임 이동, 배출부 도달 시
  함양지에서 재방출. `PointPrimitiveCollection` 사용.
- **수직 좌표계** — 모든 지하 객체를 `표고 × 수직과장` 으로 배치. `verticalExaggeration`
  은 지형에만, 동일 계수를 지하수 메시에 수동 적용해 정합 유지.

---

## 한계

- 수두는 전이 시뮬레이션 결과가 아닌 **초기수두(STRT)** — 정적 스냅샷입니다.
- 흐름은 셀 budget이 아닌 **Darcy 근사**로, 방향은 정확하나 절대 유속은 단순화됩니다.
- 입자 애니메이션은 경량 이류이며 완전한 이송·확산 모델(MT3DMS 등)이 아닙니다.
- 3D 지형/표고는 온라인 서비스(ArcGIS/Cesium ion)를 쓰므로 네트워크가 필요합니다.
  (지하수 자체는 모델 지표면 격자에 앵커링되어 지형 로딩과 무관하게 정렬됩니다.)
- 정책·교육·개념 시연용입니다. 현장 설계/인허가 분석에는 원 모델의 정식 출력을
  사용해야 합니다.

---

## 데이터 출처 · 인용

Barclay, J.R., Mullaney, J.R., and Carlson, C.S. (2026),
*MODFLOW 6 datasets for a groundwater-flow model in the Saco River basin,
New Hampshire and Maine*: U.S. Geological Survey data release,
[https://doi.org/10.5066/P1GZFYBK](https://doi.org/10.5066/P1GZFYBK) (public domain, CC0).

파이프라인·모델 상세는 [`../scripts/README.md`](../scripts/README.md) 참고.
