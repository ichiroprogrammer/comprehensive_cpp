<!-- deep/md/design_pattern.md -->
# 9 デザインパターン <a id="SS_9"></a>

ソースコードを劣化させるアンチパターンには、以下のようなものがある。

* 大きすぎる関数、クラス、ファイル等のソフトウェア構成物
* 複雑怪奇な依存関係
* コードクローン

こういった問題は、良質なコードを書くという意識を持ったプログラマの継続的な努力と、
ソフトウェア工学の知識によって回避可能である。
本章ではその知識の一翼を担うイディオム、デザインパターンを解説、例示する。

なお、ここに挙げるイディオム、デザインパターンは「適切な場所に適用される場合、
ソースコードをよりシンプルに記述できる」というメリットがある一方で、
「不適切な場所に適用される場合、ソースコードの複雑度を不要に上げてしまう」という負の一面を持つ。
また、この章で取り扱うパターンを覚えたてのプログラマは、自分のスキルが向上したという一種の高揚感や顕示欲から、
それらをむやみに多用してしまう状態に陥ることがある。

___

__この章の構成__

9.1 [イディオム](design_pattern.md#SS_9_1)  
&emsp;9.1.1 [ガード節(Early Return)](design_pattern.md#SS_9_1_1)  
&emsp;9.1.2 [前方宣言ヘッダ(`_fwd.h`)](design_pattern.md#SS_9_1_2)  
&emsp;9.1.3 [RAII(scoped guard)](design_pattern.md#SS_9_1_3)  
&emsp;9.1.4 [Copy-And-Swap](design_pattern.md#SS_9_1_4)  
&emsp;9.1.5 [CRTP(curiously recurring template pattern)](design_pattern.md#SS_9_1_5)  
&emsp;9.1.6 [Accessor](design_pattern.md#SS_9_1_6)  
&emsp;9.1.7 [Immutable](design_pattern.md#SS_9_1_7)  
&emsp;9.1.8 [NVI(non virtual interface)](design_pattern.md#SS_9_1_8)  
&emsp;9.1.9 [二段階文字列化(STRINGIZE)](design_pattern.md#SS_9_1_9)  

9.2 [実装パターン](design_pattern.md#SS_9_2)  
&emsp;9.2.1 [Pimpl](design_pattern.md#SS_9_2_1)  
&emsp;9.2.2 [lightweight Pimpl](design_pattern.md#SS_9_2_2)  
&emsp;9.2.3 [BitmaskType](design_pattern.md#SS_9_2_3)  
&emsp;9.2.4 [Future](design_pattern.md#SS_9_2_4)  
&emsp;9.2.5 [Null Object](design_pattern.md#SS_9_2_5)  
&emsp;9.2.6 [Cでのクラス表現](design_pattern.md#SS_9_2_6)  

9.3 [オブジェクト生成系デザインパターン](design_pattern.md#SS_9_3)  
&emsp;9.3.1 [Singleton](design_pattern.md#SS_9_3_1)  
&emsp;9.3.2 [Named Constructor](design_pattern.md#SS_9_3_2)  
&emsp;9.3.3 [Clone(仮想コンストラクタ)](design_pattern.md#SS_9_3_3)  
&emsp;9.3.4 [Factory](design_pattern.md#SS_9_3_4)  

9.4 [オブジェクトの動作/協調に関するデザインパターン](design_pattern.md#SS_9_4)  
&emsp;9.4.1 [Templateメソッド](design_pattern.md#SS_9_4_1)  
&emsp;9.4.2 [Strategy](design_pattern.md#SS_9_4_2)  
&emsp;9.4.3 [State](design_pattern.md#SS_9_4_3)  
&emsp;9.4.4 [Observer](design_pattern.md#SS_9_4_4)  
&emsp;9.4.5 [Visitor](design_pattern.md#SS_9_4_5)  
&emsp;9.4.6 [Proxy](design_pattern.md#SS_9_4_6)  
&emsp;9.4.7 [Active Object](design_pattern.md#SS_9_4_7)  

9.5 [アーキテクチャパターン(システムレベルの構造)](design_pattern.md#SS_9_5)  
&emsp;9.5.1 [DI(dependency injection)](design_pattern.md#SS_9_5_1)  
&emsp;&emsp;9.5.1.1 [動的DI](design_pattern.md#SS_9_5_1_1)  
&emsp;&emsp;9.5.1.2 [静的DI](design_pattern.md#SS_9_5_1_2)  

&emsp;9.5.2 [MVC](design_pattern.md#SS_9_5_2)  
  
  

___


[インデックス](seminer_intro.md#SS_1_2)/[章の最後](design_pattern.md#SS_9_999)/[次の章](process_and_infra.md#SS_10)

___


## 9.1 イディオム <a id="SS_9_1"></a>

### 9.1.1 ガード節(Early Return) <a id="SS_9_1_1"></a>
ガード節とは、
「可能な場合、処理を早期に打ち切るために関数やループの先頭に配置される短い条件文(通常はif文)」
であり、以下のような利点がある。

* 処理の打ち切り条件が明確になる。
* 関数やループのネストが少なくなる。

まずは、ガード節を使っていない例を上げる。

```cpp
    //  example/design_pattern/guard_ut.cpp 24

    /// @brief a(配列へのリファレンス)の要素について、先頭から'a'が続く数を返す
    /// @param 配列へのリファレンス
    int32_t SequentialA(char const (&a)[3]) noexcept
    {
        if (a[0] == 'a') {
            if (a[1] == 'a') {
                if (a[2] == 'a') {
                    return 3;
                }
                else {
                    return 2;
                }
            }
            else {
                return 1;
            }
        }
        else {
            return 0;
        }
    }
```

上記の例を読んで一目で何が行われているか、理解できる人は稀である。
一方で、上記と同じロジックである下記関数を一目で理解できない人も稀である。

```cpp
    //  example/design_pattern/guard_ut.cpp 77

    int32_t SequentialA(char const (&a)[3]) noexcept
    {
        if (a[0] != 'a') {  // ガード節
            return 0;
        }
        if (a[1] != 'a') {  // ガード節
            return 1;
        }
        if (a[2] != 'a') {  // ガード節
            return 2;
        }

        return 3;
    }
```

ここまで効果的な例はあまりない。

もう一例、(ガード節導入の効果が前例ほど明確でない)ガード節を使っていないコードを示す。

```cpp
    //  example/design_pattern/guard_ut.cpp 48

    std::optional<std::vector<uint32_t>> PrimeNumbers(uint32_t max_num)
    {
        auto result = std::vector<uint32_t>{};

        if (max_num < 65536) {  // 演算コストが高いためエラーにする
            if (max_num >= 2) {
                auto is_num_prime = std::vector<bool>(max_num + 1, true);  // falseなら素数でない
                is_num_prime[0] = is_num_prime[1] = false;
                auto prime_num                    = 2U;  // 最初の素数

                do {
                    result.emplace_back(prime_num);
                    prime_num = next_prime_num(prime_num, is_num_prime);
                } while (prime_num < is_num_prime.size());
            }

            return result;
        }

        return std::nullopt;
    }
```

上記にガード節を適用した例を下記する。

```cpp
    //  example/design_pattern/guard_ut.cpp 94

    std::optional<std::vector<uint32_t>> PrimeNumbers(uint32_t max_num)
    {
        if (max_num >= 65536) {  // ガード節。演算コストが高いためエラーにする。
            return std::nullopt;
        }

        auto result = std::vector<uint32_t>{};

        if (max_num < 2) {  // ガード節。2未満の素数はない。
            return result;
        }

        auto is_num_prime = std::vector<bool>(max_num + 1, true);  // falseなら素数でない。
        is_num_prime[0] = is_num_prime[1] = false;
        auto prime_num                    = 2U;  // 最初の素数

        do {
            result.emplace_back(prime_num);
            prime_num = next_prime_num(prime_num, is_num_prime);
        } while (prime_num < is_num_prime.size());

        return result;
    }
```

ガード節を使っていない例に比べて、

* ネストが減って読みやすくなった
* max_numが1, 2, 65535, 65536である場合がロジックの境界値であることが一目でわかるようになった

といった改善はされたものの、最初の例ほどのレベル差はない。
しかし、ソースコードの改善やリファクタリングのほとんどは、このようなものであり、
この少しのレベルアップが数か月後、数年後に大きな差を生み出すことを忘れてはならない。

[演習-ガード節](exercise_q.md#SS_18_9_1)  

---

### 9.1.2 前方宣言ヘッダ(`_fwd.h`) <a id="SS_9_1_2"></a>
class, struct, enum, enum class等の前方宣言により、特定ヘッダの依存関係を解消することは、
ビルド時間の短縮やリファクタリングを容易にするなど、多くの利点をもたらす。
しかし、前方宣言を必要とする各ヘッダファイルに個別にそれを記述する方式には、看過できない問題が存在する。
実体（クラスや列挙型の定義）側の名前空間、クラス名、あるいはテンプレート引数などが変更された場合、
これを利用する側に散在する前方宣言がその変更に追随せず、両者の間に不整合が生じ得るという点である。
この種の不整合(例えば[ODR](core_lang_spec.md#SS_15_14_10)違反)は、たとえ発生してもコンパイラが直ちに検出できるとは限らず、
実行時の[未定義動作](core_lang_spec.md#SS_15_14_3)や、原因の特定に長時間を要する難解なコンパイルエラーという形で顕在化することも少なくない。

本節で述べる手法は、この問題に対し、前方宣言を単一のヘッダファイル（以下 `*_fwd.h`）
に集約するとともに、実体を定義するヘッダファイル自身にも同じファイルをincludeさせるという構成を取る。
これにより、前方宣言と実体定義との整合性はコンパイラによって機械的に保証されることとなり、
前方宣言の記述を利用側の各ヘッダに分散させる従来の方式が内包していた保守上のリスクを、
設計レベルで排除することが可能となる。

以下に、`a.h`、`a_fwd.h`、`b.h`の3ファイルによる具体的な実装例を示す。

```cpp
// in a.h     class Aの宣言

#include "a_fwd.h"  // NS1::Aの前方宣言のためのヘッダファイル
                    // このincludeによりコンパイル時にa.hとa_fwd.hに矛盾がないことが保証される

namespace NS1 {
class A {
public:
    // 何らかの宣言、定義
    //  ...
};
}
```
```cpp
// in a_fwd.h     class Aの前方宣言

namespace NS1 {
class A;
}
```
```cpp
// in b.h     class Bの宣言

#include "a_fwd.h"  // NS1::Aの前方宣言のためのヘッダファイル

namespace NS2 {
class B {
public:
    // 何らかの宣言、定義
    //  ...

    // ※ ~B()はb.cppで定義する(NS1::Aが不完全型のため、unique_ptrのデフォルトデリータをここで実体化できない)

private:
    std::unique_ptr<NS1::A> a_;
};
}
```
---

### 9.1.3 RAII(scoped guard) <a id="SS_9_1_3"></a>
RAIIとは、「Resource Acquisition Is Initialization」の略語であり、
リソースの確保と解放をオブジェクトの初期化と破棄処理に結びつけるパターンもしくはイデオムである。
特にダイナミックにオブジェクトを生成する場合、
RAIIに従わないとメモリリークを防ぐことは困難である。

下記は、関数終了付近でdeleteする素朴なコードである。

```cpp
    //  example/design_pattern/raii_ut.cpp 19

    // Aは外部の変数をリファレンスcounter_として保持し、
    //  * コンストラクタ呼び出し時に++counter_
    //  * デストラクタタ呼び出し時に--counter_
    // とするため、生成と解放が同じだけ行われれば外部の変数の値は0となる
    class A {
    public:
        A(uint32_t& counter) noexcept : counter_{++counter} {}
        ~A() { --counter_; }

    private:
        uint32_t& counter_;
    };

    char not_use_RAII_for_memory(size_t index, uint32_t& object_counter)
    {
        auto a = new A{object_counter};  // RAIIでない例
        auto s = std::string{"hehe"};

        auto ret = s.at(index);  // index >= 5でエクセプション発生

        // 何らかの処理

        delete a;         //  この行以前に関数を抜けるとaはメモリリーク

        return ret;
    }
```

このコードは下記の単体テストが示す通り、第1パラメータが5以上の場合、
エクセプションが発生しメモリリークしてしまう。

```cpp
    //  example/design_pattern/raii_ut.cpp 72

    auto object_counter = 0U;

    // 第1引数が5なのでエクセプション発生
    ASSERT_THROW(not_use_RAII_for_memory(5, object_counter), std::exception);

    // 上記のnot_use_RAII_for_memoryではエクセプションが発生し、メモリリークする
    ASSERT_EQ(1, object_counter);
```

以下は、std::unique_ptrによってRAIIを導入し、この問題に対処した例である。

```cpp
    //  example/design_pattern/raii_ut.cpp 84

    char use_RAII_for_memory(size_t index, uint32_t& object_counter)
    {
        auto a = std::make_unique<A>(object_counter);
        auto s = std::string{"hehe"};

        auto ret = s.at(index);  // index >= 5でエクセプション発生

        // 何らかの処理

        return ret;  // aは自動解放される
    }
```

下記単体テストで確認できるように、
エクセプション発生時にもstd::unique_ptrによる自動解放によりメモリリークは発生しない。

```cpp
    //  example/design_pattern/raii_ut.cpp 101

    auto object_counter = 0U;

    // 第1引数が5なのでエクセプション発生
    ASSERT_THROW(use_RAII_for_memory(5, object_counter), std::exception);

    // 上記のuse_RAII_for_memoryではエクセプションが発生するがメモリリークはしない
    ASSERT_EQ(0, object_counter);
```

RAIIのテクニックはメモリ管理のみでなく、ファイルディスクリプタ(open-close、socket-close)
等のリソース管理においても有効であるという例を示す。

下記は、生成したソケットを関数終了付近でcloseする素朴なコードである。

```cpp
    //  example/design_pattern/raii_ut.cpp 112

    // RAIIをしない例
    // 複数のclose()を書くような関数は、リソースリークを起こしやすい。
    void not_use_RAII_for_socket()
    {
        auto fd = socket(AF_INET, SOCK_STREAM, 0);

        try {
            // Do something
            // ...
        }
        catch (std::exception const& e) {  // エクセプションはconstリファレンスで受ける。
            close(fd);                     // NG RAII未使用
            // Do something to recover
            // ...

            return;
        }
        // ...
        close(fd);  // NG RAII未使用
    }
```

エクセプションを扱うために関数の2か所でソケットをcloseしている。
この程度であれば大きな問題にはならないだろうが、実際には様々な条件が重なるため、
リソースの解放コードは醜悪にならざるを得ない。

このような場合には、下記するようなリソース解放用クラス

```cpp
    //  essential/h/scoped_guard.h 7

    /// @brief RAIIのためのクラス。コンストラクタ引数の関数オブジェクトをデストラクタから呼び出す
    ///
    #if __cplusplus >= 202002L   // c++20

    template <std::invocable F>  // Fが呼び出し可能であることを制約
    #else  // c++17

    template <typename F>
    #endif
    class ScopedGuard {
    public:
        explicit ScopedGuard(F&& f) noexcept : f_{f}
        {
        }

        ~ScopedGuard() { f_(); }
        ScopedGuard(ScopedGuard const&)            = delete;  // copyは禁止
        ScopedGuard& operator=(ScopedGuard const&) = delete;  // copyは禁止

    private:
        F f_;
    };
```

を使用し、下記のようにすることで安全なコードをすっきりと書くことができる。

```cpp
    //  example/design_pattern/raii_ut.cpp 139

    // RAIIをScopedGuardで行った例。
    // close()が自動実行されるためにリソース解放を忘れない。
    void use_RAII_for_socket()
    {
        auto fd    = socket(AF_INET, SOCK_STREAM, 0);
        auto guard = ScopedGuard{[fd] { close(fd); }};  // 関数終了時に自動実行

        try {
            // Do something
        }
        catch (...) {
            // Do something to recover

            return;
        }

        // Do something
    }
```

クリティカルセクションの保護をlock/unlockで行うstd::mutex等を使う場合にも、
std::lock_guard<>によってunlockを行うことで、同様の効果が得られる。

[演習-RAIIの効果](exercise_q.md#SS_18_9_10)  
[演習-RAII](exercise_q.md#SS_18_9_11)  

---

### 9.1.4 Copy-And-Swap <a id="SS_9_1_4"></a>
メンバ変数にポインタやスマートポインタを持つクラスに

* copyコンストラクタ
* copy代入演算子
* moveコンストラクタ
* move代入演算子

が必要になった場合、コンパイラが生成するデフォルトの
[特殊メンバ関数](core_lang_spec.md#SS_15_6_1)では機能が不十分であることが多い。

下記に示すコードは、そのような場合の上記4関数の実装例である。

```cpp
    //  example/design_pattern/no_copy_and_swap_ut.cpp 8

    class NoCopyAndSwap final {
    public:
        explicit NoCopyAndSwap(char const* name0, char const* name1)
            : name0_{name0 == nullptr ? "" : name0}, name1_{name1 == nullptr ? "" : name1}
        {
        }

        NoCopyAndSwap(NoCopyAndSwap const& rhs) : name0_{rhs.name0_}, name1_{rhs.name1_} {}

        NoCopyAndSwap(NoCopyAndSwap&& rhs) noexcept
            : name0_{std::exchange(rhs.name0_, nullptr)}, name1_{std::move(rhs.name1_)}
        {
            // move後には、
            //  * name0_はnullptr
            //  * name1_はnullptrを保持したunique_ptr
            // となる。
        }

        NoCopyAndSwap& operator=(NoCopyAndSwap const& rhs)
        {
            if (this == &rhs) {
                return *this;
            }

            // copyコンストラクタのコードクローン
            name0_ = rhs.name0_;
            name1_ = rhs.name1_;  // ここでエクセプションが発生すると*thisが壊れる

            return *this;
        }

        NoCopyAndSwap& operator=(NoCopyAndSwap&& rhs) noexcept
        {
            if (this == &rhs) {
                return *this;
            }

            // moveコンストラクタのコードクローン
            name0_ = std::exchange(rhs.name0_, nullptr);
            name1_ = std::string{};  // これがないと、name1_の値がrhs.name1_にスワップされる
            name1_ = std::move(rhs.name1_);

            return *this;
        }

        char const*        GetName0() const noexcept { return name0_; }
        std::string const& GetName1() const noexcept { return name1_; }
        ~NoCopyAndSwap() = default;

    private:
        char const* name0_;  // 問題やその改善を明示するために、敢えてname0_をchar const*としたが、
                             // 本来ならば、std::stringかstd::string_viewを使うべき
        std::string name1_;
    };
```

コード内のコメントで示したように、このコードには以下のような問題がある。

* copy代入演算子には、[エクセプション安全性の保証](core_lang_spec.md#SS_15_13_7)がない。
* 上記4関数は似ているにも関わらず、微妙な違いがあるためコードクローンとなっている。

ここで紹介するCopy-And-Swapはこのような問題を解決するためのイデオムである。

実装例を以下に示す。

```cpp
    //  example/design_pattern/copy_and_swap_ut.cpp 6

    class CopyAndSwap final {
    public:
        explicit CopyAndSwap(char const* name0, char const* name1)
            : name0_{name0 == nullptr ? "" : name0}, name1_{name1 == nullptr ? "" : name1}
        {
        }

        CopyAndSwap(CopyAndSwap const& rhs) : name0_{rhs.name0_}, name1_{rhs.name1_} {}

        CopyAndSwap(CopyAndSwap&& rhs) noexcept : name0_{std::exchange(rhs.name0_, nullptr)}, name1_{std::move(rhs.name1_)}
        {
            // move後には、
            //  * name0_はnullptr
            //  * name1_は""を保持したstd::string
            // となる。
        }

        CopyAndSwap& operator=(CopyAndSwap const& rhs)
        {
            if (this == &rhs) {
                return *this;
            }

            // copyコンストラクタの使用
            CopyAndSwap tmp{rhs};  // ここでエクセプションが発生しても、tmp以外、壊れない

            Swap(tmp);

            return *this;
        }

        CopyAndSwap& operator=(CopyAndSwap&& rhs) noexcept
        {
            if (this == &rhs) {
                return *this;
            }

            CopyAndSwap tmp{std::move(rhs)};  // moveコンストラクタ

            Swap(tmp);

            return *this;
        }

        void Swap(CopyAndSwap& rhs) noexcept
        {
            std::swap(name0_, rhs.name0_);
            std::swap(name1_, rhs.name1_);
        }

        char const*        GetName0() const noexcept { return name0_; }
        std::string const& GetName1() const noexcept { return name1_; }
        ~CopyAndSwap() = default;

    private:
        char const* name0_;  // 問題やその改善を明示するために、敢えてname0_をchar const*としたが、
                             // 本来ならば、std::stringかstd::string_viewを使うべき
        std::string name1_;
    };
```

上記CopyAndSwapのcopyコンストラクタ、moveコンストラクタに変更はない。
また、CopyAndSwap::Swapに関してもstd::vector等が持つswapと同様のものである。
このイデオムの特徴は、copy代入演算子、
move代入演算子が各コンストラクタとSwap関数により実装されている所にある。
これにより[エクセプション安全性の保証](core_lang_spec.md#SS_15_13_7)を持つ4関数をコードクローンすることなく実装できる。

[演習-Copy-And-Swap](exercise_q.md#SS_18_9_6)  

---

### 9.1.5 CRTP(curiously recurring template pattern) <a id="SS_9_1_5"></a>
CRTPとは、

```cpp
    //  example/design_pattern/crtp_ut.cpp 12

    template <typename T>
    class Base {
        // ...
    };

    class Derived : public Base<Derived> {
        // ...
    };
```

のようなテンプレートによる再帰構造を用いて、静的ポリモーフィズムを実現するためのパターンである。
以下にこのパターンを使用した[ミックスイン](glossary.md#SS_17_5_7)の例を示す。

```cpp
    //  example/design_pattern/crtp_ut.cpp 25

    std::atomic<uint32_t> DerivedClass_Count = 0;  // Counterの派生クラスのインスタンス数

    template <typename T>
    class Counter {  // 派生クラスのインスタンスを計測するミックスイン
    public:
        Counter() { ++DerivedClass_Count; }
        Counter(Counter const&) { ++DerivedClass_Count; }
        ~Counter() { --DerivedClass_Count; }
    };

    class A : public Counter<A> {
        // クラスAの実装
        // ...
    };

    class B : public Counter<B> {
        // クラスBの実装
        // ...
    };
```
```cpp
    //  example/design_pattern/crtp_ut.cpp 50

    A a0;
    B b0;

    ASSERT_EQ(2, DerivedClass_Count);  // インスタンスが２個のテスト

    {
        auto a1 = a0;
        ASSERT_EQ(3, DerivedClass_Count);  // コピーによりインスタンスの増加のテスト
    }
    ASSERT_EQ(2, DerivedClass_Count);  // a1のスコープアウトによりインスタンスが減少
```

なお、このパターンは、[std::enable_shared_from_this](stdlib_and_concepts.md#SS_16_6_1_3_2)の使用において前提知識となっている。

---

### 9.1.6 Accessor <a id="SS_9_1_6"></a>
publicメンバ変数とそれにアクセスするソースコードは典型的なアンチパターンであるため、
このようなコードを禁じるのが一般的なプラクティスである。

```cpp
    //  example/design_pattern/accessor_ut.cpp 8

    class A {  // アンチパターン
    public:
        int32_t a_{0};
    };

    void f(A& a) noexcept
    {
        a.a_ = 3;

        // Do something
        // ...
    }
```

とはいえ、ソフトウェアのプラクティスには必ずといってほど例外があり、
製品開発の現場において、オブジェクトのメンバ変数にアクセスせざるを得ないような場面は、
稀にではあるが発生する。
このような場合に適用するがのこのイデオムである。

```cpp
    //  example/design_pattern/accessor_ut.cpp 28

    class A {  // Accessorの実装例
    public:
        void SetA(int32_t a) noexcept  // setter
        {
            a_ = a;
        }

        int32_t GetA() const noexcept  // getter
        {
            return a_;
        }

    private:
        int32_t a_{0};
        // ...
    };

    void f(A& a) noexcept
    {
        a.SetA(3);

        // Do something
        // ...
    }
```

メンバ変数への直接のアクセスに比べ、以下のようなメリットがある。

* アクセスのログを入れることができる。
* メンバ変数へのアクセスをデバッガで捕捉しやすくなる。
* setterに都合の悪い値が渡された場合、何らかの手段を取ることができる(assertや、エラー処理)。
* リファクタリングや機能修正により対象のメンバ変数がなくなった場合においても、
  クラスのインターフェースの変更を回避できる(修正箇所を局所化できる)。

一方で、クラスに対するこのような細かい制御は、カプセル化に対して問題を起こしやすい。
下記はその典型的なアンチパターンである。

```cpp
    //  example/design_pattern/accessor_ut.cpp 62

    class A {  // Accessorを使用して細かすぎる制御をしてしまうアンチパターン
    public:
        void SetA(int32_t a) noexcept  // setter
        {
            a_ = a;
        }

        int32_t GetA() const noexcept  // getter
        {
            return a_;
        }

        void Change(bool is_changed) noexcept  // setter
        {
            is_changed_ = is_changed;
        }

        bool IsChanged() const noexcept  // getter
        {
            return is_changed_;
        }

        void DoSomething() noexcept  // is_changed_がtrueの時に、呼び出してほしい
        {
            // Do something
            // ...
        }
        // ...
    };

    void f(A& a) noexcept
    {
        if (a.GetA() != 3) {
            a.SetA(3);
            a.Change(true);
        }

        // ...
    }

    void g(A& a) noexcept
    {
        if (!a.IsChanged()) {
            return;
        }

        a.Change(false);
        a.DoSomething();  // a.IsChanged()がtrueの時に実行する。

        // ...
    }
```

上記ソースコードは、オブジェクトaのA::a\_が変更された場合、
その後、それをもとに何らかの動作を行うこと(a.DoSomething)を表しているが、
本来オブジェクトaの状態が変わったかどうかはオブジェクトa自体が判断すべきであり、
a.DoSomething()の実行においても、それが必要かどうかはオブジェクトaが判断すべきである。
この考えに基づいた修正ソースコードを下記に示す。

```cpp
    //  example/design_pattern/accessor_ut.cpp 130

    class A {  // 上記アンチパターンからChange()とIsChanged()を削除し、状態の隠蔽レベルを強化
    public:
        void SetA(int32_t a) noexcept  // setter
        {
            if (a_ == a) {
                return;
            }

            a_          = a;
            is_changed_ = true;
        }

        void DoSomething() noexcept
        {
            if (!is_changed_) {
                return;
            }

            // Do something
            // ...

            is_changed_ = false;  // 状態変更の取り消し
        }
        // ...
    };

    void f(A& a) noexcept
    {
        a.SetA(3);

        // ...
    }

    void g(A& a) noexcept
    {
        a.DoSomething();  // DoSomethingは無条件で呼び出す。
                          // 実際に何かをするかどうかは、オブジェクトaが決める。
        // ...
    }
```

setterを使用する場合、上記のように処理の隠蔽化には特に気を付ける必要がある。

[演習-Accessorの副作用](exercise_q.md#SS_18_9_4)  
[演習-Accessor](exercise_q.md#SS_18_9_5)  

---

### 9.1.7 Immutable <a id="SS_9_1_7"></a>
クラスに対するimmutable、immutabilityの定義を以下のように定める。

* immutable(不変な)なクラスとは、初期化後、状態の変更ができないクラスを指す。
* immutability(不変性)が高いクラスとは、
  状態を変更するメンバ関数(非constなメンバ関数)が少ないクラスを指す。

immutabilityが高いほど、そのクラスの使用方法は制限される。
これにより、そのクラスやそのクラスを使用しているソースコードの可読性やデバッグ容易性が向上する。
また、クラスがimmutableでなくても、そのクラスのオブジェクトをconstハンドル経由でアクセスすることで、
immutableとして扱うことができる。

一方で、「[Accessor](design_pattern.md#SS_9_1_6)」で紹介したsetterは、クラスのimmutabilityを下げる。
いつでも状態が変更できるため、ソースコードの可読性やデバッグ容易性が低下する。
また、マルチスレッド環境においてはこのことが競合問題や、
それを回避するためのロックがパフォーマンス問題やデッドロックを引き起こしてしまう。

従って、クラスを宣言、定義する場合、immutabilityを出来るだけ高くするべきであり、
そのクラスのオブジェクトを使う側は、
可能な限りimmutableオブジェクト(constオブジェクト)として扱うべきである。

[演習-Immutable](exercise_q.md#SS_18_9_7)  

---

### 9.1.8 NVI(non virtual interface) <a id="SS_9_1_8"></a>
NVIとは、「virtualなメンバ関数をpublicにしない」という実装上の制約である。

下記のようにクラスBaseが定義されているとする。

```cpp
    //  example/design_pattern/nvi_ut.cpp 7

    class Base {
    public:
        virtual bool DoSomething(int something) const noexcept
        {
            // ...
        }

        virtual ~Base() = default;

    private:
        // ...
    };
```

これを使うクラスはBase::DoSomething()に依存する。
また、このクラスから派生した下記のクラスDerivedもBase::DoSomething()に依存する。

```cpp
    //  example/design_pattern/nvi_ut.cpp 26

    class Derived : public Base {
    public:
        virtual bool DoSomething(int something) const noexcept override
        {
            // ...
        }

    private:
        // ...
    };
```

この条件下ではBase::DoSomething()へ依存が集中し、この関数の修正や機能追加の作業コストが高くなる。
このイデオムは、この問題を軽減する。

これを用いた上記2クラスのリファクタリング例を以下に示す。

```cpp
    //  example/design_pattern/nvi_ut.cpp 57

    class Base {
    public:
        bool DoSomething(int something) const noexcept { return do_something(something); }
        virtual ~Base() = default;

    private:
        virtual bool do_something(int something) const noexcept
        {
            // ...
        }

        // ...
    };

    class Derived : public Base {
    private:
        virtual bool do_something(int something) const noexcept override
        {
            // ...
        }

        // ...
    };
```

オーバーライド元の関数とそのオーバーライドのデフォルト引数の値は一致させる必要がある。

それに従わない下記のようなクラスとその派生クラス

```cpp
    //  example/design_pattern/nvi_ut.cpp 105

    class NotNviBase {
    public:
        virtual std::string Name(bool mangled = false) const { return mangled ? typeid(*this).name() : "NotNviBase"; }

        virtual ~NotNviBase() = default;
    };

    class NotNviDerived : public NotNviBase {
    public:
        virtual std::string Name(bool mangled = true) const override  // NG デフォルト値が違う
        {
            return mangled ? typeid(*this).name() : "NotNviDerived";
        }
    };
```

には下記の単体テストで示したような、
メンバ関数の振る舞いがその表層型に依存してしまう問題を持つことになる。

```cpp
    //  example/design_pattern/nvi_ut.cpp 126

    NotNviDerived const d;
    NotNviBase const&   d_ref = d;

    ASSERT_EQ("NotNviDerived", d.Name(false));   // OK
    ASSERT_EQ("13NotNviDerived", d.Name(true));  // OK

    ASSERT_EQ("NotNviDerived", d_ref.Name(false));   // OK
    ASSERT_EQ("13NotNviDerived", d_ref.Name(true));  // OK

    ASSERT_EQ("13NotNviDerived", d.Name());    // mangled == false
    ASSERT_EQ("NotNviDerived", d_ref.Name());  // mangled == true

    ASSERT_NE(d.Name(), d_ref.Name());  // NG d_refの実態はdであるが、d.Name()と動きが違う
```

この例のように継承階層が浅く、デフォルト引数の数も少ない場合、
この値を一致させることは難しくないが、
これよりも遥かに複雑な実際のコードではこの一致の維持は困難になる。

下記のようにNVIに従わせることでこのような問題に対処できる。

```cpp
    //  example/design_pattern/nvi_ut.cpp 145
    class NviBase {
    public:
        std::string Name(bool mangled = false) const { return name(mangled); }
        virtual ~NviBase() = default;

    private:
        virtual std::string name(bool mangled) const { return mangled ? typeid(*this).name() : "NviBase"; }
    };

    class NviDerived : public NviBase {
    private:
        virtual std::string name(bool mangled) const override  // OK デフォルト値を持たない
        {
            return mangled ? typeid(*this).name() : "NviDerived";
        }
    };
```

下記の単体テストにより、この問題の解消が確認できる。

```cpp
    //  example/design_pattern/nvi_ut.cpp 167

    NviBase const    b;
    NviDerived const d;
    NviBase const&   d_ref = d;

    ASSERT_EQ("NviDerived", d.Name(false));   // OK
    ASSERT_EQ("10NviDerived", d.Name(true));  // OK

    ASSERT_EQ("NviDerived", d_ref.Name(false));   // OK
    ASSERT_EQ("10NviDerived", d_ref.Name(true));  // OK

    ASSERT_EQ("NviDerived", d.Name());      // mangled == false
    ASSERT_EQ("NviDerived", d_ref.Name());  // mangled == false

    ASSERT_EQ(d.Name(), d_ref.Name());  // OK
```

なお、メンバ関数のデフォルト引数は、
そのクラス外部からのメンバ関数呼び出しを簡潔に記述するための記法であるため、
privateなメンバ関数はデフォルト引数を持つべきではない。

[演習-NVI](exercise_q.md#SS_18_9_9)  

---

### 9.1.9 二段階文字列化(STRINGIZE) <a id="SS_9_1_9"></a>
本節では、「プリプロセッサの文字列化演算子 `#` を二段階のマクロで包むイディオム」の代表的な応用例を解説する。

典型的な二段階文字列化(STRINGIZE)イデオムは以下のようなコードを指す。

```cpp
    //  example/design_pattern/stringize.h 1

    // 二段階文字列化イデオムマクロ
    #define STRINGIZE_INTERNAL(x) #x
    #define STRINGIZE(x) STRINGIZE_INTERNAL(x)
```

通常、関数形式マクロの実引数は、置換リストに代入される前に完全にマクロ展開される。ただし、
その仮引数が `#` または `##` の被演算子である場合は例外であり、実引数は書かれたままの形で使われる。

```c
    #define LINE_A STRINGIZE_INTERNAL(__LINE__)   // -> "__LINE__"
    #define LINE_B STRINGIZE(__LINE__)            // -> "42" など
```

STRINGIZEを使ったコードの場所の文字列化(`__LINE__`の文字列への取り込み)は以下のように実装できる。


```cpp
    //  example/design_pattern/stringize.h 7

    #define WHERE __FILE__ ":" STRINGIZE(__LINE__)
```
```cpp
    //  example/design_pattern/stringize_ut.cpp 11

    std::stringstream oss;
    auto line_no = __LINE__ + 2;  // テスト対象のWHEREが書かれている行は、この行の2行下

    char const whare[]{WHERE};
    oss << __FILE__ ":" << line_no;

    ASSERT_EQ(oss.str(), whare);
```

上記のWHEREと以下に定義したエクセプションクラスを組み合わせるとことで、

```cpp
    //  example/design_pattern/stringize_ut.cpp 25

    class LocException : public std::exception {
    public:
        LocException(char const* whare) noexcept : whare_{whare} {}
        LocException(LocException&) = delete;

        char const* what() const noexcept override { return whare_; }

    private:
        char const* whare_;
    };
```

`LocException:what()`(もしくは`std::exception:what()`)が返す文字列をアプリケーション内でユニークにすることができる。
このエクセプションクラスを使用することで、デバッグ効率を向上させることができる。

```cpp
    //  example/design_pattern/stringize_ut.cpp 42

    auto line_no = __LINE__ + 2;  // テスト対象のWHEREが書かれている行(throwした行)は、この行の2行下
    try {
        throw LocException{WHERE};
    }
    catch(LocException const& ex) {
        // こちらを通らないと誰もエクセプションをキャッチしていないことになるので、テストは失敗する
        std::stringstream oss;
        oss << __FILE__ ":" << line_no;

        ASSERT_EQ(oss.str(), ex.what());
    }
```

---

gccの警告の抑止を行うための以下のようなマクロは、

```cpp
    #define SUPPRESS_WARN_GCC_ARRAY_BOUNDS _Pragma("GCC diagnostic ignored \"-Warray-bounds\"")
    #define SUPPRESS_WARN_GCC_BOOL_OP _Pragma("GCC diagnostic ignored \"-Wbool-operation")
    #define SUPPRESS_WARN_GCC_ADDRESS _Pragma("GCC diagnostic ignored \"-Waddress\"")
```

このSTRINGIZEを使って、以下のようにすっきりと実装できる。

```cpp
    #define IGNORE_GCC_DIAGNOSTIC(s) _Pragma(STRINGIZE(GCC diagnostic ignored s))

    #define SUPPRESS_WARN_GCC_ARRAY_BOUNDS IGNORE_GCC_DIAGNOSTIC("-Warray-bounds")
    #define SUPPRESS_WARN_GCC_BOOL_OP IGNORE_GCC_DIAGNOSTIC("-Wbool-operation")
    #define SUPPRESS_WARN_GCC_ADDRESS IGNORE_GCC_DIAGNOSTIC("-Waddress")
```

---

## 9.2 実装パターン <a id="SS_9_2"></a>
### 9.2.1 Pimpl <a id="SS_9_2_1"></a>
このパターンは、「クラスA(a.cpp、a.hで宣言、定義)を使用するクラスにAの実装の詳細を伝搬させたくない」
ような場合に使用する。
そのため[オープン・クローズドの原則(OCP)](class_design.md#SS_8_1_2)の実装方法としても有用である。

一般的に、STLライブラリのパースは多くのCPUタイムを消費する。
クラスAがSTLクラスをメンバに使用し、a.hにそのSTLヘッダファイルがインクルードされた場合、
a.hをインクルードするファイルをコンパイルする度にそのSTLヘッダファイルはパースされる。
これはさらに多くのCPUタイムの消費につながり、ソースコード全体のビルドは遅くなる。
こういった問題をあらかじめ避けるためにも有効な手段ではあるが、
そのトレードオフとして実行速度は若干遅くなる。

下記は、Pimplイデオム未使用の、std::stringに依存したクラスStringHolderOldの例である。

```cpp
    //  example/design_pattern/string_holder_old.h 3
    // このファイルには<string>が必要

    #include <memory>
    #include <string>

    class StringHolderOld final {
    public:
        StringHolderOld();

        void        Add(char const* str);
        char const* GetStr() const;

    private:
        std::unique_ptr<std::string> str_;
    };
```

```cpp
    //  example/design_pattern/string_holder_old.cpp 1

    #include "string_holder_old.h"

    StringHolderOld::StringHolderOld() : str_{std::make_unique<std::string>()} {}

    void StringHolderOld::Add(char const* str) { *str_ += str; }

    char const* StringHolderOld::GetStr() const { return str_->c_str(); }
```


下記は、上記クラスStringHolderOldにPimplイデオムを適用したクラスStringHolderNewの例である。

```cpp
    //  example/design_pattern/string_holder_new.h 3
    // このファイルには<string>は不要

    #include <memory>

    class StringHolderNew final {
    public:
        StringHolderNew();

        void        Add(char const* str);
        char const* GetStr() const;
        ~StringHolderNew();  // デストラクタは.cppで=defaultで定義

    private:
        class StringHolderNewCore;  // StringHolderNewの振る舞いは、StringHolderNewCoreに移譲
        std::unique_ptr<StringHolderNewCore> core_;
    };
```

```cpp
    //  example/design_pattern/string_holder_new.cpp 1
    // このファイルには<string>が必要

    #include <string>

    #include "string_holder_new.h"

    class StringHolderNew::StringHolderNewCore final {
    public:
        StringHolderNewCore() = default;
        void Add(char const* str) { str_ += str; }

        char const* GetStr() const noexcept { return str_.c_str(); }

    private:
        std::string str_{};
    };

    StringHolderNew::StringHolderNew() : core_{std::make_unique<StringHolderNewCore>()} {}

    void StringHolderNew::Add(char const* str) { core_->Add(str); }

    char const* StringHolderNew::GetStr() const { return core_->GetStr(); }

    // この宣言、定義をしないと、StringHolderNewをインスタンス化した場所では、
    // StringHolderNewCoreが不完全型であるため、std::unique_ptrが実体化できず、コンパイルエラーとなる。
    // この場所であれば、StringHolderNewCoreは完全型であるためstd::unique_ptrが実体化できる。
    StringHolderNew::~StringHolderNew() = default;
```

下記図は、上記ファイルやそれらを使用するファイルの依存関係である。
string_holder_old.hは、std::stringに依存しているが、string_holder_new.hは、
std::stringに依存していないこと、
それによってStringHolderNewを使用するファイルから、std::stringへの依存を排除できていることがわかる。

<!-- pu:deep/plant_uml/pimpl_pattern.pu--><p><img src="data:image/png;base64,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" /></p>

このパターンを使用して問題のある依存関係をリファクタリングする例を示す。

まずは、リファクタリング前のコードを下記する。

```cpp
    // in lib/h/widget.h

    #include "gtest/gtest.h"

    class Widget {
    public:
        void     DoSomething();
        uint32_t GetValue() const;
        // 何らかの宣言

    private:
        uint32_t gen_xxx_data(uint32_t a);
        uint32_t xxx_data_{1};
        FRIEND_TEST(Pimpl, widget_ng);  // 単体テストをfriendにする
    };
```
```cpp
    // in lib/src/widget.cpp

    #include "widget.h"

    void Widget::DoSomething()
    {
        // 何らかの処理
        xxx_data_ = gen_xxx_data(xxx_data_);
    }

    uint32_t Widget::GetValue() const { return xxx_data_; }

    uint32_t WidgetNG::Widget::gen_xxx_data(uint32_t a) { return a * 3; }
```
```cpp
    // in lib/ut/widget_ut.cpp

    #include "widget.h"

    TEST(Pimpl, widget_ng)
    {
        Widget w;

        ASSERT_EQ(1, w.xxx_data_);  // privateのテスト
        w.DoSomething();
        ASSERT_EQ(3, w.xxx_data_);        // privateのテスト
        ASSERT_EQ(9, w.gen_xxx_data(3));  // privateのテスト

        ASSERT_EQ(3, w.GetValue());
    }
```

何らかの事情により、単体テストでprivateなメンバにアクセスする必要があったため、
単体テストクラスをテスト対象クラスのfriendすることで、それを実現している。

単体テストクラスをテスト対象クラスのfriendにするためには、
上記コードの抜粋である下記を記述する必要がある。

```cpp
        FRIEND_TEST(Pimpl, widget_ng);  // 単体テストをfriendにする
```

このマクロは、gtest.h内で定義されているため、widget.hからgtest.hをインクルードしている。

このため、ファイルの依存関係は下記のようになる。

<!-- pu:deep/plant_uml/widget_ng.pu--><p><img src="data:image/png;base64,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" /></p>

この依存関係は、Widgetのクライアントに不要な依存関係を強要してしまう問題のある構造を作り出す。

この問題をPimplによるリファクタリングで解決したコードを以下に示す
(コンパイラのインクルードパスにはlib/hのみが入っていることを前提とする)。

```cpp
    // in lib/h/widget.h

    #include <memory>

    class Widget {
    public:
        Widget();   // widget_pimplは不完全型であるため、コンストラクタ、
        ~Widget();  // デストラクタはインラインにできない
        void     DoSomething();
        uint32_t GetValue() const;
        // 何らかの宣言

        struct widget_pimpl;  // 単体テストのため、publicとするが、実装はsrc/の下に置くため、
                              // 単体テスト以外の外部からのアクセスはできない

    private:
        std::unique_ptr<widget_pimpl> widget_pimpl_;
    };
```
```cpp
    // in lib/src/widget.cpp

    #include "widget_internal.h"

    // widget_pimpl
    void Widget::widget_pimpl::DoSomething()
    {
        // 何らかの処理
        xxx_data_ = gen_xxx_data(xxx_data_);
    }

    uint32_t Widget::widget_pimpl::gen_xxx_data(uint32_t a) { return a * 3; }

    // Widget
    void     Widget::DoSomething() { widget_pimpl_->DoSomething(); }
    uint32_t Widget::GetValue() const { return widget_pimpl_->xxx_data_; }

    // ヘッダファイルの中では、widget_pimplは不完全型であるため、コンストラクタ、
    // デストラクタは下記に定義する
    Widget::Widget() : widget_pimpl_{std::make_unique<Widget::widget_pimpl>()} {}
    Widget::~Widget() = default;
```
```cpp
    // in lib/src/widget_internal.h

    #include "widget.h"

    struct Widget::widget_pimpl {
        void     DoSomething();
        uint32_t gen_xxx_data(uint32_t a);
        uint32_t xxx_data_{1};
    };
```
```cpp
    // in lib/ut/widget_ut.cpp

    #include "../src/widget_internal.h"  // 単体テストのみに、このようなインクルードを認める
    #include "gtest/gtest.h"

    TEST(Pimpl, widget_ok)
    {
        Widget::widget_pimpl wi;

        ASSERT_EQ(1, wi.xxx_data_);
        wi.DoSomething();
        ASSERT_EQ(3, wi.xxx_data_);
        ASSERT_EQ(9, wi.gen_xxx_data(3));

        Widget w;

        w.DoSomething();
        ASSERT_EQ(3, w.GetValue());
    }
```

このリファクタリングにより、ファイルの依存は下記のようになり、
問題のある構造は解消された。

<!-- pu:deep/plant_uml/widget_ok.pu--><p><img src="data:image/png;base64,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" /></p>
[演習-Pimpl](exercise_q.md#SS_18_9_3)  

---

### 9.2.2 lightweight Pimpl <a id="SS_9_2_2"></a>
[Pimpl](design_pattern.md#SS_9_2_1)の解説で示したように依存関係をシンプルに保つには極めて有効なパターンではあるが、
このパターンで実装されたクラスのインスタンス化のたびに一回以上のヒープからのアロケーションが必要になるため、
このオーバーヘッドが気になるような場合に備えて、アロケーションを少なくするテクニックを以下に示す
(なお、lightweight Pimplとは筆者の造語であり、ここで紹介するパターンはPimplの一種である)。

```cpp
    //  example/design_pattern/light_pimpl.h 8

    class LightPimpl {
    public:
        LightPimpl(std::string const& name);
        ~LightPimpl();
        LightPimpl(LightPimpl const&)            = delete;  // コピーは禁止
        LightPimpl& operator=(LightPimpl const&) = delete;  // コピーは禁止

        std::vector<uint8_t> const& GetVector() const;
        std::string const&          GetName() const;

        static constexpr size_t BufferLen = 10;
        uint8_t (&GetBuffer())[BufferLen];
        uint8_t const (&GetBuffer() const)[BufferLen];  // const を追加

    private:
        // Impl_tをプレースメントnewでインスタンス化する時に使用するメモリ
        alignas(std::max_align_t) uint8_t memory_[48];  // 配列長はsizeof(Impl_t)以上になるよう調整
        struct Impl_t;
        struct Impl_t* pimpl_;
    };
```

このクラスの実装を以下に示す。

```cpp
    //  example/design_pattern/light_pimpl_ut.cpp 5

    namespace {
    bool constructor_called = false;  // テスト用フラグであるため、実装には無関係
    bool destructor_called  = false;  // テスト用フラグであるため、実装には無関係
    }  // namespace

    struct LightPimpl::Impl_t {
        Impl_t(std::string const& name) : name_{name} { constructor_called = true; /* コンストラクタが呼ばれたマーク */ }
        std::vector<uint8_t> vect_{};
        std::string          name_{};
        uint8_t              buffer_[BufferLen]{};

        ~Impl_t() { destructor_called = true; /* デストラクタが呼ばれたマーク */ }
    };

    LightPimpl::LightPimpl(std::string const& name) : pimpl_{new (memory_) Impl_t{name}}  // プレースメントnew
    {
        static_assert(sizeof(Impl_t) <= sizeof(memory_), "Buffer size mismatch");
        static_assert(sizeof(memory_) - sizeof(Impl_t) < 16, "Buffer has excessive padding");
        static_assert(alignof(Impl_t) <= alignof(std::max_align_t), "Buffer alignment mismatch");
    }

    LightPimpl::~LightPimpl() { pimpl_->~Impl_t(); }  // Impl_tのデストラクタを直接呼び出す

    std::vector<uint8_t> const& LightPimpl::GetVector() const { return pimpl_->vect_; }
    std::string const&          LightPimpl::GetName() const { return pimpl_->name_; }

    uint8_t (&LightPimpl::GetBuffer())[LightPimpl::BufferLen] { return pimpl_->buffer_; }

    uint8_t const (&LightPimpl::GetBuffer() const)[LightPimpl::BufferLen] { return pimpl_->buffer_; }
```

ヒープ以外のメモリからnewするための[プレースメントnew](core_lang_spec.md#SS_15_6_9)を使用しているため、
上記の抜粋である以下のコードはやや見慣れないかもしれない。

```cpp
    //  example/design_pattern/light_pimpl_ut.cpp 21

    LightPimpl::LightPimpl(std::string const& name) : pimpl_{new (memory_) Impl_t{name}}  // プレースメントnew
    {
        static_assert(sizeof(Impl_t) <= sizeof(memory_), "Buffer size mismatch");
        static_assert(sizeof(memory_) - sizeof(Impl_t) < 16, "Buffer has excessive padding");
        static_assert(alignof(Impl_t) <= alignof(std::max_align_t), "Buffer alignment mismatch");
    }
```

プレースメントnewで構築したオブジェクトの解放にはdeleteは使えない。
オブジェクトがその上で構築されているメモリはヒープのものではないため、deleteすると未定義動作につながる。

deleteを使わずにプレースメントnewで構築したオブジェクトの各メンバのデストラクタを呼び出さなければ、
リソースリークにつながる。この問題を解決するためのコードは、上記の抜粋である以下のようなものになる。

```cpp
    //  example/design_pattern/light_pimpl_ut.cpp 30

    LightPimpl::~LightPimpl() { pimpl_->~Impl_t(); }  // Impl_tのデストラクタを直接呼び出す
```

上記のクラスの動作を以下の単体テストにより示す。

```cpp
    //  example/design_pattern/light_pimpl_ut.cpp 48

    {
        ASSERT_FALSE(constructor_called);
        LightPimpl lp{"lp"};

        ASSERT_EQ(lp.GetName(), "lp");
        ASSERT_EQ(lp.GetVector().size(), 0);
        ASSERT_EQ(lp.GetBuffer()[0], 0x0);

        ASSERT_TRUE(constructor_called);
        ASSERT_FALSE(destructor_called);
    };  // この行で、lpは解放される

    ASSERT_TRUE(destructor_called);
```

**[ 通常のPimplとの比較 ]**

| 特徴                 | 通常のPimpl                   | Lightweight Pimpl           |
|----------------------|-------------------------------|-----------------------------|
| メモリ確保           | ヒープ                        | スタック(オブジェクト内)    |
| アロケーション回数   | インスタンス毎に1回以上       | 0回                         |
| パフォーマンス       | new/deleteのオーバーヘッド    | 通常のPimplより良い         |
| 実装の複雑さ         | シンプル                      | やや複雑(プレースメントnew) |
| メモリサイズの柔軟性 | 高い                          | 低い(コンパイル時に固定)    |

---

### 9.2.3 BitmaskType <a id="SS_9_2_3"></a>
下記のようなビットマスク表現は誤用しやすいインターフェースである。
修正や拡張等に関しても脆弱であるため、避けるべきである。

```cpp
    //  example/design_pattern/enum_operator.h 6

    class Animal {
    public:
        struct PhisicalAbility {  // オブジェクトの状態を表すためのビットマスク
            static constexpr auto Run  = 0b0001U;
            static constexpr auto Fly  = 0b0010U;
            static constexpr auto Swim = 0b0100U;
        };

        // paにはPhisicalAbilityのみを受け入れたいが、実際にはすべてのuint32_tを受け入れる。
        explicit Animal(uint32_t pa) noexcept : phisical_ability_{pa} {}

        uint32_t GetPhisicalAbility() const noexcept { return phisical_ability_; }
        // ...
    };
```

```cpp
    //  example/design_pattern/enum_operator_ut.cpp 13

    Animal dolphin{Animal::PhisicalAbility::Swim};  // OK
    ASSERT_EQ(Animal::PhisicalAbility::Swim, dolphin.GetPhisicalAbility());

    Animal uma{0xff};  // NG 誤用だが、コンストラクタの仮引数の型がuint32_tなのでコンパイル可能
```

上記のような誤用を防ぐために、
enumによるビットマスク表現を使用して型チェックを強化した例を以下に示す。
このテクニックは、STLのインターフェースとしても使用されている強力なイデオムである。

```cpp
    //  example/design_pattern/enum_operator.h 30

    class Animal {
    public:
        enum class PhisicalAbility : uint32_t {
            Run  = 0b0001,
            Fly  = 0b0010,
            Swim = 0b0100,
        };

        explicit Animal(PhisicalAbility pa) noexcept : phisical_ability_{pa} {}

        PhisicalAbility GetPhisicalAbility() const noexcept { return phisical_ability_; }

    private:
        PhisicalAbility const phisical_ability_;
    };

    // &, | &=, |=, IsTrue, IsFalseの定義
    constexpr Animal::PhisicalAbility operator&(Animal::PhisicalAbility x, Animal::PhisicalAbility y) noexcept
    {
        return static_cast<Animal::PhisicalAbility>(static_cast<uint32_t>(x) & static_cast<uint32_t>(y));
    }

    constexpr Animal::PhisicalAbility operator|(Animal::PhisicalAbility x, Animal::PhisicalAbility y) noexcept
    {
        return static_cast<Animal::PhisicalAbility>(static_cast<uint32_t>(x) | static_cast<uint32_t>(y));
    }

    inline Animal::PhisicalAbility& operator&=(Animal::PhisicalAbility& x, Animal::PhisicalAbility y) noexcept
    {
        return x = x & y;
    }

    // ...
```

```cpp
    //  example/design_pattern/enum_operator_ut.cpp 28

    // コンストラクタの仮引数の型が厳密になったためコンパイル不可
    // これにより誤用を防ぐ
    // Animal uma{0xff};

    // C++17から下記はコンパイル可能となったが、アクシデントでこのようなミスはしないだろう
    auto uma = Animal{Animal::PhisicalAbility{0xff}};

    auto dolphin = Animal{Animal::PhisicalAbility::Swim};
    ASSERT_EQ(Animal::PhisicalAbility::Swim, dolphin.GetPhisicalAbility());

    auto pa = Animal::PhisicalAbility{Animal::PhisicalAbility::Run};
    pa |= Animal::PhisicalAbility::Swim;

    auto human = Animal{pa};
    ASSERT_TRUE(IsTrue(Animal::PhisicalAbility::Run & human.GetPhisicalAbility()));
```

この改善により、Animalのコンストラクタに域値外の値を渡すことは困難になった
(少なくとも不注意で間違うことはないだろう)。
この修正の延長で、Animal::GetPhisicalAbility()の戻り値もenumになり、これも誤用が難しくなった。

[演習-BitmaskType](exercise_q.md#SS_18_9_2)  

---

### 9.2.4 Future <a id="SS_9_2_4"></a>
[Future](https://ja.wikipedia.org/wiki/Future_%E3%83%91%E3%82%BF%E3%83%BC%E3%83%B3)とは、
並行処理のためのデザインパターンであり、別スレッドに何らかの処理をさせる際、
その結果の取得を、必要になるまで後回しにする手法である。

C++11では、std::future, std::promise, std::asyncによって実現できる。

まずは、C++03以前のスタイルから示す。

```cpp
    //  example/design_pattern/future_ut.cpp 11

    int do_something(std::string_view str0, std::string_view str1) noexcept
    {
        // ...

        return ret0 + ret1;
    }

    TEST(Future, old_style)
    {
        auto str0 = std::string{};
        auto th0  = std::thread{[&str0]() noexcept { str0 = do_heavy_algorithm("thread 0"); }};

        auto str1 = std::string{};
        auto th1  = std::thread{[&str1]() noexcept { str1 = do_heavy_algorithm("thread 1"); }};

        //
        // このスレッドで行うべき何らかの処理
        //

        th0.join();
        th1.join();

        ASSERT_EQ("THREAD 0", str0);
        ASSERT_EQ("THREAD 1", str1);

        ASSERT_EQ(16, do_something(str0, str1));
    }
```

上記は、

1. 時間がかかる処理を並行して行うために、スレッドを二つ作る。
2. それぞれの完了をthread::join()で待ち合わせる。
3. その結果を参照キャプチャによって受け取る。
4. その2つの結果を別の関数に渡す。

という処理を行っている。

この程度の単純なコードでは特に問題にはならないが、目的外の処理が多いことがわかるだろう。

次にFutureパターンによって上記をリファクタリングした例を示す。

```cpp
    //  example/design_pattern/future_ut.cpp 45

    TEST(Future, new_style)
    {
        std::future<std::string> result0
            = std::async(std::launch::async, []() noexcept { return do_heavy_algorithm("thread 0"); });

        std::future<std::string> result1
            = std::async(std::launch::async, []() noexcept { return do_heavy_algorithm("thread 1"); });

        // futre::get()は処理の待ち合わせと値の取り出しを行う。
        auto str0 = result0.get();
        auto str1 = result1.get();
        ASSERT_EQ(16, do_something(str0, str1));

        ASSERT_EQ("THREAD 0", str0);
        ASSERT_EQ("THREAD 1", str1);
    }
```

リファクタリングした例では、時間のかかる処理をstd::future型のオブジェクトにし、
その結果を必要とする関数に渡すことができるため、目的をよりダイレクトに表すことができる。

なお、

```cpp
    std::async(関数オブジェクト)
```

という形式を使った場合、関数オブジェクトは、

```cpp
    std::launch::async | std::launch::deferred
```

が指定されたとして実行される。この場合、

```cpp
    std::launch::deferred
```

の効果により、関数オブジェクトは、並行に実行されるとは限らない
(この仕様はランタイム系に依存しており、std::future::get()のコンテキストで実行されることもあり得る)。
従って、並行実行が必要な場合、上記例のように

```cpp
    std::launch::async
```

のみを明示的に指定するべきである。

[演習-Future](exercise_q.md#SS_18_9_12)  

---

### 9.2.5 Null Object <a id="SS_9_2_5"></a>
オブジェクトへのポインタを受け取った関数が
「そのポインタがnullptrでない場合、そのポインタが指すオブジェクトに何かをさせる」
というような典型的な条件文を削減するためのパターンである。

```cpp
    //  example/design_pattern/null_object_ut.cpp 7

    class A {
    public:
        // ...
        bool Action() noexcept
        {
            // do something
            // ...
            return result;
        }
        // ...
    };

    bool ActionOldStyle(A* a) noexcept
    {
        if (a != nullptr) {  // ←このif文を消すためのパターン。
            return a->Action();
        }
        else {
            return false;
        }
    }
```

上記例にNull Objectパターンを適用した例を下記する。

```cpp
    //  example/design_pattern/null_object_ut.cpp 41

    class A {
    public:
        // ...
        bool Action() noexcept { return action(); }

    private:
        virtual bool action() noexcept
        {
            // do something
            // ...
            return result;
        }
        // ...
    };

    class ANull final : public A {
        // ...
    private:
        virtual bool action() noexcept override { return false; }
    };

    bool ActionNewStyle(A& a) noexcept
    {
        return a.Action();  // ←Null Objectによりif文が消えた。
    }
```

この単純な例では、逆にソースコードが複雑化したように見えるが、

```cpp
    if(a != nullptr)
```

を頻繁に使うような関数、
クラスではソースコードの単純化やnullptrチェック漏れの防止に非常に有効である。

[演習-Null Object](exercise_q.md#SS_18_9_16)  

---

### 9.2.6 Cでのクラス表現 <a id="SS_9_2_6"></a>
このドキュメントは、C++でのソフトウェア開発を前提としているため、
ここで示したコードもC++で書いているが、

* 何らかの事情でCを使わざるを得ないプログラマがデザインパターンを使用できるようにする
* クラスの理解が曖昧なC++プログラマの理解を助ける(「[ポリモーフィックなクラス](core_lang_spec.md#SS_15_4_8)」参照)

ような目的のためにCでのクラスの実現方法を例示する。

下記のような基底クラスPointとその派生クラスPoint3Dがあった場合、

<!-- pu:deep/plant_uml/class_c.pu--><p><img src="data:image/png;base64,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" /></p>

C++では、Pointのコードは下記のように表すことが一般的である。

```cpp
    //  example/design_pattern/class_ut.cpp 7

    class Point {
    public:
        explicit Point(int x, int y) noexcept : x_{x}, y_{y} {}
        virtual ~Point() = default;

        void SetXY(int x, int y) noexcept
        {
            x_ = x;
            y_ = y;
        }

        void GetXY(int& x, int& y) const noexcept
        {
            x = x_;
            y = y_;
        }

        virtual int Quantity() const noexcept { return x_ * y_; }

        virtual void Multipy(int m) noexcept
        {
            x_ *= m;
            y_ *= m;
        }

    private:
        int x_;
        int y_;
    };
```

この単体テストは、下記のようになる。

```cpp
    //  example/design_pattern/class_ut.cpp 42

    Point a{1, 2};

    int x;
    int y;
    a.GetXY(x, y);
    ASSERT_EQ(x, 1);
    ASSERT_EQ(y, 2);

    a.SetXY(3, 4);

    a.GetXY(x, y);
    ASSERT_EQ(x, 3);
    ASSERT_EQ(y, 4);

    ASSERT_EQ(a.Quantity(), 12);

    a.Multipy(2);
    ASSERT_EQ(a.Quantity(), 48);
```

これをCで表した場合、下記のようになる。

```cpp
    //  example/design_pattern/class_ut.cpp 124

    struct Point {
        int x;
        int y;

        int (*const Quantity)(Point const* self);
        void (*const Multipy)(Point* self, int m);
    };

    static int point_quantity(Point const* self) { return self->x * self->y; }

    static void point_multipy(Point* self, int m)
    {
        self->x *= m;
        self->y *= m;
    }

    Point Point_Construct(int x, int y)
    {
        Point ret = {x, y, point_quantity, point_multipy};  // C言語のつもり

        return ret;
    }

    void Point_SetXY(Point* self, int x, int y)
    {
        self->x = x;
        self->y = y;
    }

    void Point_GetXY(Point* self, int* x, int* y)
    {
        *x = self->x;
        *y = self->y;
    }
```

C++のメンバ関数はプログラマから見えない引数thisを持つ。
これを表したものが各関数の第1引数selfである。
また、ポリモーフィックな関数は関数ポインタで、
非ポリモーフィックな関数は通常の関数で表される。

この単体テストは、下記のようになる。

```cpp
    //  example/design_pattern/class_ut.cpp 164

    Point a = Point_Construct(1, 2);

    int x;
    int y;

    Point_GetXY(&a, &x, &y);
    ASSERT_EQ(x, 1);
    ASSERT_EQ(y, 2);

    Point_SetXY(&a, 3, 4);

    Point_GetXY(&a, &x, &y);
    ASSERT_EQ(x, 3);
    ASSERT_EQ(y, 4);

    ASSERT_EQ(a.Quantity(&a), 12);

    a.Multipy(&a, 2);
    ASSERT_EQ(a.Quantity(&a), 48);
```

Pointから派生したクラスPoint3DのC++での実装を以下に示す。

```cpp
    //  example/design_pattern/class_ut.cpp 65

    class Point3D : public Point {
    public:
        explicit Point3D(int x, int y, int z) noexcept : Point{x, y}, z_{z} {}

        void SetXYZ(int x, int y, int z) noexcept
        {
            SetXY(x, y);
            z_ = z;
        }

        void GetXYZ(int& x, int& y, int& z) const noexcept
        {
            GetXY(x, y);
            z = z_;
        }

        virtual int Quantity() const noexcept override { return Point::Quantity() * z_; }

        virtual void Multipy(int m) noexcept override
        {
            Point::Multipy(m);
            z_ *= m;
        }

    private:
        int z_;
    };
```

この単体テストは、下記のようになる。

```cpp
    //  example/design_pattern/class_ut.cpp 98

    auto  a = Point3D{1, 2, 3};
    auto& b = a;

    auto x = int{};
    auto y = int{};
    b.GetXY(x, y);
    ASSERT_EQ(x, 1);
    ASSERT_EQ(y, 2);

    b.SetXY(3, 4);

    b.GetXY(x, y);
    ASSERT_EQ(x, 3);
    ASSERT_EQ(y, 4);

    ASSERT_EQ(b.Quantity(), 36);

    b.Multipy(2);
    ASSERT_EQ(b.Quantity(), 288);
```

これをCで実装したものが下記である。

```cpp
    //  example/design_pattern/class_ut.cpp 188

    struct Point3D {
        Point point;
        int   z;
    };

    static int point3d_quantity(Point const* self)
    {
        Point3D const* self_derived = (Point3D const*)self;

        return point_quantity(self) * self_derived->z;
    }

    static void point3d_multipy(Point* self, int m)
    {
        point_multipy(self, m);

        Point3D* self_derived = (Point3D*)self;

        self_derived->z *= m;
    }

    Point3D Point3D_Construct(int x, int y, int z)
    {
        Point3D ret{{x, y, point3d_quantity, point3d_multipy}, z};

        return ret;
    }
```

この単体テストは、下記のようになる。

```cpp
    //  example/design_pattern/class_ut.cpp 221

    Point3D a = Point3D_Construct(1, 2, 3);
    Point*  b = &a.point;

    int x;
    int y;

    Point_GetXY(b, &x, &y);
    ASSERT_EQ(x, 1);
    ASSERT_EQ(y, 2);

    Point_SetXY(b, 3, 4);

    Point_GetXY(b, &x, &y);
    ASSERT_EQ(x, 3);
    ASSERT_EQ(y, 4);

    ASSERT_EQ(b->Quantity(b), 36);

    b->Multipy(b, 2);
    ASSERT_EQ(b->Quantity(b), 288);
```

以上からわかる通り、Cでのクラス実装はC++のものに比べ、

* 記述が多い
* キャストを使わざるを得ない
* リファレンスが使えないため、NULLにならないハンドル変数をポインタにせざるを得ない

等といった問題があるため、「何らかの事情でC++が使えない」チームは、
なるべく早い時期にその障害を乗り越えることをお勧めする。

どうしてもその障害を超えられない場合は、
[モダンC言語プログラミング](https://www.amazon.co.jp/%E3%83%A2%E3%83%80%E3%83%B3C%E8%A8%80%E8%AA%9E%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%9F%E3%83%B3%E3%82%B0-%E3%82%A2%E3%82%B9%E3%82%AD%E3%83%BC%E6%9B%B8%E7%B1%8D-%E8%8A%B1%E4%BA%95-%E5%BF%97%E7%94%9F-ebook/dp/B00HWLJEKW)
が役に立つだろう。

---

## 9.3 オブジェクト生成系デザインパターン <a id="SS_9_3"></a>
### 9.3.1 Singleton <a id="SS_9_3_1"></a>
このパターンにより、特定のクラスのインスタンスをシステム全体で唯一にすることができる。
これにより、グローバルオブジェクトを規律正しく使用しやすくなる。

以下は、Singletonの実装例である。

```cpp
    //  example/design_pattern/singleton_ut.cpp 7

    class Singleton final {
    public:
        static Singleton&       Inst();
        static Singleton const& InstConst() noexcept  // constインスタンスを返す
        {
            return Inst();
        }
        // ...

    private:
        Singleton() noexcept {}  // コンストラクタをprivateにすることで、
                                 // Inst()以外ではこのオブジェクトを生成できない。
        // ...
    };

    Singleton& Singleton::Inst()
    {
        static Singleton inst;  //  instの初期化が同時に行われることはない。

        return inst;
    }

    TEST(Singleton, how_to_use)
    {
        auto&       inst       = Singleton::Inst();
        auto const& inst_const = Singleton::InstConst();

        ASSERT_EQ(0, inst.GetXxx());
        ASSERT_EQ(0, inst_const.GetXxx());
    #if 0
        inst_const.SetXxx(10);  // inst_constはconstオブジェクトなのでコンパイルエラー
    #else
        inst.SetXxx(10);
    #endif
        ASSERT_EQ(10, inst.GetXxx());
        ASSERT_EQ(10, inst_const.GetXxx());

        inst.SetXxx(0);
        ASSERT_EQ(0, inst.GetXxx());
        ASSERT_EQ(0, inst_const.GetXxx());
    }
    }  // namespace
```

このパターンを使用する場合、以下に注意する。  

* Singletonはデザインパターンの中でも、特にパターン猿病を発生しやすい。
  Singletonは「ほとんどグローバル変数である」ことを理解した上で、控えめに使用する。
* Singletonを定義する場合、以下の二つを定義する。
    * インスタンスを返すstaticメンバ関数Inst()
    * constインスタンスを返すstaticメンバ関数InstConst()
* InstConst()は、Inst()が返すオブジェクトと同じオブジェクトを返すようにする。
* Singletonには、可能な限りInstConst()経由でアクセスする。

Singletonオブジェクトの初期化(最初のコンストラクタ呼び出し)は、
C++03以前はスレッドセーフでなかったため、「 Double Checked Lockingを使って競合を避ける」か、
「他のスレッドを起動する前にメインスレッドから各SingletonのInstConst()を呼び出す」
ことが必要であった。
C++11から上記例のようなSingletonオブジェクトのコンストラクタ呼び出しはスレッドセーフとなったため、
このような黒魔術が不要になった。

なお、Inst()のような関数を複数定義する場合、そのパターンはNamed Constructor
(「[Named Constructor](design_pattern.md#SS_9_3_2)」参照)と呼ばれる。

[演習-Singleton](exercise_q.md#SS_18_9_14)  

___

### 9.3.2 Named Constructor <a id="SS_9_3_2"></a>
Named Connstructorは、[Singleton](design_pattern.md#SS_9_3_1)のようなオブジェクトを複数、生成するためのパターンである。

```cpp
    //  example/design_pattern/enum_operator.h 76

    class Mammals : public Animal {  // 哺乳類
    public:
        static Mammals& Human() noexcept
        {
            static auto inst = Mammals{PhisicalAbility::Run | PhisicalAbility::Swim};
            return inst;
        }

        static Mammals& Bat() noexcept
        {
            static auto inst = Mammals{PhisicalAbility::Run | PhisicalAbility::Fly};
            return inst;
        }

        static Mammals& Whale() noexcept
        {
            static auto inst = Mammals{PhisicalAbility::Swim};
            return inst;
        }

        bool Act();

    private:
        Mammals(PhisicalAbility pa) noexcept : Animal{pa} {}
    };
```

上記例のHuman()、Bat()、Whale()は、人、コウモリ、クジラに対応するクラスMammalsオブジェクトを返す。

次に示したのは「[Factory](design_pattern.md#SS_9_3_4)」の例にこのパターンを適応したコードである。

```cpp
    //  example/design_pattern/template_method.h 15

    /// @brief data_storer_if.cppに定義すべきだが、サンプルであるため便宜上同じファイルで定義する
    ///        データフォーマットを行うクラスのインターフェースクラス
    class XxxDataFormatterIF {
    public:
        explicit XxxDataFormatterIF(std::string_view formatter_name) noexcept : formatter_name_{formatter_name} {}
        virtual ~XxxDataFormatterIF() = default;

        static XxxDataFormatterIF const& Xml() noexcept;
        static XxxDataFormatterIF const& Csv() noexcept;
        static XxxDataFormatterIF const& Table() noexcept;

        // ...
    };
```

```cpp
    //  example/design_pattern/template_method.cpp 146

    XxxDataFormatterIF const& XxxDataFormatterIF::Xml() noexcept
    {
        static auto xml = XxxDataFormatterXml{};

        return xml;
    }

    XxxDataFormatterIF const& XxxDataFormatterIF::Csv() noexcept
    {
        static auto csv = XxxDataFormatterCsv{};

        return csv;
    }

    XxxDataFormatterIF const& XxxDataFormatterIF::Table() noexcept
    {
        static auto table = XxxDataFormatterTable{};

        return table;
    }
```

これまでにXxxDataFormatterIFオブジェクトを取得するパターンを以下のように3つ示した。

1. Factory関数によってstd::unique_ptr\<XxxDataFormatterIF>オブジェクトを返す。
2. Factory関数によってstaticなXxxDataFormatterIFオブジェクトを返す。
3. Named ConstructorによってstaticなXxxDataFormatterIFオブジェクトを返す。

最も汎用的な方法はパターン1であるが、
上記例のようにオブジェクトが状態を持たない場合、これは過剰な方法であり、
パターン3が最適であるように思える。このような考察からわかるように、
(単にnewする場合も含めて)オブジェクトの取得にどのような方法を用いるかは、
クラスの性質に依存する。

[演習-Named Constructor](exercise_q.md#SS_18_9_19)  

___

### 9.3.3 Clone(仮想コンストラクタ) <a id="SS_9_3_3"></a>
オブジェクトコピーによる[スライシング](class_design.md#SS_8_3_4_3)を回避するためのイデオムである。

下記は、オブジェクトコピーによるスライシングを起こしてしまう例である。

```cpp
    //  example/design_pattern/clone_ut.cpp 8

    class BaseSlicing {
    public:
        // ...
        virtual char const* Name() const noexcept { return "BaseSlicing"; }
    };

    class DerivedSlicing final : public BaseSlicing {
    public:
        // ...
        virtual char const* Name() const noexcept override { return "DerivedSlicing"; }
    };

    TEST(Clone, object_slicing)
    {
        auto b = BaseSlicing{};
        auto d = DerivedSlicing{};

        BaseSlicing* b_ptr   = &b;
        BaseSlicing* b_ptr_d = &d;

        ASSERT_STREQ("BaseSlicing", b_ptr->Name());
        ASSERT_STREQ("DerivedSlicing", b_ptr_d->Name());

        *b_ptr = *b_ptr_d;  // コピーしたつもりだがスライシングにより、*b_ptrは、
                            // DerivedSlicingのインスタンスではなく、BaseSlicingのインスタンス

    #if 0
        ASSERT_STREQ("DerivedSlicing", b_ptr->Name());
    #else
        ASSERT_STREQ("BaseSlicing", b_ptr->Name());  // "DerivedSlicing"が返るはずだが、
                                                     // スライシングにより"BaseSlicing"が返る
    #endif
    }
```

下記は、上記にcloneイデオムを適用した例である。

```cpp
    //  example/design_pattern/clone_ut.cpp 50

    // スライシングを起こさないようにコピー演算子の代わりにClone()を実装。
    class BaseNoSlicing {
    public:
        // ...
        virtual char const* Name() const noexcept { return "BaseNoSlicing"; }

        virtual std::unique_ptr<BaseNoSlicing> Clone() { return std::make_unique<BaseNoSlicing>(); }

        BaseNoSlicing(BaseNoSlicing const&)            = delete;  // copy生成の禁止
        BaseNoSlicing& operator=(BaseNoSlicing const&) = delete;  // copy代入の禁止
    };

    class DerivedNoSlicing final : public BaseNoSlicing {
    public:
        // ...
        virtual char const* Name() const noexcept override { return "DerivedNoSlicing"; }

        std::unique_ptr<DerivedNoSlicing> CloneOwn() { return std::make_unique<DerivedNoSlicing>(); }

        // DerivedNoSlicingはBaseNoSlicingの派生クラスであるため、
        // std::unique_ptr<DerivedNoSlicing>オブジェクトから
        // std::unique_ptr<BaseNoSlicing>オブジェクトへのmove代入可能
        virtual std::unique_ptr<BaseNoSlicing> Clone() override { return CloneOwn(); }
    };

    TEST(Clone, object_slicing_avoidance)
    {
        auto b = BaseNoSlicing{};
        auto d = DerivedNoSlicing{};

        BaseNoSlicing* b_ptr   = &b;
        BaseNoSlicing* b_ptr_d = &d;

        ASSERT_STREQ("BaseNoSlicing", b_ptr->Name());
        ASSERT_STREQ("DerivedNoSlicing", b_ptr_d->Name());

    #if 0
        *b_ptr = *b_ptr_d;                // コピー演算子をdeleteしたのでコンパイルエラー
    #else
        auto b_uptr = b_ptr_d->Clone();              // コピー演算子の代わりにClone()を使う。
    #endif

        ASSERT_STREQ("DerivedNoSlicing", b_uptr->Name());  // 意図通り"DerivedNoSlicing"が返る。
    }
```

B1::Clone()やそのオーバーライドであるD1::Clone()を使うことで、
スライシングを起こすことなくオブジェクトのコピーを行うことができるようになった。

[演習-Clone](exercise_q.md#SS_18_9_8)  

___

### 9.3.4 Factory <a id="SS_9_3_4"></a>
Factoryは、専用関数(Factory関数)にオブジェクト生成をさせるためのパターンである。
オブジェクトを生成するクラスや関数をそのオブジェクトの生成方法に依存させたくない場合や、
オブジェクトの生成に統一されたルールを適用したい場合等に用いられる。
DI(「[DI(dependency injection)](design_pattern.md#SS_9_5_1)」参照)と組み合わせて使われることが多い。

「[Templateメソッド](design_pattern.md#SS_9_4_1)」の例にFactoryを適用したソースコードを下記する。

下記のXxxDataFormatterFactory関数により、

* XxxDataFormatterIFオブジェクトはstd::unique_ptrで保持されることを強制できる
* XxxDataFormatterIFから派生したクラスはtemplate_method.cppの無名名前空間で宣言できるため、
  これらのクラスは他のクラスから直接依存されることがない

といった効果がある。

```cpp
    //  example/design_pattern/template_method.h 65

    enum class XxxDataFormatterMethod {
        Xml,
        Csv,
        Table,
    };

    /// @brief std::unique_ptrで保持されたXxxDataFormatterIFオブジェクトを生成するFactory関数
    /// @param method XxxDataFormatterMethodのいずれか
    /// @return std::unique_ptr<const XxxDataFormatterIF>
    ///         XxxDataFormatterIFはconstメンバ関数のみを持つため、戻り値もconstオブジェクト
    std::unique_ptr<XxxDataFormatterIF const> XxxDataFormatterFactory(XxxDataFormatterMethod method);
```

```cpp
    //  example/design_pattern/template_method.cpp 108

    std::unique_ptr<XxxDataFormatterIF const> XxxDataFormatterFactory(XxxDataFormatterMethod method)
    {
        switch (method) {
        case XxxDataFormatterMethod::Xml:
            return std::unique_ptr<XxxDataFormatterIF const>{new XxxDataFormatterXml};  // C++11
        case XxxDataFormatterMethod::Csv:
            return std::make_unique<XxxDataFormatterCsv const>();  // C++14 make_uniqueもFactory
        case XxxDataFormatterMethod::Table:
            return std::make_unique<XxxDataFormatterTable const>();
        default:
            assert(false);
            return {};
        }
    }
```

以下に上記クラスの単体テストを示す。

```cpp
    //  example/design_pattern/template_method_factory_ut.cpp 7

    TEST(Factory, xml)
    {
        auto xml = XxxDataFormatterFactory(XxxDataFormatterMethod::Xml);

        // ...
    }

    TEST(Factory, csv)
    {
        auto csv = XxxDataFormatterFactory(XxxDataFormatterMethod::Csv);

        // ...
    }

    TEST(Factory, table)
    {
        auto table = XxxDataFormatterFactory(XxxDataFormatterMethod::Table);

        {
            auto const xd     = XxxData{1, 100, 10};
            auto const expect = std::string_view{
                "+--------|--------|--------+\n"
                "| a      | b      | c      |\n"
                "+--------|--------|--------+\n"
                "| 1      | 100    | 10     |\n"
                "+--------|--------|--------+\n"};
            auto const actual = table->ToString(xd);

            ASSERT_EQ(expect, actual);
        }
        {
            auto const xds    = std::vector<XxxData>{{1, 100, 10}, {2, 200, 20}};
            auto const expect = std::string_view{
                "+--------|--------|--------+\n"
                "| a      | b      | c      |\n"
                "+--------|--------|--------+\n"
                "| 1      | 100    | 10     |\n"
                "+--------|--------|--------+\n"
                "| 2      | 200    | 20     |\n"
                "+--------|--------|--------+\n"};
            auto const actual = table->ToString(xds);

            ASSERT_EQ(expect, actual);
        }
    }
```

一般にFactory関数はヒープを使用してオブジェクトを生成する場合が多いため、
それを例示する目的でXxxDataFormatterFactoryもヒープを使用している。

この例ではその必要はないため、ヒープを使用しないFactory関数の例を下記する。

```cpp
    //  example/design_pattern/template_method.cpp 125

    XxxDataFormatterIF const& XxxDataFormatterFactory2(XxxDataFormatterMethod method) noexcept
    {
        static auto xml   = XxxDataFormatterXml{};
        static auto csv   = XxxDataFormatterCsv{};
        static auto table = XxxDataFormatterTable{};

        switch (method) {
        case XxxDataFormatterMethod::Xml:
            return xml;
        case XxxDataFormatterMethod::Csv:
            return csv;
        case XxxDataFormatterMethod::Table:
            return table;
        default:
            assert(false);
            return xml;
        }
    }
```

次に示すのは、このパターンを使用して、プリプロセッサ命令を排除するリファクタリングの例である。

まずは、出荷仕分け向けのプリプロセッサ命令をロジックの内部に記述している問題のあるコードを示す。
このようなオールドスタイルなコードは様々な開発阻害要因になるため、避けるべきである。

```cpp
    // in shipping.h

    #define SHIP_TO_JAPAN 1
    #define SHIP_TO_US 2
    #define SHIP_TO_EU 3

    class ShippingOp {
    public:
        virtual int32_t DoSomething() = 0;
        virtual ~ShippingOp()         = default;
    };
```
```cpp
    // in shipping_japan.h

    class ShippingOp_Japan : public ShippingOp {
    public:
        ShippingOp_Japan();
        int32_t DoSomething() override;
        ~ShippingOp_Japan() override;

    private:
        // 何らかの宣言
    };
```
```cpp
    // in xxx.cpp 仕分けに依存した処理

    // SHIPPINGはmake等のビルドツールから渡される

    #if SHIPPING == SHIP_TO_JAPAN
        auto shipping = ShippingOp_Japan{};
    #elif SHIPPING == SHIP_TO_US
        auto shipping = ShippingOp_US{};
    #elif SHIPPING == SHIP_TO_EU
        auto shipping = ShippingOp_EU{};
    #else
    #error "SHIPPING must be defined"
    #endif

        shipping.DoSomething();
```

このコードは、
関数テンプレートの特殊化を利用したFactoryを以下のように定義することで改善することができる。

```cpp
    // in shipping.h

    // ShippingOpクラスは改善前のコードと同じ

    enum class ShippingRegion { Japan, US, EU };

    template <ShippingRegion>
    std::unique_ptr<ShippingOp> ShippingOpFactory();  // ShippingOpFactory特殊化のための宣言

    template <>
    std::unique_ptr<ShippingOp> ShippingOpFactory<ShippingRegion::Japan>();  // 特殊化関数の宣言

    template <>
    std::unique_ptr<ShippingOp> ShippingOpFactory<ShippingRegion::US>();  // 特殊化関数の宣言

    template <>
    std::unique_ptr<ShippingOp> ShippingOpFactory<ShippingRegion::EU>();  // 特殊化関数の宣言
```
```cpp
    // in shipping_japan.cpp
    // ファクトリーの効果で、ShippingOp_Japanは外部への公開が不要

    class ShippingOp_Japan : public ShippingOp {
    public:
        ShippingOp_Japan();
        int32_t DoSomething() override;
        ~ShippingOp_Japan() override;

    private:
        // 何らかの宣言
    };

    template <>
    std::unique_ptr<ShippingOp> ShippingOpFactory<ShippingRegion::Japan>()
    {
        return std::unique_ptr<ShippingOp>{new ShippingOp_Japan};
    }
```
```cpp
    // in xxx.cpp 仕分けに依存した処理

    // SHIPPINGはmake等のビルドツールからShippingRegionのいづれかとして渡される
    auto shipping = ShippingOpFactory<SHIPPING>();

    shipping->DoSomething();
```

もしくは、
関数オーバーロードを利用したFactoryを以下のように定義することで改善することもできる。

```cpp
    // in shipping.h

    // ShippingOpクラスは改善前のコードと同じ

    enum class ShippingRegion { Japan, US, EU };

    template <ShippingRegion R>
    class ShippingRegion2Type : std::integral_constant<ShippingRegion, R> {
    };

    using ShippingRegionType_Japan = ShippingRegion2Type<ShippingRegion::Japan>;
    using ShippingRegionType_US    = ShippingRegion2Type<ShippingRegion::US>;
    using ShippingRegionType_EU    = ShippingRegion2Type<ShippingRegion::EU>;

    std::unique_ptr<ShippingOp> ShippingOpFactory(ShippingRegionType_Japan);
    std::unique_ptr<ShippingOp> ShippingOpFactory(ShippingRegionType_US);
    std::unique_ptr<ShippingOp> ShippingOpFactory(ShippingRegionType_EU);
```
```cpp
    // in shipping_japan.cpp
    // ファクトリーの効果で、ShippingOp_Japanは外部への公開が不要

    class ShippingOp_Japan : public ShippingOp {
    public:
        ShippingOp_Japan();
        int32_t DoSomething() override;
        ~ShippingOp_Japan() override;

    private:
        // 何らかの宣言
    };

    std::unique_ptr<ShippingOp> ShippingOpFactory(ShippingRegionType_Japan)
    {
        return std::unique_ptr<ShippingOp>{new ShippingOp_Japan};
    }
```
```cpp
    // in xxx.cpp 仕分けに依存した処理

    // SHIPPINGはmake等のビルドツールからShippingRegionのいづれかとして渡される
    auto shipping = ShippingOpFactory(ShippingRegion2Type<SHIPPING>{});

    shipping->DoSomething();
```

[演習-Factory](exercise_q.md#SS_18_9_18)  

___

## 9.4 オブジェクトの動作/協調に関するデザインパターン <a id="SS_9_4"></a>

___

### 9.4.1 Templateメソッド <a id="SS_9_4_1"></a>
Templateメソッドは、雛形の形式(書式等)を定めるメンバ関数(templateメソッド)と、
それを埋めるための振る舞いやデータを定めるメンバ関数を分離するときに用いるパターンである。

以下に実装例を示す。

```cpp
    //  example/design_pattern/template_method.h 6

    /// @brief 何かのデータを入れる箱
    struct XxxData {
        int a;
        int b;
        int c;
    };

    /// @brief data_storer_if.cppに定義すべきだが、サンプルであるため便宜上同じファイルで定義する
    ///        データフォーマットを行うクラスのインターフェースクラス
    class XxxDataFormatterIF {
    public:
        explicit XxxDataFormatterIF(std::string_view formatter_name) noexcept : formatter_name_{formatter_name} {}
        virtual ~XxxDataFormatterIF() = default;

        std::string ToString(XxxData const& xxx_data) const { return header() + body(xxx_data) + footer(); }

        std::string ToString(std::vector<XxxData> const& xxx_datas) const
        {
            std::string ret{header()};

            for (auto const& xxx_data : xxx_datas) {
                ret += body(xxx_data);
            }

            return ret + footer();
        }
        // ...
    private:
        virtual std::string const& header() const                      = 0;
        virtual std::string const& footer() const                      = 0;
        virtual std::string        body(XxxData const& xxx_data) const = 0;

        // ...
    };
```

上記XxxDataFormatterIFでは、以下のようなメンバ関数を宣言、定義している。

|メンバ関数  |                      | 振る舞い                                                 |
|:-----------|:---------------------|:---------------------------------------------------------|
| header()   | private pure-virtual | ヘッダをstd::stringオブジェクトとして生成                |
| footer()   | private pure-virtual | フッタをstd::stringオブジェクトとして生成                |
| body()     | private pure-virtual | XxxDataからボディをstd::stringオブジェクトとして生成     |
| ToString() | public  normal       | header(),body(),footer()の出力を組み合わせた全体像を生成 |

この構造により、XxxDataFormatterIFは、

* 全体の書式を定義している。
* 各行の生成をXxxDataFormatterIFから派生した具象クラスに委譲している。

下記XxxDataFormatterXml、XxxDataFormatterCsv、XxxDataFormatterTableでは、
header()、body()、footer()をオーバーライドすることで、それぞれの機能を実現している。

```cpp
    //  example/design_pattern/template_method.cpp 8

    /// @class XxxDataFormatterXml
    /// @brief XxxDataをXmlに変換
    class XxxDataFormatterXml final : public XxxDataFormatterIF {
        // ...
    private:
        virtual std::string const& header() const noexcept final { return header_; }
        virtual std::string const& footer() const noexcept final { return footer_; }
        virtual std::string        body(XxxData const& xxx_data) const override
        {
            auto content = std::string{"<Item>\n"};

            content += "    <XxxData a=\"" + std::to_string(xxx_data.a) + "\">\n";
            content += "    <XxxData b=\"" + std::to_string(xxx_data.b) + "\">\n";
            content += "    <XxxData c=\"" + std::to_string(xxx_data.c) + "\">\n";

            return content + "</Itemp>\n";
        }

        static inline std::string const header_{"<?xml version=\"1.0\" encoding=\"UTF-8\" ?>\n<XxxDataFormatterXml>\n"};
        static inline std::string const footer_{"</XxxDataFormatterXml>\n"};
    };

    /// @class XxxDataFormatterCsv
    /// @brief XxxDataをCsvに変換
    class XxxDataFormatterCsv final : public XxxDataFormatterIF {
        // ...
    private:
        virtual std::string const& header() const noexcept final { return header_; }
        virtual std::string const& footer() const noexcept final { return footer_; }
        virtual std::string        body(XxxData const& xxx_data) const override
        {
            return std::string{std::to_string(xxx_data.a) + ", " + std::to_string(xxx_data.b) + ", "
                               + std::to_string(xxx_data.b) + "\n"};
        }

        static inline std::string const header_{"a, b, c\n"};
        static inline std::string const footer_{};
    };

    /// @class XxxDataFormatterTable
    /// @brief XxxDataをTableに変換
    class XxxDataFormatterTable final : public XxxDataFormatterIF {
        // ...
    private:
        virtual std::string const& header() const noexcept final { return header_; }
        virtual std::string const& footer() const noexcept final { return footer_; }
        virtual std::string        body(XxxData const& xxx_data) const override
        {
            auto a = std::string{std::string{"| "} + std::to_string(xxx_data.a)};
            auto b = std::string{std::string{"| "} + std::to_string(xxx_data.b)};
            auto c = std::string{std::string{"| "} + std::to_string(xxx_data.c)};

            a += std::string(colomun_ - a.size() + 1, ' ');
            b += std::string(colomun_ - b.size() + 1, ' ');
            c += std::string(colomun_ - c.size() + 1, ' ');

            return a + b + c + "|\n" + border_;
        }
        // ...
    };
```

以下の単体テストで、これらのクラスの振る舞いを示す。

```cpp
    //  example/design_pattern/template_method_ut.cpp 6

    TEST(TemplateMethod, xml)
    {
        auto xml = XxxDataFormatterXml{};

        {
            auto const xd     = XxxData{1, 100, 10};
            auto const expect = std::string_view{
                "<?xml version=\"1.0\" encoding=\"UTF-8\" ?>\n"
                "<XxxDataFormatterXml>\n"
                "<Item>\n"
                "    <XxxData a=\"1\">\n"
                "    <XxxData b=\"100\">\n"
                "    <XxxData c=\"10\">\n"
                "</Itemp>\n"
                "</XxxDataFormatterXml>\n"};
            auto const actual = xml.ToString(xd);

            ASSERT_EQ(expect, actual);
        }
        {
            auto const xds    = std::vector<XxxData>{{1, 100, 10}, {2, 200, 20}};
            auto const expect = std::string_view{
                "<?xml version=\"1.0\" encoding=\"UTF-8\" ?>\n"
                "<XxxDataFormatterXml>\n"
                "<Item>\n"
                "    <XxxData a=\"1\">\n"
                "    <XxxData b=\"100\">\n"
                "    <XxxData c=\"10\">\n"
                "</Itemp>\n"
                "<Item>\n"
                "    <XxxData a=\"2\">\n"
                "    <XxxData b=\"200\">\n"
                "    <XxxData c=\"20\">\n"
                "</Itemp>\n"
                "</XxxDataFormatterXml>\n"};
            auto const actual = xml.ToString(xds);

            ASSERT_EQ(expect, actual);
        }
    }

    TEST(TemplateMethod, csv)
    {
        auto csv = XxxDataFormatterCsv{};

        {
            auto const xd     = XxxData{1, 100, 10};
            auto const expect = std::string_view{
                "a, b, c\n"
                "1, 100, 100\n"};
            auto const actual = csv.ToString(xd);

            ASSERT_EQ(expect, actual);
        }
        {
            auto const xds    = std::vector<XxxData>{{1, 100, 10}, {2, 200, 20}};
            auto const expect = std::string_view{
                "a, b, c\n"
                "1, 100, 100\n"
                "2, 200, 200\n"};
            auto const actual = csv.ToString(xds);

            ASSERT_EQ(expect, actual);
        }
    }

    TEST(TemplateMethod, table)
    {
        auto table = XxxDataFormatterTable{};

        // ...
    }
```

上記で示した実装例は、public継承による動的ポリモーフィズムを使用したため、
XxxDataFormatterXml、XxxDataFormatterCsv、XxxDataFormatterTableのインスタンスやそのポインタは、
XxxDataFormatterIFのリファレンスやポインタとして表現できる。
この性質は、[Factory](design_pattern.md#SS_9_3_4)や[Named Constructor](design_pattern.md#SS_9_3_2)の実装には不可欠であるが、
逆にこのようなポリモーフィズムが不要な場合、このよう柔軟性も不要である。

そういった場合、private継承を用いるか、
テンプレートを用いた静的ポリモーフィズムを用いることでこの柔軟性を排除できる。

下記のコードはそのような実装例である。

```cpp
    //  example/design_pattern/template_method_ut.cpp 112

    #if __cplusplus >= 202002L // c++20
    template <typename T>
    concept DataFormattable = requires(T t, const XxxData& xxx_data) {
        { t.Header() } -> std::convertible_to<std::string>;
        { t.Body(xxx_data) } -> std::convertible_to<std::string>;
        { t.Footer() } -> std::convertible_to<std::string>;
    };
    template <DataFormattable T>  // TはDataFormattableに制約される

    #else // c++17
    template <typename T>  // Tは下記のXxxDataFormatterXmlのようなクラス
    #endif
    class XxxDataFormatter : private T {
    public:
        std::string ToString(XxxData const& xxx_data) const { return T::Header() + T::Body(xxx_data) + T::Footer(); }

        std::string ToString(std::vector<XxxData> const& xxx_datas) const
        {
            auto ret = std::string{T::Header()};

            for (auto const& xxx_data : xxx_datas) {
                ret += T::Body(xxx_data);
            }

            return ret + T::Footer();
        }
    };

    class XxxDataFormatterXml_Impl {
    public:
        std::string const& Header() const noexcept { return header_; }
        std::string const& Footer() const noexcept { return footer_; }
        std::string        Body(XxxData const& xxx_data) const
        {
            auto content = std::string{"<Item>\n"};

            content += "    <XxxData a=\"" + std::to_string(xxx_data.a) + "\">\n";
            content += "    <XxxData b=\"" + std::to_string(xxx_data.b) + "\">\n";
            content += "    <XxxData c=\"" + std::to_string(xxx_data.c) + "\">\n";

            return content + "</Itemp>\n";
        }

    private:
        inline static std::string const header_{"<?xml version=\"1.0\" encoding=\"UTF-8\" ?>\n<XxxDataFormatterXml>\n"};
        inline static std::string const footer_{"</XxxDataFormatterXml>\n"};
    };

    using XxxDataFormatterXml = XxxDataFormatter<XxxDataFormatterXml_Impl>;
```

上記の単体テストは下記のようになる。

```cpp
    //  example/design_pattern/template_method_ut.cpp 168

    auto xml = XxxDataFormatterXml{};

    {
        auto const xd     = XxxData{1, 100, 10};
        auto const expect = std::string{
            "<?xml version=\"1.0\" encoding=\"UTF-8\" ?>\n"
            "<XxxDataFormatterXml>\n"
            "<Item>\n"
            "    <XxxData a=\"1\">\n"
            "    <XxxData b=\"100\">\n"
            "    <XxxData c=\"10\">\n"
            "</Itemp>\n"
            "</XxxDataFormatterXml>\n"};
        auto const actual = xml.ToString(xd);

        ASSERT_EQ(expect, actual);
    }
    {
        auto const xds    = std::vector<XxxData>{{1, 100, 10}, {2, 200, 20}};
        auto const expect = std::string{
            "<?xml version=\"1.0\" encoding=\"UTF-8\" ?>\n"
            "<XxxDataFormatterXml>\n"
            "<Item>\n"
            "    <XxxData a=\"1\">\n"
            "    <XxxData b=\"100\">\n"
            "    <XxxData c=\"10\">\n"
            "</Itemp>\n"
            "<Item>\n"
            "    <XxxData a=\"2\">\n"
            "    <XxxData b=\"200\">\n"
            "    <XxxData c=\"20\">\n"
            "</Itemp>\n"
            "</XxxDataFormatterXml>\n"};
        auto const actual = xml.ToString(xds);

        ASSERT_EQ(expect, actual);
    }
```

[演習-Templateメソッド](exercise_q.md#SS_18_9_17)  

___

### 9.4.2 Strategy <a id="SS_9_4_2"></a>
関数f(args)の振る舞いが、

* 全体の制御
* 部分的な振る舞い(何らかの条件を探す等)

に分けられるような場合、関数fを

* 「全体の制御」を行う関数g
* 「部分的な振る舞い」を規定するStrategyオブジェクト(関数へのポインタ、関数オブジェクト、ラムダ式)

に分割し、下記のように、Strategyオブジェクトをgの引数として外部から渡せるようにしたパターンである
(std::sort()のようなパターン)。

```cpp
    g(args, Strategyオブジェクト)
```

Strategyオブジェクトにいろいろなバリエーションがある場合、このパターンを使うと良い。
なお、このパターンの対象はクラスになる場合もある。

「ディレクトリをリカーシブに追跡し、引数で指定された属性にマッチしたファイルの一覧を返す関数」
を開発することを要求されたとする。

まずは、拡張性のない実装例を示す。

```cpp
    //  example/design_pattern/find_files_old_style.h 4

    /// @enum FindCondition
    /// find_files_recursivelyの条件
    enum class FindCondition {
        File,              ///< pathがファイル
        Dir,               ///< pathがディレクトリ
        FileNameHeadIs_f,  ///< pathがファイル且つ、そのファイル名の先頭が"f"
    };
```

```cpp
    //  example/design_pattern/find_files_old_style.cpp 9

    /// @brief 条件にマッチしたファイルをリカーシブに探して返す
    /// @param path      リカーシブにディレクトリをたどるための起点となるパス
    /// @param condition どのようなファイルかを指定する
    /// @return 条件にマッチしたファイルをstd::vector<std::string>で返す
    std::vector<std::string> find_files_recursively(std::string const& path, FindCondition condition)
    {
        auto files = std::vector<fs::path>{};

        // recursive_directory_iteratorはファイルシステム依存するため、その依存を排除する他の処理
        std::copy(fs::recursive_directory_iterator{path}, fs::recursive_directory_iterator{}, std::back_inserter(files));

        std::sort(files.begin(), files.end());

        auto ret = std::vector<std::string>{};

        std::for_each(files.begin(), files.end(), [&](fs::path const& p) noexcept {
            auto is_match = false;

            switch (condition) {
            case FindCondition::File:
                if (fs::is_regular_file(p)) {
                    is_match = true;
                }
                break;
            case FindCondition::Dir:
                if (fs::is_directory(p)) {
                    is_match = true;
                }
                break;
                // ...
            }

            if (is_match) {
                ret.emplace_back(p.generic_string());
            }
        });

        return ret;
    }
```

```cpp
    //  example/design_pattern/find_files_ut.cpp 29

    TEST(Strategy, old_style)
    {
        assure_test_files_exist();  // test用のファイルがあることの確認

        auto const files_actual = find_files_recursively(test_dir, FindCondition::File);
        auto const files_expect = sort(std::vector{
            test_dir + "dir0/file2",
            test_dir + "dir0/gile3",
            test_dir + "dir1/dir2/file4",
            test_dir + "file0",
            test_dir + "gile1"
        });
        ASSERT_EQ(files_expect, files_actual);

        auto const dirs_actual = find_files_recursively(test_dir, FindCondition::Dir);
        auto const dirs_expect = sort(std::vector{
            test_dir + "dir0",
            test_dir + "dir1",
            test_dir + "dir1/dir2"
        });
        ASSERT_EQ(dirs_expect, dirs_actual);

        auto const f_actual = find_files_recursively(test_dir, FindCondition::FileNameHeadIs_f);
        auto const f_expect = sort(std::vector{
            test_dir + "dir0/file2",
            test_dir + "dir1/dir2/file4",
            test_dir + "file0"
        });
        ASSERT_EQ(f_expect, f_actual);
    }
```

この関数は、見つかったファイルが「引数で指定された属性」にマッチするかどうかを検査する。
検査は、「引数で指定された属性」に対するswitch文によって行われる。
これにより、この関数は「引数で指定された属性」の変更に強く影響を受ける。

下記は、この関数にStrategyパターンを適用したものである。

```cpp
    //  example/design_pattern/find_files_strategy.h 7

    /// @typedef find_condition
    /// @brief find_files_recursively仮引数conditionの型(関数オブジェクトの型)
    using find_condition = std::function<bool(std::filesystem::path const&)>;

    // Strategyパターン
    /// @fn std::vector<std::string> find_files_recursively(std::string const& path,
    ///                                                     find_condition     condition);
    /// @brief 条件にマッチしたファイルをリカーシブに探索して返す
    /// @param path      リカーシブにディレクトリを辿るための起点となるパス
    /// @param condition 探索するファイルの条件
    /// @return 条件にマッチしたファイルをstd::vector<std::string>で返す
    extern std::vector<std::string> find_files_recursively(std::string const& path, find_condition condition);
```

```cpp
    //  example/design_pattern/find_files_strategy.cpp 6

    std::vector<std::string> find_files_recursively(std::string const& path, find_condition condition)
    {
        namespace fs = std::filesystem;

        auto files = std::vector<fs::path>{};

        // recursive_directory_iteratorはファイルシステム依存するため、その依存を排除する他の処理
        std::copy(fs::recursive_directory_iterator{path}, fs::recursive_directory_iterator{}, std::back_inserter(files));

        std::sort(files.begin(), files.end());

        auto ret = std::vector<std::string>{};

        std::for_each(files.cbegin(), files.cend(), [&](fs::path const& p) {
            if (condition(p)) {
                ret.emplace_back(p.generic_string());
            }
        });

        return ret;
    }
```

```cpp
    //  example/design_pattern/find_files_ut.cpp 69

    TEST(Strategy, strategy_lamda)
    {
        namespace fs = std::filesystem;

        assure_test_files_exist();  // test用のファイルがあることの確認

        // ラムダ式で実装
        auto const files_actual
            = find_files_recursively(test_dir, [](fs::path const& p) noexcept { return fs::is_regular_file(p); });

        auto const files_expect = sort(std::vector{
            test_dir + "dir0/file2",
            test_dir + "dir0/gile3",
            test_dir + "dir1/dir2/file4",
            test_dir + "file0",
            test_dir + "gile1"
        });
        ASSERT_EQ(files_expect, files_actual);

        auto const dirs_actual
            = find_files_recursively(test_dir, [](fs::path const& p) noexcept { return fs::is_directory(p); });
        auto const dirs_expect = sort(std::vector{
            test_dir + "dir0",
            test_dir + "dir1",
            test_dir + "dir1/dir2"
        });
        ASSERT_EQ(dirs_expect, dirs_actual);

        auto const f_actual = find_files_recursively(
            test_dir, [](fs::path const& p) noexcept { return p.filename().generic_string()[0] == 'f'; });

        auto const f_expect = sort(std::vector{
            test_dir + "dir0/file2",
            test_dir + "dir1/dir2/file4",
            test_dir + "file0"
        });
        ASSERT_EQ(f_expect, f_actual);
    }

    /// @brief find_files_recursivelyの第2仮引数に渡すためのファイル属性を決める関数
    bool condition_func(std::filesystem::path const& path) { return path.filename().generic_string().at(0) == 'f'; }

    TEST(Strategy, strategy_func_pointer)
    {
        assure_test_files_exist();  // test用のファイルがあることの確認

        // FindCondition::FileNameHeadIs_fで行ったことを関数ポインタで実装。
        auto const f_actual = find_files_recursively(test_dir, condition_func);
        auto const f_expect = sort(std::vector{
            test_dir + "dir0/file2",
            test_dir + "dir1/dir2/file4",
            test_dir + "file0"
        });
        ASSERT_EQ(f_expect, f_actual);
    }

    /// @brief
    ///  find_files_recursivelyの第2仮引数に渡すためのファイル属性を決める関数オブジェクトクラス。
    ///  検索条件に状態が必要な場合、関数オブジェクトを使うとよい。
    class ConditionFunctor {
    public:
        ConditionFunctor()  = default;
        ~ConditionFunctor() = default;

        /// @brief 先頭が'f'のファイルを最大2つまで探す
        bool operator()(std::filesystem::path const& path)
        {
            if (path.filename().generic_string().at(0) != 'f') {
                return false;
            }

            return ++count_ < 3;
        }

    private:
        int32_t count_{0};
    };

    TEST(Strategy, strategy_func_obj)
    {
        // 条件に状態が必要な場合(この例では最大2つまでを判断するのに状態が必要)、
        // 関数ポインタより、ファンクタの方が便利。
        auto const f_actual = find_files_recursively(test_dir, ConditionFunctor{});
        auto const f_expect = sort(std::vector{
            test_dir + "dir0/file2",
            test_dir + "dir1/dir2/file4",
        });
        ASSERT_EQ(f_expect, f_actual);
    }
```

捜査対象のファイル属性の指定をfind_files_recursively()の外に出しため、
その属性の追加に対して「[オープン・クローズドの原則(OCP)](class_design.md#SS_8_1_2)」に対応した構造となった。

なお、上記find_files_recursivelyの第2パラメータをテンプレートパラメータとすることで、

```cpp
    //  example/design_pattern/find_files_strategy.h 22

    #if __cplusplus >= 202002L  // c++20
    // ファンクタがboolを返し、std::filesystem::path const&を引数に取るかを確認するコンセプト
    namespace Inner_ {
    template <typename F>
    concept find_condition = requires(F f, std::filesystem::path const& p)
    {
        { f(p) } -> std::same_as<bool>;
    };
    }  // namespace Inner_

    template <Inner_::find_condition F>
    auto find_files_recursively2(std::string const& path, F condition)
        -> std::enable_if_t<std::is_invocable_r_v<bool, F, std::filesystem::path const&>, std::vector<std::string>>

    #else  // c++17
    template <typename F>  // Fはファンクタ
    auto find_files_recursively2(std::string const& path, F&& condition) -> std::vector<std::string>
    #endif
    {
        namespace fs = std::filesystem;

        auto files = std::vector<fs::path>{};

        // recursive_directory_iteratorでディレクトリ内のファイルを再帰的に取得
        std::copy(fs::recursive_directory_iterator{path}, fs::recursive_directory_iterator{}, std::back_inserter(files));

        std::sort(files.begin(), files.end());  // ファイルリストをソート

        auto ret = std::vector<std::string>{};

        std::for_each(files.cbegin(), files.cend(), [&](fs::path const& p) {
            if (condition(p)) {  // 条件を満たすファイルをretに追加
                ret.emplace_back(p.generic_string());
            }
        });

        return ret;
    }
```

のように書くこともできる。

次に示すのは、このパターンを使用して、プリプロセッサ命令を排除するリファクタリングの例である。

まずは、出荷仕分け向けのプリプロセッサ命令をロジックの内部に記述している問題のあるコードを示す。
このようなオールドスタイルなコードは様々な開発阻害要因になるため、避けるべきである。

```cpp
    //  example/design_pattern/strategy_shipping_ut.cpp 11

    class X {
    public:
        X() = default;

        int32_t DoSomething()
        {
            int32_t ret{0};

    #if SHIPPING == SHIP_TO_JAPAN
            // 日本向けの何らかの処理
    #elif SHIPPING == SHIP_TO_US
            // US向けの何らかの処理
    #elif SHIPPING == SHIP_TO_JAPAN
            // EU向けの何らかの処理
    #else
    #error "SHIPPING must be defined"
    #endif
            return ret;
        }

    private:
        // 何らかの宣言
    };
```
```cpp
    //  example/design_pattern/strategy_shipping_ut.cpp 43

    X x;

    x.DoSomething();
```

このコードは、Strategyを使用し以下のようにすることで、改善することができる。

```cpp
    //  example/design_pattern/strategy_shipping_ut.cpp 56

    class ShippingOp {
    public:
        virtual int32_t DoSomething() = 0;
        virtual ~ShippingOp()         = default;
    };

    class X {
    public:
        X() = default;

        int32_t DoSomething(ShippingOp& shipping)
        {
            int32_t ret = shipping.DoSomething();

            // 何らかの処理

            return ret;
        }

    private:
        // 何らかの宣言
    };
```
```cpp
    //  example/design_pattern/strategy_shipping_ut.cpp 81

    class ShippingOp_Japan : public ShippingOp {
    public:
        ShippingOp_Japan();
        int32_t DoSomething() override;
        ~ShippingOp_Japan() override;

    private:
        // 何らかの宣言
    };
```
```cpp
    //  example/design_pattern/strategy_shipping_ut.cpp 100

    X                x;
    ShippingOp_Japan sj;

    x.DoSomething(sj);
```

あるいは、[DI(dependency injection)](design_pattern.md#SS_9_5_1)と組み合わせて、下記のような改善も有用である。

```cpp
    //  example/design_pattern/strategy_shipping_ut.cpp 112

    class ShippingOp {
    public:
        virtual int32_t DoSomething() = 0;
        virtual ~ShippingOp()         = default;
    };

    class X {
    public:
        explicit X(std::unique_ptr<ShippingOp> shipping) : shipping_{std::move(shipping)} {}

        int32_t DoSomething()
        {
            int32_t ret = shipping_->DoSomething();

            // 何らかの処理

            return ret;
        }

    private:
        std::unique_ptr<ShippingOp> shipping_;
        // 何らかの宣言
    };
```
```cpp
    //  example/design_pattern/strategy_shipping_ut.cpp 138

    class ShippingOp_Japan : public ShippingOp {
    public:
        ShippingOp_Japan();
        int32_t DoSomething() override;
        ~ShippingOp_Japan() override;

    private:
        // 何らかの宣言
    };
```
```cpp
    //  example/design_pattern/strategy_shipping_ut.cpp 157

    X x{std::unique_ptr<ShippingOp>(new ShippingOp_Japan)};

    x.DoSomething();
```

[演習-Strategy](exercise_q.md#SS_18_9_21)  

___

### 9.4.3 State <a id="SS_9_4_3"></a>
Stateは、オブジェクトの状態と、それに伴う振る舞いを分離して記述するためのパターンである。
これにより状態の追加、削減、変更に伴う修正範囲が限定される
(「[オープン・クローズドの原則(OCP)](class_design.md#SS_8_1_2)」参照)。
またオブジェクトのインターフェース変更(パブリックメンバ関数の変更)に関しても、修正箇所が明確になる。

<!-- pu:deep/plant_uml/state_machine.pu--><p><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnYAAAHBCAMAAADTrQabAAABZVBMVEUAAAAICAcLCwsREQ8REREbGxcYGBgjIx4iIiIrKyUrKyszMywwMDA7OzM4ODhAQDdHRz5GRkZISD5KSkBPT09QUEVTU0hTU1NbW09fX1JbW1thYVRnZ1liYmJra11vb2BpaWlzc2R2dmh3d3d3eGp7e2t6end5eXl/gG+Cg3KAgH2FhYWHiHaIiXeLjHuMjIWMjIyPkH2PkICRkn+UlYGQkImXl5eXmISbnIecnYiYmJabm5ufoIuio42mp5Gjo6OnqJKqq5Sur5iqqqapqamvsJmvsKSys5u2t6K2t6m3t7e3uJ+4uaC7u7e7u7u/wKa/wKrAwafGx6zAwLfExMTHyK3Jyq/Oz7PPz8/P0LTS07fT1LjQ0MfT09PX2Lva277e38HZ2dff39/f4MLi48Xm58jh4tDi4t/i4uLn6Mnu78/o6Nro6OPv7+/v8ND299bx8e/x8fH3+Nf+/935+uD4+Pb////MPl/YAAAAKnRFWHRjb3B5bGVmdABHZW5lcmF0ZWQgYnkgaHR0cHM6Ly9wbGFudHVtbC5jb212zsofAAABBWlUWHRwbGFudHVtbAABAAAAeJxzKC5JLCopzc3h4orWilXQ1bVTyEzJSeUCEQpAABIoKs3Ly8xLV7ACsVBkwGwrhcSk/KISbBLFpcUFqXkpXFwwIzCNQ5ZBMQ5ZAmoORBeUow+l45PzS/NKFGwVDLm4kNQhWwW2SSEaTYOtgkGsfkyeri6qOIYhyK5S0FdAt9YAQwNW12pro1nDlZdfkqpQkl+gkJ8GCXNQ4JVkFKUmpjxuXPe8a9uz1u7HTZOe9s54vmXK48bVLxaueNw4/XHjfLDCx007Hze3PW7e87i543HzvMdN2x83b346ezMX0AoFkNFcXA5AJjhmDfWMDIzM9AwNAD28sp6+InkKAAA+H0lEQVR42u2d/18TV77/3+abDGCCEJAghAVU0KKt2IoLtcVuZS1YrF/qF9Z+2e7tfvrY3nv3/nT/iPvYu4/d7t791nWvWldbq0W4Qi1aRDFWaIVWqEKVUIIyVIOS4ctoJsTPzOQrEJKZZJLJJOf5eJD5kjNnzkxenC/vc877LPhPQCAijUzsBCDiESQ7hAgg2SFEAMkOIQJIdggRUIidAKnSbBc7BUFwb0eS2ElwgGQXLJvFTkAQNHz6UnToDhWy8QT28qeTYqeBBckurlBEie6Q7OKLKNEdkl2cER26Q7KLN6JCd0h2cUc06A7JThxu99EfTY59SyPYoNcGZud3pDvUiA16bjsDQ98I8zlA+Y6wwb1Hkl6nH4/NDRoFukOyE4CPTP6/H/mnY0uOWFynblyjP/psH9kARo/mmv9ua27/4MMBx3dHP3GFOtsAOK2nJlZ2nw8D2Gxnb9voa+CTHk/0FxpobjIfF5jD+gavW393yEd6xNcdMheHyL1H2XCf8B+GHGU++y6Mg0yW9/ICeHzxefa8XYHVvWr7QH4J4BR8V7yWFmWP0UaNyT+wUdlVdICqz2DzOHmNYvYHpld+mHYTHjXKYEs+4DnQR1E2inoyBRTsj6hw/oE9wXPjqb6FPZPL0twnzjq3sg9/IepbQ7ILkTP52dwCtn69qvTgr283vf+WYoGpUUWfoXOtKiso9EDrpGgkbbLuwS/BMrXgdkZawkJMx1xzRP5HmD4wveBP/04r5tnz1ObN8Lcq9n6UmmyWyWUyeUEK5HaCIzbIZXamPb/p4QmQXVBmuGXn6Vk5yyXJ4QPJzgHefdtqVSXnrVbzu+6q5duhl8DadDe1SgEN5QZFle2zOwkb84D89EHyFg2thqZ76kI64EDXnixcAdlvvd9UAzWN6fDhHYD/BtiRdy9dCQPpeoV9aSVAObSOZlJPOoVi+zUd5peY7fd0/W78i0ev2Q7RmVTPdztobamxf3OlQYExnwkLnL+ml+x+ueDP65/sv3eLhFXLxH7DM0CyYyDOsNV16/37XXmVSj5XLvs6vSQJLq/68fmGHWCaUj0NRxV7Rhr2ZH6o2dZx7B2AQ6qa+5/TAS8UZIFxEf3C17UDaGrPwl64dzh3FxPHhBUoGHre1JtKy3S0a+EYceRdy/epefRXf6b//nfBY/pz6etnMjs2Ma0F60PmIk8qR9nMjs3tOtdradklur9aYJta9uDzhQmq6Qdiv+KZINnRmE7bXLv2/g928cnwNKo0utDLfwEsX9NH8h2Aj74D+py2V19TwKY/2RQ48W+KdKqFbq7+GOB7LXMFe68RumD9IcHRdn1IgR3gkn4PLSrbxxk/s3W2/cGOrWNk9ybAn2oXWv9OK2iAfOlYieu2NvqHw3VeT2DXff8jeDzN7D92KHLgAR26X6WBX4n9en2AZEcXsA3eg5gmPnqTV37HoKdzHyaOlXRk8AG9o4XOzgUKoBT4QvoNs6M+6NqcuYzemunYLR+P02L9Lsc0ypSmVVjvNWzBWp353A5dh/Jnhq+UsuJN7A+TxLRDPwSgc0nykuyTRR3UiYcXKDqmx7Bg5Oi/aNibp1XZGuw/V/55k6VBy+jarmJPf5FAy64vDSxDxWK/4Lkg2QFVP3PoHHliX7BR0YpaLP8lszdieE3LVN0WW+kDxlqRdCtvAJgMrDsTjPUFuWMAw9vgAl1Ne2IRjC5Tb+i9teBJHZStv9BTk/c/OuZ3sY0xZfChrXTGaE7BKosUtxflwN0MbTqd99GKWuRQHdgM1x7rMCg48HjN856kjI4wTzG8Bk6rkOyiEYN11ol7xnzuV8ssthnvME/RUAOXyJWyJGgCK5anbKqaukSf3/D5sgtZdD5Xb62GzM3FdEvygipH/Q+zFoo+XjlR9feVtWMfrKHDKW49kwcrMpmoei+yMbJmuOeKz1vw0W1r4cuV2Z/IaVVSyZMdhUmPCXv6vb7Kvkd0nnlAVc6G13z3DMDUx+l0GUxOPgEP1ov9gn2AZAfX55xp5yG7J8+Z9iXQuVwinSepmOJtz6k/LFC/iuW8L89bel8DO+rfU2z4CqAYP4XtsXw0nvIzDBKZ/Gfg6z2gKTjxL4p6Wo2KfQY4tOrzArpNqjcY1XD50fReKGazqf/+OdtQnbJn9ab30XKk4C6bFa77ob2N3i76pe6X0Gc13Fzz1kd/Limlv3rxn39ZbDWr99JfXk3UgL7tetL0Q1Wt2K95Bkh2RtucU6MU99odo42f09vCQgC2eE1zGGJ3OL/X0a1ZYJoCmzcDYCuWua18Z39Ca6jqH98vTaga6PiTzP57bLOOEdhmnZGYXiBPnHUfY+oijG6VgOaUXEWXsosUUEVnZgsSWU2mDSxYs2bB3r4LGjo1ab/qNCufZcpzSF8HUDNwfUqeukTs1zyTBXHvFcBwde65V/QBL2v+SUh3Jag070PL4wVJ8+QArgarqyx/PC1EVnF2iwCRBA/K7Xz0lQPBOxa+zDLSaOYP6TKTuH6pBbHwk6GhAAgRQLJL8XGOZw8Zgi9Idrq5p2Q6/tEg+BALFYXQyFfMacqm8e6m4AIJGL8LptwjOpWJ/K6MepDsYNW12WdK+Vxum2I+H6tYTQ04Rwgv91F018n3OPdIl56sTGdWj/F5d4uCNBV6Ljg4vcCx81gejf2qoYBkB+W9s7op0nlYiwGabrKbhHeZz64Rx0ksxd8lR92t5+U1APY7f9dVO4V3vfWLVzyXbs+2aBqqFLaRBogxkOxAue3kjE5ZbBevyzeXyxeolH9ju7PcRmL/7GNzuwXKjq8YO/KaNX2XmHJ+jNbbuqz6/y1nerMaC4qYMI3pj5qKP3tZ7FckOEh2dKOi5rRX9S55F7+aHcaUrj0kaz02uQ1+ah8G54nhLMeOs6Y22rUyG8BM6QrZkvXI6ueZTo0GZr4F2csMyxz7v1f/ufPa+UKIOZDsaPT7z4y4D14KxnpyaSlbSrYyoyltMhnA4teBaHd9+6yjLUEck6esXMe+8QvrMbB9nMLMkei6pirYRAdomHb02dcwH6eTGK2lLP20JvuucdMdsV+Q4CDZMah3uwe1dze/wf/6T8jX2S37+d+bHSONRt1NlWKH7LJ29n7XYdino9sIN755Oe+QfT9zdvP6jr6VedB38zlPQ/e2aSu7rTnaBm0vLxD79QgPkp0DnctUV95nKOd78ZcDCzqfdR1YXD1deb92nXK9ZEVxMdxmbrTgnY8/WWR9zXFewwwSuP2p/hl3fJZTemfBWnvgkzxeDRyJgMzFs6np4tsje/bimuovG11HfZ5eVBfegZ0jUF59ejzfqyO24+OMV90Htw5j2x17tw+TG+4evCX2KxEelNvNRltcx6uYnaobeZpuCzQuqGIP8fZsTu/0eaxN6xqA2XdhfI1rLqHtWteYfrsjisGvltcqyjubnxT7nQgOkt0cKv7RzsNe3Nql2pEHUDjVklJGi65lJGMntwvX29oU7JScT4YfZe50DoMa+GxSpqvOdAYZyrEx/iqyh8R+JYKDZDeXmg9Xcm/NJq6qZKv8ay3MjAkNbJ3X3JEyyzBTNuYoze0rSt3FrTqrcIWnBaFa5NjaINZAwzx90Hx3f+AwoQ3z5II5xZkp2Ma0Qsct8jBP1KTwQSXZKXYSGLTuFrDgqhMbJDtfbL1Mhh4JYn6Q7HyhW3FK7CTENkh2Pqm09IQeCWJekOx8U9WKitkwgmTnG33e/4mdhFgG2e3mofovPf59h3wu5N0eObo4FnwaluH0PhA5u0Gym4+q04X+NFAp5L2u5Di25zbGyZw1VMjOh35pXaRuNTXm6A67nhUnqkOym58qc2+E7vT5JnYzjkehS7DwgGQ3L8otLVTosXCgX++o6lwQtOCOapDs5id/SURmbD2+5sjknHleXIBk54eaH4wRuEurwwdn/FTsAMnOL8oXmsNfzN6TscOeiPip2AGSnX+KUpvCfg+DYxbGxfip2AGSXQBevmMKPRK/fB1/FTtAsgsA9lyYszvrEOvtNa4qdoBkF4hiTWPokfihhc3l4qtiB0h2AXllAA9j7MMp7Jzs+KrYAZJdQLCy02GMvZ2dk30uvip2gGQXmBKsOWxxX2Fnyl5fGl8VO0Cy40DNd+EqZh1DAOKuYgdIdhxQP/NpmGJ2WE3irmIHSHZcKJW3hiXe/lxmCED8VewAyY4T23vMYYj1cfcTEJcVO0Cy44R6bTiGorQ+B/FZsQMkO26Uyw2Cx3lPwQwBiKMxdt4g2XGimrfTu4AYmKW0z70g9pOJA5IdJ7TFQk+suLqW/vg2Lit2gGTHlYrp9tAj8cKKZ9MVu5G4rNgBkh1nar4UtJhtqYC4rdgBkh1ntCuEbM2a0rD4rdgBkh13BHV611kSxxU7QLLjgYBO7y79GMAStxU7QLLjgS5PKKd3xENtfHbFukGy4061UE7vLmyM64odINnxQiCndzcKFHFdsQMkO14I4/SOulUY3xU7QLLjR+V9AbzxXHo2zit2gGTHD2Vl6N547inUcV6xAyQ7nuQvDdlobCiL94odINnxpSpUbzxX18Z9xQ6Q7Pii3HImpGKWvJcd9xU7QLLjTYhO71o2oYodINnxJySnd6YlClSxAyQ7/oTk9K5zLarYMSDZ8SYEp3eXfowqdixIdvwJ2ukdYdWeRRU7BiQ7/gTt9O78c99mo4odA5JdEATp9K5nZZzOip0Lkl0wBOX0jvq+4OJPxU55lIBkFwxBOb07/zyq2LlAsguKkmTeTu9w9QCq2LlAsguOV3g7vWvPRxU7N0h2wcG7mG1fexlV7Nwg2QVJCdbKbLjmeeTYDVSx84BkFyw1rNO7yxxDt6Siip0XSHbBon6GGYpyh1tgI3YfVey8QLILGsa3rMnObXJFF4Eqdt4g2QXP9h4zDn1cQl6yoYrdDJDsgsOEs75lb8vucghMfPcEqtjNQCF2AiSKvvVjVXrmNG7nMmH7dAaq2M0E5XZBUlELQ1cf2cAe2O1dD7lV7NRGG0h2waJ95xm7jd7eChSQurxL7LRGHUh2wVP+7mL6cyBQsKYyjdgpjTqQ7EJA+cYWGdwLEAiXo4rdHJDsQqLo33OsAYJYUMVuLqglGyJV7fV+32FKodgpjEaQ7ELC2K0p1PoNYekzZJaKncyoQ14udgokDHV64bP6RP9hEpYuh3PJqFExkwX/KXYKpAtxdjPGLWQHoP/uGaAmRdBQZ6s4qg7Wp7WKndroAskuaJo2c68YF2gFXNQiBkCyCxZjDte8jqEQF2xRi1gAyS5YulfzCr6xTewERxNIdkFC8myc8skaYx8kuyC55tsM3DFE//X7+maZQGupxARIdkFimWElfv+Ec6f7Fv3nU3Y5w2InOYpAvRSCsA7Zg3mBZBckMz16FqjoD9KkKHCfsQ3a9Kg+Nx9IdoJQl1EF/U2J8lab88RQQ5L83JaCkCKNYZDshMLWnFsDfU6Hi7aG5ZVwvvltHq+XZPNPKwHA1hqVMZ1VItkJBf5wM0DhRcfBoDXJAPDwns7PBcSkZcoMY0BaKbDSvwTbupPRaptkdmx2UEGCHEtKUqeotQHvLjGQ7IRijDXNOS0DUzBKfxYofYQjx0bNlnHykU2lxFQpqmWqRCwJfM5nJGDMNkZM3rVOPFQlJWfm6JQQKyDZCYUWcB3YHroOyugcyjbj7VLmEfPdiQnZwuREbaEmJXAhqvaokRjDR25ZVKm5K2Njwi2SnVDokj/bozzlbFLotPW7NENNr3tpy3ZzSKPO1QWXZanVevqTMPV3QU6JLpgYogskO0HAaH3tbvibIm9pEkAy/ber4TCoyrxzNMXyStJK2LrdJxJVoFbxyrzUxcVAdH8KT0h+uDIa5hkkjT6WNZlZqM48AttfZQq6weClRBJIu1WxMFmt1fvOwI6V632dxtvMG0qCTTf++X7xXpoblNsJiMLPEShW+Vx/h2lh3L5GJmevniu9UR8eB8xTet1uc2PfriDbF6RZ7Lfk490gIg2GsXIz9Z6eXs8lC2tcRueA2jfqj74hdspDAckuOtDrAW/9ep+jCCab7idXM7U+68n7qczI+VajfHUJ1JcbFDpLt4n5atux1go2bM8Xcrqqd3yLGnpHKpxH9esv30+tUQLVPIRtzAfmwtG0Kvq46a5mldhPyoJGoEQNun3Zpxx7x2C7+gizcylz68QhgCPGlzZeboXBs7aSZZiunNVmhcOfI9G8/SUjCaZJOsMcdB0NnszeOnEQ4OiD2tJTOMDgh5qyoSaAg2Pb17SK/ZgsSHaRh+qcZ+jdJqdji9d2al+YYPrKisp1tVNG88g+XX7VVwDynTq1Sqtna3U6h4XQaid0+9zNFNdRcamu1mLC7+1U5uYyo5pXVBQV3wXcUqstqhD76VlQIRthqO5uy7PzeEXpdA6f6rwKSrDR6soCUCbiYwm0knLsBHgXkHgCu9FuaZJ5mrWuo0z2OiXQOSWk0390dRCbpi+howwwrTdCINlFElpzD0BR67uLlWoe2Mvu4G1vauG/mD3Gv4pVo2Y2FsBm/Fht+Y5tcXFvk1Yvo/PGcfcR2NjrVIp3ZtwghYlnSux3wIJkFyQPeK/+9KDz+n2ZDdSvKQEn82d+R+FDA/eX/sJRWlKyJGgEij7oWIkZ7IVKVWM1NGY5LCbyMYrZMdzfzh4SnRVFrQQkdut7B9NcR3CpAGuFAqWifhsYJt12m3xFYzV5UewXx4JkFySL+a6C3X+G/sXtdHbzV7s9KeMWANNDYaZFNjlNTtmSMp4qdFni9Ll/lRXkmNWwcM0Bu4xuke6te8++ZBeomLGkTzUP7ldTTXitM/TgbxWaYqhq+E166R3XEeTQ1+1grvudTLMb2AuZgVSv1v1OUdYh9ptjQL0UQdLIe/H1prEHjh11IUZOMnqjyz1GfSp1Cr8O/varS2r8WYvfqywS+/UEAOV2kaJ/AFSsL7wtoWkC7xxI2y710QBIdpGiIAd3eGBss6Trghw6TPb334FlewON+lyXJfbDBgLJLmIsqvnIDDKVdbL32yk7pklK0fApXInhkbv3ranZ5RxGGke/eykku8ih3N/ebre+MDiwU0eZcfPIADPEOAFLxJIwZogx5qO6RoB5ymoeJ5nxxSnLdFIvW90g2UWS0oLj1tZ/Ja5olS4FEWOEZdL8aNpqpWx0M5dpq0KC3MpO52GnUyTJVSnZGo02dga0MyDZRRTt23XD9du8GsHqmcUsO9JpksSSmG0MTx5Dsossyt2dl4n5a3Rq90dsg4YCRJqSvVfEToL4INkFh6HfFuyl2k1iJ158UCEbDOYGKJrk6W0HdxvTYqt1EBRIdkFg6FpbTnSv53dRL8rkPCDZ8cbcIH9dDeoxflfZKJTJeUCy40vn5bVsL4AO52W87ZT83FYhQbLjB1V3f6dDbiX1fGRnmYw59zmhgFqyvMAPyH/hUttaHiPXbBd4j5OKaVBuxwdDV4VnGoR+qJ+r20RbcxUQMdzpwBu01B13qOMj+3K8jvV9E9xKTsu5LRjY37+dER3zZ6IAJDvOEP9M/tnCGWf0d7tzAtdSbF+ZXqZbscqbd7tvJi8W+ymiAyQ7rhhPrPnp7HMZWW3fJywCGJrfdIx/1f+kY72elOuPp25etWeL/SDRAJpLwRFDV1W+zy96hmH0h/ldPGS5Z+bAH9n+NFnmy6iSh2THjeOWPfMODGm8Cf/BJY7Wr507Oc/HuzUFtWS5QH0kf3PeToYjXF13ldKyU1QUcwwd0yC7HQfID7B986mO+gtnh3HYEoCdrWhhWUCy4wJxKHvnvN/99SH3iMploNt7pV3s54kCkOwCgh9ZPW8Xg/GgTbWYc0VFT4fU7u9qFfuJxAfJLhCmk8/Na2TqOZ2+4+fjaznH9ST9p67t5e0+JeZAsguAqaFq3kZAr+XtffoWHfeBd6xHMPUbg41iP5XYINn5B294MX/eL4vKMaAGNis5z7nB2BHG2P7herGfS2SQ7PxiPlkRwGPJeZ0anuIc3wb2E3tz9KTYTyYuSHb+MB8vC2Bmo757HmA15wid60woX7PEt+6Q7PxAHA+47IghQ0uriHenQ7zrDslufsij6wKpjup5gdnw97qvfG0innWHZDc/x3QB5z90pLEZHfdS1o2yduK42A8oHkh283JctS1gmG8q2E0wk8KUtWT85ndIdvPRen9PwDAGdQiuv+j8Lm51h2Q3D709HBaT++a5UG6hrI3bdgWSnW+Ic1WBm6ftaj2HqOaHbs/Gqd0Yyc43J9bmBw7UFVJmB4zuRuNTd0h2PmlUcZhj0omFltkBo7u7cdk/i2TnC+PgTg6hOjaGfifl/uFWsZ9WBJDsfECd2cJhlk2PikM5HBBsf69B7OeNPEh2PmhawkVQX5QJcjOs9pv4G2+MZDcX050aDqF6QKAVltT7r8bd/Aoku7l89hyXXoeOHwt1P/Xuy71iP3OEQbKbg0HFZU5h77RwMw+1O88ZxX7qyIJkNxuyi5NPsMuCZXY0uqomXOznjihIdrNp4bTEktEq6DTr/BdPcp5uGwsg2c2CHNjMJVgbT4fZgSgqO06I/egRBMluFs05XCbkmCYDDQDlS8mTRymxnz1yINnNhBziVLO7uE7wO5fnHBX74SMHkt1M2jO4eAHDiTD4Xa9WHRP76SMGkt1MejdwCdX6ZDjuvc8aN8MCkOxm0CvnMqgEHxW4QeGkdiheumeR7Gbw1RouodqKw7OijrL2mx6x30BkQLLzhhjj0kA13/UajHfMJOD91dtbhYwuekGy86Yzh0s21uKd2Y36MLeZg9aOrqohLszGSHbeGLlMeCXuBhp53DgUdAryy46TYr+FCIAWCPCC7GCWAKjXnu1fcTxnIfT2/Ig5uGwqkHuHOp21ggnbYPgudyFAR9Zlw/d5dPbX2nLNrmMvnrg5ejN3YXBJAN1k6xp5kNdKB5TbeXEtg/kcPGsrAdMkgGmQPvhQUzbU5B2IwNmx7Mdgu/oIs3Mpc+vEIYAjxpc2Xm5lL16G6cqDXwOgIvUjsd9D+EGy8+Kmw5eJfKfXYIAVFUXFd70Dnc9jJfXaTu0LE0x3VlG5rnbKaB7Zp8uv+oq9WK3S6kNo6u6E2J9NhhYI8OJ+IbuZ4UhHD4BNex2TQ79gt51XQQk2Wl1ZAMpEfCyBFmOOnQjCC88c9hxsj/XFZ1Fu5wHHHHkU868oozOycV+BWnLYzA5v2/2rt9kTVuZPo2U2FsCE+D9W7rka62YUJDsPplTPfmI39A76CEMObGK3lCwJGoEpZDtIMNgL9apGugWb5dCtfCy0wSTqradjfBQUKmQ93HasQqdS0R9VDb9JL73jOPBeCLZN5xgXpc/9q6wgx6yGhWsO2GU1Sthb9559yS7HxU81D+7n7M/YF/oNH70Zno6QKAGtOebh/a0BxxVTf309JD1xppHYJ/brCCeokHVDkYFHsxsyIqM6qJ6O6cUrkOzcWFQBgzh9xkaCPcZYHhWAZOeGCGziZR1kRwblrosxPJkMyc7NWEDZUT0CONvhiva5utjtnUWyc0MkBQrRkRaCz1jeFC+LXZ/aSHZuRgMWoE4H2ZGiUhWzvWRIdm6sgXK79lAcZAfDLjxWffIg2XHnaqg+Y/mi3HY5Rgd9Itm5mQ7QY9OZFLLPWL7oyk7E5pxtJDs30wHsdkL4jOVLSXqdOC8jzCDZcUUYn7F82WmJyTmMSHZuAhSyAvmM5cuerli0GiPZuVFN+fu2Ry6Qz1ieqCvqY7B6h2TnRm7z9+0X4XEEEJjiWKzeIdm5UU36+bIXBHWjyIedltjz5I5k50bhL7cT1GcsT7Z/GXPWOyQ7N5if3E5gn7H80D4Tc8Uskp0bzfj83wntM5Yfpcmx1jmLZOdGM/84IxMptM9Yfuy6E2MLCCDZudFMzPvVxbXiJk255UxsWVGQ7NywU119YgqHz1he5C89IXIKhAXJzo2SnfbqawbDxbD4jOXFNktMjYFCsvOAmQE6fWR5OBEFbrG2XY6lGdtIdiztzG+qwQG/5MPDXXgcZPNEVxxLVhQkO5aVh1sBUnDqZOrcyfjmMDnI5knFdAx1ViC3iiwL713/OjlpqHvi6bnj1k/nFYidPJac5qJgfTVGHSi3c1CtsrVcHTXD3DLWHNBnbITQFjeInQTBQLJzstVmldtAPbeMvbAiWpzgVJAx05pFsnOizwK6IfvEnPMEvknspLnZejlWJmwj2bnYzryKuX1gZ/OiJbOjW7N5p8ROgkAg2blQviCDhDkSI/CIOdvhQLUlRvzxINm5KdZAzpyTTgfZ0ULlxdjom0Wy87BdNjdnuxNNmR1AvjY23N7FrTdPontszrnJAO4oUgoj5mdsPsgDe0VPgwDEqe/iziFtoYb3VZY+Q6bIY1GwZxrfEDcFghCXvRSm1oKSpQn8r0tYuhzOJfOXq5Bkdz6OsAOgcBCPsjMQFYuCvXZR4Y2hiLtCmUFm81rpr0kWh00KQ1pIXfvr01pFTb5O1xR6JGITf7Lr1ITYs1+gFbePqmpI+vMX4052JF4YahSFuKh9VFjxGTFvLwhxJ7s2AdyFbWwT9REqJiQ/jyzuZAcC9DqI3XHx7OciJyBk4k12PcuEiGWZuF2jxSqpDzSON9kN53AN+b6fKYI5w+I+ReWXEu+ajTfZcWedyFOy/aHLkLiPzzjtHGOxJEF/oSWJfgXmFAVzhCt04N4WqDz7dAN4OFHZudFTqaNIKwFMr24K/Q5TsEiPyXvhw/LoGQYYBPEsuxNFPfbCo+vWg+2DXTlwIh2Hh5l73Nu6jCr3PvSdUz+c8FhebNe/kyU5WxbTVpi0AZasztVHaPVFGq3ufKXYry8U4ll2cL3Me8bO4C7d0Amz1r31PtfyVDkcULgzO8WqWT86ZR4d7r4I2mWrI5QJbT68Uez2dCjEteySZswTy9VBjmxU6956n7NmAmj8TMtX6nTFAMSNvkupT0fEx7E6p3mbiG8uVOJadjNHrjFDUmRWz9b7nL5lirizJVB86tJSqrutdX0kvJJVHiAiV6YLTty3ZGUUQGAX/BkJt0Z3cOlVU5a8Xfn1+xHw6Y/lnQ//TcJG3Mtu0U3LUOA+zuuqZU9wzVzy31pzMgLm3BeGJDx7MZ5lhzFj2KvhYNMLiQrnUYLKs8U852DD/a/bDh+1cYy4dO/V8NvVMJ24PcMhEW9zKZqDmmxt/uAtDZB/2ese1xvIfEEc2RL2paKIw/9vTrP5WLnfMagmIhjP3/jn+0NJp7n94drZLyOeczvuKGWdZvxsQjrnC9Rbwj84Se2jq2LUR2vbbHLvXglqYDTJeXyf163cGA9DWsPslCLZcUGze+zTc4paHs3+fHX4q3cbr3MK1jjk2qPIMDd+Pbfy0FRcXbFl9suIt7kU/XlBXbZo5ZNPLvea9PN9wBHKsutrHDv12rP9K47nLITenh8xB5dNBQLNhVjUR2Y7d8kGw3e5CwE6si4bvmfcZ7S2XLPr2HtP3By9mevwUPaV1hG+p/4baza40uQ4qtc0G75fLgfqTMu36sXuhFKn2/pTjBvc92y88I0ywxU9zHqsTs+t3Jg7XlkI2vbkjJlvR5g3gJhNgWsa7uBZWwmYJumK1SB98KGmbEiwuRBl11x7x2C7+gizcylz68QhgCPGlzZebmXvvQzTlTs7NHodBkWieftLRtKVJufR4MnsrRMHAY4+qC09hbsTenBs+5pWzx0PDf+07FyvK/rZj+W8FfEPlkPsFWYZk8MmzCqn49pcHE4wd7NXvtPr9IoKGLkp1D3ym43OuvprSnjhDxSdyxWVQ+0fjOqRdzGo+qSCvbdK66zREc4RC1Y7kb/PHYnrqLgUan9vUt57F3Jz23Y7E4pbfq3U2s65wuL36Hiz1GZX9LMeS+24lfo170SyGZt8lktoJLswQbnLkVXep+mfBZsW7Car252y67wKSrDRqsqi2z+J+FgCnenk2ImZ92572rHVbmmSbXD3pLiOMtkrlcBkUumuhOKMM6JEdww4E68aTM7oPTXFGY9F9Tm2bKtZw/77PZo1uTgeZEdYialJC/mInH5ot22M0BPjnnED4OgLGQ8htnlY3+X46fG2N7XwX8wek6tYNWpmYwFs5s/7Q7Vzp7i4t0mrd6XJcQQ29kqV4h3vS1KYiDzr7DqX7tC6ovf9WDbHIFgV+6lT9BYBOTWrLhyzsiPGiEnL+DRJ2mwqGaZSLdJiiSqt8lSLILE/CBjCOKMOndit7x1ME/whlTlXWAMiJUuCRqBopXesxAz2QqWqsRoasxxlqnyMYneMrvYH0VlR1Eq40uQ8gksFWCsUKBX128Aw6TJL5isaq8mL7vvpVSd3wpHlpa7oZz+W41bYDKNmbksudnLxLMctsSU7ysKobZIkrXZVggpblImlqJNmDBBKE8Y3Z+D+0N4q546K+a+vavhNeukdx4FSwBFL5R+yP7E+96+yghyzGhauOWCX1Shhb9179iW7HPd+qnlwP5MntrsyOxj8rUJT7E6T4why6Ct3MFf+TqbZ7U7oq3W/U5R1uO+3t+63oCt1RT/nsVy38mbnsf+B1Nn25pjopaDMFotlfIIRWxK2UKNOUWvmG/YWXC/FHAIOsjTcioyHnEPruPY7UEf9pui9Sn8DthwN0STB/mEkndsRY2ZilCRJUGFYSrZGo42agd6mrr2RudHqr7nKDl8Xwm0usJ9PCDaUUJKyo3DCPEpOPFQkYupMTVqKmONsqb7MuQ7nTA0vRsgL3epLJMenD9Avti7L37c7QVikJTvKPGq+OzFlx5ITM9O0GtEzN6K7b6pirsAMXS9GZIgxjTKzU5h+psj2VklEdh69qXN16dExi8DUPWgF1c453uZ6vlC9HrmBv09/LsXuzaiXHYUPmcfGWb2l66JDb0yqeq6PyOx2xaLds5KEdxtVGyOV1THknzFL0KtsFMuOwvERWnDJmszCrCibNtB/8yYtOpDlVXudJMy4aVS2dFuEnW3mtleHHkmkiUrZMYIbJ2yYJiPqBOegIO8RndmBffCQY7KsdRrIh7JkTf7myOc8JVJc8DPaZEcOjuCWh0m04LTRXHZg2/Bmix2e1IFjoEmiSi1WA0cHuPScGUeR7MhB090xW1JGvl4Kr1H3Rm+L9cstkazGzcPSbim8r5lEh+yoIRP+wJactjzsissSJGvAGSNXUVF7+xlV2KdMBGR1q9gp4I/4ssNNt+9Zk9MKdRH5ny08L8Rteh1dbKUlzU1Vousuv0l6E7VFlR01dOvufVXq0rLIlRJKyhb6I9soZz1OWU2cV4i7XgBNxg2R12jhj2iyo/r7f5hIXvJUQYRtcaWdIS0PwNLp+ZnV28R3m77qayQ7LlD9fXdJja5CjPJJ22kJdRkdy6R3I1v8BnehMGMII0nkZWfqvT2hyV0rWtFUWV8Z2kPbLgjdMR4iSswkekHPk8jKztxnuodliZLLeahsDkl3tuaqEK4OCxlGJLt5Md4Ysi9ZHem63Fywyuby4MtZy4Uq0Z9gNoWSc9weIdmRN26NJGdHurtyHrBtzUklwT24rXMyykpYhgLJrW0cCdmR13ot6YUvR1EmUWluURbN8z8wNP8SAngvVSp+C2Iu0qvchV12RPet8YzSKOhDmoG2murr9fkNdXP5vJ2rWZtEH1jqG8lV7sIrO6rz2yld1GmORVnsexJCPTyU3kCinD6xU8CTcMqup/teZllUam5+yEG4I3Ya+KPrCD2OiBI22eGX8UWrd0VpoTQ/dOXc3i45o7/OSknrTYdHdlTntemi6DM0BIYctANclZzsADNHh5GAK+GQHd4xlPYT0QdmBEWzXWYHm1FyideY4l12vZetRZUSzOgYyAGZygr2NsnJLmNE7BTwQ2jZtXep1gfjljk6aILMF45vOf1AcpOx9BLz2i6o7CjD9cVVErMgeUPe+XGpWZa/tSHaOvsDop4UOwX8EFB21PnvcvZLbpyrN9dqtTClgvyaJq4eHqIFjTX0OCKJYLKjDD26CE6GDwtMC9YmB8ivEsjDQ8RQKqT1jyKU7AzfaKUuOgdTjEu4fMk9ysKxOJSdsVmzW2q18Hmwst77Jfcw2KikLChCyI5otFRKzuQwH+TC0OMQAcwidgp4IYDsWnuK94UeS7RAiT+FMxgWjYUeRwQJ+SWb65J/IalqRQCs0urcdJEk/gQ2PoQqO0NXWSTWio4cVJLYKQgKBddFR6OD0GRH1EFstF89PJRca4JFKdwaK5EgJNmZTj8pMftWYKalWciq4kd27Ve3SrgnbB6mVWKnICgUcSO7+rvS7grzzbQ0W7Jxk9sdkb8pzfLIPxLN7SRG0LI7ototdtrDgkRzO6tASyNHiGBf8hFMamODOCLRJoVNWrILcvXsmFWdVJFYbhec7OrlMas6ieZ2ZBzIrhPfJXa6w4Zdmk0KiXUlByM7/LL05r9yxi7NR7NKq188CNlR9RXS7EDihF1a2YaLcWl1JQchu/Op0p0aFhiJ5nYTwq8IH074y474bovYiUbMgZRWAcRfdmeKY7BLTPI8DNUPeGThLTvcXCF2msMJFaQhU2QIhbTqBrzfcscysZMcVmzSlN1Yotgp4Afvtzy0QewkhxWJ5nbmZLFTwA++5oLOlLit2Z0kn+LbhMc/3y/Irc3tD9fmg2Ego5I5MhFz0jG0VOy3ww++/9zXnxI7xeHFOv8LwWt4G45IzhNrzCY/XxoPQ1qDAcrLbrOHV+YOrr2bA5KCb243FnvjiWdAidS32bjMz4ttKq6EzCbX/AGKnFPgUKTEfhaesiMg9svY+nKDovr4FjX0jlQwB6NpVe5mYs8X8idKwfWl46h+/eX7qTVKoJqHsI354LqEarqrWeUVbeOwnHHB1mqUry4BmBV/p6XbVD3fqzVP0fXpojM9zsy2c647aFxaXWO8ZTecInaCwwyd2w1OqdaDaVINJhxgcKi48FzTNue3RPPrVOsazPml82hw6Jmy5oNvw1F57fCpfTrXJQdV283nPBEfsv506oyi6Ij1JbKJqJgd/7KrGWsZ6RAn2MDy7c7tG8ynWcYIMsFVYPfWzkm1MUPs98YTnrIzSe35+MIMl5wxqmtFBYzcdB1Y7US+xwOC66i4FGp/b1Leexdyc9t2Oy/BLb9Wam1u3eH33sUgS20eoTdVn1TMjl+t0rLFpPo1x1nla96JYuubcqcvMQKba6LDC8V+bzzhKTuJTl7mh3fRCLQaMPf0GO2WJtmGktlHmbRMEnElHKLPpbsuwRNodXisaXgCnZnRGRyzybF7LXc9I36gnAtMFDq3bLmqYadeP3L2Q7Q9PTfFo1IzpvKUnU1axvDgYN6JjAIYn/tVcXFvk1bv+tJxBIwqrBqV4h3vkClM5jTlPtRaPRsLYPPFbxtmN6oC55b91Cl6i4CcKnAE+WHuai3GhVKrcUfQOoofYTemniAvDJqe49zDugaHJ3ZD7+Ccb4lWKEokXF86j+ASCa1QkK+oBzC4F53LVzQCedF9pV51EuBIu17VSDcuspRz4pePUcwGq2SpcG0dX+a2kHBysaOz35g9N9Hdy0N7QZGHb24Xwmg0pxHrCu8BLDysX1NzDQmGLxVTXK9nUTF5TFXDb9JL7zgOlJ524uBvFZpi95eOI8g5YJftUMLeut/JNLvdl7xa9ztFmWd1nL11vwVdKb15z75k19z4n2oenH/W8c5j/wOpTsNzu4+lqe5IzjfDgv/kFbwxqSLoWxkb/oP+pI6+EdyFXDi0bO4PQGCWf3B/yJ7ueZ2m/XEedy/vVfpb4MrxL5MkiIXD2PqWr9eH178TRGSiwjP3SvHKeHjYsMBjxGKsThG1fglX7albF8T41gvs5xNCLL3W/i0tsXVzz3dLrIsCeMsubcC9y8eGBR4jVm9t5KxfvPNVv/zrPOfXZfm7SsApdqWlbMN3DsaoW0U+IDxll+VxGsnDhgUeIxZjdYqY9SsyiF2xMsol1jMGvGWnlrlNTjxsWOAxYjFWp4hZv2J5zoeH9jVip4A/fFum2hvu5Qe527C8jFis1SlS1i+xX25EIEYlOGmZr91ulbujiIcNy2PEYq1OEbN+if1yI0JbjgRN+Hxzu8IW94K5PGxYbiOWw+oUYeuXike2F0b3hEKN+ZzFwN6wpTh88LTbARzL97fIr38blj+jXeSsX37p/Sos2mDgbH70ZfSel87rYUtwGOHd61D6eQhrS/uyOnFCQOuXf6LBK6bfIZ+z6agUO7nBwFt2+c3+1pb2b8MCfbBXRqODqeDM5SzBD/mcTTsmyfWP+A8FWOtvxdzyoPsEgr9SJIjm7S8ZSTBNApgGXUeDJ7O3ThwEOPqgtvQUY8f+UFM21ARwcGz7mlb3pYeGf1p2rheOGF/aeJk+64zCFXgZpivnWpugrkoyswvCm2fpVZP0zJOcCdikwDsBqpmP0qDM5WwU3IzeXDAsltQKd26CGFGy7txbYqc6fARcVoR66PwIzlzOwNHozQGyR4rNWAhKdqXXeuLD/O8Tvd71EZS5nIGj0ZsDLTppedxxE8wwz59cpMROdtjgvohSUOZyFo5G78CYB6Q3CMD5iEF0ZC8eGAi/JUMkbN88wzHkoystXyZXQkb7xQdryCecR+0/arly75VUyL/a1jFFt2C7ViyGu/efAv0Vwzc//sE1CyK/68IX6i2Q/6XhC81uuSsKd2BZx7VCTqvafvjUj8R+X0HC21zMQL0fg6s+OSCO/CqUywOYy4W1ercOCjuyK4IENUhd+VzTLyTYEcjp0ezhjF1Qq7e55/Xwv48wEdzciOK+uthcgwcUockugLlcUKt3w1qpmTo9BDlzrMbSLnbKw0OIuV0Ejd6GYKrl0UKQslNu/xIXO+nxjbmrOvRIRCPYebLaF+sIsdMez1AnyiRqsmMJenp20ZNHSbETHw5k0rBJ1qWXhB6JeATvFaA8/1As5ncym9gp4ILBEo1jcrgTgjOKyqKjMag7SeR2xq49YichNELxgVKx9ogphMsRwWJuqpGu7YQlJNc7pVsaYs6OIrOKnYKAkCfKpN5JFJrHp/y9105KoVDigTzqn4c6li/p5gRDiI7GtG/CgdgqaKNfdkc10hxR7E2o/u2UOytON4cYR1Qhj/aW7DGVtBuxLKG7VSz6+ehfjGI/RvxwbHpf6JGIjgCL9mL7jM2pL0vNRf18yKO7SXFsWorTYucgiBPZ/HdSDjRHfZ2IG9FdyMaI6oTyXVz5+vj7sWFLiebcjjoEsaE6IQpZFvVO/POr60JwGBAtRHFLljySGgOtCRbhBm0tWrOk65I9O/SIxOVmQrSaYs3H8l4WOw1CIVRux6Dfb7p4dVV5jA53Fxtj0zMxUJg4EXaIqmZN3o1WPIvTtKcopV/+I7GT4JP2C1WrxU6DcAiZ2zFod5Ith1Oelu6ERmV0NilO3tsr5WGdsxF+QL5yxXrbl19MLpFoWTtCROG/jPmf8v2LxE6EkAid27GUlOCXD6StlqTLCkUU2u06L62pEDsNwhIW2QHodlLdV1vzSqTnj4i7N4pIQdWZX4nW1nWwhEl29M9XUkJcqYf8DRIbkBgN7jxngNdr3pZohWV+wiY7GnUlmLoOJxaulpLyEqOsSdHaUyb50XVzCafsgPXIZezqSswvkYzywuiqPQhMn6lel8yr40GYZUeTnw/G7sMLc4ukUT+Jprod1TQUQyZib8IvO2CVZ+r9jFryREH0V1KSoqdPtufi4pjM6iBCsgO2tCVufHUuJa8wyq2e4XX5xAOiYWKLJL2wcyFSsqNRl5ZC77ffyHQFhVGc6YXo8kkoyOah4gqxExE+Iig7hqIiMPd83YJlrYzWlbKiIrejDD05v4iV8dq+CMqbZ8iYenGLRhfxRgbRPRZ6JC5SwmcXar+qfSHK6yIhIo7saKihG8NkarY+crle55C2UCNcdJY+c05YLGo9l7BK6fXu8EM02TFQff2jE8lLcgsiUJ6YutYK/lviXWsFz7Dbu1QVMduScCOq7BioIdPt+6r07ILwlioGWB+OaDuEXbKdMlxXl8W+6KJAdiy4adBsT8nQ54Yr2zOkFYQn4v5R4XRHtgxkbIz14tVBdMiOgaClZ1Es1ufohK/tdaoKw5XsPqtAFTzTl3dyN8WodXgOETag+EFdXAxgNg31TWB0S0PQf3oSD5/XkMJmUoAsmuq8Nl1UFcsmk5lET27nATeO3J9M0izVCdXKbd4Qxh+UvBKypvHLd9JL46FK5yZ6cjsPOiarw00jfROKxWlZegEKnnBmI6HGTXZep1bFUUbHEo25nQfzyOCDMXtymjakCl9PYk4oiejQ+b98aCr40ftUZ68l8+m4yuhYojG386DVFjM1M5zO+GQpi3J02qDEN7wppER0T+bA+4t3zft9zvkgZUd1X7+fvk6SM05CJbplx4LlM7kBMTxy6+pkgkat03LM+SgBW8Tr/HVvXL/u2KogQYWladM4/XOQN/rupa5aHaU90+FGArJzoFYzEwnNI+ZbV0nZohStTheoOnS+xJcFun9KrwFLEv3c5hSF+xD6HQWxbdCmp+OlT+AKpoZJmhSswa9A5X1yOFHZudFz+1XONgVJjU1ZzPgEqUpd6n98F959eyKz8JU4q9B5IRnZOdCyvyYxPGq+NW5PTk7J8pO1bDjsYxbCBw+TWkvXH123Hmwf7MpxHp5IxxeOL9qDwVBDkvzclgKgT8DDzD3Q35Qob2VmMNZlVLlP9p1TP5zwZQfEMGfrB8cHvoEla31X2ai+vh9kujjoAPOHxGTnQM3+vBRuxrsnSFmixnfBps67eGv7rNNm878p8JQ5h0N7tOTBM9ttDcsr4Xzz2woY3KUbOmFOac6tgb4mV2jHSW3LU+VwQOEvp9LpSoDobm1asXFWKKq/f5jULHs+toeXcECSsnOg1LP98CR+z4xbHqoSNGlqbbr371z9x+EDu2b+wikJxzfmzD3M0wJWcBMGrUkGgIf3dJCrgxzZKPlwM0Che7F1x0mtNRNAE3AhGHV5udlwIKfSnSBq6MYPExrdT6UxpSTMSFh2ThwtDiDMtPquPrJjybT41A6xvdj88GjpjDkwijfPNqi2a2cfMtrQ3oApGKV3mAkfCcCsUGFlv3B7nnScBH3LFHFnC4eUabeRzQfYOTi46fZ9UhPvJasX0pedE7Wa/U0p86j5di9JZ37JKZp0zbjti95a72BYje34p68xKzzhnkMYp3dHEkALzLKFNvc70QKuA9vDWXfKmLgl38HNEohtM5+4ljFmUaXmlsVHHz9HYkZ2TpQ6x89LmMfMg70WO8CDP2d6vja3btakjMKim8XEGc8hDPQV4v3FoNPW79IMNb3uKhh1yZ/tUZ6a7RTlunpZIpeeEwofMo9OqKg7z0Xz3BFxiDXZuWBaHVTdOC07lXV4yJ03JcFBmaoGqusOJrx4TuE6hLwvmqFgE8CuhsOgKsMAS6LDJqhgd8PfFHlLk5hGKrhPbrj09fR42m4/b47EcfM4YcNSM9fqlFB/NS4twn6J7s6xkDCfeEjXy1Kz83u9eylsM//T2MMD+ZvcJattppxsc9Rl/uAtDZB/2espNM+7xwKYiXtmgpyQLUrOTMty54hHMoIcLIB/znrINhGh69YZVbQQq7kd451LsaRwGfPb9/p5YMXs0/N870Ep61xNfZmQ7nWKGCMsY5PkpFWVlJw2txel5nCQ/odIM7u5wqX9wi0qDpinItDWjlnZEdp/5xxWx8eOptl95VNIq/W8ONv1WwlYokaXop1HXGpdZ0UIT0KRjnibnXlmc3iXHGtchmQXPGoeGUwVr5h122ceK1YF0sHaNudOzxfyJ0rh+BY19I5UOI/q11++n1qjBKp5CNuYD/XlhtG0Kvqw6a5mFXtRp9O96K1K7y2HqFxxeaJy0DgsX08X261G+eoScEfhDNxp6TZVh32Qs0DLoSD8oRt3bInm7S8ZSTBN0vW1QdfR4MnsrRMHAY4+qC09hcPgh5qyoSaAg2Pb17SyV/X6GjXPJSpXXJ6oWA4N/7TsXC8cMb608TJ92hmFK/AyTFce/r7imM3tognMaYOx2ol8z0J1rqPiUqj9vUl5713IzW3bDSsqYOQm4JZfK7W2c/TXBKZkfFPQ4etB8YJzW80pKkdcnqhY8HvvYpClNo/Qm6pPKjypdNxYrdKiQjY2oJxlinZLk2yDO+9yHWXSzZREXAmH6HN0Q4X+0bFpwBNosSUywdqepj8UqwGGVnu23KJyxOWJigVPoDMzNZiYTY6d8JSnjhtHBiS7CGB2lVrFxb1NWj3TRzLuPgImK7RqVIp3vC9JYZyKTjF7P1TTH0q6piZjumFc26CiYtFaPRsLYOCKIqLEg+xGw7zOcsBhAUbnIFGis6KolYDEbn3vYJrrCC4VYK1QoFTUbwPDpKt1kq9orCaZQQhG38tpBROVA73q5E44srxU1VgNjVlKVxRu5GNCjo+dh3iQXVpog9oDcj5QgD6XR4LB3yo0xVDV8Jv00juuI8g5YJftUMLeut/JNLtBpaLzNjp3fLXud4qyDoD2alcsy2ZsOUTlissVlZO9db8FXSm9ec++ZBe4o3Dd+Knmwf1hb8nGcC+Fm+Zwyy6AAcV45ld+vn2v0t/6K9TRN7gnxH9U4LAYJ0XDmOZ4yO1Ehmp+LviL8XXCJeQC+/lENKwyhGQXbqij6X67VNdl+fuWlzHDf1QQRYvRItkJCNk5d+YOcSLZ/88toMsowdePCxtIdoJhvoBXzVGdoSuWXRAHDZKdQBjbHkDNrEHrZOc36phaj1MwkOwEof2qzT5LdbjxliVzOxrK7hMku9ChGvvBDrKtDtURVmKMGLVMqHTx6WeCE0h2IdN/k93YG0DFdDipZBiWlP1MGJxDxhBIdiFTsBz66cxOVpVPxIszzpARftH26IOkwrrgOY49Wzp9dxq+S88MPbI4IR5kt/irvHBG/9XTctCvT75D3UxfLPajSoV4GF2spGyhRzIvNseAjeJ39qQ2GcV+VKkQD7kdpPYsDV/kXz3pHEK5aM3qm4mJoUUWL8RDbgfaSUvY4rZMeuzBWDmyDXMjLmQHlYZwFbM2Q3inD8Yo8SE7qGwOj+5sYZ60GqvEieywyuZwlLOW5spoGDQpPeLFXIxta04qEfhhbZ2T28R+LokSL7Kjy1lzi7JIwJ55vJcqRS2IIImHuRRuqL5h4SLLQl7rgid+cjsaZTEaExIdxEmTAhFdINkhRADJDiECSHYIEUCyQ4gAkh1CBJDsECKAZIcQASQ7hAgg2SFEAMkOIQL/H67HfvK0y1JKAAAAAElFTkSuQmCC" /></p>

上記ステートマシン図の「オールドスタイルによる実装」と、「stateパターンによる実装」、
それぞれを例示する。

まずは、下記にオールドスタイルな実装例を示す。
この実装では、状態を静的なenum変数thread_old_style_stateで管理するため、
ThreadOldStyleStateStr()、ThreadOldStyleRun()、ThreadOldStyleAbort()、ThreadOldStyleSuspend()
には、thread_old_style_stateに対する同型のswitch文が入ることになる(下記例では一部省略)。
これは醜悪で、バグを起こしやすい構造である。
ただし、要求される状態遷移がこの例程度であり、状態ごとに決められた振る舞いの数が少なければ、
この構造でも問題ないともいえる。

```cpp
    //  example/design_pattern/state_machine_old.h 4

    extern std::string_view ThreadOldStyleStateStr() noexcept;  // 現在の状態を文字列で返す、単体テストやロギング用の関数

    // スレッドの状態を変えるためのコマンドを発行するための関数群
    extern void ThreadOldStyleRun();
    extern void ThreadOldStyleAbort();
    extern void ThreadOldStyleSuspend();
```

```cpp
    //  example/design_pattern/state_machine_old.cpp 6

    namespace {
    enum class ThreadOldStyleState {
        Idle,
        Running,
        Suspending,
    };

    ThreadOldStyleState thread_old_style_state;  // 状態の保存
    // ...
    }  // namespace

    std::string_view ThreadOldStyleStateStr() noexcept
    {
        switch (thread_old_style_state) {  // このswitch文と同型switch文が何度も記述される
        case ThreadOldStyleState::Idle:
            return "Idle";
        case ThreadOldStyleState::Running:
            return "Running";
        case ThreadOldStyleState::Suspending:
            return "Suspending";
        default:
            assert(false);
            return "";
        }
    }

    // スレッドをrunning状態に移行させる
    void ThreadOldStyleRun()
    {
        switch (thread_old_style_state) {
        case ThreadOldStyleState::Idle:
        case ThreadOldStyleState::Running:
            thread_old_style_state = ThreadOldStyleState::Running;
            break;
        case ThreadOldStyleState::Suspending:  // suspend状態
            --thread_old_style_suspend_count;  // suspend状態はネスティングする
            if (thread_old_style_suspend_count == 0) {
                thread_old_style_state = ThreadOldStyleState::Running;  // suspend状態 ->  running状態
            }
            break;
        default:
            assert(false);  // バグ以外でここに来ることはない
        }
    }

    void ThreadOldStyleAbort()
    {
        // 現在の状態をアボートするための処理
        // ...
    }

    void ThreadOldStyleSuspend()
    {
        // 現在の状態をサスペンドするための処理
        // ...
    }
```

```cpp
    //  example/design_pattern/state_machine_ut.cpp 15

    // ステートのテスト。仕様書よりも単体テストでその仕様や使用法を記述したほうが正確に理解できる。
    TEST(StateMachine, old_style)
    {
        ASSERT_EQ("Idle", ThreadOldStyleStateStr());

        ThreadOldStyleAbort();
        ASSERT_EQ("Idle", ThreadOldStyleStateStr());

        ThreadOldStyleRun();
        ASSERT_EQ("Running", ThreadOldStyleStateStr());

        ThreadOldStyleRun();
        ASSERT_EQ("Running", ThreadOldStyleStateStr());

        ThreadOldStyleSuspend();
        ASSERT_EQ("Suspending", ThreadOldStyleStateStr());  // suspend_count_ == 1

        ThreadOldStyleSuspend();
        ASSERT_EQ("Suspending", ThreadOldStyleStateStr());  // suspend_count_ == 2

        ThreadOldStyleRun();
        ASSERT_EQ("Suspending", ThreadOldStyleStateStr());  // suspend_count_ == 1

        // ...
    }
```

下記は、上記例へstateパターンを適用した例である。
まずは、stateパターンを形成するクラスの関係をクラス図で示す。

<!-- pu:deep/plant_uml/state_machine_class.pu--><p><img src="data:image/png;base64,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" /></p>

次に上記クラス図の実装例を示す。

```cpp
    //  example/design_pattern/state_machine_new.h 6

    /// @brief ThreadNewStyleのステートを表す基底クラス
    class ThreadNewStyleState {
    public:
        ThreadNewStyleState()          = default;
        virtual ~ThreadNewStyleState() = default;

        std::unique_ptr<ThreadNewStyleState> Abort()  // NVI
        {
            return abort_thread();
        }

        std::unique_ptr<ThreadNewStyleState> Run()  // NVI
        {
            return run_thread();
        }

        std::unique_ptr<ThreadNewStyleState> Suspend()  // NVI
        {
            return suspend_thread();
        }

        std::string_view GetStateStr() const noexcept { return get_state_str(); }

    private:
        virtual std::unique_ptr<ThreadNewStyleState> abort_thread()
        {
            return {};  // デフォルトでは何もしない。
        }

        virtual std::unique_ptr<ThreadNewStyleState> run_thread()
        {
            return {};  // デフォルトでは何もしない。
        }

        virtual std::unique_ptr<ThreadNewStyleState> suspend_thread()
        {
            return {};  // デフォルトでは何もしない。
        }

        virtual std::string_view get_state_str() const noexcept = 0;
    };
```

```cpp
    //  example/design_pattern/state_machine_new.h 51

    class ThreadNewStyle final {
    public:
        ThreadNewStyle();

        void Abort() { change_state(state_->Abort()); }

        void Run() { change_state(state_->Run()); }

        void Suspend() { change_state(state_->Suspend()); }

        std::string_view GetStateStr() const noexcept { return state_->GetStateStr(); }

    private:
        std::unique_ptr<ThreadNewStyleState> state_;

        void change_state(std::unique_ptr<ThreadNewStyleState>&& new_state) noexcept
        {
            if (new_state) {  // 次の状態を表すオブジェクトが非ヌルであれば、状態の遷移させる
                state_ = std::move(new_state);
            }
        }
    };
```

```cpp
    //  example/design_pattern/state_machine_new.cpp 11

    class ThreadNewStyleState_Idle final : public ThreadNewStyleState {
    public:
        ThreadNewStyleState_Idle() { LOG(); }

        virtual ~ThreadNewStyleState_Idle() override { LOG(); }

    private:
        virtual std::unique_ptr<ThreadNewStyleState> run_thread() override;
        virtual std::string_view                     get_state_str() const noexcept override { return "Idle"; }
    };

    class ThreadNewStyleState_Running final : public ThreadNewStyleState {
        // ...
    };

    class ThreadNewStyleState_Suspending final : public ThreadNewStyleState {
    public:
        // ...
    private:
        virtual std::unique_ptr<ThreadNewStyleState> abort_thread() override
        {
            // アボートの処理
            // ...

            return std::make_unique<ThreadNewStyleState_Idle>();
        }

        virtual std::unique_ptr<ThreadNewStyleState> run_thread() override
        {
            --suspend_count_;

            if (suspend_count_ == 0) {
                // レジュームのための処理
                // ...
                return std::make_unique<ThreadNewStyleState_Running>();  // running状態を管理するためのオブジェクトを返す
            }
            else {
                // suspend_count_ が０でないため、レジューム状態を維持
                return {};
            }
        }

        virtual std::unique_ptr<ThreadNewStyleState> suspend_thread() override
        {
            ++suspend_count_;

            return {};
        }
        // ...
    };
```

```cpp
    //  example/design_pattern/state_machine_ut.cpp 57

    TEST(StateMachine, new_style)
    {
        auto tns = ThreadNewStyle{};

        ASSERT_EQ("Idle", tns.GetStateStr());

        tns.Abort();
        ASSERT_EQ("Idle", tns.GetStateStr());

        tns.Run();
        ASSERT_EQ("Running", tns.GetStateStr());

        tns.Run();
        ASSERT_EQ("Running", tns.GetStateStr());

        tns.Suspend();
        ASSERT_EQ("Suspending", tns.GetStateStr());  // suspend_count_ == 1

        tns.Suspend();
        ASSERT_EQ("Suspending", tns.GetStateStr());  // suspend_count_ == 2

        tns.Run();
        ASSERT_EQ("Suspending", tns.GetStateStr());  // suspend_count_ == 1

        // ...
    }
```

オールドスタイルな構造に比べると一見複雑に見えるが同型のswitch構造がないため、
状態の増減や振る舞いの変更等への対応が容易である。
一方で、前述したとおり、この例程度の要求であれば、
シンプルさという意味においてオールドスタイルのソースコードの方が優れているともいえる。
従って、オールドスタイルとstateパターンの選択は、
その要求の複雑さと安定度によって決定されるべきものである。

なお、C++でのstateパターンの実装には、下記に示すようなメンバ関数を使う方法もある。
多くのクラスを作る必要はないが、
各状態での状態管理変数を別の状態のものと分けて管理することができないため、
複雑な状態管理が必要な場合には使えないが、単純な状態管理で十分な場合には便利なパターンである。

```cpp
    //  example/design_pattern/state_machine_new.h 76

    class ThreadNewStyle2 final {
    public:
        ThreadNewStyle2() noexcept {}

        void             Abort() { (this->*abort_)(); }
        void             Run() { (this->*run_)(); }
        void             Suspend() { (this->*suspend_)(); }
        std::string_view GetStateStr() const noexcept { return state_str_; }

    private:
        void (ThreadNewStyle2::*abort_)()   = &ThreadNewStyle2::abort_idle;
        void (ThreadNewStyle2::*run_)()     = &ThreadNewStyle2::run_idle;
        void (ThreadNewStyle2::*suspend_)() = &ThreadNewStyle2::suspend_idle;
        std::string_view state_str_{state_str_idle_};

        void                                 abort_idle() {}  // do nothing
        void                                 run_idle();
        void                                 suspend_idle() {}  // do nothing
        static inline std::string_view const state_str_idle_{"Idle"};

        void                                 abort_running();
        void                                 run_running() {}  // do nothing
        void                                 suspend_running();
        static inline std::string_view const state_str_running_{"Running"};

        void                                 abort_suspending();
        void                                 run_suspending();
        void                                 suspend_suspending() {}  // do nothing
        static inline std::string_view const state_str_suspending_{"Suspending"};
    };
```

```cpp
    //  example/design_pattern/state_machine_new.cpp 106

    void ThreadNewStyle2::run_idle()
    {
        // スレッドの始動処理
        // ...

        // ステートの切り替え
        run_       = &ThreadNewStyle2::run_running;
        suspend_   = &ThreadNewStyle2::suspend_running;
        state_str_ = state_str_running_;
    }

    void ThreadNewStyle2::abort_running()
    {
        // スレッドのアボート処理
        // ...

        // ステートの切り替え
        run_       = &ThreadNewStyle2::run_idle;
        suspend_   = &ThreadNewStyle2::suspend_idle;
        state_str_ = state_str_idle_;
    }

    void ThreadNewStyle2::suspend_running()
    {
        // スレッドのサスペンド処理
        // ...

        // ステートの切り替え
        run_       = &ThreadNewStyle2::run_suspending;
        suspend_   = &ThreadNewStyle2::suspend_suspending;
        state_str_ = state_str_suspending_;
    }

    void ThreadNewStyle2::run_suspending()
    {
        // スレッドのレジューム処理
        // ...

        // ステートの切り替え
        run_       = &ThreadNewStyle2::run_running;
        suspend_   = &ThreadNewStyle2::suspend_running;
        state_str_ = state_str_running_;
    }
```

```cpp
    //  example/design_pattern/state_machine_ut.cpp 95

    TEST(StateMachine, new_style2)
    {
        auto tns = ThreadNewStyle2{};

        ASSERT_EQ("Idle", tns.GetStateStr());

        tns.Run();
        ASSERT_EQ("Running", tns.GetStateStr());

        tns.Suspend();
        ASSERT_EQ("Suspending", tns.GetStateStr());

        tns.Suspend();
        ASSERT_EQ("Suspending", tns.GetStateStr());
    }
```

[演習-State](exercise_q.md#SS_18_9_15)  

___

### 9.4.4 Observer <a id="SS_9_4_4"></a>
Observerは、クラスSubjectと複数のクラスObserverN(N = 0, 1, 2 ...)があり、
この関係が下記の条件を満たさなければならない場合に使用されるパターンである。

* ObserverNオブジェクトはSubjectオブジェクトが変更された際、その変更通知を受け取る。
* SubjectはObserverNへ依存してはならない。

GUIアプリケーションを[MVC](design_pattern.md#SS_9_5_2)で実装する場合のModelがSubjectであり、
ViewがObserverNである。

まずは、このパターンを使用しない実装例を示す。

```cpp
    //  example/design_pattern/observer_ng.h 6

    /// @brief SubjectNGからの変更通知をUpdate()で受け取る。
    ///        Observerパターンを使用しない例。
    class ObserverNG_0 {
    public:
        ObserverNG_0() = default;

        virtual void Update(SubjectNG const& subject)  // テストのためにvirtual
        {
            // 何らかの処理
        }

        virtual ~ObserverNG_0() = default;
        // 何らかの定義、宣言
    };

    class ObserverNG_1 {
    public:
        // ...
    };

    class ObserverNG_2 {
    public:
        // ...
    };
```

```cpp
    //  example/design_pattern/observer_ng.cpp 6

    void ObserverNG_1::Update(SubjectNG const& subject)
    {
        // ...
    }

    void ObserverNG_2::Update(SubjectNG const& subject)
    {
        // ...
    }
```

```cpp
    //  example/design_pattern/subject_ng.h 9

    /// @class SubjectNG
    /// @brief 監視されるクラス。SetNumでの状態変更をObserverNG_Nに通知する。
    ///        Observerパターンを使用しない例。
    class SubjectNG final {
    public:
        explicit SubjectNG(ObserverNG_0& ng_0, ObserverNG_1& ng_1, ObserverNG_2& ng_2) noexcept
            : num_{0}, ng_0_{ng_0}, ng_1_{ng_1}, ng_2_{ng_2}
        {
        }

        void SetNum(uint32_t num);
        // ...
    };
```

```cpp
    //  example/design_pattern/subject_ng.cpp 4

    void SubjectNG::SetNum(uint32_t num)
    {
        if (num_ == num) {
            return;
        }

        num_ = num;

        notify();  // subjectが変更されたことをobserverへ通知
    }

    void SubjectNG::notify()
    {
        ng_0_.Update(*this);
        ng_1_.Update(*this);
        ng_2_.Update(*this);
    }
```

```cpp
    //  example/design_pattern/observer_ut.cpp 15

    struct ObserverNG_0_Test : ObserverNG_0 {  // テスト用クラス
        virtual void Update(SubjectNG const& subject) final
        {
            ++call_count;
            num = subject.GetNum();
        }

        uint32_t                call_count{0};
        std::optional<uint32_t> num{};
    };

    auto ng0 = ObserverNG_0_Test{};
    auto ng1 = ObserverNG_1{};
    auto ng2 = ObserverNG_2{};

    auto subject = SubjectNG{ng0, ng1, ng2};

    ASSERT_EQ(0, ng0.call_count);  // まだ何もしていない
    ASSERT_FALSE(ng0.num);

    subject.SetNum(1);
    subject.SetNum(2);

    ASSERT_EQ(2, ng0.call_count);
    ASSERT_EQ(2, *ng0.num);

    subject.SetNum(2);  // 同じ値をセットしたため、Updateは呼ばれないはず
    ASSERT_EQ(2, ng0.call_count);
    ASSERT_EQ(2, *ng0.num);
```

上記実装例のクラス図を下記する。
これを見ればわかるように、クラスSubjectNGとクラスObserverNG_Nは相互依存しており、機能追加、
修正が難しいだけではなく、この図の通りにパッケージを分割した場合
(パッケージがライブラリとなると前提）、リンクすら難しくなる。

<!-- pu:deep/plant_uml/observer_class_ng.pu--><p><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAArQAAAFGCAMAAACsUvxnAAABsFBMVEUAAAAHCQgICAcJCQkPEg8REQ8XFxcUGBQYGBUYGBgbIRwjIx4hISEhKCInLygrKyUsLCwuMy8vMzAzMywwMDA0OzU3PDg7OzM4ODg9QT0+S0BAQDdHRz5DQ0NDTUVHT0lCUERJST9LS0FOTk5JUEpJWUtPX1FSUkdXV0tWVlZQYVJbW09fX1JfX19Ya1tjY1ZlZVhlZWVkd2dkeWdmeGhqalxvb2Bubm5udG9vc3BofWtvhnJzc2R0dHR3eHdzi3Z/f255eXl/gG99loF+mIKAgXCFhYWHiHaHiHuAl4OBnIWFoYmIiXeLjH+MjIeIiIiPkH2Kp46NqZGSk3+Wl4OWlpaXmISUs5iam4aen4qampqfoIubu5+dvaGfwKOjpI6lppCkpKSnqJKhw6akxqmqq5Sur5itra2vsJmqza+rz7Ct0bKys5u3t7e3uJ++v6a+vrS/v7/AwafFxqzAwMDHyK3IKTDIya7LzLHMzMzP0LTS07fU1bnX19fX2Lva277e38He3t7f4MLk5cbm58ji4uLn6Mnu78/u7u7v8NDyTVz19tXx8fH3+Nf+/93///9lKsOlAAAAKnRFWHRjb3B5bGVmdABHZW5lcmF0ZWQgYnkgaHR0cHM6Ly9wbGFudHVtbC5jb212zsofAAABEWlUWHRwbGFudHVtbAABAAAAeJxzKC5JLCopzc3hKk5OzElVyE2sUDA3MFAoz0wpyeDiKkhMzk5MT1VQCi5NykpNLvFzV1JILFaA8+IDstMVqrkUgCA5J7EYSQYqCgK6efklmWmVGppgkVquWoS5/knFqUVlqUVw9RBTEMLxRkgGhRakJJakaiDsSM7PKy5Rg5mL3QBDSg0wIN4AoBEIqXzdlPzyPF07oAyyaQRVGBJUYcTFheI+3dICXbAauEYulADAL2+ETZ4LGGepoKj2Q7jmceOKAEi8IXRzPW7seT57x5Ndk57sm/t07YzHjasfN6563NT9uKGJKzUvRQFkDheXA5AJSmRchnpGBkZmeoYGAL3zzCvOEq/XAAA3LElEQVR42u2dC1xU1b74f7qHGWB4gwgiqCgGpvgoRCluaGYRHSjTmx6ObzP5p9covL1PdbJz7coNPWiUmm8TMzFIo8wS44SQhoYPMAVBGx0RkEEGnGF2/vdjBuax9zAPZvbsmfX9fJg9e6291l5r85u1f+u3Hr9+OYBA8Iv+XBcAgTAXJLQI3oGEFsE7kNAieIeA6wI4IB1NfZgZFsZ1dZwPJLQGFB/p0+y8VgRzXSNnAwmtPoojY6b1YXYde3Lf57pKzgYSWn2aYFpEX+a3MLcukus6ORmoI6YP3sf5RWL/5rpKzgYSWpsz6jzXJXA2kNDanASlhOsiOBlIp2WhrqR10PQArYBNN96hv1S1JLGkOVk7kVRfC0ISiM/Gb5u8RsdjAFFYxQyua+NcoJaWmbLcK3Dqn3VaIe0d6i8HCw0v78gnP09XfEpeVFFOfBT/z+nOa/tXE+fY0NNc18bJQELLzCGv91/+h3czU9RzswzDiiroo3KrOqDuSNAHb77/11byPL69kevqOBdIPWBG6Q3gSeoDxb7Eu75gVDTxtaZMNSkW4I6M+H71aEdECvHuv/pt+9AnPOtqoUCQCiCML62KpdLvhRWeAHFdZLrYz8tTua6PU4FaWmYebH2vivpSdoz4KC0jPpSf3rqxjVADSkuI0Jxrnj+txuFkTr2wbLWiWQ6XrhKX4GkeexRkKrwpxIc8JpBasSgc6Qd9CmppmZntW7LN45k4nbC/xsGHFU+SwogXhL8Mdbmlifu83sUa82RxtRWvUpdgy3J2LCWOchhAfNZIAZKI46T9bT5cV8iZQELLQvL0ikOfg7bUComT5G0XySAJ3vQecfg9En8Ug+B3ui/BIWL86Toh+VhbidOj9ThMFgGM21+ZxHV9nAkktGxgCQ/8/Zs4vUAv6CIPKhhEDvUOVYFQP9lzNdvcCXVYeBPHYDkUkcoFeAb9nMR1dZwJpNMygu+sI3RRTAXgfheA1m6VhLZ6BgaTX4NAmJqaOnRECFQSZ0VtWilFS9rJmY0PKfeTZ+pJjg81dZhzd4RxUEvLiKLm9JjQ6s5EgOEVO73K6MA1TzaVBlGTaXzGnN364IWK6cljzm4aXX5ttI8nFHeqRxAix5wlPlOrKxpiu6qlMSIybELhmQSuq+REYE9wXQJHQ1Y+2RfcJt+6cPnufzwNEHPj3M0kWXgMnB3g/dOV6Bfc4CfloxAr+62yJeUxGN969tyfC6Mg9EyNxwNwSZ5EZDDqTOhYgMlQW13v/jRt6xJV3JrMdb2ciH5oCbkeV3My6amJhFLKhOLvAa9qR7NcpkvRsTUirivmPCCdlhVmYaz5uzJZJ9oUmYVJar0Y0RcgndZMBt1nyRzxYK+KOPNTIZhBQmsmPossSja+zCQ1AmEKSD2wD/H4Ja6L4DwgobUPYcIyrovgPCD1QB8V1FmfiSHhF+rMedZYCNImWEFCq89VKLQ+EyZyzboaeyqJ6yfhsCCh1ScCZg2xQbb4HyHmPGvV0UJqghiCASS0+ghgsE12MjLTULZ006FEpCEwgzpijso0XMp1ERwVJLSOiqDPtw1xGpDQIngHEloE70BCi+AdSGgRvAMJLYJ3IKFF8A4ktAjegYQWwTvQMG7vSOyxVCYWecExGSS0vVID0+1wl0s10VxXlDcg9aBXpFH2uEvUFa7ryR+Q0DoKHlwXgD8goUXwDqTTmoOkvL5TIfIYOgn1mrgECa3pNOzHwyeLfdrk9bsxm6xuQJgGElpTUR0+N4Hq4Pv4hE6u2T06BT06rkA6rYmodjQ822OUin62YYeK6yK5LEhoTeSw/CntLeRET8kPc10kl8U1hdb8hSwN56f3o778WX649A5x7Df9fAPX1XBVelHMjt3juoC2oOv4C+b2o74cT7ez9/JvA1x8zptoa8d/+QoVpJAqB4l7rqwc2ItpQa7yJQ8yMfnsVTdb/QYi7dg8enteU7guoE04vn2BeVIrUan12TO3/RMqb5wgB3ajqySkeEo2errfSkjrvvRHzSyC1fcZeslTEKK/s3ZWPPH1w4VRROLNygAZLEGmCLNw0R/54s/Mk9pT4eov52BKaOBOesg1/BQpntvi06B5c5KvQZpn/AyCjtxKJz6HF0Srr27+V0KKQPXdx2/4AsJ0XFOnhbDF283SSOuH0sc/27BQ8B4ZTHm4G1pPft4ZARD4mi/x1idOZOSHqoHasWBoEPld0kBdq5JcUoDihkpGnEWM3K7O9gv/NAEIUma4aNNhKa76uMLMa2vvqJXWFiBV28foEzHZIYOR+72ojNamTgDV+1khcGO1f5PvChHkxU4H6cYg4fVlYSD9ROB9fV77ZdicGA+q2R9UkAoCqGppBSKe66fBM1xVaM2UWoUXfVRqPzAvqg2dvy/X78lYreCLrwQq1n5J6gGg2pg4HUo3vwWfRKVDw9HFl4EKFs/cN5r8FcgoB09k4+yy/waLcFH1AMzUEETtmm9a5pR2yqAgSH9v/L6NWiMN8YEgeuw89fVmp29FBbTLbrY/DTBkcfclEwbtpJJSArvxzdf2cP0w+IXrCq1ZUustp49CysR78cxd8kTuTQeKU/77+sWea8k5hgFK6msHSKXSlkRBBybWzW9B/SWMSIiRyVZ+mMj1o+AZdnwv4Z1eXNdWFzM0hBFXQ6ljAHTe6wdlHcPciZOrI8ggaQjREfNoAUGX2kGjjPi74qW+nLQqqAQqvDmQtnep8Z1BNq6C2NJHkKcm8zG1pa0pKGrsOdup/t4gZ7z499/Iz0ayHWsoKvhNPf4kXd0dX1Ze1WiYbGcjGIHI6Re816vYS6JdFDWmt7Xj/lA/Lv979dDWIaRMVH+MIz7kOftlqtL2URBaLpduJ4NPNYCshHbQGDh8sxykaxSB4ZtlULFa5dWmUtAZxXt1Ep8zsRyJSl5RgVbamIWJLe3e35ObP0rtdpVZ3x5MHT99Rt/RUKuSiDnYpCTCy5sWwWe1k/x/+CqLejl6dEvMQXGEfL//y/o3qe80UoINN6eKKwpfDuy+t0n0lESnKPCm5oJPXzRpamyYm3oJV+zxY63VQDWxNW5kUnHmvvfBa2EgzN7yD++F29zAf+pXNyF+Kp1uUf4H4PmcCJbl/xMPelEQv/G9Zyb4UGsUns8REqry619uVGKDTCsDQoOJQnvyzUCYqDQI/qdByBfjSJFKPDCKEo6i+ndEMOWzHyhnmyIcx6DrWiTxNT4O8LerY8woZ0HzuxhMLFj/DzPrpymJblE+6I4/ZqK8PL13GPUiH91QXwbe5K9X8dscKiZkpYp6iuKVxMdbAIthgop6qjIia9F8oE7Ux5D3ie+UAQF836WeSTodjzAHE58YVhcIhFa2N1UMDRLiX6YoqB+aIoLiiYGAF5/3e4r4/xRXC5+MPHftdvVMMUS1bltOJiv9G/mfVveaxXDuetVNj7/TWhzm2wKKw/VBz4rVSanQlu9mAB2oOCwZcH3oDE32JxaR22KnnaiL1Nz790PCxLHddy9KKnHreiCMLKI7HUSGJHeXRLco5jMkpoSeMZNyReo9ilCq7pXEaPRhg2dIBjQfotvj7li2J41k1mxM1GkXfbGB1P4qiV5z3Tniy+fh85vWEQ0w0enY0rj8idwW2FT9t7981jDMPyaZ6KMo51wn9wpowYdr5fEL7KpNfOcDdc+j7lYUbILFA4hc6KRkoDxnnEgduE6wcCDp2JvOvhmnhBoLuaC5t3zr4r+eUWjuDicPquLcDhLZ/i5WB5Eh3SXRK4oFpHgcodXRYZNHEw9NccQjxej1XYKXUB/LRpj4O49594e84Bd7/gtT42DxG3+QpvHmy6shZOJ3j/9OSOMbYvAKoTROtyWb7nODLtL80/45+XIEfH3zzDg3dfKDXyuF84Lh/2Ew9Xtcpk4K0JH91xh1INzMwqYclovV2U9VF1So1NzbB28Pm6+5O/GiFs6AR37s8Dz6WHeQcEZPSXSKYtmDSj/81cRhmrMrv8T0snIhJJ2D/6aLYOrLSZya8vGmFd2nxJsRC7hOCm0jEM0iRDV6i0gFoJvIqD1h4AXNweCR0raVCDjc+fcemU95kPp+7lA/d1D1JN19L0ITKPL9ObFKJNZk7wutgeQVjRO67/38FsGMGHU0UEOhnlEVCXWLf9cExWuVRKcoFj6ptHFfVUaGkGvEpHVuc9DELO4wUWi73ABL2QL9cYDb5Dn5pmwnJ4SAjxvlSP5mh16Kv72nEoiDiucDFkbZ4M/O0HpbCqnvLbvf8oWXwb876X+2bHhVHQjJx075vdKdPQw8QnZ7GuRju+898p2GvJc10bQz8JQtorFYdxCmVRLQLoqlDFkpOXPyjkLkPWIO6u5ziWk6rfztKsCPDoGAX6H+FzKgSAEncaqxCRMVAZQfGygugHuf/QZYs9qwJZpbA7DkXFEXyL8kpdujzGA+uQpzh2JQaZIC+E1xK1AHQuHD82cHdGcPCyuLcaj79DEvzb3lZTDEv1UTTRMGxY+DbpCmJNpFsZywlJVvvf/WyhQks5xiWksrXrp7OzbkeViY92PUjFriZfvoh12CFzFqID5zy5v9By+Al7a82m9ULEz5tPIlsT/ZkMaM9Ybg1z5/FRM+TOqR8z7671Dffh1y+ZwY8KfHi4InvieYPLZVrE4K/gJ4ITteHZhWfFreljFYk33wqt3fY+5PT+y+d7+zRW7hIzXR4EVV5PGygO4CUSHdJdEuCoLn9MsxGn0siS3mXj+ic/Xa6wG93uFeP/Xx6h9tXd4i8Qhxr0kIWrL/CVB8XcdE1e18XpOluTCkOzZVP+RqTqaun7oS+0wNKE3qpRwIDRZbCYn/f/OOkN5lFjSC0m+IOX0X9z9/HtJ8Yo5OGKafpQVlRjgB1pi23RMn2Kxcnm//Vun9kgm/CTtQ2WSHmyA12XSsEVpxnBWJe808wfo8+gjb/TS1KeW6mvzBhefTIvgKEloE7zBdaO/RBti9CqJr/xvrRUSMosdFAf4L24VyQCAsxHSdtubz98kZBJN2L4bG0rE4NSPV/1XYINNc4P4KwPlDYwF2vUT2KvA/AH47O5CKGoxBwbhIrczuvfPfPbNif1Ep7inwp7h+FAi+YLrQ/jIK4NiV9MIUvLVZ3iyANQCydQBz8a4P36Daa9IidSSpAMBjdxTA9H4HoOvm4ANU2hfEcGYENOBKpaIr1gs62hv+bK6/f92E6ZQV6xfw9DvTmeAYpgKE42Oi0LZcv1Xtnz954jdPLcZkn8pVn04mQ0m7py/UDKRG9AWEALb88WIZnBa0+BNx4pehuHZ5dw4KX8UmTCQQCEd4wfHjKmGR+L6/7T7xAtkmExftBROGKRAIChOFtqJSoIzt2rBq8u6XwfeNnZdeVX39GqidW5xueoc8eBMKw3YQTcGPLv+I3gHs15JXC04QR4xolKHLS9S9XiA5+e/PEmqE22tH9lFrbvCP+73tZlpBuADZaR0ME4U2Ofm735Ph8vmU11uIFrFG+dl8ISGJbdQY8IVVpHpaXQZQR6453H5fqF9TW/4bgB96KGDGDFCsizC4U3M7ueJq7X8mJ5Nn7f/Xb/BHQdMcdrIfstM6GCZbD07Fk1OwRZElhHz+OfT2j90Rsi6qS3ViDIDfMoCC8w9D5Gd5zwDkyagpVetiyMFYnFB5m7vTHI8kJ7II6EVnN1Z3Ro16wn9DEdfPAsETTO2IyZrJmawe8OgPAF8kXF2m+F6jHtRj+eQFF2cCBARA0dlAgAcq3/SDRuFoqKon9wIogocC/4R+LR+8r54rc+8XarKVB7V+Bc+dmEaow2NHf/I4Wp+CMAVThZZqG9t9ISYGvhs88qqvols9GEWtlZIKfajrHknOBRiJyfwgeOkOcCe6aP3d3IlWlmjRawZq5nedwmIavpYH3aaaXuyt29mQHEsodQoktAhTMFVoy+cSbSL9vk8CHY+YbtQkgWJ66SnQG63O2PIWJYAjRwIcpexaGKh8mn4b4f5n559+UP0kfPzQkOu13194bjCA59aIEfvqUw/4+kDzJ6rFg7l+JAhHx0ShrYKY3xpasRDyO90eKt8G+FMI7eqtV05G1cBgem73xdI/3vz3uixMLwt89NQvyN04Br4K8wD6dQjdu9J/+/h94rLh/xY/UFLRPxOgcIHfJ69w/UgQjo6JQtucAr4NdxZpCaLwXULRzYXmn+jTkDs/weOU0HqdeOJvsOIjOa0uSD5TT90eiEFysuJuPxEt8ysOfuE+64EHqMjk+84pHo6J7gcw7Ce/QVw/EYTDY9HKBfyuGFrJzdll+tuuNwf2rC8AuYAQ0FZvDEynuuMB+9bfBisXJKc8ureVO/LIVU8TLbBo5YLJWDTLi9y4knIoYOAqIFBrfQGIyX+dnzkyCzF2ltk+hDSFrNlDyOy/Ajo1u9VWXhMN2obmBvU1aGpiH3HkS+LjL0kAp0YmpqnNJKqDM0E8/huui+Z0IKE1mUYa9ZlcpZJSJjuVlHQFQvsAGRoE8iaQNZOtrkIOVUHEqyjpFPJH2seg7c9MhzL4aeYh5EWdhTuj5kNznsD3WnLiGcoHyJYRKd/Uw2aVbwbAVp/006QdUOx9JYrrkjsZSGgtpeKVQGm2TJwblQ7S7Ih4tQ8QmKWEdEmOXCyvfR1u/AcZEoqEto9B6oGlxAdCCNZKuQAJGV6iExUW8jP8HBIIHZ7kmbvMkuwR7PTS0vYr4bqANsbyHy057wJTKqmt83zadOOS90//5RkimtZmhVxX0tnoRWiTuC6foxNAmqbhht60yvugouM+jSOnNmRu7WOQemA6TSR6YYHh2xRQemsq9PgAIRA8WhBPNAfDLpMn1yPNuQmid5DQmkwwjfrMnxxY8RHCsgHvvfHzfwVC/PX3zoOfD4AXOZgdiycRnxOriY9mfCDXJXc2kPXAQqit8V7rcQVC+QAhpwmnkRH/Hk7KdJRKGgI/JqFn3MegltZ6DIRSvv8nyokOLNwNzbVTzc4QYRwktDZApPwvepZMWJqiKwM1tH0NeqI2QNDtJCQKQrgujBOCWloE70BC2yud1meB6FOQ0PbKsEuMwVpmWQ1MM2elhgkZZn0pVJeQHmEySKc1Av625tskH92YtqZrCv0wkJ6P0w+CzlKDyzpLRe5iobuXh4dWfuVYeEs02hnKNJDQGkEydCl1LJOmagc3/lp5F8ceTNW/+vgww2HvmtKry/XDro0fePNG0yXZ+1qLOoIO1dcfAnF4zHAkub2ChNYIp8bTx2MZ3UF4wy/nBZRiME3vYsmWJUFrDPYb+Qlu1ukP446/FkdOR9gk0ZqUkHCM1C3kNTUAsQlosoJxkNAaoZoWzLoB6tav4/zpeiC3eALAwvXe+oTMhsH47/SaX/wa4Lve0lsmd98R6jD+lLZwPr8OQDQsIsIPtbS9goSWnTagBfOoplH1jKNco9TsU4BAzwc5JbPwuH5Te0mAg6pwhu61PtBGZqyWXTXB0TWYwCvRrGWgrgqyHrBzMYY6tNzSfb+XHcgEcNdbGL5lLhkgGv+dbnCZAgP8dKNexjEXyU9CdrUD0zGYrlyvNzEXwQQSWnZOP0gdSqbohBaVZ/mAKFnv2jG0aeuB0zqh+BVCkRDh2/QufpC+ipZdDdgs/NrsaTk1XNeaByD1gJWq+k+oI/aWdmh+20ryFR6rd3FSHrmlmWL7XJ3QS4AtO/jM4foyXadoYfUfDggKHRh+WscRW2xxPcQO3nxBT5lAGICElgW88NJrPoahn7lTVrBH9CMCBpBGgs1T9DQJ/MUwH8XSsu/HeWoHY/9sa7154+wtma5hIWMtkU/W/o+WGN4XoQ0SWmbatgzKMuwUKTaOoMwD2GSDqGlHl0J+kG6Lil9ZFgZ+zZEJo4/rqRM+PqTloDHvuWjtwOTGYMBmV+XMRWsdjIJ0WkbqchJnG8psW/Yk2qQ13nAn3chbLWVNs3XDGpYRohnURIjjdJzpLsGZB8q0z2mRj12xH22KbhQktEwU7V3B4Pe3MedZdUs6jSHNlO3HntcLGkJaFALIFeQYsynLJ6tcRz7ptTwBWa0bOrh+BI4MElpDOj5qeo3BxF+Xt1DzMmdSOh9oytBvfylJ9TZmxRKtlO40DMXmTVh7leun4MAgodUHgz2TFjE0jFV7VxgfXhUxj2V5tBu921LYxKA6JGTsKgE00MACElp9KoRxCQzBxcWZxgdY5d7M4e69zMedF7KeQRcIzroi9Of6UTgqyHqgi2IHeJ4cbfhUvr09qxcXeH8Ayxtd3subfpxq7TN++oGqo60xOc8HA4KBXnYCdzUk2yckS3IM39dCUPaWFAOcOULYe1LM8BLsqaSr2x5L6C2pS4KEVpuy7xcSeisu1RO/jgOh03pNe6o9iTli11/8ekv7R/GjeqZZLITQaDu2+qQjxdYQpB70gO/oWEWOXGF6k2Hadk0xocU7E8PST/MN6fUtHxGdJ2awsXkuL8h+Hk1VNAB1xLppWRO03JMhXNJtnjVKB0tHDDzv9p44IPPHYqbwGWm5aAaNAUhoNVTlzkllCq/ZsiTalPRtrEJrykCBZ9a1fKbw6BWFaHhMHyS0agqKMxlH/MsOZJrmU+k2q9DeMSU5tlTJZLBFw2MMIKGl6PhImcU4t6qgPMvEOVd32Tz7+pjok2leSDaTdJLDYxKun49jgTpiJFe3PRnHFI7vgJWmdt9Z3VGLb5iYQ2poTgZTtythyPaHkjh+Qg4FamkJSnZlMMpsx3q/RabKbIeYLcbb5Ld73JxcxoGIsKxzW3FTM3EBkNACvvX3LEajVEvOJNNXEdz1YIsxqSNGE5mxrYopXLQ8KLuFuyfkaCChbVkTtJTxzS7JnWPGgFSnF1sMZobzu+DM4hLGiNRZyPbVjcsLbQ2LpQuqtmSYs4BA4c4WY3yalx4+L51jNH1BZCayfWlwdaEtKGS2dJGzusyarqJkdbwk6DInH1EGs+kLfJDtS4NrC23HhnYWi9bO2pfMW154x5MtRmCeb1yMea4iZfvKQbYvEpcWWsnaCfMYrQOKDcLlIvPykrPKuMiEYVwdUhNzmHtdCQu2lJmZl1PiykJbtn0Jc0+rbd3w2WbmBZ2s6gFmtrWKzfQFYasqdyLblwsLLb61kmWAVpKTnGxmZsasBxZIbWTGLkbTF3gu98pGOye5rNC2ZDPP6aJmyMSamRlBO7vQmqnUkgRnFhczx8xIznH5NY+uKrR1uWnMli4oMXWGjC532XVggQVvdM+sazuZY2LJNY+ujYsKbfHeFSzzDfPPmTpDRhelG2uUBS0tOetLuEHBGBOc9buLD+q6pNAqNl3LYl4QoNgA5poN1MhZBxfAzRKhBZg9mkV9FS0NXePSg7quKLQt2eHMA7fQtm602WYDNUbUA6FlQgtJz7LZZZPnuPSgrgsKbU3uHBbjgCQnLcnSXFXskzyFZg2JaRG9ZAuLbEa69IIG1xPaIraBW6gycWENIzj7HEZLOmI0YZmFJcwxAVlNmxRm5eVEuJrQKjY1sXW0iostMhv0jkUdMRrW+TOALRrpsrMVXUxoW7JHskzrxndeM3O2gW5yG+1PIFquZDEiQJLLKrauJbSEOpvEHNOx3mupZWaD3ul9ixljzBu+jmUMzGVnK7qU0LKrs2YtUmBCZbvFdslpbEYEn6ymDa6o2LqQ0Co2tLKps3VmLVJgAjcitNa1tJQRgXkmAqHYjs5uNC8zZ8B1hLYxe/Q8FsWzbO8Ka70cGGtpBda2hmGsMxEgaW5elVl5OQMuI7RVeXOTWKIKyjOt3jBL5WZtDsbweeka25TEiMziAlve2hFxFaEtKM5k2R9Osal9pad5mTEhZI9ys3RwoQfRUuF6lvbaJ6vV1Sy2riG0CtZlNdC2LnxeH5irLDfFmsjsSWxmWdez2LrEDjMteaw7tEi2PGf5KJgWXULr8zBOQkjuQpaXRVJEbt/UgidgT3BdAttTs3X+WJaoqi9eGNIn92itH88ad9k9vC9u4T9qm4AlI//Yz+9E9Uk9eIELqAfFhWzqLBQdNW+dODs2tNN2E5xZztbnCnjpmgvNsXV6ocU3XWNTZ/FNTX3RBbMfnivb2fpcoqWhrrN4zNmFti07fCnGGmXy9nIOAjYvnFU0k9Ny6rgun51wcqG9mpPGtrBWkptm/ppbzkl+lnVdY/SKvSVcF88+OLfQluxiWwoGVduf52WHOzpj10mWqICsc66xK4IzCy2+81wW21BX33XBaOxnOgzOLGXrjolcZFcEJxbajvVebIsUedcF08ZzZesmtgZ1RrIrbPflvEIrWZvINtuQh10wbbBF7N2x2Iztzr/dl9MK7cktS+JYoiQ5fOyCaZPM3qAGZ5bnO7ti66xCW1C6im3BV9WWDF52wbSJZZ1iC54vw3on38fWOYVWsYF95lbR0VVO4Nw7LLOYdanN7MQc554Z7pRC28I+31thqy6Yzad56eGTJWUduI1b4Nwzw51RaOtYly+SExH53AXTBlsaxNodM9YOOwFOKLQl7ItnrnLSBeuy0aqGVPbumI9T7+XhdEJrbEShjH2AjJcQ3TG20TFsUcg6px1ncDahNTaisLMyy+q1YGwYcxamstWGChC2inV0DFLTnHb3ZScT2kb2/Qs61pvt/MMM3IwsE1fablWD58p21p0PojO2Oek4g3MJbU3eXLb9CxpzEi3dxdMUBFbubWAp2LzRrAvEglc56TiDUwmtkTUKVXkL4szKy0yMebizYUsL1JZebPNoPVcqnXKcwYmEFt/KvoVcka12RDQFGy/FiWSfR0v6y3PCcQbnEdqO9X5sW8gZ2d+zr7BiO0+rMTaPNmlOnvNtreg0QttoZFKXHUYUjFoPbH1z0XIvVjUgcsWBEhvf3u44i9BW5bFO6rLLiIKxllZp0y2TKGYkrmVTA5xwPYOTCK0RnbVslz0mdRn1ymiHZQ1xS1inG4iWC52sO+YUQotvlbIuE99ZmcX1pC67WMOMTvua5FzdMWcQ2rbsILZl4rYdUTCRLrssIDM23SBhrlN1x5xAaCU5ySweQ209oqCNEf3AHrvPALUKZx3bOENEZmGxWZk5NPwX2ip2/8u2HlHQhkubl4bkNNZxBh9n2jeJ90JrxJFSgT1HFNzZZwLa3OTVTfSKvWwNqmipn9N0x3gutEYcKRnZk9YWGHGAq7CfVh2Qxd6gznCaVTj8FlojjpSMuFiwCV6dXD8MCpGR9QxxztId47XQGpmIWMPuYsE2sPsStZVfPBZS2Teii8h0jtExTce2o8km2WO2VCrrdi1k3Xi2OtOOqgGJJ6vCaCfjQTfRK1g3PvfJ2nw1nf9r5NQPtPiIjfIXPpRiq4dUdmwFy0IExQ5Blr3/NezOwnB7uwgIyNpRN5+5/qLl+euX8XZDKA30A1UcGTPNJtmrSo5dftk2Jc+/nsWizrbkTbD/8kWPdraYux72LotoaVF2BsubZnZZTobNFh3ZCVpom2BahJUZsRB58vOrtshascN9JUtjWrNvrrWu7CzAV8YWo7K5DxFDUofmsKlOCSG5XDyfvoTuiNnQ7ByHldggVyOOlIoKrXa/aAnszsJs7/iGgdiMXSUsUZEr9vJ87ZjtrQejzvd9npKcZBYFgJzvzcnbz5u1I6Zw56I8wewzEgPYHY7wA9sLbYKyz3dMrWEduW3hbBNP9o5YuxcnBTKyw7KxHW75AO1HTFY+2Zc8Sr769kxzBKnnbjqUZG5WJ0s9/YlDwW3S2VXjgR/OKgaRPwn/H/rH9G2ZS75bOYA5pmZr+kQ7PjxtOqofYIm52nEfN0WK8dkW6csY039848FYzme/WYyOOaboGDaoubaUfL+2mz9Ofbr69DueABUDEygTWtDt6u9XEefY0NMzzM7LGPlNbGYD+1tne2C3Hsg5K1NsyOYpLEvqk8NylnC31NNKtNWDqmMhH7z8zgudOZZmptyq/lJ3JOiDN9//ayt1Ht/el0Peig1Klhmydli+aAR31mHcTi46YjTBmZVsim3ski28HdPVVg8+ufu6B0CQ8vdBA+GEPLzopNtAop++74eGCEJKrh74WTqiP5RdE+3xL70xlBDMY0PctAP9f21LOEOkPOo1GT7ueJVQ5MJ8ppAmyqCjbn33fmzbEDOTOaZxw/hnOByU7n90KkvM2ZCBnJXKbWJDEYse4DNh+59DOSuYVWj9mxWt4dRYycNwhvhUfnrrxrZ8gDU1fqfX4FCWc83zp9U4lJb/3+/QWkho+LtOeeoEAuBpHnuoCXp4UwjV5CVQ/XhR+Ok+K24jq9mgyt6TDfRgnwTOUUdMDftUBJ+sc/lclsxytHRaBfhRRzFQnc6/xsGHFU9C55TUjnYMLwh/GepyS5Pgeuw88DpdktrYOl03kABblrNjKXGUA9lRqpECJJHBk/a39dFru2YfmyJWcIk7dZZG3MEyPHqX2x5P9Aq2AULR8p0bnudjd0yrpRWod7NWAKmECeMIbR0u+oQc++hyMEjwpvfe2wVEe4qnE6pSSDn8CFN1A8khiojx1XVCMqdW4vToocJCquEdB5V9U9iyAyyzujvsO3eWEY+7LBF2WEFulIDXbrAtHps3nJf7gWq1tJ4etdTxImgctHtBF2SVHt82fLkKBpGjgkOJ/w1pBk3eVnd6jEgvkOS5mm3uRE7CmzgGy6HoGJ1x0M9JfVHWgnoWs4Fky2MJZubV97BOqJVzMrigBbaoJPt55iXJ/DQiaHddJinJgZKOg9gjxEFJ/DjPwGBQJL0TX9sSBMLU1NShI9RXxgq3KR8HvUAS0ZJ2co7jQ8r95JlmuuNDTX2w0APf1LqSWWbLtizhXmbZ19twrB6QJM1l2xWBl0YEbTttSnXppdjOCuVCSjlb82RTaVCEJHv8xCYQi8ac3frghYrpGuXooWNBYeCjF0gSOeYs8ZlaXdEQ21UtjaH/XxMKz1gtVR2fjGBec4vvaVvlCJPtvNgMtXZcbcNKROaWC8zrksMyc9lm3zos2iav/pO7ai9eHfD8SCLk7ADvn65Ev+Dmc+/kL3fnhkGs7LfKlpTH4MK9h8kE4T8+TbxVdAMvycnKjzoTOhZgMtRW17s/rRYzUcWtyVaWsyU3kXnyZFte8HyOlUaam51DGcPxn6aal5FNEE28cGQs43MSxX9bN5rr4plHP2ok4WqOZmNXhrUhmiDGZSOmrSUpOrbGuuZGsoVlOl3drmdizczLRpy8wfwm6Mh5k+uiqQv4DctsRXzP3cW8Ws6gb45nKDzGHsUSaMAksM6vVdWWDGaZLd67wkFklnWaV7vd54CzEMc2WxGbF5LNq9Xl9hlDCvaqsCZ5STGzn3vFphvczENkgm2R2F0/rkumITjrHMv68tSpOS1mZsYldhr4HF9vxVS4/HPMexs0Zo9c5ACdHDVerczhHY7QS6QRLQ9icdAQNyeXR65w7CS08fglS5Pim5QZjKJ5kuOBWz3Ed5jD7ziO0JKDurnMFq7IjF388UxqJ6ENE1q6wqNjfQjjwho8v3SVjda1WYaIxU7bFMR1ybSJXlHIvGohOLOYN1vU0XZaFdRZmU9vhF+os2gldevBMeOYXlytXw+YaZutGixGVMPYpt7ocqwX76yjH6YxFnTWV9ee4LpwjGAheq0WbfIqKeS6YGwIcUZlGMNwh1svwrLgRuhwJcUwlqVBQvvs/2x+gZ9K0jmnm78ImDXEtvfF/wgxp6VtldxPHs6XJQ9mii658iR3c1TZKBpNmuVa9Y0Fe6c6XFFvfnMf8whlybVnHUkDV6M6WkhPF9QgUH8OtvW0CfP0z1NJpCnrZGUmk0WrY6vnW45lDG+7GwwwKICoY52XfkVV9zucHETE7vl2vqZzqz1tdN7JA464k8fSTYcStf/hjrkBneI0+eiKShllVpIzgaMVt6z4lEsAAloAWnYZvLEcYL6MAaJFo7M1a6COakfEzcnt87XTfcA0XKp96phCe4KczZcvXcnURpVtX+AAc7r0mLZFQgqtIjdc/+eEmzhoaGcSFmw+SX87rWP1iMxwxFlfAt3tZBxTaH8YQJpnmbx/4FsrOXQYyornsI0Sv1ZYpxijHyPndLENO2GZFfSaR/yETnhw5gGH33/GIYW2Cg9RrA+ZxxDTsiZ0ucOpiCTpsLG1NV+G3a8fccef66Kx4Ll8AD08dlw33CervMiS/OyIQwrt1xCUPYlpztTJ3Dn23w/RJLDpkH+7Suxv8Iu6w/UyIHaS5+SSo2AqvaEw0UrpTq6LZhxHFFrJXfj+WQa9Fd9Zusph9/tLwgi9y9dwL50WXwsysxMRq47m44B/rReMLQXH3jXJ3hv+msJBHBTUb31EQpSWWtuyOWqepVnagXSiyHLDrZGaQrkumBE8Xy7IJkpdp98UzCta/6IDGj00OKDQtt2kDuIJU3WeW9XB5+zg49Zyon1l4ruGMyhbHXVVAH6p7LL6616DaeqpZdkrHFevcUCh/QYnJXa6rukA33+d640NeuP5bN9BhqFtDmo9ACw6Gq+suE5uMiKXGBhkEgJyMrj2KcyK4wmt4ryBxJIrwaJWOqS9U4uAEZefNAyVOarQEmBxcUR7e8WrfferBnHRCze/5qhPnEVo8VLgyi9WF9EFM3BbUjbMw1RXJh6QaMLDtkUFgy5fvGgQKD9uQU72rGBo6A2QFTGseZxgK+cxVleQRWhLJzqWHj7VjDeCojSp94tsUsFxDMMe0/v+Nn1fQYVK3PfFtF0FWYSh07Fk1iwtRmRKC2OTCtppqK7vKyhyrH93bxV0RDstAmEUJLQI3mGV9UBy6nKnQuQxZLIDTmHpE1AFHRIrhLZhPx4+WezTJq/fjdl64QMnoAo6KBYLrerwuQnUCJWPT+jkmt3RaY5n8bUOVEGHxVKdVrWj4dmeUdXoZyU7VFxXpW9BFXRcLBXaw/KntM0koqfkh7muSt+CKui4WCi0DdXT+1Ff/iw/XEpurdJv+rkGruvSl6AKOjAWCu2XY+lf6b38X+ur9pF1Fk3Yr3OFSnK+gXrfVJq5Uk5Ou/OWqdS5SHTeWs2XpHZ5i3FWQVWDzLzs+FbB5vPN1pbdMuVbgqu1oTO3/RMqb5wgxyqjq7TnCjVsgaDbyvT7AX6MNc+csrN2Vjxx+HBhFHGfzcoAGSzp7tiqNt4c2CReYfsxR64q2PxjVScV66wVVG2+HnT9wVnWFd4yof1Vs7j/HEwJDdx5hfoefqqnbtKPE1IEULrthSjzMx9eEK2e7d/8LyIX1Xcfv6GZ/X+w8x2RKvurdOvq7MAVbPdcttnmleOygodvviVq/t9R95ufqRaWqQdX1FX+sw0LBe+RwdQq5KGXey7YN4g0oCSO30OeqBroVeuSS3LyTNJAXi5XqRrk5BeFXCcMIGLkdnUuX/gTuQhSZnT/skLmikAQc82qGjt0BYek2MnKz1UFKx4VQWDsUbAKy1raO+oXdAuQitFj9Im4Z5qD6tpC6ph0WuYLN1b7N/muEEGebEDtzAnSjUHC68vCIC/xe9VAz/kAnwxN0w57F1SzP6ig3pCqWvo10vO6TCRDzw7r6/+g41TQbnBUwWYl2XDH7LOu8JYJrUI9s1mpnd6rZ9cHGQRSxyBo9YWLrwQq1n6ZLqtdI2j2Um1MnA6lm98SwLHnoho+Vglk1xbohJHPbua+0WIqF3IjL5VuKWV5gpm9Fc96OKygfeCognfBm/gMxFVWVdgy9UDU7X7oXk9ge4/ZT7MjCNVtjA8E0WPnQey1QxooutnpW1EB7UT/ckAUDPGogorhvjphJBMG7aRzIdNvfPO1PT03Of/h8Cw7zKPjroJ2gqMK9s1aCMuE1ltOH4VU1S6eoTxsyr2748UYvd/tdeKXCqSjjADiF/160MY1sg6QSqUticQPjXQLmfAjlE0D3TCSBfWXMDIXciHAyg8Te258JP/FWfZolTiroL3gqILelANaqdC6/6FlqUdI6YXRAdB5rx+UdQwj99662qNrCmJ/mEzkrCoMF5PvCELvJ95GorSUHZ//JyQRHUnN2+GRH85DFJGLdhiJ74w9VC6lj+i2qudLX7PPFHuuKmg3OKqgOIg0UFTeZ13hLWtpx6k3Du/vf68e2jqElEHjD61F/zMhW6KSbmxZQHw/1QCykgSQ7ZELQiBw+GY5SNeolSfRqD0JoBdGEU95mp2J5UhU8oqK7iHy/AebGgj68r/nWBW0G1xVcHpZg6qi9nHrCm9ZSxvmpt7fIfb4sdZqoLzj1rhpWWtEq778F46NXEA8C/+pX92E+KngDv/APDNgUf4H4PmcCPypx/T4BdIPr06YD+V36/kcIZHL619uVGKDXtRkrMJOnyaP79ri3+gIFSTxt8vyXa4qOEH+qdJrYYh1hdf32KimuJf1eA17n6ab/cP1hKJClBYUX83Rm5HZ87ZQaTw7CPQimC5mitD8rE2r0xET9vtCFeSsgiZYDvQrqCefFmrEQ2JK6PkWKVek3qMIHePe9zH6s4gF+t8EBhEmlIOK2E1/X2xZYVEFHaqC1nekLc0hZc+RJOqXOoxS3hUlPilWl4UdO/4zUQUdv4KWzqcVpId+daX7rO6r0HTezHtHFeR7BS0uqCBt3FeVkSHkCiNpndscHq0wQhXkewWt+HUNWSk5c/KOQuQ9Yg6v1nKiCvK9gla9EsJ4VVVUQWepINqsA8E7kNAieAcSWgTvYNNpKx3MxbcZmKamoQo6Lr1VkE1oJ3BdcCswafEoqqAD00sFkXqA4B1IaBG8AwktgncgoUXwDiS0CN6BhBbBO5Cdln+4fAWRnZaHuHoFkXqA4B1IaBG8AwktgncgoUXwDiS0CN6BhBbBO4wLrYzeGESm75ujUsqW4giRQtFwSa5zdW8mGm3PEgaOJXpF1kDd7ZKZ7ixQBXlbQewJKlX5ZF+d4MvDqcM6JXV8a4yPbqo9HloLjhVatt7Ki3EgWVtdW9yhtafanv50bqtvMmy1T6b+7CtfcvPdfwwNBMm6csnPx4f7mVR46s6lu1oKIwIB3PMeENLBtSa4CUAV5FMF9eTT+g0ajtzq8duhOpgFsC0+DZo3J/kaXPmMH1vqbs8SBo4ler2z6tD/G1JRSNxWPP4bK52moArypIKm6rSkBwj6jaJoULfiKgnp0ktxQ0W8gtR+IqqCiKLeGQEQ+JovkQS6nUlRaYcGQbdHCeJ4SaFJ3eNZQs+xBH0RcZTSiYhSSCkvVKTHCjotcTko3ciwpFPWeBhDFeRPBU1tafOiznrfHLhMBJKNAW5d5L7RDZ8OvCPIFJ25DJsTh6j9RJwmt4wcud+LevWsTZ0AqvezQkDjaCIvdjpoPEpIPxF4X593P5U6vtuzhJ5jCfVF0Jwn8L2WnEiVAu6Mmk97rOii0yZ8+eSRJeTVYu8rFrgPQhXkXwVNVg9OZfkq/qdolmoz8epoyCUCLqbfD2vOxMdfhnTVe2o/ETf+g4iYvy/X78lY7YzVjibIOqk9SsAnUenQcPR+MjVVXNqzhK5jCZX6IlUucZRmRxAPsuKVQGm2DCiPFSI67YjSbf8VosJFAKHW/E9RBflTQZNNXpN8QZRQBU3tRM9tCPmWmD60oVJAv2+6/UR0eJKlTX9v/L6N2g292tGE1pU3258mstHaSo/2LKHrWEJzEXUMGV5C5xSCtdIeK+iER/YvFP4KV9YSX92tctCJKsibCprS0lKlJ3ufYUq4Q+2LS6YqPBWtUcs7gKx6ogAwuqLilEn/e1Grn6l2NKF1ZQem7zthwT8vYaRjCeLHuBIKW6mL1Rd1AHn0aVPnhCkFr3+7UZxBafqKI1khQ9eq6ieSJ0IL/52ogvyqoHGhHVBLfkrAj/SSBlDvDQHQHAgq4gchK33bF9RTNrv9RFCOfqSEDhTo0QKCLlBfoHE00XOlCieyAYXWzteUZwldxxIB6ouoe8INLRsN5bEig/zWDt4gzsxWLiO+t0WAuaAK8rGCxtWDJ2oPK1SSbWOI30lZAzT//AgEBu1WqPZRv7lOuHSBqKJXm8pL4ydi2GWif5izX6YqbR8FoeVy6XYqG7WjCejxKBEYvlkGFatVZGr1zuaUZwkdxxKaiwLDtymg9NbU7mLRHiuotL4e+XJ5Be6dKwe4Hmn2/xRVkI8VND644DPs22+Pnhw1pz+UjSsvOvHQNIDx5w7+e4TvoFB3jz0/NM+snQB+Px4PfPzKwR/OPhcMHj89DMIx5V8flaQPgfsqD52fXxPvCdXTjhT9HP94/7KBwyFWfeX4hoLvGpf6UKlDf/clb3d/5YN+gsmSw9+VyhbEULfXXDT+yoEfGpcOBKiOINT8k+P8LnxxrHmBJ5k2bOyJ4uNuSx85PyCw+ee/0D9BM2zvqIK8qKCefPbqKESuEpMqRHZ8osbBQ7ejBx2PD/TJ6iWk4xKVgdZBxb49+37tZGwOIxiyNbhYxaDX7PdVF9o8Pxqogo5fQT357NV6IPbV9w7RfTOdu9InCymHEAKD8hABzTtoxz9GvU2wZGtwseEdoLl2KlgCqiDvKmiqySvGNNdPYWkKtqguwUs29U7YlWHVkDSqIH8qaOpzMNXzCbu2FZJuYhYWYqVDNVRB/lQQzadF8A4ktAjewSK0HgrzsnEkFB4mXIQq6MD0VkEWnTaxlOuCW0GiKdegCjowvVSQRWixJK7LbWNQBXkM0mkRvAMJLYJ3IKFF8A4ktAjegYQWwTuQ0CJ4BxJaBO9AQovgHUhoEbwDCS2CdyChRfAOWmgxrouBQBhBpSuhtND6w02uy4VAsHIU01nVQM/y8gwqCrR+008Ewhaojlan6bS09BJykOTgXBcNgWABeypJ51wttIBLkdQiHBMsRK/PpVEKMNMcriIQ3INMXgjegYQWwTuQ0CJ4BxJaBO9AQovgHUhoEbwDCS2CdyChRfAOJLQI3oGEFsE7kNAieMf/ByZXsFpEICbLAAAAAElFTkSuQmCC" /></p>

このようなクラス間の依存関係は下記のようにファイル間の依存関係に反映される。
このような相互依存は、差分ビルドの長時間化等の問題も引き起こす。

<!-- pu:deep/plant_uml/observer_file_ng.pu--><p><img src="data:image/png;base64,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" /></p>

次に、上記にObserverパターンを適用した実装例
(Subjectを抽象クラスにすることもあるが、下記例ではSubjectを具象クラスにしている)を示す。

```cpp
    //  example/design_pattern/observer_ok.h 3

    /// @brief SubjectOKからの変更通知をUpdate()で受け取る。
    ///        Observerパターンの使用例。
    class ObserverOK_0 : public Observer {
        // ...
    private:
        virtual void update(SubjectOK const& subject) override;
    };

    class ObserverOK_1 : public Observer {
        // ...
    private:
        virtual void update(SubjectOK const& subject) override;
    };

    class ObserverOK_2 : public Observer {
        // ...
    private:
        virtual void update(SubjectOK const& subject) override;
    };
```

```cpp
    //  example/design_pattern/observer_ok.cpp 5

    void ObserverOK_0::update(SubjectOK const& subject)
    {
        // ...
    }

    void ObserverOK_1::update(SubjectOK const& subject)
    {
        // ...
    }

    void ObserverOK_2::update(SubjectOK const& subject)
    {
        // ...
    }
```

```cpp
    //  example/design_pattern/subject_ok.h 8

    /// @brief 監視されるクラス。SetNumでの状態変更をObserverOK_Nに通知する。
    ///        Observerパターンの使用例。
    class SubjectOK final {
    public:
        SubjectOK() : observers_{}, num_{0} {}

        void SetNum(uint32_t num)
        {
            if (num_ == num) {
                return;
            }

            num_ = num;

            notify();  // subjectが変更されたことをobserverへ通知
        }

        void     Attach(Observer& observer);           // Observerの登録
        void     Detach(Observer& observer) noexcept;  // Observerの登録解除
        uint32_t GetNum() const noexcept { return num_; }

    private:
        void notify() const;

        std::list<Observer*> observers_;
        // ...
    };

    /// @brief SubjectOKを監視するクラスの基底クラス
    class Observer {
    public:
        Observer() = default;
        void Update(SubjectOK const& subject) { update(subject); }

        // ...
    private:
        virtual void update(SubjectOK const& subject) = 0;
        // ...
    };
```

```cpp
    //  example/design_pattern/subject_ok.cpp 3

    void SubjectOK::Attach(Observer& observer_to_attach) { observers_.push_back(&observer_to_attach); }

    void SubjectOK::Detach(Observer& observer_to_detach) noexcept
    {
        observers_.remove_if([&observer_to_detach](Observer* observer) { return &observer_to_detach == observer; });
    }

    void SubjectOK::notify() const
    {
        for (auto observer : observers_) {
            observer->Update(*this);
        }
    }
```

```cpp
    //  example/design_pattern/observer_ut.cpp 51

    struct ObserverOK_Test : Observer {  // テスト用クラス
        virtual void update(SubjectOK const& subject) final
        {
            ++call_count;
            num = subject.GetNum();
        }

        uint32_t                call_count{0};
        std::optional<uint32_t> num{};
    };

    auto ok0 = ObserverOK_Test{};
    auto ok1 = ObserverOK_1{};
    auto ok2 = ObserverOK_2{};

    auto subject = SubjectOK{};

    subject.Attach(ok0);
    subject.Attach(ok1);
    subject.Attach(ok2);

    ASSERT_EQ(0, ok0.call_count);  // まだ何もしていない
    ASSERT_FALSE(ok0.num);

    subject.SetNum(1);
    subject.SetNum(2);

    ASSERT_EQ(2, ok0.call_count);
    ASSERT_EQ(2, *ok0.num);

    subject.SetNum(2);  // 同じ値をセットしたため、Updateは呼ばれないはず
    ASSERT_EQ(2, ok0.call_count);
    ASSERT_EQ(2, *ok0.num);
```

上記実装例のクラス図を下記する。
Observerパターンを使用しない例と比べると、
クラスSubjectOKとクラスObserverOK_Nとの相互依存が消えたことがわかる。

<!-- pu:deep/plant_uml/observer_class_ok.pu--><p><img src="data:image/png;base64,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" /></p>

最後に、上記のファイルの依存関係を示す。
ファイル(パッケージ)の依存関係においてもSubjectOKはObserverOKに依存していないことがわかる
(MVCに置き換えると、ModelはViewに依存していない状態であるといえる)。

<!-- pu:deep/plant_uml/observer_file_ok.pu--><p><img src="data:image/png;base64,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" /></p>

[演習-Observer](exercise_q.md#SS_18_9_24)  

___

### 9.4.5 Visitor <a id="SS_9_4_5"></a>
このパターンは、クラス構造とそれに関連するアルゴリズムを分離するためのものである。

最初に
「クラス構造とそれに関連するアルゴリズムは分離できているが、
それ以前にオブジェクト指向の原則に反している」
例を示す。

```cpp
    //  example/design_pattern/visitor.cpp 42

    /// @brief
    ///  ファイルシステムの構成物(ファイル、ディレクトリ等)を表すクラスの基底クラス
    class FileEntity {
    public:
        explicit FileEntity(std::string pathname) : pathname_{std::move(pathname)} {}
        virtual ~FileEntity() {}
        std::string const& Pathname() const { return pathname_; }

        // ...

    private:
        std::string const pathname_;
    };

    class File final : public FileEntity {
        // ...
    };

    class Dir final : public FileEntity {
        // ...
    };

    class OtherEntity final : public FileEntity {
        // ...
    };

    class Printer {
    public:
        static void PrintPathname1(FileEntity const& file_entity)
        {
            if (typeid(File) == typeid(file_entity)) {
                std::cout << file_entity.Pathname();
            }
            else if (typeid(Dir) == typeid(file_entity)) {
                std::cout << file_entity.Pathname() + "/";
            }
            else if (typeid(OtherEntity) == typeid(file_entity)) {
                std::cout << file_entity.Pathname() + "(o1)";
            }
            else {
                assert(false);
            }
        }

        static void PrintPathname2(FileEntity const& file_entity)
        {
            if (typeid(File) == typeid(file_entity)) {
                std::cout << file_entity.Pathname();
            }
            else if (typeid(Dir) == typeid(file_entity)) {
                std::cout << find_files(file_entity.Pathname());
            }
            else if (typeid(OtherEntity) == typeid(file_entity)) {
                std::cout << file_entity.Pathname() + "(o2)";
            }
            else {
                assert(false);
            }
        }
    };
```

下記クラス図からもわかる通り、ポリモーフィズムに反したこのような構造は複雑な依存関係を作り出す。
このアンチパターンにより同型の条件文が2度出てきてしまうため、
Printerのアルゴリズム関数が増えれば、この繰り返しはそれに比例して増える。
またFileEntityの派生が増えれば、それら条件文はすべて影響を受ける。
このようなソースコードは、このようにして等比級数的に複雑化する。

<!-- pu:deep/plant_uml/visitor_ng1.pu--><p><img src="data:image/png;base64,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" /></p>

これをポリモーフィズムの導入で解決した例を示す。

```cpp
    //  example/design_pattern/visitor.cpp 142

    class FileEntity {
    public:
        explicit FileEntity(std::string pathname) : pathname_{std::move(pathname)} {}
        // ...
        virtual void PrintPathname1() const = 0;
        virtual void PrintPathname2() const = 0;

    private:
        std::string const pathname_;
    };

    class File final : public FileEntity {
    public:
        // ...
        virtual void PrintPathname1() const override { std::cout << Pathname(); }
        virtual void PrintPathname2() const override { std::cout << Pathname(); }
    };

    class Dir final : public FileEntity {
    public:
        // ...
        virtual void PrintPathname1() const override { std::cout << Pathname() + "/"; }
        virtual void PrintPathname2() const override { std::cout << find_files(Pathname()); }
    };

    class OtherEntity final : public FileEntity {
    public:
        // ...
        virtual void PrintPathname1() const override { std::cout << Pathname() + "(o1)"; }
        virtual void PrintPathname2() const override { std::cout << Pathname() + "(o2)"; }
    };

    class Printer {
    public:
        static void PrintPathname1(FileEntity const& file_entity) { file_entity.PrintPathname1(); }
        static void PrintPathname2(FileEntity const& file_entity) { file_entity.PrintPathname2(); }
    };
```

上記例では、PrinterのアルゴリズムをFileEntityの各派生クラスのメンバ関数で実装することで、
Printerの各関数は単純化された。

<!-- pu:deep/plant_uml/visitor_ng2.pu--><p><img src="data:image/png;base64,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" /></p>

これはポリモーフィズムによるリファクタリングの良い例と言えるが、
SRP(「[単一責任の原則(SRP)](class_design.md#SS_8_1_1)」)に反するため、
Printerの関数が増えるたびにPrintPathname1、
PrintPathname2のようなFileEntityのインターフェースが増えてしまう。

このようなインターフェースの肥大化に対処するパターンがVisitorである。

上記例にVisitorを適用してリファクタリングした例を示す。

```cpp
    //  example/design_pattern/visitor.h 9

    class FileEntityVisitor {
    public:
        virtual void Visit(File const&)        = 0;
        virtual void Visit(Dir const&)         = 0;
        virtual void Visit(OtherEntity const&) = 0;
        // ...
    };

    class FileEntity {
    public:
        explicit FileEntity(std::string pathname) : pathname_{std::move(pathname)} {}
        // ...
        std::string const& Pathname() const { return pathname_; }

        virtual void Accept(FileEntityVisitor&) const = 0;  // Acceptの仕様は安定しているのでNVIは使わない。
    private:
        std::string const pathname_;
    };

    class File final : public FileEntity {
    public:
        using FileEntity::FileEntity;
        virtual void Accept(FileEntityVisitor& visitor) const override { visitor.Visit(*this); }
    };

    class Dir final : public FileEntity {
    public:
        using FileEntity::FileEntity;
        virtual void Accept(FileEntityVisitor& visitor) const override { visitor.Visit(*this); }
    };

    class OtherEntity final : public FileEntity {
    public:
        using FileEntity::FileEntity;
        virtual void Accept(FileEntityVisitor& visitor) const override { visitor.Visit(*this); }
    };

    class PathnamePrinter1 final : public FileEntityVisitor {
    public:
        virtual void Visit(File const&) override;
        virtual void Visit(Dir const&) override;
        virtual void Visit(OtherEntity const&) override;
    };

    class PathnamePrinter2 final : public FileEntityVisitor {
    public:
        virtual void Visit(File const&) override;
        virtual void Visit(Dir const&) override;
        virtual void Visit(OtherEntity const&) override;
    };
```

```cpp
    //  example/design_pattern/visitor.cpp 218

    void PathnamePrinter1::Visit(File const& file) { std::cout << file.Pathname(); }
    void PathnamePrinter1::Visit(Dir const& dir) { std::cout << dir.Pathname() + "/"; }
    void PathnamePrinter1::Visit(OtherEntity const& other) { std::cout << other.Pathname() + "(o1)"; }

    void PathnamePrinter2::Visit(File const& file) { std::cout << file.Pathname(); }
    void PathnamePrinter2::Visit(Dir const& dir) { std::cout << find_files(dir.Pathname()); }
    void PathnamePrinter2::Visit(OtherEntity const& other) { std::cout << other.Pathname() + "(o2)"; }

    class Printer {
    public:
        static void PrintPathname1(FileEntity const& file_entity)
        {
            auto visitor = PathnamePrinter1{};

            file_entity.Accept(visitor);
        }

        static void PrintPathname2(FileEntity const& file_entity)
        {
            auto visitor = PathnamePrinter2{};

            file_entity.Accept(visitor);
        }
    };
```

上記クラスの関係は下記のようになる。

<!-- pu:deep/plant_uml/visitor_ok.pu--><p><img src="data:image/png;base64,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" /></p>

このリファクタリングには、

* FileEntityのインターフェースを小さくできる
* FileEntityVisitorから派生できるアルゴリズムについては、
  FileEntityのインターフェースに影響を与えずに追加できる
  (「[オープン・クローズドの原則(OCP)](class_design.md#SS_8_1_2)」参照)

という利点がある。
一方で、この程度の複雑さの(単純な)例では、Visitorの適用によって以前よりも構造が複雑になり、
改悪してしまった可能性があるため、デザインパターンを使用する場合には注意が必要である。

なお、上記の抜粋である下記コード

```cpp
    //  example/design_pattern/visitor.h 38

    virtual void Accept(FileEntityVisitor& visitor) const override { visitor.Visit(*this); }
```

はコードクローンだが、thisの型が違うため、
各Acceptが呼び出すFileEntityVisitor::Visit()も異り、単純に統一することはできない。
これを改めるためには、「[CRTP(curiously recurring template pattern)](design_pattern.md#SS_9_1_5)」が必要になる。

このパターンを用いて、前記したFileEntityの3つの派生クラスが持つコードクローンを解消した例を以下に示す。

```cpp
    //  example/design_pattern/visitor_crtp.h 31

    class FileEntity {  // VisitorのFileEntityと同じ
    public:
        explicit FileEntity(std::string&& pathname) : pathname_{std::move(pathname)} {}
        virtual ~FileEntity() {}
        std::string const& Pathname() const { return pathname_; }

        virtual void Accept(FileEntityVisitor&) const = 0;  // Acceptの仕様は安定しているのでNVIは使わない。
    private:
        std::string const pathname_;
    };

    template <typename T>
    class AcceptableFileEntity : public FileEntity {  // CRTP
    public:
        virtual void Accept(FileEntityVisitor& visitor) const override { visitor.Visit(*static_cast<T const*>(this)); }

    private:
        // T : public AcceptableFileEntity<T> { ... };
        // 以外の使い方をコンパイルエラーにする
        AcceptableFileEntity(std::string&& pathname) : FileEntity{std::move(pathname)} {}
        friend T;
    };

    class File final : public AcceptableFileEntity<File> {  // CRTPでクローンを解消
    public:
        explicit File(std::string pathname) : AcceptableFileEntity{std::move(pathname)} {}
    };

    class Dir final : public AcceptableFileEntity<Dir> {  // CRTPでクローンを解消
    public:
        explicit Dir(std::string pathname) : AcceptableFileEntity{std::move(pathname)} {}
    };

    class OtherEntity final : public AcceptableFileEntity<OtherEntity> {  // CRTPでクローンを解消
    public:
        explicit OtherEntity(std::string pathname) : AcceptableFileEntity{std::move(pathname)} {}
    };
```

---

次に示すソースコードはVisitorとは関係がないが、
FileEntityVisitorから派生するクラスを下記クラス図が示すように改善することで、
単体テストが容易になる例である(「[DI(dependency injection)](design_pattern.md#SS_9_5_1)」参照)。

<!-- pu:deep/plant_uml/visitor_ut.pu--><p><img src="data:image/png;base64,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" /></p>

```cpp
    //  example/design_pattern/visitor.h 71

    class TestablePrinter : public FileEntityVisitor {
    public:
        explicit TestablePrinter(std::ostream& os) : ostream_{os} {}

    protected:
        std::ostream& ostream_;
    };

    class TestablePathnamePrinter1 final : public TestablePrinter {
    public:
        explicit TestablePathnamePrinter1(std::ostream& os) : TestablePrinter{os} {}
        virtual void Visit(File const& file) override;
        virtual void Visit(Dir const& dir) override;
        virtual void Visit(OtherEntity const& other) override;
    };

    class TestablePathnamePrinter2 final : public TestablePrinter {
    public:
        explicit TestablePathnamePrinter2(std::ostream& os) : TestablePrinter{os} {}
        virtual void Visit(File const& file) override;
        virtual void Visit(Dir const& dir) override;
        virtual void Visit(OtherEntity const& other) override;
    };
```

```cpp
    //  example/design_pattern/visitor.cpp 245

    void TestablePathnamePrinter1::Visit(File const& file) { ostream_ << file.Pathname(); }
    void TestablePathnamePrinter1::Visit(Dir const& dir) { ostream_ << dir.Pathname() + "/"; }
    void TestablePathnamePrinter1::Visit(OtherEntity const& other) { ostream_ << other.Pathname() + "(o1)"; }

    void TestablePathnamePrinter2::Visit(File const& file) { ostream_ << file.Pathname(); }

    void TestablePathnamePrinter2::Visit(Dir const& dir) { ostream_ << find_files(dir.Pathname()); }

    void TestablePathnamePrinter2::Visit(OtherEntity const& other) { ostream_ << other.Pathname() + "(o2)"; }
```

```cpp
    //  example/design_pattern/visitor_ut.cpp 28

    TEST(Visitor, testable_visitor)
    {
        auto oss = std::ostringstream{};

        // 出力をキャプチャするため、std::coutに代えてossを使う
        auto visitor1 = TestablePathnamePrinter1{oss};
        auto visitor2 = TestablePathnamePrinter2{oss};

        auto file = File{"visitor.cpp"};
        {
            file.Accept(visitor1);
            ASSERT_EQ("visitor.cpp", oss.str());
            oss = {};
        }
        {
            file.Accept(visitor2);
            ASSERT_EQ("visitor.cpp", oss.str());
            oss = {};
        }

        auto dir = Dir{"find_files_ut_dir/dir0"};
        {
            dir.Accept(visitor1);
            ASSERT_EQ("find_files_ut_dir/dir0/", oss.str());
            oss = {};
        }
        {
            dir.Accept(visitor2);
            ASSERT_EQ("find_files_ut_dir/dir0/file2,find_files_ut_dir/dir0/gile3", oss.str());
            oss = {};
        }
    }
```

[演習-Visitor](exercise_q.md#SS_18_9_22)  

___

### 9.4.6 Proxy <a id="SS_9_4_6"></a>
Proxyとは代理人という意味で、
本物のクラスに代わり代理クラス(Proxy)が処理を受け取る
(実際は、処理自体は本物クラスに委譲されることもある)パターンである。

以下の順番で例を示すことで、Proxyパターンの説明を行う。

1. 内部構造を外部公開しているサーバ クラス
2. そのサーバをラッピングして、使いやすくしたサーバ クラス(Facadeパターン)
3. サーバをラップしたクラスのProxyクラス

まずは、内部構造を外部公開しているの醜悪なサーバの実装例である。

```cpp
    //  example/design_pattern/bare_server.h 5

    enum class Cmd {
        SayHello,
        SayGoodbye,
        Shutdown,
    };

    struct Packet {
        Cmd cmd;
    };

    class BareServer final {
    public:
        BareServer() noexcept;
        ~BareServer();
        int GetPipeW() const noexcept  // クライアントのwrite用
        {
            return to_server_[1];
        }

        int GetPipeR() const noexcept  // クライアントのread用
        {
            return to_client_[0];
        }

        void Start();
        void Wait() noexcept;

    private:
        int         to_server_[2];  // サーバへの通信用
        int         to_client_[2];  // クライアントへの通信用
        std::thread thread_;
    };
```

```cpp
    //  example/design_pattern/bare_server.cpp 9

    namespace {
    bool cmd_dispatch(int wfd, Cmd cmd) noexcept
    {
        static char const hello[]   = "Hello";
        static char const goodbye[] = "Goodbye";

        switch (cmd) {
        case Cmd::SayHello:
            write(wfd, hello, sizeof(hello));
            break;
        case Cmd::SayGoodbye:
            write(wfd, goodbye, sizeof(goodbye));
            break;
        case Cmd::Shutdown:
        default:
            std::cout << "Shutdown" << std::endl;
            return false;
        }

        return true;
    }

    void thread_entry(int rfd, int wfd) noexcept
    {
        for (;;) {
            auto packet = Packet{};

            if (read(rfd, &packet, sizeof(packet)) < 0) {
                continue;
            }

            if (!cmd_dispatch(wfd, packet.cmd)) {
                break;
            }
        }
    }
    }  // namespace

    BareServer::BareServer() noexcept : to_server_{-1, -1}, to_client_{-1, -1}, thread_{}
    {
        auto ret = pipe(to_server_);
        assert(ret >= 0);

        ret = pipe(to_client_);
        assert(ret >= 0);
    }

    BareServer::~BareServer()
    {
        close(to_server_[0]);
        close(to_server_[1]);
        close(to_client_[0]);
        close(to_client_[1]);
    }

    void BareServer::Start()
    {
        thread_ = std::thread{thread_entry, to_server_[0], to_client_[1]};
        std::cout << "thread started !!!" << std::endl;
    }

    void BareServer::Wait() noexcept { thread_.join(); }
```

下記は、上記BareServerを使用するクライアントの実装例である。通信がpipe()によって行われ、
その中身がPacket{}であること等、不要な依存関係をbare_client()に強いていることがわかる。
このような構造は、機能追加、保守作業を非効率、困難にするアンチパターンである。

```cpp
    //  example/design_pattern/proxy_ut.cpp 17

    /// @brief 非同期サービスを隠蔽していないBareServerを使用したときのクライアントの例
    std::vector<std::string> bare_client(BareServer& bs)
    {
        auto const wfd = bs.GetPipeW();
        auto const rfd = bs.GetPipeR();
        auto       ret = std::vector<std::string>{};

        bs.Start();

        auto packet = Packet{};
        char buffer[30];

        packet.cmd = Cmd::SayHello;
        write(wfd, &packet, sizeof(packet));

        auto read_ret = read(rfd, buffer, sizeof(buffer));
        assert(read_ret > 0);

        ret.emplace_back(buffer);

        packet.cmd = Cmd::SayGoodbye;
        write(wfd, &packet, sizeof(packet));

        read_ret = read(rfd, buffer, sizeof(buffer));
        assert(read_ret > 0);

        ret.emplace_back(buffer);

        packet.cmd = Cmd::Shutdown;
        write(wfd, &packet, sizeof(packet));

        bs.Wait();

        return ret;
    }
```

次に、このむき出しの構造をラッピングする例を示す(このようなラッピングをFacadeパターンと呼ぶ)。

```cpp
    //  example/design_pattern/bare_server_wrapper.h 6

    enum class Cmd;  // C++11からenumは前方宣言できる。
    class BareServer;

    class BareServerWrapper final {
    public:
        BareServerWrapper();

        void        Start();
        std::string SayHello();
        std::string SayGoodbye();
        void        Shutdown() noexcept;

    private:
        void                        send_message(enum Cmd cmd) noexcept;
        std::unique_ptr<BareServer> bare_server_;
    };
```

```cpp
    //  example/design_pattern/bare_server_wrapper.cpp 8

    BareServerWrapper::BareServerWrapper() : bare_server_{std::make_unique<BareServer>()} {}

    void BareServerWrapper::Start() { bare_server_->Start(); }

    void BareServerWrapper::send_message(enum Cmd cmd) noexcept
    {
        auto packet = Packet{cmd};

        write(bare_server_->GetPipeW(), &packet, sizeof(packet));
    }

    std::string BareServerWrapper::SayHello()
    {
        char buffer[30];

        send_message(Cmd::SayHello);
        read(bare_server_->GetPipeR(), buffer, sizeof(buffer));

        return buffer;
    }

    std::string BareServerWrapper::SayGoodbye()
    {
        char buffer[30];

        send_message(Cmd::SayGoodbye);
        read(bare_server_->GetPipeR(), buffer, sizeof(buffer));

        return buffer;
    }

    void BareServerWrapper::Shutdown() noexcept
    {
        send_message(Cmd::Shutdown);

        bare_server_->Wait();
    }
```

下記は、上記BareServerWrapperのクライアントの実装例である。
BareServerWrapperがむき出しの通信をラップしたことで、bare_wrapper_client()は、
bare_client()に比べてシンプルになったことがわかる。

```cpp
    //  example/design_pattern/proxy_ut.cpp 56

    /// @brief BareServerを使いやすくラップしたBareServerWrapperを使用したときのクライアントの例
    std::vector<std::string> bare_wrapper_client(BareServerWrapper& bsw)
    {
        auto ret = std::vector<std::string>{};

        bsw.Start();

        ret.emplace_back(bsw.SayHello());

        ret.emplace_back(bsw.SayGoodbye());

        bsw.Shutdown();

        return ret;
    }
```

次の例は、BareServerとBareServerWrapperを統合し、
さらに全体をシンプルにリファクタリングしたWrappedServerである。
Packet{}やpipe等の通信の詳細がwrapped_server.cppの無名名前空間に閉じ込められ、
クラスの隠蔽性が強化されたことで、より機能追加、保守が容易になった。

```cpp
    //  example/design_pattern/wrapped_server.h 5

    class WrappedServer {
    public:
        WrappedServer() noexcept;
        virtual ~WrappedServer();

        void        Start();
        std::string SayHello() { return say_hello(); }
        std::string SayGoodbye() { return say_goodbye(); }
        void        Shutdown() noexcept;

    protected:
        virtual std::string say_hello();    // 後で拡張するためにvirtual
        virtual std::string say_goodbye();  // 同上

    private:
        int         to_server_[2];
        int         to_client_[2];
        std::thread thread_;
    };
```

```cpp
    //  example/design_pattern/wrapped_server.cpp 8

    namespace {
    enum class Cmd {
        // ...
    };

    struct Packet {
        Cmd cmd;
    };
    }  // namespace

    // 以下、bare_server_wrapper.cppのコードとほぼ同じであるため省略。

    // ...
```

WrappedServerの使用例を下記する。当然ながらbare_wrapper_client()とほぼ同様になる。

```cpp
    //  example/design_pattern/proxy_ut.cpp 75

    /// @brief 非同期サービスを隠蔽しているWrappedServerを使用したときのクライアントの例
    std::vector<std::string> wrapped_client(WrappedServer& ws)
    {
        auto ret = std::vector<std::string>{};

        ws.Start();

        ret.emplace_back(ws.SayHello());

        ret.emplace_back(ws.SayGoodbye());

        ws.Shutdown();

        return ret;
    }
```

WrappedServerが提供する機能はスレッド間通信を含むため処理コストが高い。
その対策として、サーバから送られてきた文字列をキャッシュするクラス(Proxyパターン)の導入により、
そのコストを削減する例を下記する。

```cpp
    //  example/design_pattern/wrapped_server_proxy.h 7

    class WrappedServerProxy final : public WrappedServer {
    public:
        WrappedServerProxy() = default;

    private:
        std::string         hello_cashe_{};
        virtual std::string say_hello() override;
        virtual std::string say_goodbye() override;
    };
```

```cpp
    //  example/design_pattern/wrapped_server_proxy.cpp 7

    std::string WrappedServerProxy::say_hello()
    {
        if (hello_cashe_.size() == 0) {
            hello_cashe_ = WrappedServer::say_hello();  // キャッシュとし保存
        }

        return hello_cashe_;
    }

    std::string WrappedServerProxy::say_goodbye()
    {
        hello_cashe_ = std::string{};  // helloキャッシュをクリア

        return WrappedServer::say_goodbye();
    }
```

下記図のようにWrappedServerProxyはWrappedServerからのパブリック継承であるため、
WrappedServerのクライアントは、そのままWrappedServerProxyのクライアントとして利用できる。

<!-- pu:deep/plant_uml/proxy.pu--><p><img src="data:image/png;base64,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" /></p>

なお、正確には下記のようなクラス構造をProxyパターンと呼ぶことが多いが、
ここでは単純さを優先した。

<!-- pu:deep/plant_uml/proxy_general.pu--><p><img src="data:image/png;base64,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" /></p>

[演習-Proxy](exercise_q.md#SS_18_9_20)  

___

### 9.4.7 Active Object <a id="SS_9_4_7"></a>

Active Objectは、メソッドの呼び出しと実行を別のスレッドに分離するデザインパターンである。

通常のメソッド呼び出しでは、呼び出したスレッドがそのままメソッドを実行し、完了するまで戻らない。
Active Objectでは、呼び出しは要求としてキューに積まれ、直ちに戻る。
キューに積まれた要求は、オブジェクトが内包するワーカスレッドが1つずつ取り出して実行する。
実行結果は、呼び出し時に返されたfutureを通して受け取る。

<!-- pu:deep/plant_uml/active_object_seq.pu--><p><img src="data:image/png;base64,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" /></p>

<!-- pu:deep/plant_uml/active_object_class.pu--><p><img src="data:image/png;base64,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" /></p>

この構造により、以下の性質が得られる。

呼び出し側のスレッドは、処理の完了を待たずに次の処理を進められる。
実際の処理を行うServantはワーカスレッドからのみ呼び出されるため、Servant自身はロックを持つ必要がない。
複数のスレッドからの要求はキューによって直列化され、受け付け順に実行される。

これらを実現するコードを以下に示す。

```cpp
    //  example/design_pattern/active_object_ut.cpp 11

    class Servant {  // 実際の処理。ワーカスレッドからのみ呼ばれるため、ロックは不要
    public:
        int Add(int a, int b) { return a + b; }
    };

    class ActiveObject {
    public:
        // 全メンバの初期化後にworker_が構築され、その時点でワーカスレッドがdispatch()を開始する
        ActiveObject() : worker_{&ActiveObject::dispatch, this} {}
        ~ActiveObject();

        ActiveObject(ActiveObject const&)            = delete;  // worker_がthisを保持するため、
        ActiveObject& operator=(ActiveObject const&) = delete;  // コピーもムーブも禁止する

        // Proxyに相当する。Servant::Addの呼び出しを要求としてキューに積み、結果を待たずに戻る。
        // 引数は値でキャプチャする。要求の実行時には、呼び出し側の変数はすでに存在しない可能性があるためである。
        // thisのキャプチャが安全なのは、デストラクタがワーカスレッドの終了を待つためである。
        std::future<int> Add(int a, int b)
        {
            return enqueue([this, a, b] { return servant_.Add(a, b); });
        }

    private:
        template <typename F>
        auto enqueue(F func) -> std::future<decltype(func())>;
        void dispatch();  // Schedulerに相当する。ワーカスレッドのメイン関数

        Servant servant_{};  // ワーカスレッドからのみアクセスされる

        // 以下はクライアントスレッドとワーカスレッドで共有される。requests_とstop_はmtx_で保護する
        std::list<std::packaged_task<void()>> requests_{};   // Activation Listに相当する。未実行の要求
        bool                                  stop_{false};  // デストラクタからの終了要求
        std::mutex                            mtx_{};
        std::condition_variable cv_{};  // 要求の追加と終了要求をワーカスレッドに通知する

        // ワーカスレッドは構築と同時に他のメンバへアクセスし始める。
        // メンバは宣言順に初期化されるため、worker_は必ず最後に宣言する。
        std::thread worker_;
    };

    // func()をワーカスレッドで実行する要求を生成してキューに積み、結果を受け取るfutureを返す。
    //
    // std::packaged_task<R()>は、func()の戻り値、またはfunc()が送出した例外をfutureに格納する。
    // 戻り値型Rはメンバ関数ごとに異なるため、そのままでは1つのキューに積めない。
    // そこで、R()のtaskを呼び出すだけのラムダ式を作り、packaged_task<void()>に包んでキューに積む。
    // 外側のpackaged_task<void()>は、ムーブ専用のラムダ式を保持する入れ物として使うだけであり、
    // そのfuture(future<void>)は使用しない。
    // なお、std::function<void()>はコピー構築可能な関数オブジェクトしか保持できないため、
    // ムーブ専用のtaskをキャプチャしたラムダ式を保持できない。
    template <typename F>
    auto ActiveObject::enqueue(F func) -> std::future<decltype(func())>
    {
        using R = decltype(func());

        auto task   = std::packaged_task<R()>{std::move(func)};
        auto future = task.get_future();  // taskをムーブする前に取得する
        {
            std::lock_guard<std::mutex> lock{mtx_};
            requests_.emplace_back([task = std::move(task)]() mutable { task(); });
        }
        cv_.notify_one();  // ロック解放後に通知し、起床したワーカスレッドがすぐにロックを取れるようにする

        return future;
    }

    inline void ActiveObject::dispatch()
    {
        for (;;) {
            std::packaged_task<void()> request;
            {
                std::unique_lock<std::mutex> lock{mtx_};

                // 要求が来るか終了要求が出るまでウエイトする。
                cv_.wait(lock, [this] { return !requests_.empty() || stop_; });
                if (requests_.empty()) {  // 終了要求済みかつキューが空。残りの要求は実行済み
                    return;
                }
                request = std::move(requests_.front());
                requests_.pop_front();
            }
            request();  // 内側のtask()が実行され、結果がfutureに届く。ロックの外で実行する。実行中もクライアントスレッドは要求を追加できる
        }
    }

    inline ActiveObject::~ActiveObject()
    {
        {
            std::lock_guard<std::mutex> lock{mtx_};
            stop_ = true;  // dispatchのwaitのブロックから起こす
        }
        cv_.notify_one();
        worker_.join();  // 受け付け済みの要求をすべて実行し終えるまで待つ。この後にservant_等が破棄される
    }
```
```cpp
    //  example/design_pattern/active_object_ut.cpp 110

    ActiveObject ao{};

    std::future<int> future = ao.Add(1, 2);  // 直ちに戻る
    // この間、呼び出し側は他の処理を行える

    ASSERT_EQ(future.get(), 3);  // 結果が出るまでブロックする
```

___

## 9.5 アーキテクチャパターン(システムレベルの構造) <a id="SS_9_5"></a>
### 9.5.1 DI(dependency injection) <a id="SS_9_5_1"></a>
メンバ関数内でクラスDependedのオブジェクトを直接、生成する
(もしくは[Singleton](design_pattern.md#SS_9_3_1)オブジェクトや静的オブジェクト(std::coutやstd::cin等)に直接アクセスする)
クラスNotDIがあるとする。
この場合、クラスNotDIはクラスDependedのインスタンスに依存してしまう。
このような依存関係はクラスNotDIの可用性とテスト容易性を下げる。
これは、「仮にクラスDependedがデータベースをラップするクラスだった場合、
クラスNotDIの単体テストにデータベースが必要になる」ことからも容易に理解できる。

```cpp
    //  example/design_pattern/di_ut.cpp 8

    /// @brief NotDIや、DIから依存されるクラス
    class Depended {
        // ...
    };

    /// @brief NotDIを使わない例。そのため、NotDIは、Dependedのインスタンスに依存している。
    class NotDI {
    public:
        NotDI() : not_di_depended_{std::make_unique<Depended>()} {}

        void DoSomething() { not_di_depended_->DoSomething(); }

    private:
        std::unique_ptr<Depended> not_di_depended_;
    };
```

下記は上記NotDIにDIパターンを適用した例である。
この場合、クラスDIは、クラスDependedの型にのみ依存する。

```cpp
    //  example/design_pattern/di_ut.cpp 37

    /// @brief DIを使う例。そのため、DIは、Dependedの型に依存している。
    class DI {
    public:
        explicit DI(std::unique_ptr<Depended>&& di_depended) noexcept : di_depended_{std::move(di_depended)} {}

        void DoSomething() { di_depended_->DoSomething(); }

    private:
        std::unique_ptr<Depended> di_depended_;
    };
```

下記は、クラスNotDIとクラスDIがそれぞれのDoSomething()を呼び出すまでのシーケンス図である。

<!-- pu:deep/plant_uml/di.pu--><p><img src="data:image/png;base64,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" /></p>

このパターンの効果により、
DIオブジェクトにはDependedかその派生クラスのオブジェクトを渡すことができるようになった。
これによりクラスDIは拡張性に対して柔軟になっただけでなく、テスト容易性も向上した。

次に示すのは、このパターンを使用して問題のある単体テストを修正した例である。

まずは、問題があるクラスとその単体テストを下記する。

```cpp
    // in device_io.h

    class DeviceIO {
    public:
        uint8_t read()
        {
            // ハードウェアに依存した何らかの処理
        }

        void write(uint8_t a)
        {
            // ハードウェアに依存した何らかの処理
        }

    private:
        // 何らかの宣言
    };

    #ifdef UNIT_TEST       // 単体テストビルドでは定義されるマクロ
    class DeviceIO_Mock {  // 単体テスト用のモック
    public:
        uint8_t read()
        {
            // ハードウェアに依存しない何らかの処理
        }

        void write(uint8_t a)
        {
            // ハードウェアに依存しない何らかの処理
        }

    private:
        // 何らかの宣言
    };
    #endif
```
```cpp
    // in widget.h
    
    #include "device_io.h"

    class Widget {
    public:
        void DoSomething()
        {
            // io_を使った何らかの処理
        }

        uint8_t GetResp()
        {
            // io_を使った何らかの処理
        }

    private:
    #ifdef UNIT_TEST
        DeviceIO_Mock io_;
    #else
        DeviceIO io_;
    #endif
    };
```
```cpp
    // in widget_ut.cpp

    // UNIT_TESTマクロが定義されたWidgetの単体テスト
    Widget w;

    w.DoSomething();
    ASSERT_EQ(0, w.GetResp());
```

当然であるが、この単体テストは、UNIT_TESTマクロを定義している場合のWidgetの評価であり、
UNIT_TESTを定義しない実際のコードの評価にはならない。

こういった問題を以下の2種類のDIを用いる。

- [動的DI](design_pattern.md#SS_9_5_1_1)
- [静的DI](design_pattern.md#SS_9_5_1_2)

#### 9.5.1.1 動的DI <a id="SS_9_5_1_1"></a>

プリプロセッサ命令を使用する代わりに、
仮想関数(もしくは、[インターフェースクラス](core_lang_spec.md#SS_15_4_11))を使用した動的DIのコード例を以下に示す。

```cpp
    // in device_io.h

    class DeviceIO {
    public:
        virtual uint8_t read()  // モックでオーバーライドするためvirtual
        {
            // ハードウェアに依存した何らかの処理
        }

        virtual void write(uint8_t a)  // モックでオーバーライドするためvirtual
        {
            // ハードウェアに依存した何らかの処理
        }
        virtual ~DeviceIO() = default;

    private:
        // 何らかの宣言
    };
```
```cpp
    // in widget.h

    class Widget {
    public:
        Widget(std::unique_ptr<DeviceIO> io = std::make_unique<DeviceIO>()) : io_{std::move(io)} {}

        void DoSomething()
        {
            // io_を使った何らかの処理
        }

        uint8_t GetResp()
        {
            // io_を使った何らかの処理
        }

    private:
        std::unique_ptr<DeviceIO> io_;
    };
```
```cpp
    // in widget_ut.cpp

    class DeviceIO_Mock : public DeviceIO {  // 単体テスト用のモック
    public:
        uint8_t read() override
        {
            // ハードウェアに依存しない何らかの処理
        }

        void write(uint8_t a) override
        {
            // ハードウェアに依存しない何らかの処理
        }

        void setError(uint32_t error)
        {
            // read/writeでエラーを発生させるための処理
        }

    private:
        // 何らかの宣言
    };
```
```cpp
    // 上記DeviceIO_Mockと同様に、in widget_ut.cpp

    auto mock_ptr = std::make_unique<DeviceIO_Mock>();

    mock_ptr->setError(-5);
    Widget w{std::move(mock_ptr)};  // モックのインジェクション

    // Widgetの単体テスト
    w.DoSomething();
    ASSERT_EQ(1, w.GetResp());
```

__[Modern CMake project layout](glossary.md#SS_17_4)を採用しているプロジェクトにDIを適用した例__
を以下に示す。

まずは、DIを未使用な状態を示す。
<!-- pu:deep/plant_uml/di_init_arch.pu--><p><img src="data:image/png;base64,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" /></p>

上図のWidget_utのノートにも書いている通り、
DeviceIOのメンバ関数がエラー時のWidgetの処理のテストを行うことが困難である。

DIの適用によって、この問題を回避したクラス図は以下のようになる。
<!-- pu:deep/plant_uml/di_enhanced_class.pu--><p><img src="data:image/png;base64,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" /></p>

上記のDeviceIO_MockはWidgetのエラー処理テスト専用になることが多いため、
Widgetは、Mod_X_utのローカルヘッダで宣言・定義されることになる。

#### 9.5.1.2 静的DI <a id="SS_9_5_1_2"></a>
[動的DI](design_pattern.md#SS_9_5_1_1)の例では、単体テストのためだけに仮想関数を導入しているため、少しだけ可読性と実行速度が劣化する。
それを避けるためには、下記のようにクラステンプレートを使用し、静的ポリモーフィズムを用いればよい。

```cpp
    // in device_io.h

    class DeviceIO {
    public:
        uint8_t read()  // Widgetがテンプレートであるため非virtualで良い
        {
            // ハードウェアに依存した何らかの処理
        }

        void write(uint8_t a)  // Widgetがテンプレートであるため非virtualで良い
        {
            // ハードウェアに依存した何らかの処理
        }
        virtual ~DeviceIO() = default;

    private:
        // 何らかの宣言
    };
```
```cpp
    // in widget.h

    template <class T = DeviceIO>
    class Widget {
    public:
        Widget(std::unique_ptr<T> io = std::make_unique<T>()) : io_{std::move(io)} {}
        void DoSomething()
        {
            // io_を使った何らかの処理
        }

        uint8_t GetResp()
        {
            // io_を使った何らかの処理
        }

    private:
        std::unique_ptr<T> io_;
    };
```
```cpp
    // in widget_ut.cpp

    class DeviceIO_Mock {  // 単体テスト用のモック
    public:
        uint8_t read()  // Widgetがテンプレートであるため非virtualで良い
        {
            // ハードウェアに依存しない何らかの処理
        }

        void write(uint8_t a)  // Widgetがテンプレートであるため非virtualで良い
        {
            // ハードウェアに依存しない何らかの処理
        }

        void setError(uint32_t error)
        {
            // read/writeでエラーを発生させるための処理
        }

    private:
        // 何らかの宣言
    };
```
```cpp
    // 上記DeviceIO_Mockと同様に、in widget_ut.cpp

    auto mock_ptr = std::make_unique<DeviceIO_Mock>();

    mock_ptr->setError(-5);
    Widget<DeviceIO_Mock> w{std::move(mock_ptr)};

    // Widget<>の単体テスト
    w.DoSomething();
    ASSERT_EQ(2, w.GetResp());
```

[演習-DI](exercise_q.md#SS_18_9_13)  


___

### 9.5.2 MVC <a id="SS_9_5_2"></a>

MVCはデザインパターンと言うよりもアーキテクチャパターンである。
一般にGUIアプリケーションのアーキテクチャに使用されるが、
外部からの非同期要求を処理するアプリケーションのアーキテクチャにも相性が良い。

MVCのそれぞれのアルファベットの意味は、下記テーブルの通りである。

|   | MVC            | 主な役割                        |
|:-:|:---------------|:--------------------------------|
| M | Model          | ビジネスロジックの処理          |
| V | View           | UIへの出力                      |
| C | Controller     | 入力をModelへ送信               |

下記はMVCの概念モデルである(矢印は制御の流れであって、依存関係ではない)。

<!-- pu:deep/plant_uml/mvc.pu--><p><img src="data:image/png;base64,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" /></p>

制御の流れは、

1. ユーザの入力に応じてControllerのメソッドが呼び出される。
2. Controllerのメソッドは、ユーザの入力に応じた引数とともにModelのメソッドを呼び出す。
3. Modelは、それに対応するビジネスロジック等の処理を(通常、非同期に)行い、
自分自身の状態を変える(変わらないこともある)。
4. Modelの状態変化は、そのModelのオブザーバーとして登録されているViewに通知される。
5. Viewは関連するデータをModelから取得し、それを出力(UIに表示)する。

ViewはModelの[Observer](design_pattern.md#SS_9_4_4)であるため、ModelはViewへ依存しない。
多々あるMVC派生パターンすべてで、そのような依存関係は存在しない
(具体的なパターンの選択はプロジェクトで使用するGUIフレームワークに強く依存する)。

そのようにする理由は下記の通りで、極めて重要な規則である。

* GUIのテストは目で見る必要がある(ことが多い)ため、Viewに自動単体テストを実施することは困難である。
  一方、ViewがModelに依存しないのであれば、Modelは自動単体テストをすることが可能である。
* 通常、Viewの仕様は不安定で、Modelの仕様は安定しているため、Modelのソースコード変更は
  Viewのそれよりもかなり少ない。
  しかし、ModelがViewに依存してしまうと、Viewに影響されModelのソースコード変更も多くなる。

[演習-デザインパターン選択1](exercise_q.md#SS_18_9_25)  
[演習-デザインパターン選択2](exercise_q.md#SS_18_9_26)  
[演習-デザインパターン選択3](exercise_q.md#SS_18_9_27)  

---

[インデックス](seminer_intro.md#SS_1_2)/[章の先頭](design_pattern.md#SS_9)/[次の章](process_and_infra.md#SS_10)

---


<a id="SS_9_999"></a>

