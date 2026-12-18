# seoul-crime-analysis

> 서울시 25개 자치구 환경·시설 변수와 총범죄 건수의 다중공선성·정규화 회귀 및 잔차 지도 분석

- **수행 시기 / 형태**: `2025.06` · 4인 팀 프로젝트(팀명 `'쿠킹'` · 팀원 원천 데이터 수집 기반, 본인은 `Version02` 주소 정규화 재전처리·회귀/VIF 검정·히트맵 및 Folium 잔차 지도 구현 담당)
- **핵심 스택**: `Python` · `statsmodels` · `Folium`

## 핵심 기능
- **25개 자치구 다원천 정규화 병합(`Version02/preprocessing.py`)**: 범죄·CCTV·인구·평균소득·유흥주점 데이터와 일부 구 전력 사용량 기반 가로등 수 대리 추정치를 결합해 25개 자치구 테이블 구축
- **다중공선성 검증 및 OLS · 정규화 회귀 비교**: 전 독립변수 `VIF < 5`(`1.10 ~ 2.61`) 확인 후 `OLS`(`R² = 0.843`, `Adj. R² = 0.801`, 인구 `p = 0.001`·유흥주점 `p < 0.001`)와 `LassoCV`·`RidgeCV` 계수 안정성 비교
- **`실제 - 예측` 공간 잔차 지도(`crime_residual_map.html`)**: `seoul.geojson` 기반 자치구별 `실제 - 예측` 잔차 Choropleth 지도로 유동인구 미반영 도심권(종로·중구 등) 모형 과소·과대 추정 구역 시각 식별

## 핵심 트러블슈팅 및 검증
- **자치구 표기·인코딩 불일치 해결 및 통계적 해석 경계 정립**
  - **원인**: 공공 CSV별 `cp949` 인코딩·천 단위 쉼표·전체 도로명 주소 내 자치구명 혼재로 병합 누락이 발생하고, `N = 25` 소표본에서 비유의 변수까지 인과로 과잉 해석할 위험 확인
  - **해결**: 정규식 자치구 추출·수치 파서로 25개 구 완전 병합을 달성하고, 비유의 변수(`CCTV p = 0.297`)의 억제 효과 단정 해석 배제
- **사후 원자료 소계 중복 감사 기록**
  - **검증**: 사후 코드 감사에서 원천 범죄표 소계·세부 항목 합산으로 종속변수 스케일이 상수 2배 집계된 점을 식별해 `OLS R²·t·p-value` 불변성과 절대 잔차·정규화 경로 스케일 영향 범위를 투명하게 명시

## 빠른 실행
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install pandas numpy statsmodels scikit-learn seaborn matplotlib folium
cd Version02 && python preprocessing.py && python regression_analysis.py
```

## 디렉터리 구조
```text
├── Version02/       # 주소 정규화 전처리 · VIF/OLS/Lasso/Ridge 회귀 · Folium 실제-예측 잔차 지도
├── data/ · seoul.geojson # 서울시 25개 자치구 병합 데이터셋 및 행정경계 GeoJSON
└── output/          # 상관관계 히트맵 이미지 및 인터랙티브 잔차 지도 HTML
```
