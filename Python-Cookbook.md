### 4.16 Replacing Infinite while Loops with an Iterator
```python
CHUNKSIZE = 8192
def reader(s):
  while True:
    data = s.recv(CHUNKSIZE)
    if data == b'':
      break
    process_data(data)
```
iter() 는 인자없는 함수와 종료조건을 받는다.

데이터를 읽고, 파일 끝인지 체크하는 로직을 iter() 로 합칠 수 있음.
```python
def reader(s):
  for chunk in iter(lambda: s.recv(CHUNKSIZE), b''):
    process_data(data)
```
