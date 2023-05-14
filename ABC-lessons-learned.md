# AtCoder Beginner Contest lessons learned

ABC 6,8問体制(126..最新)のD問題をだいたい解いたので、そこから得た教訓をまとめていきます。

- ABC (126..最新)の、C問題とF問題の緑diff
- ABC (126..最新)の、D問題のうち解いたもの(10問を除く残り)
- ABC (126..最新)の、E問題の緑diffを順番に解いている途中(残りは244..最新)
- その他記事からリンクされた問題

## データ構造とアルゴリズム別

### 二次元配列

添え字の実行時
三次元以上も同様である。

C++17標準ライブラリ

```cpp
template <typename T, size_t H, size_t W>
void fill_2darray(std::array<std::array<T, W>, H>& arr, const T& v) {
    static_assert(std::is_same_v<size_t, typename std::array<std::array<T, W>, H>::size_type>);
    static_assert(std::is_same_v<size_t, typename std::array<T, W>::size_type>);
    for(size_t y{0}; y<H; ++y) {
        for(size_t x{0}; x<W; ++x) {
            arr.at(y).at(x) = v;
        }
    }
}

constexpr size_t height = 3;
constexpr size_t width = 2;
std::array<std::array<int, width>, height> arr;
fill_2darray(arr, v);
```

Boost C++ Libraries

```cpp
using Matrix = boost::multi_array<int, 2>;
using MatrixShape = boost::array<Matrix::index, 2>;
constexpr size_t height = 3;
constexpr size_t width = 2;
MatrixShape shape {{height, width}};
Matrix arr(shape);
std::fill_n(arr.data(), arr.num_elements(), v);
```

### 行列を時計回りに回転する

回転する。

```cpp
using Num = long long int;
using Matrix = std::vector<std::vector<Num>>;

Matrix rotate_board(const Matrix& input) {
    auto input_height = input.size();
    size_t input_width = 0;
    for(const auto& row : input) {
        input_width = std::max(input_width, row.size());
    }
    auto target_height = input_width;
    auto target_width = input_height;

    std::vector<std::vector<Num>> board(target_height);
    for(decltype(target_height) y{0}; y<target_height; ++y) {
        board.at(y).resize(target_width, 0);
        for(decltype(target_width) x{0}; x<target_width; ++x) {
            const auto& row = input.at(input_height-1-x);
            board.at(y).at(x) = (y < row.size()) ? row.at(y) : 0;
        }
    }

    return board;
}
```

回転して一致するかどうか確認するために、周辺の余白を取り除く。

```cpp
using Num = long long int;
using Matrix = std::vector<std::vector<Num>>;

Matrix shrink_board(const Matrix& input) {
    const Matrix zero;
    auto height = static_cast<Num>(input.size());
    if (height == 0) {
        return zero;
    }

    Num width = 0;
    for(const auto& row : input) {
        width = std::max(width, static_cast<Num>(row.size()));
    }

    Num top {height + 1LL};
    Num bottom {-1};
    Num left {width + 1LL};
    Num right {-1};

    Num count {0};
    for(Num y{0}; y<height; ++y) {
        const auto& row = input.at(y);
        auto it_left = std::find_if(row.begin(), row.end(), [](const auto& e) { return (e > 0); });
        if (it_left == row.end()) {
            continue;
        }

        ++count;
        top = std::min(top, y);
        bottom = y;
        const auto pos = static_cast<Num>(it_left - row.begin());
        left = std::min(left, pos);

        auto max_x = std::min(width, static_cast<Num>(row.size()));
        for(Num x{max_x-1}; x>=left; --x) {
            if (row.at(x) > 0) {
                right = std::max(right, x);
                break;
            }
        }
    }

    if (count == 0) {
        return zero;
    }

    Matrix board(bottom - top + 1);
    Num y {0};
    for(Num i=top; i<=bottom; ++i, ++y) {
        board.at(y).resize(right - left + 1, 0);
        Num x {0};
        for(Num j=left; j<=right; ++j, ++x) {
            board.at(y).at(x) = input.at(i).at(j);
        }
    }

    return board;
}
```

二つの行列が等しいかどうか確認する。

```cpp
bool are_equal(const Matrix& lhs, const Matrix& rhs) {
    if (lhs.size() != rhs.size()) {
        return false;
    }

    auto size = lhs.size();
    for(decltype(size) i{0}; i<size; ++i) {
        if (lhs.at(i).size() != rhs.at(i).size()) {
            return false;
        }

        const auto eq = std::equal(lhs.at(i).begin(), lhs.at(i).end(), rhs.at(i).begin());
        if (!eq) {
            return false;
        }
    }

    return true;
}
```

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

### 数値を文字列として出力する

整数の先頭を0埋めして出力する。

```cpp
os << std::setfill('0') << std::setw(width) << value;
```

浮動小数の桁数を指定して出力する。

```cpp
os << std::setprecision(width) << value;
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

### 素数表と素数判定

エラトステネスの篩で作る。0と1は素数ではない。

- `upper` 素数の上限(正の整数: 入力)
- `std::vector<Num>& primes` 素数の列(2から上限まで昇順: 出力)
- `std::vector<bool>& are_primes` ある整数が素数かどうか(0から上限までについて: 出力)
- `std::vector<Num>& n_primes` ある整数以下の素数の個数(0から上限までについて: 出力)

```cpp
using Num = long long int;

void find_primes(Num upper, std::vector<Num>& primes,
                 std::vector<bool>& are_primes, std::vector<Num>& n_primes) {
    primes.clear();
    are_primes.clear();
    n_primes.clear();
    are_primes.resize(upper + 1, true);
    n_primes.resize(upper + 1, 0);

    for(Num i{0}; i<=std::min(upper, 1LL); ++i) {
        are_primes.at(i) = false;
    }

    for(Num p{2}; (p*p)<=upper; ++p) {
        if (!are_primes.at(p)) {
            continue;
        }
        for(Num i=p*2; i<=upper; i+=p) {
            are_primes.at(i) = false;
        }
    }

    for(Num p{2}; p<=upper; ++p) {
        if (are_primes.at(p)) {
            primes.push_back(p);
        }
        n_primes.at(p) += n_primes.at(p-1) + are_primes.at(p);
    }
}
```

素数かどうかを素因数分解無しで判定する。

```cpp
bool is_prime(Num n) {
    auto r = n;
    for(decltype(r) p{2}; (p*p)<=n; ++p) {
        if ((r % p) == 0) {
            r /= p;
        }

        if (r <= 1) {
            break;
        }
    }

    return (r == n);
}
```

### 素因数分解

pで割り切った後はp*2で割り切れる数は残っていない。

```cpp
using Num = long long int;
using FactorMap = std::map<Num, Num>;

FactorMap prime_factorize(Num x) {
    FactorMap factors;
    auto r = x;

    for(Num p{2}; (p*p)<=x; ++p) {
        while((r % p) == 0) {
            factors[p] += 1;
            r /= p;
        }

        if (r == 1) {
            break;
        }
    }

    if (r > 1) {
        factors[r] = 1;
    }

    return factors;
}
```

### 約数

昇順で、同じ数は二度挙げない。

```cpp
using Factors = std::vector<Num>;

Factors factorize(Num x) {
    Factors factors;
    for(Num p{1}; (p*p)<=x; ++p) {
        if ((x % p) != 0) {
            continue;
        }

        factors.push_back(p);
        const auto q = x / p;
        if (q != p) {
            factors.push_back(q);
        }
    }

    std::sort(factors.begin(), factors.end());
    auto it = std::unique(factors.begin(), factors.end());
    factors.erase(it, factors.end());
    return factors;
}
```

### 2のべき乗のべき乗

2のべき乗と、2のべき乗のべき乗 2, 4, 16, 256,... を求める。まずRとgmpパッケージで求める。

```r
nums <- purrr::map_dbl(1:128, ~ gmp::asNumeric(gmp::pow.bigz(2, .x) %% 1000000007))

purrr::reduce(.x=2:32, .init=list(gmp::as.bigz(2)), .f=function(acc, i) {
   v <- acc[[NROW(acc)]]
   v <- v * v
   v <- v %% 1000000007
   c(acc, list(v))
}) %>%
  purrr::map_dbl(gmp::asNumeric)
```

C++ではこう実装する。Rの結果でユニットテストする。

```cpp
#include <vector>
#include <atcoder/modint.hpp>

namespace {
    using Num = int;
    using ModInt = atcoder::modint1000000007;
}

std::vector<ModInt> two_to_the_power_of_two(void) {
    std::vector<ModInt> powered(32);
    powered.at(0) = 2;
    for(Num i{1}; i<32; ++i) {
        powered.at(i) = powered.at(i-1) * powered.at(i-1);
    }

    return powered;
}

ModInt two_to_the_n_power(Num n) {
    const auto powered = two_to_the_power_of_two();

    ModInt answer = 1;
    Num index = 0;
    Num r = n;
    while(r > 0) {
        if ((r & 1) > 0) {
            answer *= powered.at(index);
        }
        r >>= 1;
        ++index;
    }

    return answer;
}
```

### 固定小数

`std::round` でも大丈夫かもしれないが、念のため。 `std::atoll` は数値と解釈できない文字列に対して0を返すことを利用している。

```cpp
std::pair<long long int, long long int>
str_to_fixed_point(const std::string& s, size_t n_frac_digits) {
    using Int = long long int;
    const auto pos = s.find('.');
    if (pos == std::string::npos) {
        std::pair<Int, Int> num {std::atoll(s.c_str()), 0};
        return num;
    }

    const auto int_part_str = s.substr(0, pos);
    const Int int_part = std::atoll(int_part_str.c_str());

    const auto len = std::min(s.size() - pos - 1, n_frac_digits);
    const auto frac_part_str = s.substr(pos + 1, len);
    Int frac_part = std::atoll(frac_part_str.c_str());

    for(size_t i = frac_part_str.size(); i < n_frac_digits; ++i) {
        frac_part *= 10;
    }

    std::pair<Int, Int> num {int_part, frac_part};
    return num;
}

const auto [int_part, frac_part] = str_to_fixed_point("65.4321", 4);
```

### ランレングス符号化

先頭の位置を0とする。

```cpp
template <typename T>
struct RunLength {
    struct Run {
        Num pos {0};
        Num len {0};
        T value {0};
        bool operator==(const Run& rhs) const {
            return std::tie(pos, len, value) == std::tie(rhs.pos, rhs.len, rhs.value);
        }
    };

    using Runs = std::vector<Run>;
    Runs runs;

    RunLength(const std::vector<T>& seq) {
        std::optional<Run> current;

        Num pos {0};
        for(const auto& value : seq) {
            const Run run {pos, 1, value};

            if (!current.has_value()) {
                current = run;
            } else {
                if (current.value().value != value) {
                    runs.push_back(current.value());
                    current = run;
                } else {
                    current.value().len += 1;
                }
            }
            ++pos;
        }

        if (current.has_value()) {
            runs.push_back(current.value());
        }
    }
};

using Rle = RunLength<Num>;
const std::vector<Num> input {3,3,3,3,3};
const auto rle = Rle(input);
```

### 二分探索

整数の二分探索は、 $left$ が条件を満たす最大値、 $right$ が条件を満たさない最小値、が最終状態になるよう実装する。以下の方法なら $(right + left) / 2 = left$ でも正しく動く。これを誤ると区間が1または2から小さくならず無限ループに陥る。詳しくは[解説](https://atcoder.jp/contests/abc192/editorial/782)を参照すること。

```cpp
Num left = 0;
Num right = m;
while((right - left) > 1) {
    Num base = (left + right) / 2;
    if (eval(base)) {
        left = base;
    } else {
        right = base;
    }
}
```

### 三分探索

下に凸または単調な関数を三分探索する。

```cpp
using Numeric = double;
using Func = Numeric(&)(Numeric);

Numeric ternary_search(Numeric lower, Numeric upper, Func func) {
    constexpr Numeric tolerance = 1e-15;
    Numeric left {lower};
    Numeric right {upper};

    while(std::abs(left - right) > tolerance) {
        Numeric relative = std::max(std::abs(left), std::abs(right));
        relative = std::abs(left - right) / std::max(relative, tolerance);
        if (relative < tolerance) {
            break;
        }

        Numeric midleft = (left * 2.0 + right) / 3.0;
        Numeric midright = (left + right * 2.0) / 3.0;
        const auto value_midleft = func(midleft);
        const auto value_midright = func(midright);

        if (value_midleft > value_midright) {
            left = midleft;
        } else {
            right = midright;
        }
    }

    return left;
}
```

### 尺取り法

229-Dの一部である。ほぼ公式解説の実装そのままである。Rightをできるだけ伸ばし、rightが伸びきったらleftを伸ばしていく。

```cpp
Num right {1};
Num answer {0};
for(Num left{1}; left<=n; ++left) {
    while((right <= n) && ((cumsum.at(right) - cumsum.at(left-1)) <= k)) {
        ++right;
    }
    answer = std::max(answer, right - left);
}
```

### グラフ

隣接行列ではなく辺の集合で、疎なグラフを表現する。

- 有向グラフは from頂点番号 - to頂点番号 で管理する。無向グラフは辺を双方向に張った有向グラフにすればよい。
- 辺はfrom頂点の番号をキー、to頂点と属性(辺の重みなど)を値とする、配列か連想配列にする。頂点数を `n` として以下のどれかを選ぶ。
  - 辺を読み込んだら変えないなら `std::vector<std::vector<ToNode>>` 。頂点番号は通常 1-based indexing なので、要素数は `n+1` 個にする。
  - 辺を後から減らしたいなら `std::map<Num, std::vector<ToNode>>` にする。あらかじめ頂点数を指定しない。
  - To頂点集合が `std::vector<ToNode>` なら後から `ToNode` をソートできる。 `vector` の代わりに `std::set<ToNode>` にすれば、辺を追加するごとに自動的にソートできる。要素にランダムアクセスするコストが $log(n)$ 倍になることに注意。

### オイラーツアー

頂点をいつ追加するか悩むので一度実装してテストしておく。

```cpp
using Num = long long int;
using Edges = std::vector<std::vector<Num>>;
using Path = std::vector<Num>;

void eular_tour(Num current, Num prev, const Edges& edges, Path& path) {
    path.push_back(current);

    for(const auto& next : edges[current]) {
        if (next != prev) {
            eular_tour(next, current, edges, path);
            path.push_back(current);
        }
    }
}
```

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
struct Candidate {
     Num from {0};
     Num to {0};
     Num color {0};
};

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

### 頂点間の距離が固定のとき最短距離を求める

頂点間の距離が固定なら、ダイクストラ法ではなくBFSで解ける。ダイクストラ法よりBFSの方が計算量が小さい。既知の最短距離より長い経路を早めに刈る。

```cpp
struct Candidate {
    Num from {0};
    Num to {0};
    Num distance {0};
};

constexpr Num inf = 1000000000000LL;
Num max_distance {0};
std::vector<Num> distances(size, inf);
std::queue<Candidate> candidates;
candidates.push(Candidate{-1, i, 0});

while(!candidates.empty()) {
    const auto e = candidates.front();
    candidates.pop();
    const auto current = e.to;
    // 最短距離ではない
    if (distances.at(current) <= e.distance) {
        continue;
    }

    const auto min_dist = std::min(distances.at(current), e.distance);
    distances.at(current) = min_dist;
    max_distance = std::max(max_distance, min_dist);

    const auto next_dist = e.distance + 1;
    for(const auto& next : edges.at(current)) {
        if ((next == e.from) || (distances.at(next) <= next_dist)) {
            continue;
        }
        candidates.push(Candidate{current, next, next_dist});
    }
}
```

### ダイクストラ法

頂点間の距離が固定なら、ダイクストラ法を使う。優先度キューを使って計算量を減らすことと、経路を余計にたどらないように気を付ける。BFSと同様、辺には好きな情報を追加する。

```cpp
using Num = long long int;
constexpr Num inf = std::numeric_limits<Num>::max() / 2;

struct Edge {
    Num to {0};
    Num distance {0};
};
using Edges = std::vector<std::vector<Edge>>;
using Distances = std::vector<Num>;

void dijkstra_algo(Num n_nodes, Num start, const Edges& edges, Distances& distances) {
    Distances zeros(n_nodes+1, inf);
    std::swap(distances, zeros);

    using Node = std::pair<Num, Num>;
    std::priority_queue<Node, std::vector<Node>, std::greater<Node>> q;
    distances.at(start) = 0;
    q.push(std::make_pair(0, start));

    while(!q.empty()) {
        const auto [distance, from] = q.top();
        q.pop();

        if (distances.at(from) < distance) {
            continue;
        }

        for(const auto& edge : edges.at(from)) {
            const auto& to = edge.to;
            auto to_dist = distance + edge.distance;
            if (to_dist < distances.at(to)) {
                distances.at(to) = to_dist;
                q.push(std::make_pair(to_dist, to));
            }
        }
    }

    return;
}
```

### ワーシャルフロイド法

外ループから順に、経由地、出発地、到着地にする。この順番を間違えると上手くいかない。

```cpp
using Num = long long int;
using Distance = long long int;
using Matrix = boost::multi_array<Distance, 2>;
using MatrixShape = boost::array<Matrix::index, 2>;

void floyd_warshall(Num n, Matrix& distances) {
    for(decltype(n) i{1}; i<=n; ++i) {
        for(decltype(n) x{1}; x<=n; ++x) {
            for(decltype(n) y{1}; y<=n; ++y) {
                distances[x][y] = std::min(distances[x][y], distances[x][i] + distances[i][y]);
            }
        }
    }
}
```

### クラスカル法

最小全域木を作る。コストが安い辺から順に、連結成分が増える(ループにならない)辺を追加する。Union-find木を使うと簡潔に書ける。以下は 218-E のコードの要点である。辺の重みで並び替えるので、辺の重みをtupleの第一要素にする。

```cpp
using Num = long long int;
using Edge = std::tuple<Num, Num, Num>;
std::vector<Edge> edges;
atcoder::dsu tree(n + 1);

for(decltype(m) i{1}; i<=m; ++i) {
    edges.push_back(std::make_tuple(c, a, b));
}
std::sort(edges.begin(), edges.end());

for(const auto& [c, a, b] : edges) {
    if (!tree.same(a, b)) {
        tree.merge(a, b);
    }
}
```

### トポロジカルソート

トポロジカルソートに一意性はないが、辞書順で最小のものを得ることはできる。

```cpp
using Num = long long int;
using Nodes = std::vector<Num>;
using Degrees = std::vector<Num>;
using Graph = std::vector<Nodes>;

void topological_sort(Num n, const Graph& graph, const Degrees& in_degrees, Nodes& answer) {
    auto updated_in_degrees = in_degrees;
    std::priority_queue<Num, std::vector<Num>, std::greater<Num>> candidates;

    for(decltype(n) i{1}; i<=n; ++i) {
        if (updated_in_degrees.at(i) == 0) {
            candidates.push(i);
        }
    }

    Nodes sorted_nodes;
    while(!candidates.empty()) {
        const auto current = candidates.top();
        candidates.pop();
        sorted_nodes.push_back(current);

        for(const auto& next : graph[current]) {
            updated_in_degrees.at(next) -= 1;
            if (updated_in_degrees.at(next) <= 0) {
                candidates.push(next);
            }
        }
    }

    std::swap(answer, sorted_nodes);
}
```

### フェニック木

Binary Indexed Tree (BIT) ともいう。ACLの `atcoder::fenwick_tree<T>` として用意されている。

```cpp
using Num = long long int;

struct Bit {
    std::vector<Num> bits_;
    Num max_ {0};
    Bit(Num size) : bits_(size+1, 0), max_(size) {}

    void increment(Num pos) {
        for(auto i=pos; i<=max_; i+=(i&-i)) {
            bits_.at(i) += 1;
        }
    }

    void decrement(Num pos) {
        for(auto i=pos; i<=max_; i+=(i&-i)) {
            bits_.at(i) -= 1;
        }
    }

    Num count(Num right) const {
        Num total {0};
        for (auto i=right; i>0; i-=(i&-i)) {
            total += bits_.at(i);
        }
        return total;
    }
};
```

## コーディングスタイル

### インクルード文

あれこれ悩むくらいなら全部入りにする。一般的なC++のコーディングスタイルとしては歓迎されないが、一秒でも速く解くことが目的ならいいだろう。使わない定義があると警告が出たら余計なインクルード文を除く。

```cpp
#include <bits/stdc++.h>
#include <boost/multi_array.hpp>
#include <atcoder/all>
```

### 型

最初に強調しておくと、整数オーバーフローでWAすると非常に分かりにくいので、整数は 64-bit で扱う。 64-bit では収まらないならアルゴリズムを工夫する。

- 改めて、整数は `long long int` にして、別名をつける。32-bitでは表現できない整数があるので、ライブラリなどが `int` を要求するとき以外は  `long long int` (最低64-bit)にすると間違いが起きない。よく `ll` と略されるが、個人的には `Num` のようにユーザ定義型は大文字始まりの CamelCase にしたい(これは個人の好み)。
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

## 問題別

### ARC 100-D

コードは[こちら](https://atcoder.jp/contests/arc100/submissions/41204565)

貪欲法も時に青diffになる。

四分割は二分割の二分割なので、大きな二分割点を決め打ちして、小さな二分割点を決めればよさそうである。実際そうすることができ、部分列の要素の和を $sum$ とすると、先頭から $\lfloor sum/2 \rfloor$ と $\lceil sum/2 \rceil$ のどちらかで分割する。こうすれば分割してできた二つの部分列の和について、両者の差をもっとも小さくできる。この二か所以外で分割しても両者の差が広がるだけなので考えない。

あとは大きな二分割点を全探索すればよい。二分探索なら $O(N \* log(N))$ で求まる。尺取り法を用いてもよい。

### AISing Programming Contest 2019 C

コードは[こちら](https://atcoder.jp/contests/aising2019/submissions/41203070)

intを使わない。

問題自体は、連結するマスを連結成分に分解するだけである。色の異なるマス同士を連結してできるグラフでは、任意の黒マスから任意の白マスに到達可能である。よって連結成分の黒マスの数 x 白マスの数が求める個数で、これを連結成分ごとに数えればいい。連結成分といえばunion-find木である。

解の大きさが明示されていないが、どうも 32-bit 整数に収まらないようである。よって 64-bit 整数で計算する。ACLのunion-find木は成分を `int` で扱っており、したがって `long long int` から `int` への narrowing cast が発生するが気にしない。答えがオーバフローしてWAするのは非常に分かりにくいバグなので、初めから回避する方が簡単である。

### ABC 098-D

コードは[こちら](https://atcoder.jp/contests/arc098/submissions/41199272)

XORとは桁繰上りのない和である。

と知っていれば題意を満たす $A_l ... A_r$ は、各ビットついて、立っているビットの数は全部0または1個に限ると解る。立っているビットの数は $A_i$ について二進数表記したものを(2で繰り返し割ればいい)、 $i$ について累積和を取る。

2で割る回数は決め打ちでよい(入力から20回だし、32回としても問題ない)。 $A_i$ ごとに割る回数を変えるとバグの元である。

### ABC 106-D

コードは[こちら](https://atcoder.jp/contests/abc106/submissions/41199472)

累積和の累積和を取る。

- 最初にL始まりR終わる列車の二次元配列を作る。このときRで終わるのではなく、RおよびRより西で終わる列車を数える。これは累積和で求まる。
- 次にLで始めるのではなく、LおよびLより東で始まる列車を数える。これは上記に累積和を、Lついて累積和と取ることで求まる。
- あとは各クエリに答える。

### ABC 113-C

コードは[こちら](https://atcoder.jp/contests/abc113/submissions/41198904)

問題文を素直に実装する。

のだが、焦ると何をすべきか分からなくなる。順を追って考えよう。

- 入力を入力順に保存する(これを忘れがち)。県 x $10^9$ + 年 x $10^6$ でよいが、出力に引きずられて県 x $10^6$ にするとWAする。
- 市を県ごとに分類する
- それぞれの県の市を、年の昇順で並び替えて1から順位をつける。値を県 x $10^6$ + 順位 x $10^6$ とする。
- キーと値とを結び付け、入力されたキーの順に値を出力する

整数の0埋めはイディオムなので覚える。

```cpp
os << std::setfill('0') << std::setw(12) << ids[key] << "\n";
```

### ABC 116-C

コードは[こちら](https://atcoder.jp/contests/abc116/submissions/41198747)

いもす法のココロだが、いもす法ではない。

手を動かすと解るが、水やりすると左端に上りエッジが一段、右端に下りエッジが一段できることが分かる。よって $h_0=h_{N+1}=0$ として、 $h_1..h_{N+1}$ について $h_0..h_N$ から変化の絶対値を足して2で割ると答えが求まる。

図にすれば少し分かりやすい。以下の4パターン(左右対称を省略)で、上記の条件を満たすことが分かる。

```
 +++++  +++++  +++++  +++++

 --     ---     ---   -----
-+++++  +++++  +++++  +++++
```

### ABC 117-B

コードは[こちら](https://atcoder.jp/contests/abc117/submissions/41198722)

落ち着いて問題文を最後まで読む。焦らない。

### ABC 117-C

コードは[こちら](https://atcoder.jp/contests/abc117/submissions/41199021)

悩んでないで手を動かす。

$X$ は昇順に並べ替えたとして、以下を試してみよう。

- コマが1個なら、左端において、右端まで一通りなめる
- コマが2個なら、左右の端において、それぞれ中央に向かう。このとき二つのコマが出会う必要はないと解る。では最終状態でどれだけ離せるかというと $X_i, X{i+1}$ の最長距離である。
- コマが3個なら、左右の端と、先の $X_i$ または $X{i+1}$ におく、両端から中央へ、中央から端に向かう。三つのコマが出会う必要はなく、最終状態でどれだけ離せるかというと、先の $X_i, X{i+1}$ と二番目の最長距離 $X_j, X{j+1}$ である。
- 以下同様に $N$ コマあるなら $N-1$ 番目に大きい $X_k, X{k+1}$ を離せる。特に $N \geq M$ なら、すべてのコマをすべての $X$ に配置するので初期配置から移動しなくてよい

これを実装する。

### ABC 120-D

コードは[こちら](https://atcoder.jp/contests/abc120/submissions/40702975)

クエリを先読みして逆から考える。

Union-find木は要素を増やすことはできるが除くのが難しい。なので、不便さが最大という最終状態から、橋を掛けたら不便さが減っていく、と逆操作を行う。A-Bに橋を架けることで不便さはAの連結成分 x Bの連結成分だけ減る。辺のない頂点の連結成分は1個なので特別扱いは要らない。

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

### ABC 128-C

コードは[こちら](https://atcoder.jp/contests/abc128/submissions/40972118)

$N$ が小さいので $2^N$ の総当たりでいける。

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

整数を整数Nで割ったときの余りは最大N-1である。ならば数列を回転させれば、一つを除いて割った余りを最大にできる。

$1..N$ の和は $(n+1)\*n/2$ 、 $1..(N-1)$ の和は $(n-1)\*n/2$ であることは暗記してすぐ書けるようにする。

### ABC 140-D

コードは[こちら](https://atcoder.jp/contests/abc140/submissions/40990668)。

解説を読むまで、何をどうしてよいか分からなかった問題である。入力例4を解けなかった。

```
RRRLRLRLL
RRRRRLRLL
RRRRRRRLL
```

解き方は連続するLかRを反転させれば、反転させた部分の左右の端の人が幸福になる、というものである。もう少し詳しく書くと、 `L..LR..RL` の連続するRを反転させると、最右のRと最右のLの人が反転して幸福になる。ただしここで最右のLがない、つまり連続するLと連続するRは合わせて2つしかないときは、最右のRだけが幸福になる。LとRを入れ替えても同様である。一回反転させれば2人幸福になり、連続するLと連続するRの組が2つ減る(ただし最低1)。

得られた教訓と言えば、どこを反転させると最適解なのか分からないが特徴量は分かるということである。入力例を手作業で解けなくても、盤面を記述する特徴量(偶奇とかもその一種)を見つけると、解ける問題がある。

- 一回反転させると連続するLと連続するRの組という特徴量が2減る(最低1)
- 幸福な人の数 = 人数 - 特徴量

### ABC 141-D

コードは[こちら](https://atcoder.jp/contests/abc141/submissions/40970297)

優先度キュー `std::priority_queue` の使いどころである。優先度キュー `std::priority_queue` はデフォルトで値が最も大きい値を取り出すので、最も小さい値を取り出すときは比較演算を反転する。

```cpp
std::priority_queue<Num, std::vector<Num>, std::greater<Num>> q;
```

割引券を0枚以上使った後で、最も値段の高い品物に割引券を使うと、最も割引き額が多い。つまり貪欲法で解けばよく、割引後の値段を優先度キューで表現すればよい。

### ABC 142-D

コードは[こちら](https://atcoder.jp/contests/abc142/submissions/40968533)

素因数分解も頻出である。コードスニペットとして用意してテストしておく。

解法としては、AとBを素因数分解して、AとBに共通の素因数の数である。理由は以下の通りだが、ここまで思いつくに時間が掛かってしまった。
- AとBに共通ではないAまたはBの素因数は公約数にはなれない
- AとBに共通の素因数から同一の素数を含めて複数選んで掛け合わせると、他の約数と素でなくなる

### ABC 143-D

コードは[こちら](https://atcoder.jp/contests/abc143/submissions/40969649)

変数の順序を固定すると、重複なく数え上げできる。 $N$ の大きさから、 $O(N^2 \* log(N))$ はいけるだろう。

一般性を失わずに $a \leq b \leq c$ と置く。三角不等式 $c < a + b$ を満たすなら、残りの三角不等式の残り二つも満たす。

- $a \leq b < b + c$ から $a < b + c$
- $b \leq c < a + c$ から $b < a + c$

$a$ と $b$ を固定して $c$ が何個あるか数える。 `std::vector` の要素を指すイテレータが先頭から何番目にあるか(距離 $d$ )は、 `std::vector::begin()` との差として定数時間で求まる。 `std::distance()` を使ってもよい。

```cpp
const auto d = std::max(0LL, static_cast<Num>(
  std::lower_bound(nums.begin(), nums.end(), s) - nums.begin())
    - second - 1);
```

### ABC 144-D

コードは[こちら](https://atcoder.jp/contests/abc143/submissions/40969649)

実数解を求める問題は、解析解を求めるより、二分探索による絞り込みが有効な場合が多い。

角度を上げる=より多く傾ける程、容器の中身がこぼれるのは明らかなので、単調関数として二分探索できる。水面が底辺と側面のどちらにあるかを場合分けすればよい。

円周率の定義 `M_PI` は、もしかしたら下記のマクロとインクルード文が要るかもしれない。

```cpp
#define _USE_MATH_DEFINES
#include <cmath>
```

### ABC 145-D

コードは[こちら](https://atcoder.jp/contests/abc145/submissions/41015808)

二次元DPするには $X$ と $Y$ が大きすぎる。なので不変量に注目する。それと到達可能条件に注意が要る。

- ナイトが移動した前も後も、x座標+y座標は3の倍数である。
- なので $X+Y$ が3の倍数でないマスには到達不能である。
- Xにできるだけ少なく移動するなら毎回+1移動する。このときYは毎回+2移動する。なので $Y > X \* 2$ なら $X$ に達しても $Y$ に達しない。同じく $X > Y \* 2$ ならYに達してもXに達しない。どちらも ( $X$, $Y$ ) に到達不能である。 __これに注意しないとWAする。__
- 上記を除いた ( $X$, $Y$ ) には到達可能である。

$min(X,Y)$ に移動する方法は、1移動するか2移動するかの順列の組み合わせである。
- 移動する回数は $n = (X+Y) / 3$
- 毎回1移動するので、2移動する回数は追加分 $k = min(X,Y) - (X+Y) / 3$
- よって移動する方法は ${}_n \mathrm{C}_k$

### ABC 146-D

コードは[こちら](https://atcoder.jp/contests/abc146/submissions/41015925)

126-D, 138-D と同様に、木の頂点をBFSでたどるときに何を載せるかである。今回は辺の色を載せる。

- 無向グラフの辺を `std::vector<std::vector<Num>>` に載せるのはいつも通り
- 辺を塗るために、辺の始終点から辺の番号への連想配列を作る。キーは `from + to * (n+1)` にする。
- 頂点の次数(つながっている辺の数)を記録する。最大の次数が必要なの色数である。
- 次数が最大の頂点からBFSする。親頂点とつながっている辺(根を除く)以外の色を、子頂点との辺に塗る。

### ABC 147-C

コードは[こちら](https://atcoder.jp/contests/abc147/submissions/40972354)

$N$ が小さいので $2^N$ の総当たりでいける。

証言に矛盾が無いときの、正直者の最大値を答える。

### ABC 147-D

コードは[こちら](https://atcoder.jp/contests/abc147/submissions/40959268)

Nim数の発想は、2進数で桁が異なるものを独立に扱うことであった。

$A_{1..N}$ について、ビット $pos$ が立っているかどうか調べる。

- $A_i$ のビット $pos$ が立っているかどうかを、二次元配列 $board[i][pos]$ に入れる
- $A_{1..N}$ のビット $pos$ が立っている個数の合計を、一次元配列 ${nbits}[pos]$ に入れる

こうすれば $i=1..N$ について、

- $A_i$ のビット $pos$ が0なら、 $A_{i+1..N}$ のビット $pos$ が、1である個数
- $A_i$ のビット $pos$ が1なら、 $A_{i+1..N}$ のビット $pos$ が、0である個数
- 2進数で桁に対応する係数 $2^{pos}$

の個数と係数を掛けたものを足すと答えが求まる。 $board[i][pos]$ は $i$ を更新するごとに減らす。

二次元配列としては様々な実装があり、添え字検査が必要なら `boost::multi_array` がよい。要素を一括設定できる。

### ABC 148-D

コードは[こちら](https://atcoder.jp/contests/abc148/submissions/40968012)

先頭から見て最初に見つけた1を残し、次に見つけた2を残し... を繰り返す貪欲法で解ける。なぜなら最左の1を残した方が、それより後に出る1を残すより、次の2を残せる余地が高まるからだ。

### ABC 148-E

コードは[こちら](https://atcoder.jp/contests/abc148/submissions/41222133)

10の倍数=2の倍数かつ5の倍数

奇数系列は2の倍数を含まないので答えは0である。

偶数系列は5の倍数かどうかだけ調べる。10未満なら答えは0、10以上なら素因数5の数より素因数2の数が多いので素因数5の数を求める。これは $N/2$ にルジャンドルの定理を適用すれば求まる。 `N % 2` と `N & 1` はどちらかに統一して混ぜない(どのみちこの除算のコストを気にしても仕方ない)。

### ABC 149-D

コードは[こちら](https://atcoder.jp/contests/abc149/submissions/40967988)

一次元DP(動的計画法)を、複数のスロットを用意して更新する。鉄則本の力試し問題 C09: Taro's Vacation と同様である。

ここでは直前にグー、チョキ、パーを出した時の得点を用意する。グー、チョキ、パーそれぞれについて、K回前とは異なる手は2通りあるので、どちらか得点が高い方を選んで、今回の手で得た得点を足す。前述のC09で、前日に勉強したら今日は勉強しない、と同じことをしている。

実装上は以下の点に注意する。

- i回目のジャンケンで、i<Kなら前の手は無いので何を出してもいい
- i mod K回目が同じK通りについて動的計画法を解いて、K通りの得点を足す。なぜならi mod K回目が異なるジャンケンは、出す手が互いに影響しないからである。

### ABC 150-D

コードは[こちら](https://atcoder.jp/contests/abc150/submissions/41061367)

整数を因数分解するときは、因数分解が可能である(整数の積で表現できる)ことだけでなく、因数分解の式が条件を満たすことを確認する。 $a=b\*d$ を $a/d=b$ に変形できるのは $d \ne 0$ が条件という話である。

最小公倍数(LCM)は推移則 $lcm(a,b,c) = lcm(a,lcm(b,c))$ が成り立つ。C++には `std::lcm` と `std::gcd` が用意されているので自作する必要はない。

ここまでくれば $X$ は $lcm(a_{1..k})$ の最小公倍数の、奇数倍であると分かる。Xが何個あるからは、 $\lfloor a_{i}/lcm(a_{1..k}) \rfloor$ である。ここで $X$ が $a_{1..n}$ の奇数倍であることを __確認し忘れるとWAする。__

### ABC 151-D

コードは[こちら](https://atcoder.jp/contests/abc151/submissions/40955856)

マスを頂点をみなして、あるマスから他のマスへの最短距離を求める。126-Dと同様にBFSで求まる。木ではないので、既知の最短距離ではないマスは移動しない(移動すると無限ループになる)。

### ABC 152-D

コードは[こちら](https://atcoder.jp/contests/abc152/submissions/40956483)

Nが200000と読んで、いろいろ探索するより数え上げた方が早く実装できる、と勘づく。

先頭と末尾の組は9x9=81通りしかないので、 $1..N$ を81通りに分類すればよい。K進数の最上位の桁は、Kで繰り返し割ってK未満になったときの数である。

### ABC 153-D

コードは[こちら](https://atcoder.jp/contests/abc153/submissions/40955029)

上手く状態遷移をまとめれば、状態数が指数になるのを防げる。

モンスターをどういう順番で攻撃しても、体力が0になるまでの体力の減り方は同じ、ということが重要である。よって体力の減り方の経路は一通りだけ(2で繰り返し割る)で、ある体力のモンスターが何体あるかだけ数えれば攻撃回数になる。

### ABC 153-E

コードは[こちら](https://atcoder.jp/contests/abc153/submissions/41226470)

Greedyだと思ったらDPだった。

ということでDPで解く。このとき、 $i$ 番目までの魔法を使い(というか $i$ 番目の魔法を初めて繰り返し使うことにして)、 $h$ のダメージを与えた時( $h$ 以上は一律 $h$ )とする、 $dp[i+1][j+A]$ に配るのは $dp[i+1][j] + B$ である。 $j$ を内ループに置くと魔法を無制限に使えることを表現できる。品物を一個だけ加えるナップザックDPの $dp[i][j] + B$ から引くと上手くいかない。

### ABC 154-D

コードは[こちら](https://atcoder.jp/contests/abc154/submissions/40954959)

期待値の加法性を使う。

隣接するK個のサイコロとあるので、サイコロK個の期待値は、サイコロを1個加えてK+1個になったら、最後に加えたサイコロの期待値を減らす。期待値の加法性からこれが成り立つ。移動平均の求め方と一緒である。

### ABC 155-D

コードは[こちら](https://atcoder.jp/contests/abc155/submissions/41175286)

困ったら二分探索。

二数を書けた結果が、正、ゼロ、負の三通りに分けて、 $k$ を超える積が何個あるか尺取り法で数え上げる。緻密な実装が問われる。

### ABC 156-D

コードは[こちら](https://atcoder.jp/contests/abc156/submissions/41062355)

二項定理に対する基本的な知識が問われる。それとダブリングの使いどころである。

Nから0..N通り選ぶ組み合わせの総和は $2^N-1$ 通りである。なぜなら $1..N$ 番目の要素を選ぶか選ばないかを、全要素について独立に数え上げることと同じだからである。1引くのは何も選ばないケースを除くためだ。

nが $10^9$ と大きいので $2^n$ を繰り返し求めると終わらない。 $2^{i+j} = 2^i \* 2^j$ なので $i$ と $j$ を2のべき乗について求めると巨大なnでも $2^n \: mod \: 1000000007$ が求まる。 $2^{0..32} \: mod \: 1000000007$ はダブリングで求める。コードスニペットを書いてテストしておくとよいだろう。

ここまできたら $2^n - {}_n C_a - {}_n C_b$ が答えである。

### ABC 157-D

コードは[こちら](https://atcoder.jp/contests/abc157/submissions/40951674)

Union-find木を知っていると解ける、知らないと解けないか実装が大変な問題である。

友達の友達は友達という推移関係は、友達関係をグラフで表現した時の連結成分である。なのでそれぞれの連結成分の頂点数から、既に友達である関係の数と、 __同じ連結成分で__ ブロックしている関係の数を引く。異なる連結成分でブロックしている関係は、友達の友達は友達という推移関係は成り立たないので引かない。

### ABC 158-D

コードは[こちら](https://atcoder.jp/contests/abc158/submissions/40951114)

コレクションを反転するのはコストが高いが、反転したとみなすのフラグ1個書き換えるだけである。手元の列に対して、

- 手元の列が反転していないときに先頭に追加するのは、列の先頭に追加する
- 手元の列が反転していないときに末尾に追加するのは、列の末尾に追加する
- 手元の列が反転しているときに先頭に追加するのは、列の末尾に追加する
- 手元の列が反転しているときに末尾に追加するのは、列の先頭に追加する

反転しているか否か、先頭と末尾のどちらに追加するか if文で4通りに分けてもいいし、xorを取って2通りにまとめてもよい。

### ABC 159-D

コードは[こちら](https://atcoder.jp/contests/abc159/submissions/40951018)

全部の組み合わせの個数を挙げてから、ある種の組み合わせの個数を引く。

整数 $x$ が書かれたボールが $m$ 個あるなら、ボールの選び方は $((m+1) \* m) / 2$ 通りである。整数 $x$ から個数 $m$ への連想配列にしておけば $x$ の値域について悩まなくて済む。

後はボールが一個 ($A_1 .. A_N$) 減ったら、その分ボールの選び方が減るのでその値を計算する。

### ABC 160-D

コードは[こちら](https://atcoder.jp/contests/abc160/submissions/40950841)

入力サイズから計算量を見切ることが大事である。

頂点の位置を、Xより右、X-Y間、Yより左に場合分けして解くととてもめんどくさい。BFSで距離を求めると簡単である。こういうときは $N$ が二千しかないことから、各頂点を出発点として総当たりでTLEしないと予想できる。

辺の長さが固定のときにBFSで距離を求める方法は既出なので省略する。

### ABC 160-E

コードは[こちら](https://atcoder.jp/contests/abc160/submissions/41227051)

`std::vector::resize()` を使う

問題文から X<A, Y<B なので場合分けを減らせる。無色のリンゴを補充しなければならない状況はなく、置き換えるだけでよいことが分かる。リンゴを色別に、美味しさの降順にソートして、赤いリンゴは元々 $X$ 個だったと考えると楽である。 `std::vector::resize()` は余分な要素を切り捨てるので便利である。

置き換えるなら最もおいしくない赤と緑のリンゴを、最も美味しいリンゴに置き換えればよいだろう。これは尺取り法でできる。赤と緑のリンゴをすべて置き換え終わったらもうできることはない(もっと美味しい無色のリンゴに置き換えたはずだから)ので、尺取り法のインデックスに気を付ける。

### ABC 161-D

コードは[こちら](https://atcoder.jp/contests/abc161/submissions/40949813)

これも 160-Dと同様に、入力サイズから計算量を見切ることが大事である。

再帰とメモ化で取りうる組み合わせを累計するとめんどくさそうである。しかし10進数5桁しかないのだから、上の桁に下の桁(0には0と1、9には8と9、それ以外の $i$ は $i-1, i, i+1$ をくっつけても全探索できる。

### ABC 162-D

コードは[こちら](https://atcoder.jp/contests/abc162/submissions/40939286)

これも 160-D, 161-Dと同様に、入力サイズから計算量を見切ることが大事である。配列の添え字がはみ出さないように全探索すればよい。

### ABC 163-D

コードは[こちら](https://atcoder.jp/contests/abc163/submissions/40938630)

巨大な数 $10^{100}$ が意味するのは、数を何個足したかが和から区別できることである。この習慣を覚えておく。

それさえわかれば、 $0..N$ から $K$ 個選んだときに、和として表現できる数とできない数を求めればよい。

- 和の最小値は何も選ばない0、最大値は全部選ぶ  $sum(i=0..{N})$ である。
- $s = sum(i=0..{K-1})$ が最小値なので、それより小さい数 $S$ 個は和になりえない。
- 足す数をそれぞれ $N-i$ とすれば左右反転して、 $sum(i=0..{N})$ までの $S$ 個は和になりえない。
- それ以外の和は表現可能である(和にする数の集合に対して、ある数とそれより1多い数を交換すればよい。このような数は必ずみつかる)

### ABC 164-D

コードは[こちら](https://atcoder.jp/contests/abc164/submissions/41067021)

- 鉄則本の「8.6 文字列のハッシュ」問題 A56を知っていると解ける
- 累積和から部分列の総和を取る方法が使える

文字列から部分文字列を取っていくときに、部分文字列から得られるハッシュのような情報を得る。ある数が2019で割れるかどうかは、2019のすべての素因数(3と673)で割れるかどうかと同じである。つまり3で割った余りと673で割った余りを、文字列の末尾から先頭に向かって取っていく。説明の都合上、文字列を `std::reverse` で逆順にして最も下の桁を文字列の先頭とする。

...abcdef と桁がたくさんある整数のうち、下位1,2,3...桁を673で割った余り(mod 673)について考える。3で割った余りも同様である。

- f mod 673は、実際に割れば分かる
- ef mod 673は、(e*10 + (f mod 673)) mod 673
- def mod 673で割った余りは、(d*100 + (ef mod 673)) mod 673
- cdef mod 673で割った余りは、(c*1000 + (def mod 673)) mod 673

こうして最上位の桁まで、最も下の桁から連続する桁を673で割った余りを計算できる。10, 100, ... と $10^n$ を673で割った余りも併せて計算しておく。

次に下の桁から順に0に置き換えていく。

- 最初は何も置き換えない。このときf, ef, def, ... を673で割り切れるかどうかは既に調べてある
- 最下位の桁を0に置き換える。例えばcdefをcde0に置き換える。cde0が673で割り切れるかどうかは、 $(cdef - f) \: mod \: 637 \equiv 0$ つまり $f$ を673で割った余りと $cdef$ を673で割った余りが等しいということである。ここで f mod 7 を固定して、f mod 7 と等しい f, ef, def, ... を数えれば、題意の総数の一部が求まる。
- 一般的には、下の桁から連続する $i (\geq 0)$ 個の0を置き換える。下i桁 mod 7 と等しい f, ef, def, ... を数えれば、題意の総数が求まる。下i桁の値は初期値を0とし、 $i$ を更新するごとに $10^{i}$ * i桁目の数字 mod 673 を足す。
- f, ef, def, ... mod 673 と f, ef, def, ... mod 3 から、 f, ef, def, ... mod 2019 が求まる。これは $i$ と関係ないので、mod 2019をキーとして該当する余りの出現回数を一度数えて連想配列に保存しておく。

この考え方は、部分列の総和を求めるのに累積和を使う方法とよく似ている。和を余りに置き換えただけなので。

Mod 3とmod 673はACLを使うと書きやすい。

```cpp
#include <atcoder/all>
using ModInt3 = atcoder::static_modint<3>;
using ModInt673 = atcoder::static_modint<673>;
```

### ABC 165-C

コードは[こちら](https://atcoder.jp/contests/abc165/submissions/40950017)

$N$ が小さいのでDFSの全探索で行ける。

### ABC 165-D

コードは[こちら](https://atcoder.jp/contests/abc165/submissions/40940563)

直観的には、Aを増やすほどBで割った余りが溜まっていって、Bになると余りが0に戻る、ということである。 $A < B$ だと戻らないので入力条件に気を付ける。

### ABC 166-D

コードは[こちら](https://atcoder.jp/contests/abc166/submissions/41068568)

三次以上の多項式の問題は、n条根を取ると変数の取る領域がそれほど大きくないので総当たりできる。

$A^5-B^5 = (A-B)(A^4+A^3B+A^2B^2+AB^3+B^4)$ なので、 $X$ の約数を求めて総当たりすればいい。 $A-B$ は約数を総当たりし $A$ を決め打ちして総当たりすればいい。 $X^5-(X-1)^5 > 5X^4$ なので、 $A$ は下限が0、上限は ${5*x}^{1/4}$ もあれば十分だろう。

約数を求めるは頻出なのでコードスニペットを書いておく。平方数の約数を二度数えてしまいがちである。

### ABC 166-E

コードは[こちら](https://atcoder.jp/contests/abc166/submissions/41228033)

絶対値は順序を固定すれば外せる。

組み合わせを列挙するので、一般性を失わず $A_i, A_j$ (i<j) なペアだけ考えればよい。定式化すると以下のように大変だが、手を動かすと何となくわかってくる。

題意から $A_1 + A_2 = 1, A_1 + A_3 = 2, ...$ と解る。これを $A_1, A_2, ...$ について数えあげると $O(N^2)$ なのでTLEするが、 $A_1$ を $A_2$ に取り換える方法がありそうである。

実際できるのである。 $A_i + A_j = j-i \Leftrightarrow A_j - j = -(A_i + i)$ である。よって $A_j - j \: for \: j=1..N$ が何個あるか求めて連想配列にいれておき、 $-(A_i + i) \: for \: i..N$ がいくつあるか連想配列で引いて総和を求めると答えが出る。

### ABC 168-D

コードは[こちら](https://atcoder.jp/contests/abc168/submissions/41069015)

部屋1から他の部屋の距離をBFSで求める。方法は既出の通り。

### ABC 169-D

コードは[こちら](https://atcoder.jp/contests/abc169/submissions/41069130)

素因数分解して、素数pで1回、2回、3回... 割ってみる。素因数とその数をコードスニペットを書いておく。

### ABC 170-D

コードは[こちら](https://atcoder.jp/contests/abc170/submissions/41069272)

任意の組み合わせを数え上げるのに、ソートしても一般性を失わないだろうか。

小さな数でそれより大きな数を割ることはできない。よって昇順にソートして、自分より大きな数で割り切れるかどうか確かめる。そのまま実装すると $O(N^2)$ になってしまうので、約数が既に出現したかどうか調べる。

なお同じ値の数が複数ある場合は互いに割り切れるので、答えの回数には含めない。

### ABC 171-D

コードは[こちら](https://atcoder.jp/contests/abc171/submissions/40932063)

要素が何個あるかは気にしない。

なので $B_i$ が何個あるかを連想配列で管理する。クエリごとに、 $B_i$ がn個あるなら、 $C_i$ をn個追加して $B_i$ をn個削除する。

### ABC 172-C

コードは[こちら](https://atcoder.jp/contests/abc172/submissions/40972816)

Aをから何冊読むか決めたら、Bから最大何冊読むかは一意に決まるので、尺取り法で求まる。

### ABC 172-D

コードは[こちら](https://atcoder.jp/contests/abc172/submissions/40931966)

縦の物を横にする。

ある数に約数が何個あるかを調べるのは大変である。しかし $1..N$ に約数 $i$ が何個あるかは、 $\lfloor N/i \rfloor$ 個とすぐわかる。縦横を入れ替えるだけですんなり解ける(私自身はこの解法を思いつかなかったが)。

### ABC 173-D

コードは[こちら](https://atcoder.jp/contests/abc173/submissions/40930606)

あれこれ悩むより、手を動かして試した方が早い。

最後の一人は誰かにとって心地よさは与えないので、フレンドリーさが最大の人から降順到着するのがよいと分かる。どこに入れるかであるが、Nが十分大きいとき、フレンドリーさが上位二名の間に入れればそこの心地よさが最小になる。つまり N, N-1, N-1, N-2, N-2, ... となる。

### ABC 174-C

コードは[こちら](https://atcoder.jp/contests/abc174/submissions/40930389)

$K$ が小さいので、実際に求めれば分かる。

### ABC 174-D

コードは[こちら](https://atcoder.jp/contests/abc174/submissions/40930180)

選択肢が二つあるが、片方があればもう片方は要らないということがある。

RWの並びはよいがWRの並びはよくないので、WRを減らせばいい。ならばRだけ左にずらっと並べて、Wだけ右にずらっと並ぶよう、Wを右に寄せればいいと分かる。つまり最左のWと最右のR入れ替えればよく、この回数を求める。これは尺取り法でできるので O(N)で解ける。

石を入れ替えれば災いは1または2減るするかもしれないが、石の色を変えても1しか減らないので、石の色を変える意味はない。

### ABC 177-D

コードは[こちら](https://atcoder.jp/contests/abc177/submissions/40930050)。

グループ分けといえばunion-find木である。

友達の友達は友達という推移関係は連結成分に分解できる。これをバラバラにするには、連結成分の数だけグループを作って、疎な連結成分の人をそれぞれのグループに集めればいい。よって最小のグループ数は最大の連結成分の要素数である。これは気が付かなかった。

当時は自前で実装したUnion-find木を使っていた。今はACLを使っている。

### ABC 177-E

コードは[こちら](https://atcoder.jp/contests/abc177/submissions/41249166)

用語の定義を落ち着いて理解すれば分かる。

$GCD(A,B,C) = GCD(GCD(A,B),C) = GCD(A,GCD(B,C))$ なので、すべての要素のGCDが1より大きければ not coprime である。

Pairwise coprime なら必ず setwise coprime だが逆は成り立たないので、 pairwise coprime ではない例を一つでもみつけたら setwise coprime と出力し、そうでなければ pairwise coprime である。これは $A_{i+1}$ の素因数が $A_1..A_i$ の素因数を含むかどうかで分かる。

### ABC 178-D

コードは[こちら](https://atcoder.jp/contests/abc178/submissions/40992789)

DFS(幅優先探索)はスタックの深さに注意すればきれいに再帰で書ける。

数列は順序が異なれば違うものと数えるので、3以上の数を $S$ から引いて残りを再帰的に求めればよい。 $S$ は2000しかないので、メモ化しておけば計算時間が指数オーダーになるのを防げるし、スタックもあふれない。

### ABC 178-E

コードは[こちら](https://atcoder.jp/contests/abc178/submissions/41250180)

45度回転。

$x+y$ で等高線が引けるのは分かったが、 $x-y$ の等高線は使い道が分からなかった。式変形は公式解説にあり、より詳しい解説が[記事](https://kagamiz.hatenablog.com/entry/2014/12/21/213931)にある。

しかし式変形をしなくても直観的に理解する方法がある。xが左、yが上に増える座標系で、x+y等高線は左下-右上関係をとらえ、x-y等高線は右下-左上関係を捉えると思えば、二点のマンハッタン距離は、二点における等高線の差の大きい方と一致する。

### ABC 179-E

コードは[こちら](https://atcoder.jp/contests/abc179/submissions/41251393)

厳密解を求めるより、鳩の巣原理で解く。

余りは $0..M-1$ しかないのだから、同じ余りが二度出たら以後は周期的になる。よって、周期を求めて、

- 周期に入る前
- 周期を繰り返し
- 周期の途中で $n$ に達する

について和を求める。ただし周期に入る前に $n$ に達することがある。

### ABC 180-D

コードは[こちら](https://atcoder.jp/contests/abc180/submissions/40915945)

ジムに通うと強さがどう変わるかは今の強さと今通うジムだけで決まり、これまでどう鍛えたかには関係ない。これをマルコフ性という。

なので両方のジムに通ったとして強さが低くなる方を選べばよい。弱いうちは強さをA倍にし、その後はB増やすとよさそうだが、そこまで考察しなくても解ける。

### ABC 181-D

コードは[こちら](https://atcoder.jp/contests/abc181/submissions/40915324)

算数的な方法で解ける。Nが大きいので、順列を数え上げるとTLEする。

算数的な方法は、数字をいい感じに組み合わせると、下から3桁目が偶数か奇数かと、下から1,2桁目の組を使って8の倍数になるかどうか調べる。要は000, 008, ..., 192 かどうか調べる。間違い無いがコード量が大きい。

実は下三桁を求める方が簡単である。[こちらの記事](https://drken1215.hatenablog.com/entry/2020/11/02/023700)を参照。

### ABC 181-E

コードは[こちら](https://atcoder.jp/contests/abc181/submissions/41335484)

数学的考察が必要。

解を満たす組は、小さい値から順に二つずつ取る、である。最も大きい値と最も小さい値を組む、ではない。この前提が間違っているとどうにもならない。これが分かれば累積和をつかって計算量を減らせる。

### ABC 182-D

コードは[こちら](https://atcoder.jp/contests/abc182/submissions/40914881)

問題をよく読む必要がある。問われているのは最大瞬間座標であって、 $A_{1..i}$ 一組の動作完了後ではない。

累積和を累積するのは頭がこんがらがるが、コードに落とし込めばそのままである。 $i$ 組目の動作をすると、最大瞬間座標は以下の最大値である。

- 出発点(右側にしか行かない場合)
- $A_i$ だけ進まずに行ける場所(これまでの最大瞬間座標)
- $A_i$ 進むことで初めて行ける最大瞬間座標

この後、位置に累積和と $A_i$ を足し、累積和に $A_i$ を足し、累積した動きの最大瞬間座標が過去最大なら差し替える。

### ABC 182-E

コードは[こちら](https://atcoder.jp/contests/abc182/submissions/41334399)

帰納法。縦横を独立な問題として考える。

縦方向に光が届くかと、横方向に光が届くは独立なので別々に考える。公式解説にある通り、すでに光が当たっているマスはその隣もあっていることを利用して計算量を減らせる。

### ABC 183-D

コードは[こちら](https://atcoder.jp/contests/abc183/submissions/40914552)

いもす法(Imos method)を使う。

NとSとTが大きいので、すべての整数時刻についてお湯の量を求めるとTLEする。だが変化点だけその累積和を求めることで、計算量を $O(N)$ に抑えらえる。

- S, T, P を得て、入りの変化点Sでお湯の量を +P, 出の変化点Tでお湯の量を -P するイベントを作る
- イベントを時刻の昇順に並べ替える
- 同一時刻のイベントについてお湯の量をまとめる
- ある時刻のお湯の量が容量Wを超えてたら供給不能、そうでなければ供給可能である

### ABC 184-D

コードは[こちら](https://atcoder.jp/contests/abc184/submissions/40912732)

確率DPと呼ばれる。

期待値の加法性から、分岐点のその先に行く確率を逐次的に求める。DPの更新式は条件付き確率そのもの(A,B,C枚あるときにA,B,Cを一枚引く確率はA:B:C)である。私の解法は出発点(A,B,C枚)から配るDP、公式解説は終着点(いずれかの硬貨が100枚)からメモ化再帰で実装している。

### ABC 185-D

コードは[こちら](https://atcoder.jp/contests/abc185/submissions/40909810)

問題文を制約に落とし込む。

赤いハンコが青いハンコに重なってはいけないが、赤いハンコを押す場所同士が重なってもいい。ということは以下の制約になる。

- 連続する白のマスの最小値が、赤いハンコの長さの最大値 $l$ になる
- 連続する白の $n$ マスに押す回数は、 $\lfloor l/n \rfloor$ である

### ABC 185-F

コードは[こちら](https://atcoder.jp/contests/abc185/submissions/41339392)

セグメント木を使う。

加法 `+` と同様に XOR もセグメント木に載せられる。自分で実装したセグメント木を使ったが、ACLを使ってもよい。

### ABC 186-D

コードは[こちら](https://atcoder.jp/contests/abc186/submissions/40909697)

絶対値があると上手く値をまとめられないので、絶対値を外す。

$A_i$ を昇順にソートしても、得られる結果は等しい。なぜなら以下が成り立つからだ。

- $i < j$ かつ $A_i < A_j$ ならソートしても $i < j$ なので、 $i,j$ の相対的な位置は同じ。
- $i < j$ かつ $A_i \geq A_j$ なら位置が入れ替わるのでソート前の $|A_j - A_i|$ を足すことに等しいが、絶対値なので値は変わらない

計算量を減らすために累積和を取りたい。要素の差だけに意味があるので、最小値を0にしても同じである。よって $min(A)$ を全部の $A_i$ から引いておく。これですべて非負の値になるので、 $(A_i - A_{i-1}) + (A_{i-1} - A_{i-2}) + ... (A_2 - A_1)$ は $i$ 番目までの累積和になる。

二重 $\sum$ における $j$ の寄与分は、 $(A_j - A_1) \* j$ の長方形を描くと分かる。この長方形の上辺から $A_j - A_1$ に下ろした長さの和が寄与分であり、つまり長方形の面積から $A_1..A_j$ の累積和を引いたものである。

### ABC 187-D

コードは[こちら](https://atcoder.jp/contests/abc187/submissions/40909555)

多数決は、得票数ではなく、得票数の差で考える。

得票差は全く演説しないときが最小(最も不利)である。得票数の差を増やす方法を考える。演説すると $A_i \* 2 + B_i$ だけ得票数の差が埋まるので、この値が大きい順に演説し、得票差が正の値になったところで終わる。

### ABC 188-D

コードは[こちら](https://atcoder.jp/contests/abc188/submissions/40909362)

いもす法を使う。

既述の通り時刻ごとのイベントを作り、同一時刻のイベントをまとめる。後はイベントを時刻順にみて、前のイベントからの期間について、1日あたりプライム料金を最大として支払えばよい。

### ABC 188-E

コードは[こちら](https://atcoder.jp/contests/abc188/submissions/41305322)

DAGである。

ということで、in-degreeが0の頂点から順番に最安値を伝搬すればいい。トポロジカルソートを使ったが、元々入力がトポロジカルソート済なのだからもっとすっきりした線形時間の実装があった。

### ABC 189-D

コードは[こちら](https://atcoder.jp/contests/abc189/submissions/40909224)

ランレングス圧縮を実装する。その上で、ビット操作の意味を考える。

- ビット操作のANDは、出力をTrueにしたいなら、入力をTrueにせよ、と捉える
- ビット操作のORは、入力がなんであれ、出力をTrueにしたいならそうできる、と捉える

$S_i$ がANDなら $x_i$ はTrueしか選択肢が無いので組み合わせの数には影響しない。ORの並びだけみる。連続するORつまりrunにおいて、 $pos$ 個目から $len$ 個ORが連続する場合、

- この run で $y_N$ をTrueにするので、それ以前の $y$ は何でもよい。組み合わせは $(2^{len-1}) \* 2^{pos}$ 通り
- このrunではTrueにせず、それ以前の run でTrueにする。このrunについては全Falseの一通りで、組み合わせの数は以前のrunで決まる。

ので、後ろのrunから順に調べて組み合わせを加算していく。

### ABC 190-D

コードは[こちら](https://atcoder.jp/contests/abc190/submissions/40909032)

等差数列の公式を因数分解する。

等差数列の公式 $N=(n+1)\*n/2$ を逆に利用して $2\*N=(n+1)\*n$ とし、 $N$ の約数から $n$ を列挙する。 $n$ を重複して数えないように注意する。約数の数はそれほど多くないので ($log2(N)$ を超えることは無い)、重複が心配なら `std::set` で集計する。

### ABC 191-C

コードは[こちら](https://atcoder.jp/contests/abc191/submissions/40976928)

辺ではなく頂点に注目する。

辺に注目すると、凹の部分で上手く値が求まらなくなる。よって頂点が90度曲がる箇所を数える。ある点の周辺4マスについて、白黒のマスの数が1または3ならそこで辺が曲がるとわかる。

### ABC 191-D

コードは[こちら](https://atcoder.jp/contests/abc191/submissions/41082551)

浮動小数で簡単に解けると思ったら、精度に注意する。

X座標が求まればY座標は三角関数から求まるので、Y座標の上下限を引いて(両端が整数の場合に注意する)数える。のだが、浮動小数で実装すると丸め誤差が原因でWAする。問題文をよく読み返すと、

- $|X|,|Y|,|R| \leq 10^5$
- X,Y,R は高々小数第4位まで与えられる

なので、1+52ビット精度の浮動小数では精度が足りない。しかし64-bitではギリギリ精度が足りる。そのため浮動小数を固定小数(整数部x10000+浮動小数部)として扱う。これで10進数18桁(9桁の二乗)を誤差なく扱うことができる。

### ABC 192-D

コードは[こちら](https://atcoder.jp/contests/abc192/submissions/40827469)

答えが整数 $n$ ちょうどであることを確認するのは大変だが、答えが $n$ 以上または以下であることを確認するのは容易、という問題がある。そのときは二分探索すると求まる。

$n$ 進数と決め打ちして $M$ を表記可能かどうかは、実際に $n$ 進数で表記すればよい。 $n$ には単調性がある( $n$ を増やすと小さな数を表現できなくなる)ので、ある $n$ ではMを表記可能、 $n+1$ では表記不可能と解る。下限は $d+1$ なので、答えは $n-(d+1)$ である。

整数の二分探索は、素朴に実装すると区間が2以下のときに無限ループに陥りやすいので、パターンを確立する。

### ABC 192-E

コードは[こちら](https://atcoder.jp/contests/abc192/submissions/41305833)

ダイクストラ法である。

距離の定義を時刻にすれば、そのままダイクストラ法で解ける。BFSで最短距離を求めるときに優先度キューに追加情報を足すように、目的地と移動時間(いわゆる距離)の他に発車間隔をキューに載せればよい。

### ABC 193-D

コードは[こちら](https://atcoder.jp/contests/abc193/submissions/40804257)

条件付き確率の定義そのものである。ある数字が表に書かれたカードで出尽くした場合を考慮する。

### ABC 194-D

コードは[こちら](https://atcoder.jp/contests/abc194/submissions/40787464)

確率の加法性から明らか。

### ABC 194-E

コードは[こちら](https://atcoder.jp/contests/abc194/submissions/41323771)

Binary Indexed Tree (Fenwick Tree) を使ってみた。あるいは縦の物を横にする。

公式解説によれば $O(N)$ 解法がある。だが $O(N\*log(N))$ は容認されるので、 $1..k$ が連続して出現する要素をBITで管理して、この $k$ を二分探索すると求まる。セグメント木を使うとTLEする。注意点として、BITに $A_i$ があるかないか(1か0か)を載せるので同じ数を何個載せたかは別途管理することと、BITに0を載せられないので(1-based indexing)、0は特別扱いする必要がある。

$O(N)$ 解法は縦の物を横にする、つまりmexになりうる数は連続するM個の中に出ないことを、 $A_i$ の位置から求める。

### ABC 195-D

コードは[こちら](https://atcoder.jp/contests/abc195/submissions/41174399)

$N, M, Q$ が小さいのでgreedyでいけそう。

実際価値が大きい荷物を、その荷物が入る最小の箱に収めればよい。そうでなくて、同じ価値のものをもっと大きな箱に入れるのも、同じ大きさに価値が低い荷物に入れるのも意味がない(交換すればいい)。クエリ間に依存関係はなく、 `std::multiset` で箱を管理して荷物の入った箱を取り除けばいい。

### ABC 197-C

コードは[こちら](https://atcoder.jp/contests/abc197/submissions/40787182)

$N$ が小さいので全探索する。

### ABC 197-D

コードは[こちら](https://atcoder.jp/contests/abc197/submissions/40786695)

ベクトルを回転させれば求まる。

### ABC 198-E

コードは[こちら](https://atcoder.jp/contests/abc198/submissions/41332625)

$N=10^5$ ならDFSできる。

なので木を頂点1からDFSして、途中にある色を数えればいい。木なので葉に向かうときに経由した頂点の色を加え、根に向かうときに頂点の色を除く。

### ABC 200-D

コードは[こちら](https://atcoder.jp/contests/abc200/submissions/41162337)

鳩の巣原理。

鳩の巣原理であっさり解ける。こういう発想も重要である。定石通りDFSと再帰で求めてもいいが、パスを保存しながらエッジケースを実装するのが難しい。[コードはこちら](https://atcoder.jp/contests/abc200/submissions/41164561)。

### ABC 202-D

コードは[こちら](https://atcoder.jp/contests/abc202/submissions/41083402)

上の桁から順番に決めていく。
- 未決定の桁のうち、最上位桁をaをして残りの組み合わせがk以下なら、最上位桁をaをして残りの桁を決める
- そうでなければ最上位桁をbにして、kから残りの桁が取りうる組み合わせを引いてあら、残りの桁を決める
- aとbのどちらか一方が残っていなければ、残りはbだけまたはaだけに決まる

aとbの組は $2^{a+b}$ なので、組み合わせの数は 32-bit intでは収まらないが64-bit intには収まる。

### ABC 203-D

コードは[こちら](https://atcoder.jp/contests/abc192/submissions/40827469)

答えが整数 $n$ ちょうどであることを確認するのは大変だが、答えが $n$ 以上または以下であることを確認するのは容易である。

中央値を求めるのではなく、中央値 $median$ を決め打ちする。中央値を決める順位の定義 $rank = \lfloor k^2/2 + 1 \rfloor$ より、

1. すべての池で中央値を超える要素数が $rank$ 以上なら中央値を上げられる
1. いずれかの池で中央値を超える要素数が $rank - 1$ 以下なら中央値を下げられる

と $left-right$ 間を二分探索する。中央値を超える要素数を池ごとに数えるのは、二次元累積和でできる(累積和の逆算が池の要素数)。境界条件がややこしいが、境界条件 $left+1=right$ ではrightが二番目を満たす最低値であり、求める答えである。

### ABC 204-D

コードは[こちら](https://atcoder.jp/contests/abc204/submissions/40775342)

値域から計算量が少ないことが読み取れる。

$T_i$ が1000通り、 $N$ が100なので、 $T_i$ の和は10万通りしかない。よってオーブンを使う時間として10万通りがありうるか否かを計算すればよい。 $sum(T_{1..N})/2$ 以上の最も近い和が答えである。

### ABC 205-D

コードは[こちら](https://atcoder.jp/contests/abc205/submissions/40766298)。もっと簡潔に実装できる。

$K_i$​ がAに含まれるなら、Aに含まれない数まで滑っていくと考える。 $A_j$ 以下でAに含まれない整数の数は、Aを昇順に並べ替えてスキャンすると分かるので、これを二分探索すればよい。

### ABC 206-D

コードは[こちら](https://atcoder.jp/contests/abc206/submissions/40765593)

Union-find木は推移関係を表現できる。

AをBに置き換え、BをCに置き換えれば、AはCになるという推移則が成り立つ。なのでAからB、BからCに置き換えると分かっているなら、AからCまたはCからAへの置き換えは要らない。これをunion-find木で管理する。答えはunion-find木に追加した回数である。

### ABC 207-D

コードは[こちら](https://atcoder.jp/contests/abc207/submissions/40897353)

この種の数学問題は正解率が低いので、獲れると差がつく。

重心で回転すれば、二つの図形が一致するならすべての点が重なる。一方を固定すれば、回転角は点の数だけしかない。原点からの距離が一致する点を見つけて(見つからないなら二つの図形が一致しない)角度をそろえ、すべての点の座標が一致するかをどうかを一通りの回転角で試してみる。

すべての点の座標が一致するかどうかを総当たりで計算してよいのである。我ながら惜しかった。

### ABC 208-D

コードは[こちら](https://atcoder.jp/contests/abc208/submissions/40754711)

頂点数が少ないグラフには、ワーシャルフロイド法が使える。

ワーシャルフロイド法のループは外から順に、経由地、出発地、到着地にする。この順番を間違えると解けない。

ワーシャルフロイド法は、経由地の番号が浅い順に最短距離が更新される。この途中結果を集計すれば、問題の答えが求まる。

### ABC 209-D

コードは[こちら](https://atcoder.jp/contests/abc209/submissions/40746700)

二点間の距離は、余分に往復しても計算結果が変わらないことがある。

例えばオイラーツアーは、行きを枝の重み $w$ 、帰りを $-w$ にすれば余分な経路は足し引き0にできて二点間の最短距離(共通の祖先で折り返す)が求まる。

この問題では、一往復すると距離は偶数増えるので、最短距離か寄り道したかで、二点間の距離の偶奇は変わらない。なので二点間の移動は必ず根を経由することにして、根からの距離の和にしても、二点間の距離の偶奇は変わらない。距離が偶数なら街で、奇数なら道路上で出会う。

### ABC 210-D

コードは[こちら](https://atcoder.jp/contests/abc210/submissions/41176226)

盤面を回転すれば絶対値を外せる。

ということで、盤面を4回回転して、左上の駅の方が高いという仮定の下で求める。DPを上手く使う。なんとなく解るというだけでは実装できないので、よく理解する必要がある。

### ABC 211-D

コードは[こちら](https://atcoder.jp/contests/abc211/submissions/41084241)

辺の距離が等しいのでBFSで解く。

キューには距離を載せ、それとは別に頂点1から他の頂点への距離と、他の頂点に行く組み合わせを管理する。

- 辺をたどると最短経路にならない頂点(迂回路の先に頂点)はキューに載せない
- 辺をたどると最短経路以下になる頂点については、その頂点に行く方法の数を足す
- つまり辺の先の頂点が最短経路ちょうどのとき、辺の先の頂点をキューに載せないが、その頂点に行く方法の数を足す。これがこの問題の肝である。

鉄則本の力試し問題 C14の要領で解いたら、ダイクストラ法なので $O(N\*log(N))$ 解法だったために 1791 ms のTLEぎりぎりだった。ここでは辺の長さは固定なのでBFSでよく、過去問の知識を手直しせずそのまま使ってはいけない。

### ABC 212-D

コードは[こちら](https://atcoder.jp/contests/abc212/submissions/40607628)

下駄を履かせる。

変数に一斉に同じ数を足す操作は、足した値をオフセットとして持てば、それぞれの変数を更新しなくて済む。オフセットの初期値は0である。

### ABC 213-D

コードは[こちら](https://atcoder.jp/contests/abc213/submissions/40687688)

辺の数が頂点の数-1で、すべて頂点が連結なら木である。

辺を `std::vector<std::vector<Num>>` で管理すると、頂点から次にたどる頂点を並べ替えできる。あとはDFSで訪ねればいい。この方法はオイラーツアーなので、スニペットにしておく。

### ABC 214-D

コードは[こちら](https://atcoder.jp/contests/abc214/submissions/40621363)

辺の重みの最大値に関心があるなら、その辺より重い辺を除けばいい。

ということで、軽い辺から重い辺に向かって順番に辺を追加して、最終的に木になるようにする。辺 $(u,v)$ を一本追加したときに、その辺によって推移的に連結可能になる(互いに行き来できる)頂点は、 $u$ の連結成分(最低1個)と、 $v$の連結成分(最低1個)との相互間なので、両連結成分の数の積である。

連結成分はunion-find木で管理する。辺が無い頂点の連結成分は1個で、 `atcoder::dsu::size` もそうなっている。

### ABC 215-D

コードは[こちら](https://atcoder.jp/contests/abc215/submissions/40625861)

エラトステネスの篩っぽいことをする。

これは公式解説通りである。 $A_i$ の素因数の倍数をすべて削除済という印をつける。同じ素因数は一度だけ行う。エラトステネスの篩はかなり計算量が小さいので、似たようなことを頑張って実装しても大変なだけである。

### ABC 216-D

コードは[こちら](https://atcoder.jp/contests/abc216/submissions/40624044)

シミュレーションしてもいいが、しなくても済むことがある。

色が $I$, $J$ 、個体が $I_1$, $I_2$, $J_1$, $J_2$ のボールがある。詰んでいる状況は以下の通りである。

- 同じ筒に $I_1$, $I_2$ がある
- $I_1$ の上に $J_2$ かつ $I_2$ の上に $J_1$ がある (1と2を入れ替えても対称なので同じ)

これだけ検出すればACできた。解を示せと言われたらトポロジカルソートでできるらしい。

### ABC 216-E

コードは[こちら](https://atcoder.jp/contests/abc216/submissions/41336649)

上から整地する。

楽しさが最大のアトラクションに、楽しさが二番目になるまで乗りまくる。次に楽しさが最大だったおよび最初は二番目のアトラクションに、楽しさが三番目になるまで乗りまくる。以下同様に楽しさを整地して、K回乗るかすべてのアトラクションの楽しさが0になるまで乗ればよい。このとき満足度が最大になるので貪欲法で解ける。Kが中途半端に余ったときの処理に気を付ける。

別解として二分探索がある。 [こう実装した](https://atcoder.jp/contests/abc216/submissions/41337654)。

### ABC 217-D

コードは[こちら](https://atcoder.jp/contests/abc217/submissions/40606872)

STLの使いこなしが問われる。

切れ目 `std::set<Num> cuts` を順序付けて並べ、 `cuts.upper_bound(x)` で見つかる。「クエリを処理する時点で切られていないことが保証されます」ので `lower_bound` でよかった。

### ABC 217-E

コードは[こちら](https://atcoder.jp/contests/abc217/submissions/41338149)

コレクションを二つに分ける。

この種の問題で何度も見た通り、ソート済集合と、挿入順序がついた集合の二つを分ける。ソート済集合は `std::multiset` でも優先度キューでもよい。挿入順序は `std::queue` だが、クエリ3で空にするので `std::vector` でもよいかもしれない。

### ABC 218-C

コードは[こちら](https://atcoder.jp/contests/abc218/submissions/40976311)

実際にやってみる。

余白の削除と回転はそこそこ長いコードになるので、あらかじめコードスニペットにしておく。

### ABC 218-D

コードは[こちら](https://atcoder.jp/contests/abc218/submissions/40606793)

制約をよく見る。

$N$ が小さいので二重ループできる。長方形の頂点は、対角線上の二点を定めれば残りも求まる(x軸とy軸に並行なので)。後は総当たりでよい。

### ABC 218-E

コードは[こちら](https://atcoder.jp/contests/abc218/submissions/41338401)

逆から考える。

辺を除くのではなく、辺を付け足すことを考えると、union-find木を活用できる。

報酬が負の辺は除く価値がないので最初から存在することにする。このとき辺を増やせばいつかは全頂点が連結になる。これは最小全域木を構成するアルゴリズムと同じである。

- 辺 $(A_i, B_i)$ の $A_i, B_i$ が連結なら、連結成分は増えないので辺を足す意味は無い。これは辺を除くことの逆操作なので、報酬 $C_i$ をもらえる。
- 辺 $(A_i, B_i)$ の $A_i, B_i$ が連結でなければ、連結成分が増える。報酬はもらえない。

### ABC 219-D

コードは[こちら](https://atcoder.jp/contests/abc219/submissions/40632819)

繰り返しになるが、制約をよく見る。

たこ焼きとたい焼きはそれぞれ300個しか食べないのだから、300個以上は一律300個とみなして構わない。そうすれば $A_{1..N}$ から任意の要素を取ったときの和として取りうる値は、301通りしか考えなくて済む。

### ABC 220-D

コードは[こちら](https://atcoder.jp/contests/abc220/submissions/40606244)

悩むより手を動かすこともときには大事。

問題文の通り実際に実装すると答えが求まる。 $(10^5, 10)$ 要素のテーブルを作ってもMLEしないので、省メモリを考えるのは時間の無駄である。

### ABC 221-D

コードは[こちら](https://atcoder.jp/contests/abc221/submissions/40586653)

いもす法である。

いつも通り出入りイベントを定義して、同一時刻を圧縮してから計算する。

### ABC 222-D

コードは[こちら](https://atcoder.jp/contests/abc222/submissions/40594939)

制約をよく見ると、値域が狭い。

基本は数列の $i$ 番目までみて、 $C_i=J$ なら $dp[i][j]$ 通りである。 $dp[i][j]$ を引っ張ってくる元は、最も広い区間で $dp[i-1][a_{i-1}..b_{i-1}]$ なので、jについて累積和を取らないとTLEする。

### ABC 223-D

コードは[こちら](https://atcoder.jp/contests/abc223/submissions/40605953)

A happens before B という条件は有効グラフで表現できる。

すべての条件をを満たす解があるなら、トポロジカルソートで解を得られる。トポロジカルソートに一意性はないが、優先度キューを使うとできるだけ頂点番号が最小のものから並べた解が得られる。

トポロジカルソート可能と循環(サイクル)が無いことは同値である。トポロジカルソート後の頂点数が入力より少なければ、トポロジカルソートできなかった、つまりサイクルがあったと分かる。

### ABC 224-D

コードは[こちら](https://atcoder.jp/contests/abc224/submissions/41129806)

状態遷移はグラフで表現できる。

この種のパズルは、コマではなく空白を動かすと考える。すべてのコマの状態を遷移前と遷移後を辺で結び、状態間の最小距離が答えだ。よってBFSで求まる。C++で1秒掛かる。

### ABC 225-D

コードは[こちら](https://atcoder.jp/contests/abc225/submissions/41130232)

電車の前と後を別の頂点と考える。

公式はfrontとbackという二つの頂点配列を用意し、車両をindexとしている。頂点を一つの配列で管理し、奇数を車両の先頭、偶数と車両の末尾としてもいいが、公式のように上手く考えないとif文だらけでコードが長くなる。

### ABC 226-D

コードは[こちら](https://atcoder.jp/contests/abc226/submissions/40584260)

最少公約数を使えばその倍数は表現できる。

$N$ が小さいので、総当たりで最小公約数を求められる。あとは `std::unique` なり `std::set` なりで重複を排除する。

### ABC 227-D

コードは[こちら](https://atcoder.jp/contests/abc227/submissions/41130349)

二分探索と、縦の物を横にする。両方思いつくのは結構大変である。

条件を満たすのにちょうど $K$ 人必要なことを示すのは難しい。しかし $K$ 人以上ならできて $K-1$ 人以下ではできないことは示せそうである。

$N$ 個のプロジェクトを構成可能かどうかは、プロジェクトに人を集めるのではなく、部署からプロジェクトに人を出せるかどうか判断する方が簡単である。

部署からプロジェクトに出す人数は、プロジェクトの数か部署の人数かどちらか少ない方である。よって人数が多い部署から
プロジェクト1,2,... に人を出し、足りなければその次に人数が多い部署からプロジェクト3,4,... に人を出す、というのを繰り返せば $N$ 個のプロジェクトを構成可能かどうかわかる。縦のものを横にするとすんなり解ける。

例によって整数の二分探索は、幅が2のときが大変なので、 $(right - left) > 1$ に限る。体で覚える。

### ABC 228-D

コードは[こちら](https://atcoder.jp/contests/abc228/submissions/40573698)

指定された値以上に滑っていくことを想像する。

`std::set::lower_bound` がうってつけである。
- 値が -1 の要素を全部入りとして集合 `std::set` で持っておく
- 添え字が $x_i$ 以上(Nは0にループする)で -1 の要素は集合にあるはずだから探す
- $A_h$ が $x_i$ から来たことを書き留めて、クエリ2で返す。まだ書き留めてないなら、クエリ2の返り値は-1である。

### ABC 229-D

コードは[こちら](https://atcoder.jp/contests/abc229/submissions/40563832)

二分探索には向かないが尺取り法ならいけそう。

先頭からみて、連続するXが最長何個か求める。これも公式解説は累積和を用いたすっきりした解法で、私の元の解法はif文だらけでごちゃごちゃして見づらい。尺取り法も二分探索と同様に、型に嵌めて覚える。

### ABC 229-E

コードは[こちら](https://atcoder.jp/contests/abc229/submissions/41402485)

Union-find木は辺を削除できない。

なので辺が無い状態から辺を付け加える。連結成分の数はライブラリからは直接求められないが、以下から求まる。初期状態は頂点も辺もないので連結成分は0個である。

- 頂点1個を加えたら1増える
- 辺を1本加えて、非連結成分な頂点を結んだら1減る

### ABC 230-D

コードは[こちら](https://atcoder.jp/contests/abc230/submissions/41132917)

Greedyでいけそうと思ったらgreedyな件である。

並べ替えをどうするかで実装量が変わる。公式解説は非常にすっきりして、そうでないとif文だらけになる。229-D と同様に、尺取り法のような単純なループで実装する方法を覚える。尺取り法はleftをfor eachしてカウンタをインクリメントする方が、条件に合うときだけイテレータをインクリメントするより書きやすい。Leftとrightの両方を自由に動かすとややこしい。

### ABC 230-E

コードは[こちら](https://atcoder.jp/contests/abc230/submissions/41403384)

除算の商を固定して、その商になるような割る数を考える。

$d = \lfloor n/i \rfloor$ を満たす $i$ は $\lfloor n/d \rfloor - \lfloor n/(d+1) \rfloor$ 個である、 $\sqrt{n}$ に対して対称性があることを利用する。考えるとややこしいので、こちらの[解説](https://kanpurin.hatenablog.com/entry/2021/12/07/211249)のまま実装した。

### ABC 231-D

コードは[こちら](https://atcoder.jp/contests/abc231/submissions/40573391)

ループ検出はトポロジカルソートでできるが、union-find木の方が簡単である。

木構造つまり連結している頂点同士はたどっていけるがループが無い、という状況で、連結成分にある頂点同士を短絡するとループになる。というのをunion-find木だと簡単に確認できる。それと、次数が3以上の頂点があると題意を満たさないことも忘れずに検出する。

### ABC 232-D

コードは[こちら](https://atcoder.jp/contests/abc232/submissions/40560222)

再帰がそれほど深くなければDFSで書ける。

公式回答は右下から左上に向かってループで実装している。左上から右下に向かっても同じことができるし、ループではなくDFSでも解ける。

### ABC 233-D

コードは[こちら](https://atcoder.jp/contests/abc233/submissions/40559753)

下駄を履かせる、つまりオフセットで考える。

$k = sum(A_l..A_r) = sum(A_1..A_r) - sum(A_1..A_{l-1})$ である。つまり $l-1$ までの累積和をオフセットとして累積和を検索すればよい。

### ABC 233-E

コードは[こちら](https://atcoder.jp/contests/abc233/submissions/41403973)

自力で筆算を実装する。縦の物を横にする。

なので任意精度整数の足し算と、10で割る操作を実装すればよい。しかし10で割る操作をそのまま実装すると計算回数が桁数の2乗になってTLEする。なので上位 $i$ 桁を $i=1..size(X)$ について求めた累積和を求める。こうすれば上から $i$ 桁目には、 $i=(1..i-1)$ 桁の数字の和と、下の桁からの繰上りを足せばよい。最上位桁の繰上りを忘れないように。

任意精度整数を用いた別解をC++と `boost::multiprecision::cpp_int` で実装したらTLEした。

### ABC 234-D

コードは[こちら](https://atcoder.jp/contests/abc234/submissions/41133279)

一度圏外に落ちたら復活できない。

のでこれまでの上位K番目までの値を `std::priority_queue` で持ち、数がくるごとに圏内か圏外か調べて集合を更新する。

### ABC 234-E

コードは[こちら](https://atcoder.jp/contests/abc234/submissions/41407260)

候補を全列挙してもよいことがある。

等差数は少ないので全列挙してよかった。これは思いつかなかった。

$X$ 以上の等差数を辞書順比較で実装したらかなりのコード量になる。先頭の桁の数字が $c$ 、桁の数字の差を $d$ として、等差数 $N = c, c+d, c+2d, ...$ について

1. すべての桁について、数字が0以上9以下に収まる
1. $N \geq X$ である。つまり辞書式順序で以下が成り立つ
  - 上から $i$ 桁目が Xより大きい $X_i < c+d*(i-1)$
  - 上から $i$ 桁目が Xと同じ $X_i = c+d*(i-1)$ で $i+1$ 桁目についてこれらの条件を満たす

となる $N$ を求める。先頭の桁が $c$ , $d=-9..9$ について上記の条件1,2を満たす数を求める。それでだめなら $c+1$ , $d=-9..9$ について条件1を満たす数を求める(条件2は必ず満たすので調べなくていい)。全桁 $c+1$ なら($d=0$) $X$ より大きな等差数なので、そういう $N$ は必ず見つかる。

### ABC 235-D

コードは[こちら](https://atcoder.jp/contests/abc235/submissions/41133569)

探索するかどうか悩むより、BFSに任せよう。

DFSでもスタックを使い切らず答えが求まるが、BFSすべきだろう。遷移先の数字は6桁しかないので、Nから1を作るより1からNを作る方が簡単である。

### ABC 236-D

コードは[こちら](https://atcoder.jp/contests/abc236/submissions/40550353)

重複する組み合わせをできるでだけ数えない。

XORは動的計画法できないので総当たりしかないが、 $N=8$ だと思って雑に組むとTLEする。重複なしに組み合わせを網羅する方法を実装する。組の対称性から以下の通り決められる。

- 組1には、人1が必ずいて、人 $2..2N$ の誰か組む
- 組2は、組1が $(1,2)$ なら人3が必ずいて人 $4..2N$ と組む。そうでなれば組1は $(1,i), i\ne 2$ なので、組2には人2が必ずいて、人 $3..2N$ のうち人 $i$ 以外と組む。
- 一般的に組 $k$ には、まだ組んでいない人のうち最も小さい番号の人を固定し、それ以外の残りの人と組む

これをDFSかループ実装すると、すべての組み合わせを再帰的に求められる。

### ABC 237-D

コードは[こちら](https://atcoder.jp/contests/abc237/submissions/40442098)

返り値のイテレータが何かSTLの仕様を把握しておく。

イテレータによる挿入は、挿入した要素を指すイテレータを返す。よって挿入した場所の前後に挿入する処理は、返り値のイテレータを連鎖させればよい。挿入コストが定数の `std::list` を使う。

### ABC 238-D

コードは[こちら](https://atcoder.jp/contests/abc237/submissions/40442098)。解説のように解析的に解かず、かなりややこしい解き方をしたがこれでもACできる。

式変形が問われることがある。

詳しは公式解説を参照。直観的な説明は、加算器を思い浮かべて桁の繰上りが起きない条件とは何かを考えれば分かる。

### ABC 239-D

コードは[こちら](https://atcoder.jp/contests/abc239/submissions/40441134)

Min-max戦略である。

先手が何をしても後手が最善を尽くせば後手必勝、そうでなければ先手必勝である。これを総当たりで求める。

### ABC 239-E

コードは[こちら](https://atcoder.jp/contests/abc239/submissions/41407930)

入力範囲に注目する。

$K \leq 20$ なので、すべての頂点について上位20位を保持して構わない。DFSで求まる。部分木といえば、オイラーツアーでも解けるらしい。

### ABC 240-D

コードは[こちら](https://atcoder.jp/contests/abc240/submissions/40440934)

たまにはスタックを使う。

$k$ 番のボールで消えるのは $k$ 番だけなので、 $k$ 番以外のボールが見えるまで消せばよい。これはスタックがうってつけである。

### ABC 240-E

コードは[こちら](https://atcoder.jp/contests/abc240/submissions/41408663)

題意を諦めずに読み解く。

問題文がとてもややこしいので読解に時間が掛かるが、要するに部分木を葉ノードで分類する、ということである。つまりある二つの部分木について、葉ノードが互いに素なのか包含関係かということを、通し番号で表現する。これは葉を左から右(あるいは右から左)に番号をつければよいので、DFSの訪問順に葉ノードに番号をつければよい。

### ABC 241-D

コードは[こちら](https://atcoder.jp/contests/abc241/submissions/40440793)

解説を読むと様々な方法があって面白い。

クエリ先読みをするかしないかどちらでも行ける。クエリ先読みをしないかつSTLの範囲で解くなら、 `std::multiset` と `std::multiset::upper_bound` を使えばよい。座標圧縮してセグメント木やBITでも行けるらしい。

### ABC 242-D

コードは[こちら](https://atcoder.jp/contests/abc241/submissions/40440793)

ゴールからスタートに再帰する。

再帰の方向を間違えるとどうしようもないことがある。公式解説のようにゴールからスタートに再帰するとあっさり解ける。しかしスタートからゴールに再帰すると、ノード数が $10^{18}$ を超えたところでどうしていいか分からなくなる。

### ABC 243-D

コードは[こちら](https://atcoder.jp/contests/abc241/submissions/40440793)

完全二分木なら、 $i$ 段目のノード数は $2^i$ 目である。

なので ノード $i \geq 1$ の子ノードは $2\*i, 2\*i+1$ と決まる。直に整数演算するとオーバフローするので、いったんtrue/falseの無限列にしてから、二進数とみなして整数に変換する。

### ABC 244-D

コードは[こちら](https://atcoder.jp/contests/abc244/submissions/40437753)

転倒数が答えになる。

一般解は転倒数だがこの問題は奇置換か偶置換かだけ区別できればいい。置換は3通り、状態は6通りしかないので全部数えあげればいい。

### ABC 244-E

コードは[こちら](https://atcoder.jp/contests/abc244/submissions/41411891)

真面目に数え上げると辛いときはDPを使う。

$0..K$ 回移動して、頂点 $1..N$ にいるとき、 $X$ を通った回数が奇数か偶数かというテーブルを作る。テーブルは奇数と偶数の二種類、移動するごとに直前の移動以外は忘れていいので、用意するのは `std::vector<ModInt> table(n+1, 0)` を奇数、偶数、前と今の4個である。前と今のテーブルを入れ替えるのは `std::swap` が便利である。

これをDPで更新する。

- 移動先が $X$ なら、前に $X$ を通った回数が奇数なら今は偶数、前の回数が偶数なら今の回数は奇数である。このように移動元の回数を移動先に加える。
- 移動先が $X$ なら、前に $X$ を通った回数が奇数なら今も奇数、前の回数が偶数なら今の回数も偶数である。

### ABC 245-D

コードは[こちら](https://atcoder.jp/contests/abc245/submissions/40436335)

小学生の筆算である。

多項式の除算を筆算するには、単に10進数ではない割り算と考えればよい。

### ABC 246-D

コードは[こちら](https://atcoder.jp/contests/abc246/submissions/41135366)

値域に注意する。

$10^{18}$ の三乗根は $10^{6}$ なので、aを固定した全数探索でいけそうである。私はaを固定してbを二分探索で求めたので $log(N)$ 余分に実行時間が掛かっている。公式解説にある通り、 $a$ が増えれば $b$ の上限は単調減少するので二分探索は要らない。単調減少なら二分探索ではなく尺取り法なので $log(N)$ コストが無くなるのは、問題によっては無視できない(TLEする)。

整数の累乗が式で与えられときに定義域や値域を求めよ、という問題は探索範囲を上手く狭めないとTLEする。

### ABC 247-D

コードは[こちら](https://atcoder.jp/contests/abc247/submissions/40406298)

ランレングス符号化である。以上。

### ABC 248-D

コードは[こちら](https://atcoder.jp/contests/abc248/submissions/40405883)

値域に注意する。

$A_i$ は $N$ 以下で20万通りしかない。なのでそれぞれの値がいつ出てくるか数えておけばよい。そうすれば位置を与えた時にそれ以前またはそれ以後の出現位置を、 `std::lower_bound` で検索できる。

### ABC 249-D

コードは[こちら](https://atcoder.jp/contests/abc249/submissions/41135690)

計算量解析が重要である。

素朴な方法は、 $A_i, A_j, A_k$ が全て異なる、二つが一致 $A_j=1$ 、三つが一致 $A_i=1$ に場合分けして数える。これでも上手くいくがかなりめんどくさい。

公式解説にある通り、二重ループの計算量は実は小さい。 $\sum_{1..i} (1/i) \sim log(n)$ である。なので計算量解析をした上で二重ループに持ち込んで構わない。

### ABC 250-D

コードは[こちら](https://atcoder.jp/contests/abc250/submissions/41136954)

やはり値域に注意する。特に変数間の制約は大事。

$10^{18}$ の三乗根は $10^{6}$ なので $q$ の上限は $10^{6}$ と解る。よって $q$ を全探索して $p$ の個数を求めればいい($p$ を全探索して $q$ を求めると $p\*q^3$ が64-bitに収まらない)。

素数表を二分探索してもいいし、尺取り法でも求まるらしいが `std::upper_bound` の方がコードは簡潔である。素数表を求める方法は頻出なのでスニペットにしておく。

### ABC 251-D

コードは[こちら](https://atcoder.jp/contests/abc251/submissions/40402638)

n進数表記とは、ばらばらの桁を集めて数を表示する方法である。

Nim数は2進数のそれぞれの桁を独立に扱えるのが原理である。同じ原理を2進数以外でもできる。100進数を導入すると、10進数2桁をひとくくりにできて、297通り(0はおもり無しに相当する)の数を表現できる。2進数の複数ビットをまとめれば上手くいくのではと思って、300個以下に減らなかったのはちょっと惜しい。

### ABC 252-D

コードは[こちら](https://atcoder.jp/contests/abc252/submissions/40401207)

包除原理が使える。

3つの数が異なる組を数えるのは大変だが、3つのうち2つの数が同じ組、3つとも同じ組を数えるのは容易である。

### ABC 253-D

コードは[こちら](https://atcoder.jp/contests/abc253/submissions/41139704)

やはり包除原理が使える。

整数をAで割った余りとBで割った余りは、AとBの最小公倍数の周期で求まる。ので求めようと思えば求まるが大変煩雑である。包除原理を使って、AまたはBの倍数、AおよびBの倍数を数えるとあっさり終わる。

### ABC 253-E

コードは[こちら](https://atcoder.jp/contests/abc253/submissions/41412786)

累積和でDPの計算量を減らす。

素直にDPするとTLEするので、累積和を使って $sum(A_{1..m})$ を求めて置く。 $K=0$ の扱いに注意する( __これを忘れるとWAする__ )。

### ABC 254-D

コードは[こちら](https://atcoder.jp/contests/abc254/submissions/40399800)

公式解説の最初の方にある方法とはかなり異なる。

$i$ を素因数分解して、ある素因数が奇数個あったとする。 $i \* j$ を平方数にするためには、 $i \* j$ の素因数が偶数個になるよう、 $j$ がこの素因数を必ず含む必要がある。例えば $i = p \* q^3$ なら、 $n \geq j = p \* q \* r \* r$ である。 $1 \leq r \leq \sqrt{n / (p \* q)}$ から、 $i$ を固定した時の $j$ は $r$ 個であることが分かる。

### ABC 255-D

コードは[こちら](https://atcoder.jp/contests/abc255/submissions/40376770)

Qが大きいので、累積和が必要と解る。

Aを昇順に並び替えても答えは変わらないので並び替える。そうすると $X_i$ より大きい数と小さい数に二分でき、それぞれの個数は `std::lower_bound` から分かる。後は累積和を使って答えを求める(幅が要素数、高さが $X_i$ の長方形を切り取る)。

### ABC 256-D

コードは[こちら](https://atcoder.jp/contests/abc256/submissions/40376688)

区間といえばいもす法。

ということで区間の累積和を取る。正の累積和が続く区間を合併し、累積和が0になったところで別の区間に切り分ければよい。ランレングス符号化と似ている。

### ABC 257-D

コードは[こちら](https://atcoder.jp/contests/abc257/submissions/40397162)

頂点が少ないグラフはワーシャルフロイド法。

ということでワーシャルフロイド法で解ける。最低で何回訓練を行う必要があるかを距離と定義し、距離の和をsumではなくmaxにすると、どの経由地を通ったかで最短距離を求めることができる。

### ABC 258-D

コードは[こちら](https://atcoder.jp/contests/abc258/submissions/40376643)

残機つぶしを思い出す。

あるステージから先に進まずそのステージを解き続ける方が、ステージの繰り返し回数に対して必要な時間が減るということである。今のステージから先に進む必要はなく、そうでなければ先のステージに進み、前のステージに戻ってもいいことは何もない(前のステージも今のステージもストーリー映像はみなくていいのだから)。これを全ステージ試せば解る。

### ABC 259-D

コードは[こちら](https://atcoder.jp/contests/abc259/submissions/40369535)

推移可能といえばunion-find木

二つの円が重なっているかどうかの判定は、以前書いた通りである。

### ABC 260-D

コードは[こちら](https://atcoder.jp/contests/abc260/submissions/40368857)

たまには使うスマートポインタ。

カードの山を `std::set<Num>` で持ち、山の一番の番号をキーとして連想配列に入れる。このとき素のコンテナではなくスマートポインタ経由にすると、山に重ねたカードが変わったとき `std::move` で移せる。ムーブではなく山をコピーして削除だと時間が掛かるかもしれない(ムーブのコストはplaceholderのポインタだけかもしれないが)。

### ABC 261-D

コードは[こちら](https://atcoder.jp/contests/abc261/submissions/40448381)

二次元DP。

公式解説通り、i回目までコイントスを行い、現在のカウンタがjである、というDPを作ればよい。

### ABC 262-D

コードは[こちら](https://atcoder.jp/contests/abc262/submissions/40396543)

三次元DP。

公式解説通り、先頭j項からk項選んだ総和をiで割った余りremになる、というDPを作ればよい。

### ABC 263-D

コードは[こちら](https://atcoder.jp/contests/abc263/submissions/41151332)

一次元DP。

公式解説通りだが、訓練しないと簡潔なコードを速く短く正確に描けるようにならない。

### ABC 264-D

コードは[こちら](https://atcoder.jp/contests/abc264/submissions/40350489)

転倒数。

atcoderが異なる一文字ずつからなるので、a..rの出現順序で転倒数を数えればいい。

### ABC 265-D

コードは[こちら](https://atcoder.jp/contests/abc265/submissions/40350152)

累積和があれば部分和は求まる。

あとは、`std::lower_bound` で探せばよい。

### ABC 266-D

コードは[こちら](https://atcoder.jp/contests/abc266/submissions/40349710)

引く二次元DP。

ある時刻 t に 場所 i に居るかでDPする。今 i に居るためには j 時間に居られる(出発しなけばならない)範囲が限られるので、それを基に引くDPすればよい。

### ABC 267-D

コードは[こちら](https://atcoder.jp/contests/abc267/submissions/40348695)

等比数列の公式っぽい。

等比数列の公式
$$\sum_{i}^{n} a^i = a^{n+1}/(a-1)$$
は、掛けてずらして引くことで得られる。この問題も足して引くことで、Bの始点 $ofs$ をずらしたときの値が求まる。

$$\sum_{i}^{M} i \times B_{i+ofs+1} = \sum_{i}^{M} i \times B_{i+ofs} + M \times B_{M+1} - \sum_{i}^{M} B_{i+ofs}$$

最後の一項は累積和から求まる。

### ABC 268-D

コードは[こちら](https://atcoder.jp/contests/abc268/submissions/40340607)

ややこしいことは再帰にやらせよう。

文字列の連携をDFSで再帰すれば解けるし、TLEしない。

### ABC 269-D

コードは[こちら](https://atcoder.jp/contests/abc269/submissions/40331434)

連結成分といえば、union-find。

ということで、マスの連結関係をunion-findに登録すればいい。

### ABC 270-D

コードは[こちら](https://atcoder.jp/contests/abc270/submissions/40330848)

Min-max戦略である。

残り $i$ 個の石について、最善手を打った時に得られる石の総数を $score(i)$ とする。残り $i$ 個の石について、選択肢 $A_i$ を考える。 $i < A_i$ の手は打てず、 $i \geq A_i$ なら

- 今 $i - A_i$ 個の石が手に入り、残りは $p = i - A_i$ になる
- 相手が最善を尽くすなら、相手は次の手番で $score(p)$ 個の石を取る
- 合わせて自分が取る石の総数は $p + score(p)$ 個である

よって $score(N)$ をすべての手 $A_{1..K}$ について再帰的に求めることで答えが求まる。

### ABC 271-C

コードは[こちら](https://atcoder.jp/contests/abc271/submissions/41219794)

C問題としてはかなりややこしい。

1. 重複している巻は、一つを残してすべて売ってよい
1. N巻より先は読めないのですべて売ってよい
1. 持っていない巻のうち最小のものを買う
1. 持っている巻は買わない

重複している巻が1冊または0冊のときの実装が回りくどくなってしまった。公式解説を読んでコードを改善する。

### ABC 271-D

コードは[こちら](https://atcoder.jp/contests/abc270/submissions/40330848)

部分和である。

$N, a, b$ が小さいので、部分和は1万通りしかなく、したがってある部分和を作る表裏のシーケンスを全部列挙すればよい。

### ABC 272-D

コードは[こちら](https://atcoder.jp/contests/abc272/submissions/41152439)

マスが少ないので網羅する。

400x400マスしかないので、行ける場所を頂点、行く方法を辺で結んだグラフを構築して、最小距離を求めればよい。グラフと同時に最小距離を求める方がおそらく速い。

### ABC 273-D

コードは[こちら](https://atcoder.jp/contests/abc273/submissions/40205187)

壁の位置を二分探索するのも、番兵を導入して条件分岐を減らすのも、以前見たような気がする。

### ABC 274-D

コードは[こちら](https://atcoder.jp/contests/abc274/submissions/40203374)

独立に考えられる変数を分ける。

x座標とy座標は独立なので別々に考える。そうすれば $A_i$ の $i$ が奇数と偶数を独立な問題として考える。 $x$, $y$ が小さいので、 `std::set` で取りうる部分和を全列挙すればいい(取りうる値の種類が少ないなら `std::vector` の方が挿入コスト $log(N)$ がないので速い)。

### ABC 275-D

コードは[こちら](https://atcoder.jp/contests/abc275/submissions/40202652)

再帰の深さを考えてDFSする。

再帰の深さは対数オーダーなので、DFSしてもスタックはあふれない。よってメモ化しながら再帰すると答えが求まる。

### ABC 276-D

コードは[こちら](https://atcoder.jp/contests/abc276/submissions/40202341)

最大公約数。

- 2と3で割り切ったあと残った数(1でもよい)。残った数が不一致なら -1 。
- すべての $a_i$ を2と3で割れる最小回数(0回でもいい)

である。

### ABC 277-D

コードは[こちら](https://atcoder.jp/contests/abc277/submissions/40201956)

余りが滑っていくのは何度目かである。

mod M が連続する(Nは0にループする)ならテーブルに置けるので、そのような run を求める。Run以外のカードの総数が手札に残るので、その総和を求める。

### ABC 278-D

コードは[こちら](https://atcoder.jp/contests/abc278/submissions/40195622)

キャッシュの無効化またはバージョン管理を思い出す。

クエリ1は、既に数列にある要素を無効化して $x_q$ で上書きすると考える。以後 $x_i$ の読み書きで、要素が無効化されたら $x_q$ を使い、そうでなければ $x_i$ を使う。

### ABC 279-D

コードは[こちら](https://atcoder.jp/contests/abc279/submissions/41153208)

実数関数は素直に探索すればよい。

下に凸である、つまり微分が常に正であることは分かるので、三分探索で求まる。

### ABC 280-D

コードは[こちら](https://atcoder.jp/contests/abc280/submissions/40186305)

解析的に求められるようだが、迷ったら決め打ちする。

$K$ の素因数を求める。 $K$ が素因数 $p$ を $i$ 個含むとして、 $n$ を決め打ちして $n$ 以下の数を $p$ で割り切れる合計回数が $i$ になる $n$ を二分探索する。この合計回数は、ルジャンドルの定理 $\lfloor 1/p \rfloor + \lfloor 1/p^2 \rfloor ...$ で求まる。このような $n$ の最大値が、求める $k$ である。

### ABC 281-D

コードは[こちら](https://atcoder.jp/contests/abc281/submissions/40163434)

三次元DP。

余りで分類するのも定番である。i個目までからj個目まで選んで、総和の余りがremになるような組の総和を更新する。

### ABC 282-D

コードは[こちら](https://atcoder.jp/contests/abc282/submissions/40143848)

二部グラフでないグラフに、余計な辺を足しても二部グラフではない。

連結成分分解は例によってunion-find木である。二部グラフかどうかは、連結成分をBFSで実際に彩色すれば分かる。彩色できないなら辺を足してもやはり二部グラフではない。

よって題意を満たすもの個数は、すべての頂点の組み合わせの数から、すでに連結されている頂点間と、二部グラフの同じ色同士を結ぶ辺を除く。

### ABC 283-D

コードは[こちら](https://atcoder.jp/contests/abc283/submissions/40141733)

括弧と言えば、プッシュダウンオートマトンとスタックである。

括弧と併せて、括弧間のボールをスタックに積めば、スタックから括弧を取り出した時に開き括弧と閉じ括弧に対応するボールも取り出せる。

### ABC 284-D

コードは[こちら](https://atcoder.jp/contests/abc283/submissions/40141733)

三乗根なので $10^6$ あればよさそうである。探索範囲を相補的にしないとTLEする。

$p < q$ なら $q$ が大きいので素数判定に持ち込むと言いたいが、そうすると $q \leq 10^9$ の探索が必要になりTLEする。なの $q$ を小さい順に調べる。

- $q \leq 10^6$ を決め打ちして求まる $p$ は、 $p$ が整数かどうか調べれば分かる
- $q > 10^6$ なら $p < 10^6$ なので、 $p \leq 10^6$ を決め打ちして求める $q$ は $q$ が整数かどうか調べれば分かる
- 両者で求まる $p, q$ が重なっていても(不等号を雑に組むとそうなる)、重複を後から除けばいい

公式解説はもっと体系的である。

### ABC 285-D

コードは[こちら](https://atcoder.jp/contests/abc285/submissions/40124660)

可能かどうか判断するだけなら、手順を求める必要はない。

名前の変更関係に循環参照がなければ、依存関係の連鎖の先にある物から順に処理すればよい。なのでサイクルがあるか調べるだけでいい。Union-findが簡単である。

### ABC 286-D

コードは[こちら](https://atcoder.jp/contests/abc286/submissions/40122100)

入力の範囲をよく確かめる。

ちょうど $X$ 払う方法を求めるのは難しいが、金額が 5000 までしかないのだから 1..5000円 払えるかどうか部分和を求めればよい。

### ABC 287-D

コードは[こちら](https://atcoder.jp/contests/abc287/submissions/40119864)

一致関係は単調減少。

マッチする文字列にマッチしない文字の組を加えたら、マッチしない文字列になる。よって文字の組を加えていけば、文字列がマッチするかどうかは逐次的に分かる。

### ABC 288-D

コードは[こちら](https://atcoder.jp/contests/abc288/submissions/40112367)

不変量に注目する。

$A_i$ に $c$ を足すと、 $i \: mod \: K=0..{K-1}$ を一斉に $c$ 足し引きする。よって $i \: mod \: K$ の $i$ ごとの累積和が等しければ適切な $c$ を選んで $A$ をすべて0にでき、そうでなければ0にならない成分が残る。

### ABC 289-D

コードは[こちら](https://atcoder.jp/contests/abc289/submissions/40101457)

一次元DP。

到達可能かどうかだけ伝搬すればよい。

### ABC 290-D

コードは[こちら](https://atcoder.jp/contests/abc290/submissions/40072162)

余りで分類する。

$N$ と $D$ の最小公倍数を周期として印をつける。 $K$ を $LCM(N,D)$ で割った余りだけ進んだところに $LCM(N,D)$ 回の印がつく。

### ABC 291-D

コードは[こちら](https://atcoder.jp/contests/abc291/submissions/40065620)

一次元DP。

隣のカードと同じものを選ぶことがあるのかないのかだけで、表のみ、裏のみ、表裏両方のどれにするか決まる。これを基に取りうる組み合わせ数をDPで伝搬する。

### ABC 292-D

コードは[こちら](https://atcoder.jp/contests/abc292/submissions/40010306)

Union-find木。

連結成分の代表ノードが分かれば、そこに属している頂点と辺が分かる。

### ABC 293-D

コードは[こちら](https://atcoder.jp/contests/abc293/submissions/39999052)

次数に注意する。

ループかどうかはBFSで分かる。ループならすべての頂点の次数が2なので、次数1が見つかればループではない。

### ABC 294-D

コードは[こちら](https://atcoder.jp/contests/abc294/submissions/39921015)

std::setは便利。

優先度がある集合(`std::priority_queue`, `std::set`)で管理する。線形時間でも解けるらしい。

### ABC 295-D

コードは[こちら](https://atcoder.jp/contests/abc295/submissions/40193644)

偶奇に注目する。

嬉しい列=出現回数が偶数である。数字は10通り、数字の出現回数が奇数か偶数は $2^{10}$ 通りの状態なので、状態が一致する組み合わせを数えればいい。

### ABC 296-D

コードは[こちら](https://atcoder.jp/contests/abc296/submissions/40277532)

割り切れなければ、割り切れるまで足せばいい。

$M$ を $a$ で割った余りrについて、 $M$ に $r-a$ だけ余分に足せばaの倍数になる。 $a \leq b$ とおいて、 $a \leq \sqrt{M}$ について総当たりすれば求まる。

### ABC 297-D

コードは[こちら](https://atcoder.jp/contests/abc297/submissions/40523439)

ユークリッドの互除法である。

ユークリッドの互除法で何回割ったかを数える。

### ABC 298-D

コードは[こちら](https://atcoder.jp/contests/abc298/submissions/40686611)

mod M 演算を行う。

Qの大きさから、 $10^{6000001} \; mod \; 998244353$ を求めておく。

- クエリ1は、 $S$ を10倍して $x$ 足してから mod
- クエリ2は、 先頭の数字 * 10の桁数乗 を引いてから mod
- クエリ3は、 mod で管理している $S$ を出力する

### ABC 299-D

コードは[こちら](https://atcoder.jp/contests/abc299/submissions/40889045)

二分探索である。

答えに従って解の候補を半分に絞れば、20回で解が一意になるはずである。中点についてジャッジに質問して、

- ジャッジが0を返したら後半に変化点がある。前半は全部0かもしれないが、後半には0から1に変わる場所が少なくとも一か所ある。
- ジャッジが1を返したら後半に変化点がある。後半は全部1かもしれないが、前半には0から1に変わる場所が少なくとも一か所ある。

### ABC 300-D

コードは[こちら](https://atcoder.jp/contests/abc300/submissions/41159188)

累乗の問題は、探索範囲の絞り方が課題である。

$a < b < c$ から、おおよそ $a < 10^{12/4} = 1000$ と解る。なので全探索二重ループと二分探索 $1000^2 \* log_2(1000)$ 回が計算量として容認されるだろう。素数はまばらなので、実際にはもっとループ回数は少ない。いつ探索を打ち切るかが問題である。

- 素数 $a$ を $a^5 \leq N$ まで全探索する
- 素数 $b (> a)$ を $a^2 \* b^3 \leq N$ まで全探索する
- 素数 $c$ の下限と上限を二分探索する。下限は $b+1$ 、上限は $n / (a \* a \* b)$

素数そのものを探索するより、何番目に小さい素数かインデックスを `std::upper_bound` で求める方が簡単である。 $a,b$ ではなく $a,c$ をについて全探索してもよい(解説より)。別の解説では累積和を用いて、整数 $N$ 以下の素数の数を求めている。

### ABC 301-D

コードは[こちら](https://atcoder.jp/contests/abc301/submissions/41402167)

累積和を上手く使う。

二進数で $i \geq 0$ 桁目の $?$ を 1に置き換えられるかどうかは、

- $i$ 桁未満の $?$ をすべて $0$ に置き換えて全体が $N$ 以下になるなら1に置き換える
- そうでなければ、0に置き換える

よって  $i \geq 0..len(s-1)$ 桁目について $S$ の $?$ を 0に置き換えたときの最低値を求めておく。 $S$ のすべての $?$ を0に置き換えて $N$ を超えるかどうかはこの時点で分かるので、超えたら `-1` を出力して終わる。超えなければ  $S$ を上の桁から順にみて、

- 0なら0に置き換えて一つ下の桁を見る
- 1なら1に置き換えて $N$ を超えてしまうなら打ち切り(これは発生しない)。超えなければ一つ下の桁を見る。
- ?は上記の方法で0にするか1にするか決める

ことで答えが求まる。
