# seoul-crime-analysis

> 서울시 25개 자치구 환경·시설 변수와 범죄율의 다중공선성·정규화 회귀 및 잔차 지도 분석

- **수행 시기 / 형태**: `2025.03 – 2025.06` · 파이썬을 활용한 데이터분석기초 4인 팀 쿠킹 (데이터 전처리·회귀/VIF 검정·히트맵 및 Folium 잔차 지도 구현 담당)
- **핵심 스택**: `Python` · `statsmodels` · `Folium`

## 핵심 기능
- **다원천 행정구역 데이터 정규화·결합**: 서울시 25개 자치구 기준 범죄·CCTV·인구·평균소득·유흥주점·가로등 공공데이터 인코딩(`cp949`/`utf-8`) 통일, 정상 영업 업소 필터링 및 결측 보완 병합
- **다중공선성 진단 및 정규화 회귀 비교**: 전 설명변수 `VIF < 5`(`1.10 ~ 2.61`) 검증 후 `OLS`(`R² = 0.843`, `Adj. R² = 0.801`)와 5-fold `LassoCV`·`RidgeCV` 계수 안정성 비교
- **전역 상관 히트맵 및 지역별 잔차 Choropleth 지도**: `seoul.geojson` 기반 자치구별 `예측 - 실제` 잔차 지도로 모형 과소·과대 추정 지역(종로·중구 등 유동인구 미반영 구역) 시각 식별

## 핵심 트러블슈팅 및 검증
- **이종 공공데이터 조인 불일치 해결**
  - **원인**: 기관별 CSV의 인코딩(`cp949`), 천 단위 쉼표 문자열, 도로명/지번 주소 내 자치구 표기 불일치로 병합 시 행 누락 발생
  - **해결**: 주소 토큰 기반 자치구명 추출기와 영업 상태 필터를 전처리 스크립트(`Version02/preprocessing.py`)로 분리해 25개 구 완전 병합 테이블 구축
- **통계 해석 경계 및 사후 원자료 감사 기록**
  - **유의성 구분**: 인구수(`p = 0.001`)·유흥주점수(`p < 0.001`)와 달리 CCTV(`p = 0.297`) 등은 개별 유의성이 확보되지 않으므로 전 변수 유의 또는 범죄 억제 인과효과로 확대 해석하지 않음
  - **집계 검증 메모**: 사후 원자료 대조에서 총범죄 소계 열과 세부 5대 범죄 합산 중복으로 종속변수가 상수 2배 스케일링된 점을 확인(상수배 변환 특성상 `OLS R²`·`p-value`는 불변이나 절대 건수·잔차 크기는 스케일 영향을 받음을 명시)

## 빠른 실행
```bash
pip install pandas numpy statsmodels scikit-learn seaborn matplotlib folium
python Version02/preprocessing.py
python Version02/multi_regression.py
# 생성된 지도 확인: output/crime_residual_map.html
```

## 디렉터리 구조
```text
├── Version02/               # 정제 전처리(preprocessing.py) 및 다중회귀 스크립트
├── analysis_VIF.py          # 독립변수 다중공선성(VIF) 산출
├── Lasso&Ridge.py           # StandardScaler + LassoCV / RidgeCV 비교
├── value_heatmap.py         # 변수 간 상관계수 히트맵 생성
└── output/                  # Folium 자치구별 회귀 잔차 지도(crime_residual_map.html)
```
