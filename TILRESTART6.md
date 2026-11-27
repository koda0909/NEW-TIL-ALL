TILRESTART 06
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
train_test_split : 데이터를 학습용과 테스트용으로 나누는 함수
StandardScaler : 데이터의 크기와 단위를 표준화하는 도구

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.3, random_state=42, stratify=y
)
X	입력 데이터 (공부시간 등)
y	정답 데이터 (합격 여부 등)
X_train	학습에 사용할 입력 데이터
X_test	테스트에 사용할 입력 데이터
y_train	학습에 사용할 정답
y_test	테스트에 사용할 정답
test_size=0.3	전체 데이터 중 30%를 테스트용으로 사용
random_state=42	실행할 때마다 동일하게 분할
stratify=y	합격과 불합격 비율을 비슷하게 유지

scaler = StandardScaler()   
표준화를 담당하는 객체를 만듭니다.

X_train_scaled = scaler.fit_transform(X_train)
fit() : 평균과 표준편차를 계산함
transform() : 계산한 값을 이용해 데이터를 변환함
fit_transform() : 두 작업을 한 번에 수행함
표준화하면 데이터의 평균은 0, 표준편차는 1이 되도록 조정함

X_test_scaled = scaler.transform(X_test)
테스트 데이터도 표준화함
여기서는 fit_transform()이 아니라 transform()만 사용함
이유는 학습 데이터에서 계산한 평균과 표준편차를 그대로 사용해야 테스트 데이터가 학습 과정에 영향을 주지 않기 때문

print(f"학습 {len(X_train)}명, 테스트 {len(X_test)}명")
len() : 
데이터의 개수를 확인함
f-string : 문자열 안에 변수 값을 넣는다

print(f"첫 학습 학생의 공부시간: {X_train.iloc[0, 0]} 시간")
iloc[0, 0] : 첫 번째 행, 첫 번째 열
X_train : 학습 데이터
첫 번째 학습 학생의 공부시간을 출력gka

print(f"표준화 값: {X_train_scaled[0,0]:.2f}")
X_train_scaled[0,0] : 표준화된 데이터의 첫 번째 행, 첫 번째 열
:.2f : 소수점 둘째 자리까지 출력함