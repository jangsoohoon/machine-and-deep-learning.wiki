### np.array
```
x = np.array([1, 2, 3, 4])
y = np.array([[2, 3, 4],[1, 2, 5]])
```
### np.arange
```
np.arange(10)
np.arange(1, 10) ==> 1, 2, 3, 4, 5, 6, 7, 8, 9
np.arange(1, 10, 2) ==> 1, 3, 5, 7, 9
```

### np.ones, np.zero
```
np.ones((4,5)) ==> type should be tuple
np.zeros((4,5))
```

### np.empty, np.full
```
np.empty((2,3)) => 초기화 되지 않는 데이타
np.full((2,3),7) => 7로 set
```
### np.eye 단위 행렬 생성
```
np.eye(5) ==> 5행 5열 행렬에서 대각선만 1이고 나머진 0
```

### np.linspace 그래프그릴때 x축 좌표를 균등하게 할때
```
np.linspace(1, 10, 3) ==> 1, 5.5, 10 리스트 개수는 3이고 1~10 중에 숫자사이 간격이 같은 3개
```

#### np.random
### np.random.rand
```
np.random.rand(2,3) ==> 0 과 1사이의 랜덤한 값 생성
```
### randn normal distribution (정규분표), 정규분포로 샘플링된 램덤 ndarray 생성
```
np.random.randn(3,4)
```

### randint 특정 정수사이에서 랜덤하게 샘플링
```
np.random.randint(1, 100, size=(3, 5))
```

### seed 램덤한 값을 동일하게 다시 생성하고자 할때
```
np.random.seed(100)
np.random.randn(3,4) seed 함수를 호출하고 randn 을 호출하면 이전에 호출된 동일한 값이 나온다
```
### choice 주어진 1차원 ndarray로 부터 랜덤으로 샘플링, 정수가 주어진 경우 np.arange(해당숫자) 로 간주
```
x = np.array([1, 2, 3, 1.5, 2.6, 4.9])
np.random.choice(x, size(2,2))
# replace = True => 중복 허용
```

### uniform, normal
```
np.random.uniform(1.0, 3.0, size(4,5))
np.random.normal(size=(3, 4))
```






