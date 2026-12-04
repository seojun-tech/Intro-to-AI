# Intro-to-AI

인공지능개론 수업 MATLAB·Python 실습 코드 모음. 주제별로 폴더를 나눴다.

| 폴더 | 주제 |
| --- | --- |
| [`knn_classification`](./knn_classification) | KNN 분류 — 직접 구현, 결정 경계 |
| [`naive_bayes_classification`](./naive_bayes_classification) | 나이브 베이즈 분류 — 베이즈 정리로 직접 구현, 정확도 계산, 직선/곡선 경계 |
| [`decision_tree_classification`](./decision_tree_classification) | 의사결정나무 분류 — 지니 불순도 직접 구현, 가지치기 |
| [`kmeans_clustering`](./kmeans_clustering) | K-means 군집화 — 직접 구현을 함수로 일반화, 계층적 군집, 공간 분리 |
| [`performance_evaluation`](./performance_evaluation) | 성능평가 (Python) — 혼동행렬, 정확도·민감도·특이도·정밀도·NPV·F1 계산(과제), FP/FN 해석 |
| [`regression`](./regression) | 회귀분석 — 최소제곱법(단순·중회귀), Stepwise 변수 선택, 마력 열 척도 문제 |
| [`ensemble`](./ensemble) | 앙상블 — 랜덤 포레스트 vs 단일 결정트리, AdaBoost 소득 분류, 불균형 데이터의 재현율 |
| [`pca_dimensionality_reduction`](./pca_dimensionality_reduction) | 차원축소 (PCA) — 공분산 행렬 직접 계산(Python), PC1·PC2로 랜덤 포레스트, pca_ex.m 정규화 오류 확인 |
| [`perceptron`](./perceptron) | 퍼셉트론 (Python) — 붓꽃 50개로 확장(과제), 엑셀에서 b 범위 찾기, 엑셀 값으로 시작 vs 난수 시작 학습 비교 |
| [`chain_rule_backprop`](./chain_rule_backprop) | 연쇄법칙·역전파 (Python) — 다중선형회귀 행렬 계산, 체인룰 1·2 순전파·역전파(과제), 수치 미분 검산 |

폴더 안에 `README.md`가 있는 곳은 파일별 설명과 결과 그림이 정리돼 있다.
