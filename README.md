# 동전 교환기 (Java Swing)

2026-2 문제해결및실습:Java (2분반) 11장 실습 과제

금액을 입력하고 **계산** 버튼을 누르면 오만원권, 만원권, 천원권, 500원, 100원, 50원, 10원, 1원짜리 동전 순서로, 큰 단위부터 몇 개씩 필요한지 보여 준다.

## 실행
```
javac -encoding UTF-8 -d bin src/MoneyChangerFrame.java
java -cp bin MoneyChangerFrame
```

## 구현 내용
- `setLayout(null)`로 배치관리자를 없애고 컴포넌트 위치를 직접 지정
- 계산 버튼에 `ActionListener`를 달아 `money / unit[i]`로 개수, `money % unit[i]`로 남은 금액 계산
- **추가 기능**: 숫자가 아니거나 음수를 입력하면 경고창을 띄우고 입력칸을 비움 (`try-catch`로 `NumberFormatException` 처리)

## 예시
| 입력 | 오만원 | 만원 | 천원 | 500원 | 100원 | 50원 | 10원 | 1원 |
|---|---|---|---|---|---|---|---|---|
| 123456 | 2 | 2 | 3 | 0 | 4 | 1 | 0 | 6 |

## 파일
- `src/MoneyChangerFrame.java` : 소스 코드
- `docs/` : 실습 보고서
