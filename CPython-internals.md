### Interpreter and source code overview - Lecture 1 
* 바이트 코드로 컴파일한 다음, 바이트 코드를 인터프리터가 해석함.
* 컴파일 과정이 보이지 않을 뿐 존재함.

코드 구조
```
# 2.7.x 기준
Include/
Objects/ # 파이썬 객체
Python/ # 인터프리터
Lib/ # 표준 라이브러리 (C 구현)
Modules/ # 모듈 (python 구현)
```
### Opcodes and main interpreter loop - Lecture 2 

```
# 실제 파일 이름, 로그나 디버깅시 출력하는 파일명, 명령어
>>> c = compile('test.py', 'test.py', 'exec')
>>> c # 코드 객체
<code object <module> at 0x10e72e330, file "test.py", line 1>
>>> [byte for byte in c.co_code]
['e', '\x00', '\x00', 'j', '\x01', '\x00', '\x01', 'd', '\x00', '\x00', 'S']
>>> [ord(byte) for byte in c.co_code] # ascii 코드로 변환
[101, 0, 0, 106, 1, 0, 1, 100, 0, 0, 83]
```





