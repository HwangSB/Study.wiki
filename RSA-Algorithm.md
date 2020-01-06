# 개요
모듈로 합동원리

공개키(Public Key)로 메시지를 암호화

개인키(Private Key or Secret Key)로 메시지를 복호화

# 코드(Rust)
## 모듈로 역
확장 유클리드 알고리즘을 사용

## 모듈로 거듭제곱
지수를 2진수로 변환하여 계산하는 빠른 모듈로 거듭제곱법을 사용

## 공개키/개인키 생성
공개키 (N, e)

개인키 (N, d)

![f1]

## 메시지 암호화
m = 'A' 일 때 ASCII 변환 -> 65

![f2]

## 메시지 복호화
![f3]

## 전체 코드
[코드 페이지로 이동](https://github.com/HwangSB/Study)

# 참고
[위키백과 - RSA 암호](https://ko.wikipedia.org/wiki/RSA_%EC%95%94%ED%98%B8)

[확장 유클리드 알고리즘](https://www.crocus.co.kr/1232)

[빠른 모듈로 거듭제곱법](https://ko.khanacademy.org/computing/computer-science/cryptography/modarithmetic/a/fast-modular-exponentiation)

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=d%20%3D%20e%5E%7B-1%7D%5C%2C%5Cbmod%5C%2C(p-1)(q-1)
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=c%20%3D%20m%5Ee%20%5C%2C%5Cbmod%5C%2C%20N
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=m%20%3D%20c%5Ed%20%5C%2C%5Cbmod%5C%2C%20N