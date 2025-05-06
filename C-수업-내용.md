# 연산자

### 산술연산자
- `+` 덧셈
- `-` 뺄셈
- `*` 곱셈
- `/` 나눗셈
- `%` 나머지 연산자

### 비교연산자
- `==` 같다
- `!=` 같지 않다
- `<=` 작거나 같다
- `>=` 크거나 같다
- `<` 작다
- `>` 크다

### 단항연산자
- `++` 변수 값을 1 증가 (전위 ++a, 후위 a++)
- `--` 변수 값을 1 감소 (전위 --a, 후위 a--) 

### 논리연산자
- `&&` and
- `||` or
- `!` not

### 수치의 형식
- 정수
   - char / 1Bite
 
   - short / 2Bite

   - int / 4Bite

   - long / 4Bite

- 실수
   - Float / 4Bite

   - double / 8Bite



---
# if문
### 예시
```cpp
#include <stdio.h>
int main()
{
    if (1) //c ++에서만 가능 1=참 0=거짓
    {
        printf("hello true\n");
    }
    if (0) //c ++에서만 가능 1=참 0=거짓
    {
        printf("hello false\n");
    }
}
```
### 실행 결과
```
hello true
```
아무 조건이 없기 때문에 참의 결과를 표시



---
# 반복문

### For문 예시
```cpp
#include <stdio.h>
int main()
{
    for (int i = 1; i <= 5; ++i) // for (초기화(1회 한정); 조건문; 증가문)
    {
        printf("hello\n");
    }
}
```
### 실행 결과
```
hello
hello
hello
hello
hello
```







