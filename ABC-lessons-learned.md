# AtCoder Beginner Contest lessons learned

ABC 6,8問体制(126..最新)のD問題をだいたい解いたので、そこから得た教訓をまとめていきます。

## データ構造とアルゴリズム別

### 配列を空白区切りで出力する

```cpp
for(Num i{1}; i<=n; ++i) {
    os << answer.at(i);
    if (i == n) {
        os << "\n";
    } else {
        os << " ";
    }
}
```

### 組み合わせ

n個からk個を選ぶ組み合わせ(n choose k)は、以下の通り計算する。なお 0 choose 0 は1である。

```cpp
#include <atcoder/all>
using Num = long long int;
using ModInt = atcoder::modint1000000007;

ModInt calc_combi(Num n, Num k) {
    if (n < k) {
        return 0;
    }

    ModInt n_combi = 1;
    for(Num i{1}; i<=k; ++i) {
        n_combi *= (n + 1 - i);
    }

    for(Num i{1}; i<=k; ++i) {
        n_combi /= i;
    }

    return n_combi;
}
```

### 素数判定

ToDo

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
- キューの先頭は根の頂点にする。木の場合は、根はなんでもよくてとりあえず1番頂点に固定して済むことが多い。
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

コードは[こちら](https://atcoder.jp/contests/abc126/submissions/41007241)

- 入力が木なので、幅優先探索(BFS)を使えば頂点数の線形時間で解ける。根である頂点からBFSすれば、各頂点を根に近い順に訪問できる。ダイクストラ法は $log(N)$ 倍だけ時間が掛かるので使わない。
- 木の頂点をキューに載せるとき、訪問元の色を追加情報に載せる。 (辺の重さ+訪問元の色) の偶奇(and 1)を、訪問先の色にする。
- 根はどの頂点でもいい。わざわざ葉=次数が1の頂点を探す必要はない。

### ABC 127-D

コードは[こちら](https://atcoder.jp/contests/abc127/submissions/41007732)

- すべての操作終了後の結果だけ解答すればよいので、操作ごとに状態を更新をする必要はない。いわゆるクエリ先読みと同じ。
- カードを削除したり置き換えたりするコストが高そうなので、これらの操作を無くしたい
- $A_i < C_j$ なら、 $C_j$ が選ばれて $A_i$​ は選ばれない。ここから「N枚のカードに書かれた整数の合計の最大値」を「降順に上位N枚選んだカードに書かれた整数の合計の最大値」と読み替える。そうすれば $C_j$ に隠された $A_i$ は無視できる。これでカードを削除せずに済む。
- ただしBが大きいので、CをB枚Aに追加する操作をM回やると、TLEかMLEするかもしれない。よって $C_j$ の降順にN枚以上までAに追加する。Cを余分にAに追加してもどのみち小さいカードは選ばれないので、ざっくり実装して構わない。
- CをB枚というのは、きちんとしたコードなら構造体とメンバと比較演算子を定義すべきである。しかし比較演算子を定義する時間がもったいない早解きなら、 `std::tuple` を使うと辞書順の比較演算子がついてくる。

### ABC 129-D

コードは[こちら](https://atcoder.jp/contests/abc129/submissions/41008266)

- 4,000,000マスなので、一マス $O(log(max(H,W)))$ の探索コストならTLEしない
- あるマスの光線が障害物に当たるかどうかは、 `std::upper_bound` で分かる
- 障害物に当たらずグリッドを突き抜けてしまうと、イテレータを `begin()` , `end()` と比較するのがめんどくさい。なので番兵としてグリッドの外周を障害物で囲っておく。番兵を使うことを覚えておきたい。

### ABC 130-D

コードは[こちら](https://atcoder.jp/contests/abc130/submissions/41008913)

- まず累積和 cumsum を取る、と勘づく
- $cumsum(a_2 ... a_i)$ = $cumsum(a_1 ... a_i) - a_1$ なので、部分列の開始点をずらしていけば部分列の cumsum を更新できる。なので部分列の総当たりは避けられる。
- 実際には cumsum を更新する代わりに、部分和を取る区間より左も含めた cumsum + k 以上になる a の位置を探す。累積和は部分列を長くすれば増えるので二分探索か尺取り法が使える。まず二分探索で書く。

```cpp
Num answer {0};
for(decltype(n) i{0}; i<n; ++i) {
    const Num d = k + cumsum.at(i);
    auto it = std::lower_bound(cumsum.begin() + i, cumsum.end(), d);
    const auto count = cumsum.end() - it;
    answer += count;
}
```

尺取り法を使えば、kの探索回数を $O(N\*log(N))$ から合計 $O(N)$ にできる。

```cpp
Num answer {0};
Num right {1};
for(Num left{1}; left<=n; ++left) {
    while((right <= n) && ((cumsum.at(left-1) + k) > cumsum.at(right))) {
        ++right;
    }
    answer += n + 1 - right;
}
```

### ABC 131-D

コードは[こちら](https://atcoder.jp/contests/abc131/submissions/41009372)

鉄則本の「6.4 一手先を考える」問題 A39とほぼ同じである。ここまでに仕事を始めないと間に合わない締め切り (b-a) を現在時刻が超過しないかどうか調べて、超過したら即 "No" と出力する。

仕事を表現する構造体は、締め切り、終点、掛かる時間から成る。ソートするのに必要なのは終点だけなので、構造体ではなく `std::tuple` で作れば比較演算子は実装しなくてもついてくる。

### ABC 132-D

コードは[こちら](https://atcoder.jp/contests/abc132/submissions/41011930)

けんちょん氏の[解説](https://drken1215.hatenablog.com/entry/2019/06/30/183400)にある通り、重複組み合わせに関する理解が問われる。

階乗を求めるコードは頻出なのであらかじめ用意してテストしておく。GMP (GNU Multi-Precision Library)を使えば、任意精度整数を使って組み合わせを求められるし mod 1000000007 も求まるので検算に使える。Rなら `gmp` パッケージから利用できる。

### ABC 133-D

コードは[こちら](https://atcoder.jp/contests/abc133/submissions/40987666)

変数の和が二つあるとき、それらから特定の変数を除くには、差を取ればキャンセルできることを思いつく。統計学では difference in differences (DID) という手法がある。

- 山 $i$ に降った雨の量を $a_i*2$ とする。雨量は偶数なのでこう表現できる。山 $i$ に降った雨の量は $a_i+a_{i+1}$ である。
- $B_2 = A_2 - A_1$, $B_3 = A_3 - B_2$, ... と置く。下記より $B_n = a_1 + a_1$ である。ここから $a_1=B_n / 2$ が求まる。
- あとは $A_{2..n}$ から芋づる式に $a_2..a_n$ が求まる。この値を2倍して出力する。

```
A1=a1+a2, A2=a2+a3, A3=a3+a4, A4=a4+a5, A5=a5+a1
    B2=A2-A1=a3-a1,
              B3=A3-B2=a4+a1,
                        B4=A4-B3=a5-a1,
                                   B5=A5-B4=a1+a1
```

### ABC 134-D

コードは[こちら](https://atcoder.jp/contests/abc134/submissions/40990400)

エラトステネスの篩は、素数 $p$ を使って $p$ の倍数は素数でないと印をつけていく。

ここではその逆で、素数とは限らない $i$ の倍数について既に印がついてるなら、 $i$ に印をつけるかどうかで、 $i$ の倍数についた印が偶数個か奇数個か(パリティ)を指定通りにできる。いいボールの入れ方が無い、という状況を思いつかない。

### ABC 136-D

コードは[こちら](https://atcoder.jp/contests/abc136/submissions/40971405)。if文だらけで長いので、もう少しすっきり書けそうである。

結論から言えば、連続するマスを分割すればよい。

十分長い移動回数になれば、 `LR` または `RL` を往復してそこから外に出ないことが分かる。 $10^{100}$ つまり移動回数が偶数回のときに左右どちらに居るかを求めればいい。

- `LR` または `RL` になる出発点は、前者は左に連続する `L` と右に連続する `R` 、後者は左に連続する `R` と右に連続する `L` である。
- 上記の分水嶺は `RL` である。よって  `RL` を見つけたらこのRとLの間でマスをグループ分けする。
- 後はグループごとに、 `LR` または  `RL` に到達するまでの回数の偶奇を求める。

別解としてはダブリングがあるらしい。

### ABC 138-D

コードは[こちら](https://atcoder.jp/contests/abc138/submissions/41012990)

126-D とほぼ同じである。違うのは辺の重みを伝搬するのではなく、親の頂点のカウンターを子にBFSで伝搬することである。

### ABC 139-D

コードは[こちら](https://atcoder.jp/contests/abc139/submissions/40970838)

Nで割ったときの余りは最大N-1である。ならば数列を回転させれば、一つを除いて割った余りを最大にできる。

$1..N$ の和は $(n+1)\*n/2$ 、$1..(N-1)$ の和は $(n-1)\*n/2$ であることは暗記してすぐ書けるようにする。

### ABC 140-D

コードは[こちら](https://atcoder.jp/contests/abc140/submissions/40990668)。解説を読むまで、何をどうしてよいか分からなかった問題である。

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

#### 要素があるかどうか

コンテナに有効な要素があるかどうか調べるのに、イテレータが `iter != arr.end()` の検査は煩雑で忘れやすいので書かないように工夫する。

`std::map<T> table` の `table[i]` は、要素がなければデフォルトコンストラクタが呼ばれる。よって to頂点を追加するときにfrom頂点が既にあるかどうかを `!= table.end()` で確認する必要はない。To頂点を読み出したとき、要素がなければ空集合のコンテナなり整数0なりが返る。

#### 構造体をソートする

構造体をソートするためには、比較演算子が必要である。きちんとしたコードなら構造体とメンバと比較演算子を定義すべきである。しかし比較演算子を定義する時間がもったいない早解きで、比較方法が一通りしかないなら、 `std::tuple` を使うと辞書順の比較演算子がついてくる。辞書順なのでメンバの順番に気を付ける。

```cpp
struct Group {
    Num num {0};
    Num size {0};
    bool operator<(const Group& rhs) const {
        return std::tie(num, size) > std::tie(rhs.num, rhs.size);
    }
};
```

```cpp
using Group = std::tuple<Num, Num>;
std::vector<Group> groups;
std::sort(groups.begin(), groups.end(), std::greater<Group>{});
```
