# 競プロ典型90問

緑diff(★4)までを速く解く練習です。解答時間は分未満切り捨て、誤答ペナルティは含みません。

## 001

コードは[こちら](https://atcoder.jp/contests/typical90/submissions/47358942) 。★4: 途中で諦めた。

二分探索

であることはすぐわかったが、何をしていいか鉄則本A77を読み返すまで全く分からなかった。右端を切りすぎないようにする。

## 002

コードは[こちら](https://atcoder.jp/contests/typical90/submissions/47377935) 。★3: 5分。

全探索

気を取り直して今度は全探索である。 $N$ が奇数なら何も出力しない。以下 $N$ が偶数とする。

`std::string` の辞書順で `(` < `)` なので、 $N/2$ 個の `(` に $N/2$ 個の `)` をつなげた文字列 $S$ を初期解とする。 $S$ を `std::next_permutation` で全探索する。 $S$ のうち正しいカッコ列は、先頭からの `)` の個数が `(` の個数以下のものである。これは $S$ を先頭から走査すれば分かる。

## 003

コードは[こちら](https://atcoder.jp/contests/typical90/submissions/47378543) 。★4: 19分。

木の直径

$N$ 頂点で $N-1$ 辺ですべての頂点間が到達可能なら木である。よって頂点間の距離の最大値が答えで、これは木の直径である。求め方は [こちら](https://algo-logic.info/tree-diameter/) にあるので、その通り実装する。木の直径を初めて実装したので、解答に20分掛かった。

スコアは木の直径に1足したもの(ループなので)である。

## 004

コードは[こちら](https://atcoder.jp/contests/typical90/submissions/47378754) 。★2: 5分。

重複を除く

$i$ 行目かつ $j$ 列目 の値は、 $i$ 行の合計 + $j$ 列の合計 - $A_{i,j}$ である。

## 007

コードは[こちら](https://atcoder.jp/contests/typical90/submissions/47378894) 。★3: 5分。

$A_i$ を昇順にソートして、それぞれの $b$ について $b \leq A_i$ なる最小の $i$ を `std::lower_bound` で求める。 $min(abs(A_i - b), abs(b - A_{i-1}))$ が答えである。ただし $i > N$ なら $abs(A_i - b)$ は無く、  $i = 1$ なら $abs(b - A_{i-1})$ は無い。

## 008

コードは[こちら](https://atcoder.jp/contests/typical90/submissions/47379127) 。★4: 6分。

DP

幾度となく見たDPである。 $DP[i][j]$ は、 $S$ の $i=1..N$ 文字目までみたときに、 `atcoder` の $j$ 文字目までを取る組み合わせの数である。

- $DP[][] = 0, DP[0][0] = 1$ で初期化する
- $DP[i+1][j] += DP[i][j]$ で一文字進める
- $s_i = j$ なら $DP[i][j]$ に $DP[i-1][j]$ を足す

## 010

コードは[こちら](https://atcoder.jp/contests/typical90/submissions/47379582) 。★2: 6分。

累積和

クラス1について、学籍番号 $i=1..N$ について累積和 $cumcum[0]$ を求める。属していないクラスについては0点とする。答えは $cumsum[0][R] - cumsum[0][L-1]$ である。クラス2も同様。

## 012

コードは[こちら](https://atcoder.jp/contests/typical90/submissions/47380211) 。★4: 22分。

Union-find木

マスがつながっているかどうかは、union-find木の連結成分かどうかで分かる。

- クエリ1についてマス $(r_i,c_i)$ を塗り、 $(r_i \pm 1,c_i \pm 1)$ が塗られていたら連結する
- クエリ2についてマス $(r_a,c_a)$ と $(r_b,c_b)$ が両方塗られていてかつ連結なら `Yes` 、そうでなければ `No` である

解の方針はすぐにたったが、なぜか実装を誤って時間が掛かった。

## 014

コードは[こちら](https://atcoder.jp/contests/typical90/submissions/47380524) 。★3: 4分。

貪欲法?

$|A_i - B_i| + |A_{i+1} - B_{i+1}| \leq |A_i - B_{i+1}| + |A_{i+1} - B_i|$ なので、 $A_i$ から $B_i$ に通うのが最適である。

## 016

コードは[こちら](https://atcoder.jp/contests/typical90/submissions/47381064) 。★3: 15分。

総当たり

$A > B > C$ に並び替えて置く。合計9999枚と解っているので、

- A は $a = 0..9999$ 枚を総当たりする。ただし $aA \leq N$ の範囲だけ調べる。
- B は $a = 0..(9999-a)$ 枚を総当たりする。ただし $aA + bB \leq N$ の範囲だけ調べる。
- C は $N - aA - bB$ から一意に求まる。ただし合計枚数が9999枚以下で、合計金額がきっちり $N$ になることが条件である。

DPにしようかどうか悩んでしまった。制約条件を上手く使う。

## 018

コードは[こちら](https://atcoder.jp/contests/typical90/submissions/47381934) 。★3: 14分。

素直に求める。

$L$ は半分、 $E$ は $T$ で割った余りとする。観覧車の始点からの角度は $rad = E/T$ なので、像を基準に観覧車の相対位置は $(tx,ty,tz) = (-X, sin(rad) \times L-Y, (1-cos(rad)) \times L)$ にある。求める角度は $arctan(tz / \sqrt{tx^2 + ty^2})$ である。

Degreeとradianの変換に悩んでしまった。

## 019

コードは[こちら](https://atcoder.jp/contests/typical90/tasks/typical90_s)。★6: 自力では解けなかった。

区間DP

鉄則本C18と同じである。初見では全く解けずに悔し涙を流した問題である。解法を知っているとはいえ、今なら30分で解ける。

コストは取り除く数の組に依存するが、組が同じならどういう順番で取り除いたかには影響しない。よって最終的には取り除く区間は全域になるが、全域になるまで連続した部分をどう組み合わせるかをDPで網羅すればよい。これをボトムアップに考える。 $A_i$ から連続する整数を除くことを考える。

- 最初は位置が2連続する整数 $[A_i, A_{i+1}] \quad for \quad 1 \leq i \leq n$ を除く
- 次に連続する4整数を除く。これは $[A_i, A_{i+1}], [A_{i+2}, A_{i+3}]$ か $[A_i, A_{i+3}], [A_{i+1}, A_{i+2}]$ のどちらかなので最小値を採用する。 $[A_i, A_{i+3}]$ はその場で計算し、残りは位置が2連続する整数を除くコストとして既に分かっている。
- 位置が $2w \geq 6$ 連続する整数を除く。これは以下の通り網羅できるので最小値を採用する。
  - 両端をつまむ $[A_i, A_{i+2w-1}], [A_{i+2}, A_{i+2w-2}]$ 。前者はその場で計算し、後者は既に求まっている。
  - 区間を分割する $1 \leq j \leq w$ なる各 $j$ について、 $[A_i, A_{i+2j-1}], [A_{2j}, A_{i+2w-1}]$ 。どちらも既に求まっている。

これまで調べた区間の幅を $2w$, 区間の左端の位置を $i$ として $DP[w][i]$ を更新すればよく、区間を分割する方法が $O(N)$ なので計算量は $O(N^3)$ である。答えは $DP[w][1]$ である。

## 020

コードは[こちら](https://atcoder.jp/contests/typical90/submissions/47382462) 。★3: 8分。

有効桁数53-bit浮動小数の罠

と思われるので64-bit整数の範囲で計算する。 $log_{2}a < b \times log_{2}c \Leftrightarrow 2^{log_{2}a} < 2^{log_{2}c \times b} \Leftrightarrow a < c^b$ に変換し、 $c^b$ を整数演算で( `std::pow` を使わずに)計算する。

$x^{y \times z}$ は ${x^y}^z$ である。うっかり $x^{y+z}$ にしてしまった。

## 022

コードは[こちら](https://atcoder.jp/contests/typical90/submissions/47404490) 。★2: 1分。

$A,B,C$ の最大公約数 $g$ が、立方体の大きさである。 $A$ を $g$ にするには、 $A/g-1$ 回切ればいい。 $B,C$ も同様である。

## 024

コードは[こちら](https://atcoder.jp/contests/typical90/submissions/47404751) 。★2: 5分。

$A,B$ の絶対値の差の和 $d$ を取る。 $d > k$ なら `No` である。 $d \leq k$ が奇数なら `No` 、偶数なら `Yes` である。

## 026

コードは[こちら](https://atcoder.jp/contests/typical90/submissions/47406508) 。★2: 43分。

鳩の巣原理

木の頂点を赤と黒で互い違いに塗る。どの頂点から塗ってもよい。赤と黒で塗った頂点は隣り合わない。赤い頂点と黒い頂点のどちらか一方は $N/2$ 個以上あるはずなので、それらを列挙する。

木は二部グラフにできることを知っていると冷静になれる。





## 027

コードは[こちら](https://atcoder.jp/contests/typical90/submissions/47413039)  。★2: 1分。

$S_i$ が既に存在するかどうかを `std::set<std::string>` で管理する。

## 028

コードは[こちら](https://atcoder.jp/contests/typical90/submissions/47413077)  。★4: 8分。

[二次元いもす法](https://imoz.jp/algorithms/imos_method.html) そのままである。

## 032

コードは[こちら](https://atcoder.jp/contests/typical90/submissions/47413137)  。★3: 11分。

$N=10$ なので、すべての順列を調べる。ある順列について、仲が悪い選手の並びが無いものについて、最小タイムを求める。

```r
factorial(10)
## [1] 3628800
```

## 033

コードは[こちら](https://atcoder.jp/contests/typical90/submissions/47413190)  。★2: 8分。

定義により $H,W=1$ なら不適切にならない。それ以外は先頭を1行目、1列目と数えて、偶数行と偶数列とを点灯せず、奇数行かつ奇数列のみ点灯する場合が答えである。

## 034

コードは[こちら](https://atcoder.jp/contests/typical90/submissions/47413407)  。★4: 30分。

デバッグに苦しんだ。 `std::multiset::size()` は要素の数、 `std::map::size()` はキーの数なので混同しない。それと `std::map::operator[]` はデフォルトコンストラクタで作った値(0)が格納されたキーを作ってしまう。つまり

```cpp
if ((size < k) || ((size == k) && (xs[d] != 0))) {}
```

はキー `d` が増えてしまうので、

```cpp
if ((size < k) || ((size == k) && (xs.find(d) != xs.end()))) {}
```

と書かなければならない。
