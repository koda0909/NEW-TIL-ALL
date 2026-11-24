TILRESTART 4

import numpy as np
import pandas as pd
import seaborn as sns  # 통계 그래프 라이브러리
import matplotlib.pyplot as plt

numpy : 숫자를 계산하는 도구
pandas : 엑셀처럼 데이터를 관리하는 도구
seaborn : 통계 데이터를 보기 좋게 그래프로 만드는 도구
matplotlib : 그래프의 크기, 제목, 축 등을 설정하는 도구

fig, ax = plt.subplots(figsize=(6, 3))

plt.subplots() : 그래프를 생성하는 함수
fig : 그래프 전체 영역(도화지)을 의미함
ax : 실제 그래프가 그려지는 영역을 의미함
figsize=(6, 3) : 그래프의 가로 6인치, 세로 3인치 크기를 설정
fig는 도화지, ax는 그림을 그리는 공간이라고 기억하시면 편할듯하다


