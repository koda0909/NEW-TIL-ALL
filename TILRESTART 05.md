TILRESTART 05 선형회귀
import pandas as pd
import matplotlib.pyplot as plt
# 선형회귀 모델 임포트
from sklearn.linear_model import LinearRegression
데이터를 분석하고 그래프를 그리며 선형회귀 모델을 학습시키기 위해 필요한 기능들을 미리 불러오는 것

plt.rcParams["font.family"] = "Malgun Gothic" 한글 고딕 설정법(윈도우버전 맥은 다르다고 함)

# 입력 데이터 (피쳐: Feature)
X = df[["hours"]]   # 공부시간

# 출력 데이터 (Target) : 1차원 - 정답 : 종속변수
y = df["scores"]    # 시험점수

X = 문제를 풀기 위해 주는 입력값 (공부시간)
y = 모델이 맞혀야 하는 정답 (시험점수)
Feature = 특징 또는 입력 데이터
Target = 목표 또는 예측할 정답 데이터
한마디로 공부시간을 보고 시험점수를 예측하도록 데이터를 나누는 코드

sgd = SGDRegressor(
    loss="squared_error",      # 제곱 오차 기반 손실함수
    learning_rate="constant",  # 학습률을 일정하게 유지
    eta0=0.01,                 # 초기 학습률
    max_iter=1000,             # 학습횟수 fit() 반복 회수
    shuffle=False,             # 학습데이터 섞지 않음
    random_state=42            # 난수 시드 설정
)

loss="squared_error"	    제곱 오차 손실함수	예측값과 실제값의 차이를 제곱해서 계산
learning_rate="constant"    일정한 학습률       학습하는 동안 학습률을 바꾸지 않음
eta0=0.01	                초기 학습률         한 번에 수정하는 정도를 0.01로 설정
max_iter=1000	            최대 반복 횟수	    최대 1,000번 반복 학습
shuffle=False	            데이터 섞기 여부	학습 데이터를 섞지 않음
random_state=42	            난수 시드	        동일한 조건에서 결과를 재현하기 위한 설정