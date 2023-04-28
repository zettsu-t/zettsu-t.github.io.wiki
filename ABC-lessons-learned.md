# AtCoder Beginner Contest lessons learned

ABC 6,8問体制(126..最新)のD問題をだいたい解いたので、そこから得た教訓をまとめていきます。

## データ構造とアルゴリズム別

### グラフ

隣接行列ではなく辺の集合で、疎なグラフを表現する。

- 有向グラフは from頂点番号 - to頂点番号 で管理する。無向グラフは辺を双方向に張った有向グラフにすればよい。
- 辺はfrom頂点の番号をキー、to頂点と属性(辺の重みなど)を値とする、配列か連想配列にする。頂点数を `n` として以下のどれかを選ぶ。
  - 辺を読み込んだら変えないなら `std::vector<std::vector<ToNode>>` 。頂点番号は通常 1-based indexing なので、要素数は `n+1` 個にする。
  - 辺を後から減らしたいなら `std::map<Num, std::vector<ToNode>>` にする。あらかじめ頂点数を指定しない。
  - To頂点集合が `std::vector<ToNode>` なら後から `ToNode` をソートできる。 `vector` の代わりに `std::set<ToNode>` にすれば、辺を追加するごとに自動的にソートできる。要素にランダムアクセスするコストが $log(n)$ 倍になることに注意。

### 木の頂点をBFSで網羅する

頂点の数=辺の数+1かつ全部の頂点が連結なら、問題に明示されていなくても木である。

- 訪問する頂点とその順番をキュー(優先度キューではない)を使って管理する。
- キューに載せるのは辺の両端の頂点である。辺の訪問元(頂点番号: 根を訪問するときは-1など頂点番号になりえない値)、辺の訪問先(有効な頂点番号)、追加情報である。この追加情報に何を載せるかでさまざまな問題が解ける。
- 訪問元は無限ループ(今きた辺をすぐ逆にたどる)を避けるために使う
- キューの先頭は根の頂点にする。木の場合は、根はなんでもよくてとりあえず1固定で済むことが多い。
- 訪問先に隣接する頂点をキューの末尾に追加する。そうすることで根から近い頂点から順番に訪問する。
- 入力が木なら、その定義上ループはありえないのでループ検出は要らない。

追加情報に何を載せるかで、色々な問題が解ける。例えば根から各頂点までの距離を得たいなら、根は0、それ以外は訪問元の距離+1とする。以下は ABC 126-Dのコード片である。

```cpp
std::vector<Num> colors(n+1, 0);
std::queue<Candidate> candidates;
candidates.push(Candidate{-1, 1, 0});

while(!candidates.empty()) {
    // popするので参照ではなく値で受け取る
    const auto e = candidates.front();
    candidates.pop();
    const auto current = e.to;

    // 次の辺がなければ空集合
    for(const auto& node : edges[current]) {
        const auto& next = node.id;
        // 来た辺をすぐ戻らない
        if (next == e.from) {
            continue;
        }

        // この味付け次第で様々な問題が解ける
        const auto color = (node.weight + e.color) & 1;
        colors.at(next) = color;
        candidates.push(Candidate{current, next, color});
    }
}
```

## 問題別

### ABC 126-D

コードは[こちら](https://atcoder.jp/contests/abc126/submissions/41007241)。

- 入力が木なので、幅優先探索(BFS)を使えば頂点数の線形時間で解ける。根である頂点からBFSすれば、各頂点を根に近い順に訪問できる。ダイクストラ法は $log(N)$ 倍だけ時間が掛かるので使わない。
- 木の頂点をキューに載せるとき、訪問元の色を追加情報に載せる。 (辺の重さ+訪問元の色) の偶奇(and 1)を、訪問先の色にする。
- 根はどの頂点でもいい。わざわざ葉=次数が1の頂点を探す必要はない。

## コーディングスタイル

### インクルード文

あれこれ悩むくらいなら全部入りにする。一般的なC++のコーディングスタイルとしては歓迎されないが、一秒でも速く解くことが目的ならいいだろう。使わない定義があると警告が出たら余計なインクルード文を除く。

```cpp
#include <bits/stdc++.h>
#include <boost/multi_array.hpp>
#include <atcoder/all>
```

### 型

- 整数は `long long int` にして、別名をつける。32-bitでは表現できない整数があるので、ライブラリなどが `int` を要求するとき以外は  `long long int` (最低64-bit)にすると間違いが起きない。よく `ll` と略されるが、個人的には `Num` のようにユーザ定義型は大文字始まりの CamelCase にしたい(これは個人の好み)。
- 素数で割った値 (mod M) を格納する整数は `atcoder::modint1000000007` を使う。元となる素数は出題に従い、元を指定して型を定義するには `static_modint<1000000007>` と書く。非負の `int` と演算できる。
- `std::` を省略するとコンパイルエラーで悩むので、個人的には `using namespace std;` で`std::` を省略するのは好まない。タイピング量を減らすために `std::` を省略する人が多いのは確か(これも個人の好み)。

```cpp
namespace {
    using Num = long long int;
    using ModInt = atcoder::modint1000000007;
}
```

### 入出力

入力を `std::istream& is` から受け取り、 `std::ostream& os` に出力する。 `std::cin` から受け取り `std::cout` に出力しても問題ないが、ユニットテストを書くときに `std::istringstream` , `std::ostringstream` に差し替えられて便利である。タイピング量も減る。

```cpp
void solve(std::istream& is, std::ostream& os);
```

改行は `"\n"` にする。 `std::endl` は遅いので、出力ストリームのフラッシュが明示的に必要な時(ABC 299-Dなど)以外は使わない。

### STL

コンテナに有効な要素があるかどうか調べるのに、イテレータが `iter != arr.end()` の検査は煩雑で忘れやすいので書かないように工夫する。

`std::map<T> arr` の `arr[i]` は、要素がなければデフォルトコンストラクタが呼ばれる。よって to頂点を追加するときにfrom頂点が既にあるかどうかを `!= arr.end()` で確認する必要はない。To頂点を読み出したとき、要素がなければ空集合のコンテナなり整数0なりが返る。
