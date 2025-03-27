C 언어의 주요 문법을 간단히 정리해 드리겠습니다. C 언어는 구조적이고 절차적인 프로그래밍 언어로, 기본적인 문법부터 시작해서 주요 기능들을 설명하겠습니다.

### 1. **변수 선언과 자료형**
C 언어에서 변수를 사용하려면 먼저 자료형을 지정하고 선언해야 합니다.

```c
int a;        // 정수형 변수 a 선언
float b;      // 실수형 변수 b 선언
char c;       // 문자형 변수 c 선언
```

- `int`: 정수형
- `float`: 실수형
- `char`: 문자형

### 2. **입출력**
입출력 함수는 주로 `printf`와 `scanf`를 사용합니다.

```c
#include <stdio.h>

int main() {
    int x;
    printf("Enter a number: ");
    scanf("%d", &x);    // 입력 받은 값을 x에 저장
    printf("You entered: %d", x);   // x 값을 출력
    return 0;
}
```

- `printf`: 콘솔에 출력
- `scanf`: 콘솔로부터 입력 받기

### 3. **조건문**
조건문에는 `if`, `else if`, `else`, `switch`가 사용됩니다.

#### `if` 문
```c
if (조건) {
    // 조건이 참일 때 실행되는 코드
} else {
    // 조건이 거짓일 때 실행되는 코드
}
```

#### `switch` 문
```c
switch (x) {
    case 1:
        printf("x is 1");
        break;
    case 2:
        printf("x is 2");
        break;
    default:
        printf("x is neither 1 nor 2");
}
```

### 4. **반복문**
반복문에는 `for`, `while`, `do while`가 있습니다.

#### `for` 문
```c
for (int i = 0; i < 5; i++) {
    printf("%d\n", i);
}
```

#### `while` 문
```c
int i = 0;
while (i < 5) {
    printf("%d\n", i);
    i++;
}
```

#### `do while` 문
```c
int i = 0;
do {
    printf("%d\n", i);
    i++;
} while (i < 5);
```

### 5. **배열**
배열은 같은 타입의 데이터를 여러 개 저장할 수 있는 자료형입니다.

```c
int arr[5] = {1, 2, 3, 4, 5};  // 크기가 5인 정수 배열 선언
printf("%d", arr[2]);           // 배열의 세 번째 요소 출력 (3)
```

### 6. **함수**
함수는 코드의 재사용성을 높이고 프로그램을 구조화하는 데 사용됩니다.

#### 함수 선언
```c
int add(int a, int b);  // 함수의 프로토타입 선언
```

#### 함수 정의
```c
int add(int a, int b) {
    return a + b;
}
```

#### 함수 호출
```c
int result = add(3, 5);  // 함수 호출
```

### 7. **포인터**
포인터는 변수의 메모리 주소를 저장하는 변수입니다.

```c
int x = 10;
int *ptr = &x;   // x의 주소를 ptr에 저장
printf("%d", *ptr);  // ptr이 가리키는 값을 출력 (10)
```

- `&`: 변수의 주소를 구하는 연산자
- `*`: 포인터가 가리키는 값을 얻는 연산자

### 8. **구조체**
구조체는 여러 개의 서로 다른 자료형을 하나로 묶을 수 있는 자료형입니다.

```c
struct Person {
    char name[50];
    int age;
};

struct Person p1 = {"Alice", 30};
printf("%s is %d years old", p1.name, p1.age);
```

### 9. **주석**
주석은 코드에 설명을 추가하는 데 사용됩니다.

```c
// 한 줄 주석
/*
   여러 줄 주석
*/
```

### 10. **메모리 관리 (동적 메모리 할당)**
C에서는 `malloc`, `calloc`, `free` 등을 사용하여 동적으로 메모리를 관리할 수 있습니다.

```c
int *ptr = (int*)malloc(sizeof(int) * 10);  // 10개의 정수를 저장할 수 있는 메모리 할당
free(ptr);  // 동적 메모리 해제
```

### 11. **파일 입출력**
파일을 읽거나 쓸 때 `fopen`, `fprintf`, `fscanf`, `fclose` 등을 사용합니다.

```c
FILE *f = fopen("file.txt", "w");
fprintf(f, "Hello, world!");
fclose(f);
```

### 12. **비트 연산자**
비트 단위로 연산을 수행하는 연산자입니다.

```c
int a = 5;  // 0101
int b = 3;  // 0011
int result = a & b;  // 비트 AND 연산 (1)
result = a | b;  // 비트 OR 연산 (7)
result = a ^ b;  // 비트 XOR 연산 (6)
result = ~a;     // 비트 NOT 연산 (~0101 = 1010)
```

---

이 외에도 C 언어에는 많은 고급 기능이 있지만, 기본적인 문법은 위와 같습니다. 각 기능에 대해 더 알고 싶으면 추가로 질문해 주세요!