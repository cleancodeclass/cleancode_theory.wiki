## Complexity (복잡도)
소스코드 내의 분기분, 반복문 등을 계산식을 통해 정량적으로 산출하는 Sotfware 품질 측정 지표.

**1. Cyclomatic Complexity**
   * McCabe는 10 이하로 유지하라고 권고 (1976년)
     - 분기문, 반복문 (if, for, while 등)에 의해 구분되는 실행 경로의 가지 수
     - 계산식 = E - N + 2P
     - 예제 = 9 - 8 + (2*1) = 3
     ![1](https://user-images.githubusercontent.com/42139382/58444777-9fc0b580-8134-11e9-9dad-32ae598d738a.png)
     ![1](https://user-images.githubusercontent.com/42139382/58444944-5b81e500-8135-11e9-8e8e-ed57d257e66f.png)
     
     - 예제 = 6 - 6 + (2*1) = 2
     ![1](https://user-images.githubusercontent.com/42139382/58444537-ab5fac80-8133-11e9-9e15-2c00097bc27a.png)

   * PMD
     - 1-4 (low)
     - 5-7 (moderate)
     - 8-10 (high)
     - 11+ (very high)로 구분 (임계치: 10)

   * Microsoft
     - 임계치 15
     - 10 이상 refactoring 고려 대상
  
   * SDS 사내 표준은 20

   * References
     - https://en.wikipedia.org/wiki/Cyclomatic_complexity
     - https://blogs.grammatech.com/your-cyclomatic-complexity-may-be-wrong

**2. NPath Complexity**
   * 실행경로의 수를 수치로 표현하는 이론이다
   * 조건의 분기마다 지수적으로 수치가 높아진다
   * 기본값은 200 임(N = 8 → 256)

**3. Modified Cyclomatic Complexity**

**4. Strict Cyclomatic Complexity**

**5. Cognitive Complexity**

**6. SonarQube Complexity 산정반식**


