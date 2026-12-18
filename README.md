# seoul-crime-analysis

- **한 줄 요약**: 서울시 25개 자치구 환경·시설 변수와 총범죄 건수의 다중공선성·정규화 회귀 및 잔차 지도 분석
- **수행 시기 / 형태**: `2025.06` · 4인 팀 프로젝트(`'쿠킹'`) 및 개인 통계 심화 리팩터링(`Version02`)
- **본인 담당**: 팀원 원천 수집 데이터 기반 주소 정규화 재전처리 · 다중공선성(`VIF`) 진단 · `OLS`/`LassoCV`/`RidgeCV` 회귀 비교 · Folium `실제 - 예측` 잔차 지도 구현
- **핵심 스택**: `statsmodels` · `scikit-learn` · `Folium`

## 핵심 기능
- **25개 자치구 다원천 정규화 병합(`Version02/preprocessing.py`)**: 범죄·CCTV·인구·평균소득·유흥주점 데이터와 일부 구 전력 사용량 기반 가로등 대리 추정치를 결합해 25개 자치구 분석 테이블 구축
- **다중공선성 진단 및 OLS · 정규화 회귀 비교**: 전 독립변수 `VIF < 5`(`1.10 ~ 2.61`) 확인 후 `OLS`(`R² = 0.843`, `Adj. R² = 0.801`, 유의수준 `p < 0.05` 기준 인구 `p = 0.001`·유흥주점 `p < 0.001` 유의 / `CCTV p = 0.297` 비유의)와 `LassoCV`·`RidgeCV` 계수 안정성 비교
- **`실제 - 예측` 공간 잔차 지도(`crime_residual_map.html`)**: `seoul.geojson` 기반 자치구별 `실제 - 예측` 잔차 Choropleth 지도로 상주인구 대비 유동인구 밀집 도심권(종로·중구 등) 과소·과대 추정 구역 시각 식별

## 핵심 트러블슈팅 및 검증
- **이종 행정구역 표기·인코딩 불일치로 인한 병합 누락 해결**
  - **원인**: 공공 CSV별 `cp949` 인코딩·천 단위 쉼표·전체 도로명 주소 내 자치구명 혼재로 자치구 키 조인 누락 발생
  - **해결**: 정규식 자치구 추출 및 수치 정규화 파서로 서울시 25개 자치구 무결성 병합 완수
  - **검증 및 통계 해석 경계**: 서울시 25개 자치구(`N = 25`) 소표본의 표본 내 적합도(`in-sample R² = 0.843`) 경계 및 가로등 전력량 대리 변수의 측정 오차 구분 / 사후 코드 감사에서 식별한 원천 범죄 소계 열 중복 합산(상수 2배 스케일: `OLS R²·t·p-value` 불변, 회귀계수·절대 잔차·정규화 스케일 비례 반영) 사실 보존(후속 `job-platform-pipeline` 입력 스키마 검증 설계 동기로 연결)

## 빠른 실행
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install pandas numpy statsmodels scikit-learn seaborn matplotlib folium
cd Version02 && python preprocessing.py && python regression_analysis.py
```

## 디렉터리 구조
```text
├── Version02/            # 주소 정규화 전처리 · VIF/OLS/LassoCV/RidgeCV 회귀 · 실제-예측 잔차 지도
├── data/ · seoul.geojson # 서울시 25개 자치구 병합 데이터셋 및 행정경계 GeoJSON
└── output/               # 상관관계 히트맵 이미지 및 인터랙티브 잔차 지도 HTML
```
