エラストテネスの篩を用いた、効率的な素因数分解。

(計算量)

- 準備 : <img src="https://latex.codecogs.com/gif.latex?O(n \log \log n) \simeq O(n)" />
- 計算 : $`O(\log(n))`$

(条件)

- $`n \le 10^6`$ 程度

## アルゴリズム
1. その整数の最小の素因数を格納した配列 `primes` を作成する。(Sieve of Eratosthenes)
2. それを用いて素因数分解する。

## 実装
素因数分解は `map` で管理すると楽。

```cpp
vi sieve(int n) {
    vi primes(n + 1);
    iota(primes.begin(), primes.end(), 0);

    for (int i = 2; i * i <= n; ++i) {
        if (primes[i] < i) { continue; }
        for (int j = i * i; j <= n; j += i)
            if (primes[j] == j) { primes[j] = i; }
    }
    return primes;
}

map<int, int> factorize(const vi& primes, ll n) {
    map<int, int> fac;
    while (n > 1) {
        ++fac[primes[n]];
        n /= primes[n];
    }
    return fac;
}
```