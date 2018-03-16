
1. for loop가 b번 만큼 반복하고 하나의 for loop의 시간복잡도는 O(1), 따라서 O(b)

2. 재귀함수가 b - 1 번 호출되고 있으므로 O(b)

3. 코드에 반복적인 연산이나 재귀호출이 없음, 상수 시간에 작동 O(1)

4. while 문 안에서 sum 이 한번에 b 만큼 증가하기 때문에 반복횟수는 a / b, O(a / b)

5. 입력의 수가 한번 재귀호출에 절반이 줄어듬, O(logN)

6. for loop 가 sqrt(N)번 반복하고 하나의 for loop 시간복잡도는 O(1), O(sqrt(N))

7. 최악의 경우는 이진 탐색 트리가 한쪽으로만 자란 경우, O(N)

8. 일반 이진 트리의 순회 방법(전위, 후위, 중위)을 통해 특정 값을 찾아야함, O(N)

9. for loop가 copyArray에서 array.length 번 반복하고, 그 루프 안에 또 copy.length 번 for 문이 반복하고 있음,
   copy.length 는 상수가 아닌 array.length 가 크면 클수록 증가, O(N^2)

10. 밑이 10인 logN 번 만큼 반복한다고 생각했음, 시간복잡도에서 log의 밑은 의미가 없으므로 O(logN)

11. 너무 헷갈렸음, 한번의 루프에 재귀를 (26 = c)번 돌고, 이 작업을 (remaining = k) 번 반복함,
    이렬 경우 총 재귀 함수는 26^remaining 번 수행함, 그리고 마지막 재귀에서 remaing 번 루프를 돌고 있음
    따라서 O(c^k*k)

12. 합병정렬(O(blogb))을 수행한 후 이진탐색(logb)을 a번 수행하고 있음, O(blogb + alogb)