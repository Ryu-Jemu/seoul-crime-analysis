# seoul-crime-analysis

- **한 줄 요약**: 서울시 25개 자치구 환경·시설 변수와 총범죄 건수의 다중공선성·정규화 회귀 및 잔차 지도 분석
- **수행 시기 / 형태**: `2025.06` · 4인 팀 프로젝트(`'쿠킹'`) 및 개인 통계 심화 리팩터링(`Version02`)
- **핵심 스택**: `statsmodels` · `scikit-learn` · `Folium`

## 분석 시각화 및 실행 화면

| 서울시 25개 자치구 `실제 - 예측` 잔차 지도 (Folium) | 다중회귀 · 정규화 회귀(Lasso/Ridge) 분석 시각화 | 독립변수 상관관계 및 다중공선성 점검 결과 |
| :---: | :---: | :---: |
| <img src="docs/images/crime-residual-map.png" width="275" alt="서울시 25개 자치구 실제-예측 잔차 Choropleth 지도" /> | <img src="docs/images/crime-regression-viz.jpg" width="275" alt="회귀 계수 및 예측 적합도 비교 시각화" /> | <img src="result.png" width="250" alt="변수 간 상관관계 분석 결과" /> |

## 내 역할 및 수행 작업
- **역할**: 4인 팀 내 Python 통계 모델링·공간 시각화 전담 및 `Version02` 주소 정규화 재전처리·사후 통계 감사 단독 수행(초기 주제 정의 및 원천 CSV 수집은 팀원 분담)
- **수행 작업**
  - **자치구 키 정규화 재전처리(`Version02/preprocessing.py`)**: 도로명 주소 내 자치구명 정규식 추출, `cp949` 인코딩·천 단위 쉼표 파싱 및 전력 사용량 기반 가로등 대리 추정치 병합 파이프라인 구현
  - **다중공선성(`VIF`) 진단 및 회귀 비교(`Version02/regression_analysis.py`)**: `statsmodels` OLS 회귀·VIF 산출 및 `scikit-learn` `LassoCV`·`RidgeCV` 계수 안정성 비교 구현
  - **`실제 - 예측` 공간 잔차 지도(`output/crime_residual_map.html`)**: `seoul.geojson` 행정경계 위에 모형 과소·과대 추정 잔차를 중첩한 인터랙티브 Choropleth 지도 생성

## 핵심 기능
- **다중공선성 검증 기반 다중회귀**: 5개 독립변수(CCTV·인구·평균소득·유흥주점·가로등) 전 항목 `VIF < 5`(`1.10 ~ 2.61`) 확인 후 회귀 적합 수행
- **자치구별 모형 오차 공간 진단**: 상주인구 변수만으로는 포착되지 않는 주간 유동인구·상권 밀집 도심권(종로·중구·강남권 등)의 잔차 분포를 지도 위에서 시각 식별

## 문제 해결 과정 및 성과
- **이종 행정구역 표기·인코딩 불일치 해소 및 엄밀한 통계 해석 경계 확립**
  - **문제 및 원인**: 공공 CSV별 인코딩(`cp949`)과 자치구 표기 포맷 불일치로 병합 누락이 발생하고, `N = 25` 소표본에서 비유의 변수까지 인과로 과잉 해석할 위험 확인
  - **해결 과정**: 정규식 자치구 추출 파서로 25개 자치구 완전 병합을 달성하고 유의수준(`p < 0.05`)에 따라 통계적 유의 변수와 비유의 변수를 엄격히 분리
  - **검증 및 성과**: 25개 자치구 무누락 병합 및 `OLS R² = 0.843`(`Adj. R² = 0.801`, 인구 `p = 0.001`·유흥주점 `p < 0.001` 유의 / `CCTV p = 0.297` 비유의 구분) 도출
  - **통계 해석 및 사후 감사 경계**: `N = 25` 표본 내 적합도(`in-sample R²`) 경계와 가로등 대리 변수의 측정 오차를 구분하고, 사후 코드 감사에서 식별한 원천 범죄 소계 열 중복 합산(상수 2배 스케일: `OLS R²·t·p-value` 불변, 회귀계수·절대 잔차·정규화 스케일 비례 반영) 기록을 보존해 후속 `job-platform-pipeline` 입력 스키마 검증 설계 동기로 연결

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
└── output/ · docs/images/# 인터랙티브 잔차 지도 HTML 및 회귀·상관 시각화 캡처
```
