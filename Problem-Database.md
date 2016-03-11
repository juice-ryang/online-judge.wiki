# DB는 사용하지 않는다. 내부 File System을 사용한다.
# 이 모든 건 /problems라는 폴더 안에 있다!
- 폴더 구조: 2-level /problemset/problem
    - Level 1: Problem set name
    - Level 2: Problem name
    - ex) /CT2015/w1p1
- 폴더에 들어가는 내용:
    - description.md: 문제 설명
    - %02d.in: %02d 번째 testcase input
    - %02d.out: %02d 번째 testcase console output (stdout이 아니다!)
    - ex)
    ```
    # description.md
    input int: 라는 console out을 통해 숫자를 하나 받아 출력하세요.
    ```
    ```python
    # ans.py
    i = int(input("input int: "))
    print("int is ", i)
    ```
    ```
    # 00.in
    3
    ```
    ```
    # 01.in
    14
    ```
    ```
    # 00.out
    input int: 3
    int is 3
    ```
    ```
    # 01.out
    input int: 14
    int is 14
    ```
