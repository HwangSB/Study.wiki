# 개요
모듈로 합동원리

공개키(Public Key)로 메시지를 암호화

개인키(Private Key or Secret Key)로 메시지를 복호화

# 코드(Rust)
## 키 지정
p, q, n, e를 선언
```rust
fn main() {
    let p = 61;
    let q = 53;
    let n = p * q;
    let e = 17;
    println!("N = {} x {} = {}, e = {}", p, q, n, e);
}
```
>```
>N = 61 x 53 = 3233, e = 17
>```

## 모듈로 역
확장 유클리드 알고리즘을 사용
```rust
fn modular_inverse(a: i128, b: i128) -> i128 {
    let mut s = vec![1, 0];
    let mut t = vec![0, 1];
    let mut r = vec![a, b];
    let mut q = Vec::new();

    loop {
        let r1 = r[r.len() - 1];
        let r2 = r[r.len() - 2];
        
        q.push(r2 / r1);
        r.push(r2 % r1);

        if r[r.len() - 1] == 0 {
            break;
        }

        let s1 = s[s.len() - 1];
        let s2 = s[s.len() - 2];

        let t1 = t[t.len() - 1];
        let t2 = t[t.len() - 2];

        let q1 = q[q.len() - 1];
        s.push(s2 - s1 * q1);
        t.push(t2 - t1 * q1);
    }

    if s[s.len() - 1] < 0 {
        return s[s.len() - 1] + b;
    }
    else if s[s.len() - 1] == 0 {
        return 1;
    }
    else {
        return s[s.len() - 1] + b;
    }
}
```

## 공개키/개인키 생성
공개키 (N, e)

개인키 (N, d)

![f1]
```rust
fn main() {
    // --<snip>--
    let d = modular_inverse(e, (p - 1) * (q - 1));
    println!("public key: {}, {}", n, e);
    println!("private key: {}, {}", n, d);
}
```
>```
>public key: 3233, 17
>private key: 3233, 2753
>```

## 메시지 암호화
m = 'A' 일 때 ASCII 변환 -> 65

![f2]
```rust
fn main() {
    // --<snip>--
    let encrypt_message = i128::pow(65, e as u32) % (p * q);
    println!("65 is encrypted -> {}", encrypt_message);
}
```
>```
>65 is encrypted -> 2790
>```

## 메시지 복호화
![f3]
```rust
fn main() {
    // --<snip>--
    let decrypt_message = i128::pow(encrypt_message, d as u32) % (p * q);
    println!("{} is decrypted -> {}", encrypt_message, decrypt_message);
}
```
>```
>thread 'main' panicked at 'attempt to multiply with overflow', /rustc/73528e339aae0f17a15ffa49a8ac608f50c6cf14\src\libcore\num\mod.rs:1840:28
>note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace.
>error: process didn't exit successfully: `target\debug\hello_world.exe` (exit code: 101)
>```
overflow 에러... 아래 참고에 있는 빠른 모듈로 거듭제곱법을 쓰면 될거같지만 다음에 하는걸로!

## 전체 코드
<details>
  <summary>펼치기</summary>

```rust
fn modular_inverse(a: i128, b: i128) -> i128 {
    let mut s = vec![1, 0];
    let mut t = vec![0, 1];
    let mut r = vec![a, b];
    let mut q = Vec::new();

    loop {
        let r1 = r[r.len() - 1];
        let r2 = r[r.len() - 2];
        
        q.push(r2 / r1);
        r.push(r2 % r1);

        if r[r.len() - 1] == 0 {
            break;
        }

        let s1 = s[s.len() - 1];
        let s2 = s[s.len() - 2];

        let t1 = t[t.len() - 1];
        let t2 = t[t.len() - 2];

        let q1 = q[q.len() - 1];
        s.push(s2 - s1 * q1);
        t.push(t2 - t1 * q1);
    }

    if s[s.len() - 1] < 0 {
        return s[s.len() - 1] + b;
    }
    else if s[s.len() - 1] == 0 {
        return 1;
    }
    else {
        return s[s.len() - 1] + b;
    }
}

fn main() {
    let p = 61;
    let q = 53;
    let n = p * q;
    let e = 17;
    println!("N = {} x {} = {}, e = {}", p, q, n, e);

    let d = modular_inverse(e, (p - 1) * (q - 1));
    println!("public key: {}, {}", n, e);
    println!("private key: {}, {}", n, d);

    let encrypt_message = i128::pow(65, e as u32) % (p * q);
    println!("65 is encrypted -> {}", encrypt_message);

    let decrypt_message = i128::pow(encrypt_message, d as u32) % (p * q);
    println!("{} is decrypted -> {}", encrypt_message, decrypt_message);
}
```
>```
>N = 61 x 53 = 3233, e = 17
>public key: 3233, 17
>private key: 3233, 2753
>65 is encrypted -> 2790
>thread 'main' panicked at 'attempt to multiply with overflow', /rustc/73528e339aae0f17a15ffa49a8ac608f50c6cf14\src\libcore\num\mod.rs:1840:28
>note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace.
>error: process didn't exit successfully: `target\debug\hello_world.exe` (exit code: 101)
>```

</details>

# 참고
[위키백과 - RSA 암호](https://ko.wikipedia.org/wiki/RSA_%EC%95%94%ED%98%B8)

[확장 유클리드 알고리즘](https://www.crocus.co.kr/1232)

[빠른 모듈로 거듭제곱법](https://ko.khanacademy.org/computing/computer-science/cryptography/modarithmetic/a/fast-modular-exponentiation)

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=d%20%3D%20e%5E%7B-1%7D%5C%2C%5Cbmod%5C%2C(p-1)(q-1)
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=c%20%3D%20m%5Ee%20%5C%2C%5Cbmod%5C%2C%20N
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=m%20%3D%20c%5Ed%20%5C%2C%5Cbmod%5C%2C%20N