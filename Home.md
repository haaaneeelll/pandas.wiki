인덱스 변경

```python
import pandas as pd

# 기존 데이터프레임 생성
df = pd.DataFrame({'A': [1, 2, 3], 'B': [4, 5, 6], 'C': [7, 8, 9]})

# 새로운 인덱스 리스트
new_index = ['B', 'C', 'A']

# 인덱스 수정
df_reindexed = df.reindex(new_index)

print(df_reindexed)

```

