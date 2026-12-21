<!-- essential/md/stdlib_and_concepts.md -->
# 16 標準ライブラリとプログラミングの概念 <a id="SS_16"></a>
この章では、C++標準ライブラリやそれによって導入されたプログラミングの概念等の紹介を行う。

___

__この章の構成__

16.1 [ユーティリティ](stdlib_and_concepts.md#SS_16_1)  
&emsp;16.1.1 [std::move](stdlib_and_concepts.md#SS_16_1_1)  
&emsp;16.1.2 [std::forward](stdlib_and_concepts.md#SS_16_1_2)  

16.2 [type_traits](stdlib_and_concepts.md#SS_16_2)  
&emsp;16.2.1 [std::integral_constant](stdlib_and_concepts.md#SS_16_2_1)  
&emsp;16.2.2 [std::true_type](stdlib_and_concepts.md#SS_16_2_2)  
&emsp;16.2.3 [std::false_type](stdlib_and_concepts.md#SS_16_2_3)  
&emsp;16.2.4 [std::is_same](stdlib_and_concepts.md#SS_16_2_4)  
&emsp;16.2.5 [std::enable_if](stdlib_and_concepts.md#SS_16_2_5)  
&emsp;16.2.6 [std::conditional](stdlib_and_concepts.md#SS_16_2_6)  
&emsp;16.2.7 [std::is_void](stdlib_and_concepts.md#SS_16_2_7)  
&emsp;16.2.8 [std::is_copy_assignable](stdlib_and_concepts.md#SS_16_2_8)  
&emsp;&emsp;16.2.8.1 [CopyAssignable要件](stdlib_and_concepts.md#SS_16_2_8_1)  

&emsp;16.2.9 [std::is_move_assignable](stdlib_and_concepts.md#SS_16_2_9)  
&emsp;&emsp;16.2.9.1 [MoveAssignable要件](stdlib_and_concepts.md#SS_16_2_9_1)  

16.3 [標準エクセプションクラス](stdlib_and_concepts.md#SS_16_3)  
&emsp;16.3.1 [std::exception](stdlib_and_concepts.md#SS_16_3_1)  

16.4 [並列処理](stdlib_and_concepts.md#SS_16_4)  
&emsp;16.4.1 [std::thread](stdlib_and_concepts.md#SS_16_4_1)  
&emsp;16.4.2 [std::mutex](stdlib_and_concepts.md#SS_16_4_2)  
&emsp;16.4.3 [std::atomic](stdlib_and_concepts.md#SS_16_4_3)  
&emsp;16.4.4 [std::condition_variable](stdlib_and_concepts.md#SS_16_4_4)  

16.5 [ロック所有ラッパー](stdlib_and_concepts.md#SS_16_5)  
&emsp;16.5.1 [std::lock_guard](stdlib_and_concepts.md#SS_16_5_1)  
&emsp;16.5.2 [std::unique_lock](stdlib_and_concepts.md#SS_16_5_2)  
&emsp;16.5.3 [std::scoped_lock](stdlib_and_concepts.md#SS_16_5_3)  

16.6 [スマートポインタとオブジェクトの所有権](stdlib_and_concepts.md#SS_16_6)  
&emsp;16.6.1 [スマートポインタ](stdlib_and_concepts.md#SS_16_6_1)  
&emsp;&emsp;16.6.1.1 [std::unique_ptr](stdlib_and_concepts.md#SS_16_6_1_1)  
&emsp;&emsp;16.6.1.2 [std::make_unique](stdlib_and_concepts.md#SS_16_6_1_2)  
&emsp;&emsp;16.6.1.3 [std::shared_ptr](stdlib_and_concepts.md#SS_16_6_1_3)  
&emsp;&emsp;16.6.1.4 [std::weak_ptr](stdlib_and_concepts.md#SS_16_6_1_4)  
&emsp;&emsp;16.6.1.5 [std::auto_ptr](stdlib_and_concepts.md#SS_16_6_1_5)  

&emsp;16.6.2 [オブジェクトの所有権](stdlib_and_concepts.md#SS_16_6_2)  
&emsp;&emsp;16.6.2.1 [オブジェクトの排他所有](stdlib_and_concepts.md#SS_16_6_2_1)  
&emsp;&emsp;16.6.2.2 [オブジェクトの共有所有](stdlib_and_concepts.md#SS_16_6_2_2)  
&emsp;&emsp;16.6.2.3 [オブジェクトの循環所有](stdlib_and_concepts.md#SS_16_6_2_3)  

16.7 [Polymorphic Memory Resource(pmr)](stdlib_and_concepts.md#SS_16_7)  
&emsp;16.7.1 [std::pmr::memory_resource](stdlib_and_concepts.md#SS_16_7_1)  
&emsp;16.7.2 [std::pmr::polymorphic_allocator](stdlib_and_concepts.md#SS_16_7_2)  
&emsp;16.7.3 [pool_resource](stdlib_and_concepts.md#SS_16_7_3)  

16.8 [コンテナ](stdlib_and_concepts.md#SS_16_8)  
&emsp;16.8.1 [シーケンスコンテナ(Sequence Containers)](stdlib_and_concepts.md#SS_16_8_1)  
&emsp;&emsp;16.8.1.1 [std::forward_list](stdlib_and_concepts.md#SS_16_8_1_1)  

&emsp;16.8.2 [連想コンテナ(Associative Containers)](stdlib_and_concepts.md#SS_16_8_2)  
&emsp;16.8.3 [無順序連想コンテナ(Unordered Associative Containers)](stdlib_and_concepts.md#SS_16_8_3)  
&emsp;&emsp;16.8.3.1 [std::unordered_set](stdlib_and_concepts.md#SS_16_8_3_1)  
&emsp;&emsp;16.8.3.2 [std::unordered_map](stdlib_and_concepts.md#SS_16_8_3_2)  
&emsp;&emsp;16.8.3.3 [std::type_index](stdlib_and_concepts.md#SS_16_8_3_3)  

&emsp;16.8.4 [コンテナアダプタ(Container Adapters)](stdlib_and_concepts.md#SS_16_8_4)  
&emsp;16.8.5 [特殊なコンテナ](stdlib_and_concepts.md#SS_16_8_5)  

16.9 [std::optional](stdlib_and_concepts.md#SS_16_9)  
&emsp;16.9.1 [戻り値の無効表現](stdlib_and_concepts.md#SS_16_9_1)  
&emsp;16.9.2 [オブジェクトの遅延初期化](stdlib_and_concepts.md#SS_16_9_2)  

16.10 [std::variant](stdlib_and_concepts.md#SS_16_10)  
16.11 [オブジェクトの比較](stdlib_and_concepts.md#SS_16_11)  
&emsp;16.11.1 [std::rel_ops](stdlib_and_concepts.md#SS_16_11_1)  
&emsp;16.11.2 [std::tuppleを使用した比較演算子の実装方法](stdlib_and_concepts.md#SS_16_11_2)  

16.12 [その他](stdlib_and_concepts.md#SS_16_12)  
&emsp;16.12.1 [SSO(Small String Optimization)](stdlib_and_concepts.md#SS_16_12_1)  
&emsp;16.12.2 [heap allocation elision](stdlib_and_concepts.md#SS_16_12_2)  
  
  

___


[インデックス](seminer_intro.md#SS_1_2)/[章の最後](stdlib_and_concepts.md#SS_16_999)/[次の章](glossary.md#SS_17)

___


## 16.1 ユーティリティ <a id="SS_16_1"></a>
### 16.1.1 std::move <a id="SS_16_1_1"></a>
std::moveは引数を[rvalueリファレンス](core_lang_spec.md#SS_15_8_2)に変換する関数テンプレートである。

|引数                 |std::moveの動作                                    |
|---------------------|---------------------------------------------------|
|非const [lvalue](core_lang_spec.md#SS_15_7_1_1)|引数を[rvalueリファレンス](core_lang_spec.md#SS_15_8_2)にキャストする      |
|const [lvalue](core_lang_spec.md#SS_15_7_1_1)  |引数をconst [rvalueリファレンス](core_lang_spec.md#SS_15_8_2)にキャストする|

この表の動作仕様を下記ののコードで示す。

```cpp
    //  example/stdlib_and_concepts/utility_ut.cpp 10

    uint32_t f(std::string&) { return 0; }         // f-0
    uint32_t f(std::string&&) { return 1; }        // f-1
    uint32_t f(std::string const&) { return 2; }   // f-2
    uint32_t f(std::string const&&) { return 3; }  // f-3
```
```cpp
    //  example/stdlib_and_concepts/utility_ut.cpp 21

    std::string       str{};
    std::string const cstr{};

    ASSERT_EQ(0, f(str));               // strはlvalue → f(std::string&)
    ASSERT_EQ(1, f(std::string{}));     // 一時オブジェクトはrvalue → f(std::string&&)
    ASSERT_EQ(1, f(std::move(str)));    // std::moveでrvalueに変換 → f(std::string&&)
    ASSERT_EQ(2, f(cstr));              // cstrはconst lvalue → f(std::string const&)
    ASSERT_EQ(3, f(std::move(cstr)));   // std::moveでconst rvalueに変換 → f(std::string const&&)
```

std::moveは以下の２つの概念ときわめて密接に関連しており、

* [rvalueリファレンス](core_lang_spec.md#SS_15_8_2)
* [moveセマンティクス](class_design.md#SS_8_3_3)

これら3つが組み合わさることで、不要なコピーを避けた高効率なリソース管理が実現される。

### 16.1.2 std::forward <a id="SS_16_1_2"></a>
std::forwardは、下記の２つの概念を実現するための関数テンプレートである。

* [forwardingリファレンス](core_lang_spec.md#SS_15_8_3)
* [perfect forwarding](core_lang_spec.md#SS_15_8_5)

std::forwardを適切に使用することで、引数の値カテゴリを保持したまま転送でき、
move可能なオブジェクトの不要なコピーを避けることができる。

## 16.2 type_traits <a id="SS_16_2"></a>
type_traitsは、型に関する情報をコンパイル時に取得・変換するためのメタ関数群で、
型特性の判定や型操作を静的に行うために用いられる。

以下に代表的なものをいくつか説明する。

- [std::integral_constant](stdlib_and_concepts.md#SS_16_2_1)
- [std::true_type](stdlib_and_concepts.md#SS_16_2_2)/[std::false_type](stdlib_and_concepts.md#SS_16_2_3)
- [std::is_same](stdlib_and_concepts.md#SS_16_2_4)
- [std::enable_if](stdlib_and_concepts.md#SS_16_2_5)
- [std::conditional](stdlib_and_concepts.md#SS_16_2_6)
- [std::is_void](stdlib_and_concepts.md#SS_16_2_7)
- [std::is_copy_assignable](stdlib_and_concepts.md#SS_16_2_8)
- [std::is_move_assignable](stdlib_and_concepts.md#SS_16_2_9)

### 16.2.1 std::integral_constant <a id="SS_16_2_1"></a>
std::integral_constantは「テンプレートパラメータとして与えられた型とその定数から新たな型を定義する」
クラステンプレートである。

以下に簡単な使用例を示す。

```cpp
    //  example/stdlib_and_concepts/type_traits_ut.cpp 13

    using int3 = std::integral_constant<int, 3>;

    // std::is_same_vの2パラメータが同一であれば、std::is_same_v<> == true
    static_assert(std::is_same_v<int, int3::value_type>);
    static_assert(std::is_same_v<std::integral_constant<int, 3>, int3::type>);
    static_assert(int3::value == 3);

    using bool_true = std::integral_constant<bool, true>;

    static_assert(std::is_same_v<bool, bool_true::value_type>);
    static_assert(std::is_same_v<std::integral_constant<bool, true>, bool_true::type>);
    static_assert(bool_true::value == true);
```

また、すでに示したようにstd::true_type/std::false_typeを実装するためのクラステンプレートでもある。


### 16.2.2 std::true_type <a id="SS_16_2_2"></a>
`std::true_type`(と`std::false_type`)は真/偽を返す標準ライブラリの[メタ関数](core_lang_spec.md#SS_15_11_2)群の戻り型となる型エイリアスであるため、
最も使われるテンプレートの一つである。

これらは、下記で確かめられる通り、後述する[std::integral_constant](stdlib_and_concepts.md#SS_16_2_1)を使い定義されている。

```cpp
    //  example/stdlib_and_concepts/type_traits_ut.cpp 32

    // std::is_same_vの2パラメータが同一であれば、std::is_same_v<> == true
    static_assert(std::is_same_v<std::integral_constant<bool, true>, std::true_type>);
    static_assert(std::is_same_v<std::integral_constant<bool, false>, std::false_type>);
```

それぞれの型が持つvalue定数は、下記のように定義されている。

```cpp
    //  example/stdlib_and_concepts/type_traits_ut.cpp 39

    static_assert(std::true_type::value, "must be true");
    static_assert(!std::false_type::value, "must be false");
```

これらが何の役に立つのか直ちに理解することは難しいが、
true/falseのメタ関数版と考えれば、追々理解できるだろう。

以下に簡単な使用例を示す。

```cpp
    //  example/stdlib_and_concepts/type_traits_ut.cpp 48

    // 引数の型がintに変換できるかどうかを判定する関数
    // decltypeの中でのみ使用されるため、定義は不要
    constexpr std::true_type  IsCovertibleToInt(int);  // intに変換できる型はこちら
    constexpr std::false_type IsCovertibleToInt(...);  // それ以外はこちら
```

上記の単体テストは下記のようになる。

```cpp
    //  example/stdlib_and_concepts/type_traits_ut.cpp 59

    static_assert(decltype(IsCovertibleToInt(1))::value);
    static_assert(decltype(IsCovertibleToInt(1u))::value);
    static_assert(!decltype(IsCovertibleToInt(""))::value);  // ポインタはintに変換不可

    struct ConvertibleToInt {
        operator int();
    };

    struct NotConvertibleToInt {};

    static_assert(decltype(IsCovertibleToInt(ConvertibleToInt{}))::value);
    static_assert(!decltype(IsCovertibleToInt(NotConvertibleToInt{}))::value);

    // なお、IsCovertibleToInt()やConvertibleToInt::operator int()は実際に呼び出されるわけでは
    // ないため、定義は必要なく宣言のみがあれば良い。
```

IsCovertibleToIntの呼び出しをdecltypeのオペランドにすることで、
std::true_typeかstd::false_typeを受け取ることができる。

### 16.2.3 std::false_type <a id="SS_16_2_3"></a>
[std::true_type](stdlib_and_concepts.md#SS_16_2_2)を参照せよ。

### 16.2.4 std::is_same <a id="SS_16_2_4"></a>

すでに上記の例でも使用したが、std::is_sameは2つのテンプレートパラメータが

* 同じ型である場合、std::true_type
* 違う型である場合、std::false_type

から派生した型となる。

以下に簡単な使用例を示す。

```cpp
    //  example/stdlib_and_concepts/type_traits_ut.cpp 99

    static_assert(std::is_same<int, int>::value);
    static_assert(std::is_same<int, int32_t>::value);   // 64ビットg++/clang++
    static_assert(!std::is_same<int, int64_t>::value);  // 64ビットg++/clang++
    static_assert(std::is_same<std::string, std::basic_string<char>>::value);
    static_assert(std::is_same<typename std::vector<int>::reference, int&>::value);
```

また、 C++17で導入されたstd::is_same_vは、定数テンプレートを使用し、
下記のように定義されている。

```cpp
    //  example/stdlib_and_concepts/type_traits_ut.cpp 90

    template <typename T, typename U>
    constexpr bool is_same_v{std::is_same<T, U>::value};
```

```cpp
    //  example/stdlib_and_concepts/type_traits_ut.cpp 108

    static_assert(is_same_v<int, int>);
    static_assert(is_same_v<int, int32_t>);   // 64ビットg++/clang++
    static_assert(!is_same_v<int, int64_t>);  // 64ビットg++/clang++
    static_assert(is_same_v<std::string, std::basic_string<char>>);
    static_assert(is_same_v<typename std::vector<int>::reference, int&>);
```

このような簡潔な記述の一般形式は、

```
   T::value  -> T_v
   T::type   -> T_t
```

のように定義されている(このドキュメントのほとんど場所では、簡潔な形式を用いる)。

第1テンプレートパラメータが第2テンプレートパラメータの基底クラスかどうかを判断する
std::is_base_ofを使うことで下記のようにstd::is_sameの基底クラス確認することもできる。

```cpp
    //  example/stdlib_and_concepts/type_traits_ut.cpp 117

    static_assert(std::is_base_of_v<std::true_type, std::is_same<int, int>>);
    static_assert(std::is_base_of_v<std::false_type, std::is_same<int, char>>);
```

### 16.2.5 std::enable_if <a id="SS_16_2_5"></a>
std::enable_ifは、bool値である第1テンプレートパラメータが

* trueである場合、型である第2テンプレートパラメータをメンバ型typeとして宣言する。
* falseである場合、メンバ型typeを持たない。

下記のコードはクラステンプレートの特殊化を用いたstd::enable_ifの実装例である。

```cpp
    //  example/stdlib_and_concepts/type_traits_ut.cpp 124

    template <bool T_F, typename T = void>
    struct enable_if;

    template <typename T>
    struct enable_if<true, T> {
        using type = T;
    };

    template <typename T>
    struct enable_if<false, T> {  // メンバエイリアスtypeを持たない
    };

    template <bool COND, typename T = void>
    using enable_if_t = typename enable_if<COND, T>::type;
```

std::enable_ifの使用例を下記に示す。

```cpp
    //  example/stdlib_and_concepts/type_traits_ut.cpp 148

    static_assert(std::is_same_v<void, std::enable_if_t<true>>);
    static_assert(std::is_same_v<int, std::enable_if_t<true, int>>);
```

実装例から明らかなように

* std::enable_if\<true>::typeは[well-formed](core_lang_spec.md#SS_15_14_2)
* std::enable_if\<false>::typeは[ill-formed](core_lang_spec.md#SS_15_14_1)

となるため、下記のコードはコンパイルできない。

```cpp
    //  example/stdlib_and_concepts/type_traits_ut.cpp 155

    // 下記はill-formedとなるため、コンパイルできない。
    static_assert(std::is_same_v<void, std::enable_if_t<false>>);
    static_assert(std::is_same_v<int, std::enable_if_t<false, int>>);
```

std::enable_ifのこの特性と後述する[SFINAE](core_lang_spec.md#SS_15_11_1)により、
様々な静的ディスパッチを行うことができる。


### 16.2.6 std::conditional <a id="SS_16_2_6"></a>

std::conditionalは、bool値である第1テンプレートパラメータが

* trueである場合、第2テンプレートパラメータ
* falseである場合、第3テンプレートパラメータ

をメンバ型typeとして宣言する。

下記のコードはクラステンプレートの特殊化を用いたstd::conditionalの実装例である。

```cpp
    //  example/stdlib_and_concepts/type_traits_ut.cpp 164

    template <bool T_F, typename, typename>
    struct conditional;

    template <typename T, typename U>
    struct conditional<true, T, U> {
        using type = T;
    };

    template <typename T, typename U>
    struct conditional<false, T, U> {
        using type = U;
    };

    template <bool COND, typename T, typename U>
    using conditional_t = typename conditional<COND, T, U>::type;
```

std::conditionalの使用例を下記に示す。

```cpp
    //  example/stdlib_and_concepts/type_traits_ut.cpp 189

    static_assert(std::is_same_v<int, std::conditional_t<true, int, char>>);
    static_assert(std::is_same_v<char, std::conditional_t<false, int, char>>);
```

### 16.2.7 std::is_void <a id="SS_16_2_7"></a>
std::is_voidはテンプレートパラメータの型が

* voidである場合、std::true_type
* voidでない場合、std::false_type

から派生した型となる。

以下に簡単な使用例を示す。

```cpp
    //  example/stdlib_and_concepts/type_traits_ut.cpp 82

    static_assert(std::is_void<void>::value);
    static_assert(!std::is_void<int>::value);
    static_assert(!std::is_void<std::string>::value);
```

### 16.2.8 std::is_copy_assignable <a id="SS_16_2_8"></a>
std::is_copy_assignableはテンプレートパラメータの型(T)がcopy代入可能かを調べる。
Tが[CopyAssignable要件](stdlib_and_concepts.md#SS_16_2_8_1)を満たすためには`std::is_copy_assignable<T>`がtrueでなければならないが、
その逆が成立するとは限らない。

#### 16.2.8.1 CopyAssignable要件 <a id="SS_16_2_8_1"></a>
CopyAssignable要件は、C++において型がcopy代入をサポートするために満たすべき条件を指す。

1. 動作が定義されていること  
   代入操作は未定義動作を引き起こしてはならない。自己代入（同じオブジェクトを代入する場合）においても正しく動作し、
   リソースリークを引き起こさないことが求められる。

2. 値の保持  
   代入後、代入先のオブジェクトの値は代入元のオブジェクトの値と一致していなければならない。

3. 正しいセマンティクス  
   copy代入によって代入元のオブジェクトが変更されてはならない(「[copyセマンティクス](class_design.md#SS_8_3_2)」に注意)。
   代入先のオブジェクトが保持していたリソース(例: メモリ)は適切に解放される必要がある。

4. デフォルト実装  
   copy代入演算子が明示的に定義されていない場合でも、
   クラスが一定の条件(例: copy不可能なメンバが存在しないこと)を満たしていれば、
   コンパイラがデフォルトの実装(「[特殊メンバ関数](core_lang_spec.md#SS_15_6_1)」参照)を生成する。


### 16.2.9 std::is_move_assignable <a id="SS_16_2_9"></a>
std::is_move_assignableはテンプレートパラメータの型(T)がmove代入可能かを調べる。
Tが[MoveAssignable要件](stdlib_and_concepts.md#SS_16_2_9_1)を満たすためには`std::is_move_assignable<T>`がtrueでなければならないが、
その逆が成立するとは限らない。

#### 16.2.9.1 MoveAssignable要件 <a id="SS_16_2_9_1"></a>
MoveAssignable要件は、C++において型がmove代入をサポートするために満たすべき条件を指す。
move代入はリソースを効率的に転送する操作であり、以下の条件を満たす必要がある。

1. リソースの移動  
   move代入では、リソース(動的メモリ等)が代入元から代入先へ効率的に転送される。

2. 有効だが未定義の状態  
   move代入後、代入元のオブジェクトは有効ではあるが未定義の状態となる。
   未定義の状態とは、破棄や再代入が可能である状態を指し、それ以外の操作は保証されない。

3. 自己代入の安全性  
   同一のオブジェクトをmove代入する場合でも、未定義動作やリソースリークを引き起こしてはならない。

4. 効率性  
   move代入は通常、copy代入よりも効率的であることが求められる。
   これは、リソースの複製を避けることで達成される(「[moveセマンティクス](class_design.md#SS_8_3_3)」参照)。

5. デフォルト実装  
   move代入演算子が明示的に定義されていない場合でも、
   クラスが一定の条件(例: move不可能なメンバが存在しないこと)を満たしていれば、
   コンパイラがデフォルトの実装(「[特殊メンバ関数](core_lang_spec.md#SS_15_6_1)」参照)を生成する。

---

## 16.3 標準エクセプションクラス <a id="SS_16_3"></a>
C++標準ライブラリは、`<exception>`と`<stdexcept>`定義される標準エクセプションクラスを提供する。

### 16.3.1 std::exception <a id="SS_16_3_1"></a>
exceptionクラスは、標準ライブラリが提供する全てのエクセプションクラスの基底クラスである。
標準ライブラリによって送出されるエクセプションオブジェクトのクラスは全て、このクラスから派生する。
したがって、標準のエクセプションは全てこのクラスで捕捉できる。

標準ライブラリによって送出されるエクセプションオブジェクトの派生の系譜を以下に示す。


```cpp
    // 標準ライブラリによって送出されるエクセプションオブジェクトの派生の系譜

    std::exception                      // すべての標準エクセプションの基底クラス
    ├── std::bad_alloc                  // メモリ確保の失敗
    ├── std::bad_cast                   // 不正なキャスト
    ├── std::bad_typeid                 // 不正なtypeid
    ├── std::bad_exception              // 予期しないエクセプション
    └── std::logic_error                // 論理エラー
        ├── std::invalid_argument
        ├── std::domain_error
        ├── std::length_error
        ├── std::out_of_range
        └── std::runtime_error          // 実行時エラー
            ├── std::range_error
            ├── std::overflow_error
            └── std::underflow_error
```

## 16.4 並列処理 <a id="SS_16_4"></a>
### 16.4.1 std::thread <a id="SS_16_4_1"></a>
クラスthread は、新しい実行のスレッドの作成/待機/その他を行う機構を提供する。

```cpp
    //  example/stdlib_and_concepts/thread_ut.cpp 9

    struct Conflict {
        void     increment() { ++count_; }  // 非アトミック（データレースの原因）
        uint32_t count_ = 0;
    };
```
```cpp
    //  example/stdlib_and_concepts/thread_ut.cpp 19

    Conflict c;

    constexpr uint32_t inc_per_thread = 5'000'000;
    constexpr uint32_t expected       = 2 * inc_per_thread;

    auto worker = [&c] {  // スレッドのボディとなるラムダの定義
        for (uint32_t i = 0; i < inc_per_thread; ++i) {
            c.increment();
        }
    };

    std::thread t1{worker};  // ラムダworker関数を使用したスレッドの起動
    std::thread t2{worker};

    t1.join();  // スレッドの終了待ち
    t2.join();  // スレッドの終了待ち
                // 注意: join()もdetach()も呼ばずにスレッドオブジェクトが
                // デストラクトされると、std::terminateが呼ばれる

    // ASSERT_EQ(c.count_, expected);  t1とt2が++count_が競合するためこのテストは成立しないため、
    //                                 一例では次のようになる  c.count_: 6825610 expected: 10000000
    ASSERT_NE(c.count_, expected);
```

### 16.4.2 std::mutex <a id="SS_16_4_2"></a>
mutex は、スレッド間で使用する共有リソースを排他制御するためのクラスである。 

| メンバ関数 | 動作説明                                                                                    |
|:-----------|---------------------------------------------------------------------------------------------|
| lock()     | lock()が即時リターンするスレッドはただ一つ。そうでない場合、unlock()が呼ばれるまでブロック  |
| unlock()   | lock()でブロックされていたスレッドの中から一つが動き出す                                    |


以下のコード例では、メンバ変数のインクリメントがスレッド間の競合を引き起こす(こういったコード領域を
[クリティカルセクション](glossary.md#SS_17_5_5)と呼ぶ)が、std::mutexによりこの問題を回避している。

```cpp
    //  example/stdlib_and_concepts/thread_ut.cpp 48

    struct Conflict {
        void increment()
        {
            mtx_.lock();  // クリティカルセクションの保護開始

            ++count_;

            mtx_.unlock();  // クリティカルセクションの保護終了
        }
        uint32_t   count_ = 0;
        std::mutex mtx_{};
    };
```
```cpp
    //  example/stdlib_and_concepts/thread_ut.cpp 66

    Conflict c;

    constexpr uint32_t inc_per_thread = 5'000'000;
    constexpr uint32_t expected       = 2 * inc_per_thread;

    auto worker = [&c] {  // スレッドのボディとなるラムダの定義
        for (uint32_t i = 0; i < inc_per_thread; ++i) {
            c.increment();
        }
    };

    std::thread t1{worker};  // ラムダworker関数を使用したスレッドの起動
    std::thread t2{worker};

    t1.join();  // スレッドの終了待ち
    t2.join();  // スレッドの終了待ち
                // 注意: join()もdetach()も呼ばずにスレッドオブジェクトが
                // デストラクトされると、std::terminateが呼ばれる

    ASSERT_EQ(c.count_, expected);
```

lock()を呼び出した状態で、unlock()を呼び出さなかった場合、デッドロックを引き起こしてしまうため、
永久に処理が完了しないバグの元となり得る。このような問題を避けるために、
mutexは通常、[std::lock_guard](stdlib_and_concepts.md#SS_16_5_1)と組み合わせて使われる。

### 16.4.3 std::atomic <a id="SS_16_4_3"></a>
atomicクラステンプレートは、型Tをアトミック操作するためのものである。
[組み込み型](core_lang_spec.md#SS_15_1_2)に対する特殊化が提供されており、それぞれに特化した演算が用意されている。
[std::mutex](stdlib_and_concepts.md#SS_16_4_2)で示したような単純なコードではstd::atomicを使用して下記のように書く方が一般的である。

```cpp
    //  example/stdlib_and_concepts/thread_ut.cpp 92

    struct Conflict {
        void increment()
        {
            ++count_;  // ++count_は「count_の値の呼び出し -> その値のインクリメント、その値のcount_への書き戻し」である
                       // この一連の操作は排他的(アトミック)に行われる

        }  // lockオブジェクトのデストラクタでmtx_.unlock()が呼ばれる
        std::atomic<uint32_t> count_ = 0;
    };
```
```cpp
    //  example/stdlib_and_concepts/thread_ut.cpp 107

    Conflict c;

    constexpr uint32_t inc_per_thread = 5'000'000;
    constexpr uint32_t expected       = 2 * inc_per_thread;

    auto worker = [&c] {  // スレッドのボディとなるラムダの定義
        for (uint32_t i = 0; i < inc_per_thread; ++i) {
            c.increment();
        }
    };

    std::thread t1{worker};  // ラムダworker関数を使用したスレッドの起動
    std::thread t2{worker};

    t1.join();  // スレッドの終了待ち
    t2.join();  // スレッドの終了待ち
                // 注意: join()もdetach()も呼ばずにスレッドオブジェクトが
                // デストラクトされると、std::terminateが呼ばれる

    ASSERT_EQ(c.count_, expected);
```

### 16.4.4 std::condition_variable <a id="SS_16_4_4"></a>
condition_variable は、特定のイベントが発生するまでスレッドの待ち合わせを行うためのクラスである。
最も単純な使用例を以下に示す(「[Spurious Wakeup](glossary.md#SS_17_5_16)」参照)。

```cpp
    //  example/stdlib_and_concepts/thread_ut.cpp 135

    std::mutex              mutex;
    std::condition_variable cond_var;
    bool                    event_occured = false;

    void notify()  // 通知を行うスレッドが呼び出す関数
    {
        auto lock = std::lock_guard{mutex};

        event_occured = true;

        cond_var.notify_all();  // wait()で待ち状態のすべてのスレッドを起こす
    }

    void wait()
    {
        auto lock = std::unique_lock{mutex};

        // notifyされるのを待つ。
        cond_var.wait(lock, []() noexcept { return event_occured; });  // Spurious Wakeup対策
    }
```
```cpp
    //  example/stdlib_and_concepts/thread_ut.cpp 162

    std::thread t1{[]() { wait(); /* 通知待ち */ }};
    std::thread t2{[]() { wait(); /* 通知待ち */ }};

    notify();  // 通知待ちのスレッドに通知

    t1.join();
    t2.join();
```

## 16.5 ロック所有ラッパー <a id="SS_16_5"></a>
ロック所有ラッパーとはミューテックスのロックおよびアンロックを管理するための以下のクラスを指す。

- [std::lock_guard](stdlib_and_concepts.md#SS_16_5_1)
- [std::unique_lock](stdlib_and_concepts.md#SS_16_5_2)
- [std::scoped_lock](stdlib_and_concepts.md#SS_16_5_3)


### 16.5.1 std::lock_guard <a id="SS_16_5_1"></a>
std::lock_guardを使わない問題のあるコードを以下に示す。

```cpp
    //  example/stdlib_and_concepts/lock_ownership_wrapper_ut.cpp 14

    struct Conflict {
        void increment()
        {
            mtx_.lock();  // ++count_の排他のためのロック

            ++count_;

            mtx_.unlock();  // 上記のアンロック
        }

        uint32_t   count_ = 0;
        std::mutex mtx_{};
    };
```

上記で示したConflict::increment()には以下のようなリスクが存在する。

1. 関数が複雑化してエクセプションを投げる可能性がある場合、
    - エクセプションをこの関数内で捕捉し、ロック解除 (mtx_.unlock()) を行った上で再スローしなければならない。
    - ロック解除を忘れるとデッドロックにつながる。

2. 複数の return 文を持つように関数が拡張された場合、
    - すべての return の前で mtx_.unlock() を呼び出さなければならない。

これらを正しく管理するためには、重複コードが増え、関数の保守性が著しく低下する。

std::lock_guardを使用して、このような問題に対処したコードを以下に示す。

```cpp
    //  example/stdlib_and_concepts/lock_ownership_wrapper_ut.cpp 63

    struct Conflict {
        void increment()
        {
            std::lock_guard<std::mutex> lock{mtx_};  // lockオブジェクトのコンストラクタでmtx_.lock()が呼ばれる
                                                     // ++count_の排他
            ++count_;

        }  // lockオブジェクトのデストラクタでmtx_.unlock()が呼ばれる
        uint32_t   count_ = 0;
        std::mutex mtx_{};
    };
```

オリジナルの単純な以下のincrement()と改善版を比較すると、大差ないように見えるが、

```cpp
    //  example/stdlib_and_concepts/lock_ownership_wrapper_ut.cpp 19
    {
        mtx_.lock();  // ++count_の排他のためのロック

        ++count_;

        mtx_.unlock();  // 上記のアンロック
    }
```

オリジナルのコードで指摘したすべてのリスクが、わずか一行の変更で解決されている。

```cpp
    //  example/stdlib_and_concepts/lock_ownership_wrapper_ut.cpp 68
    {
        std::lock_guard<std::mutex> lock{mtx_};  // lockオブジェクトのコンストラクタでmtx_.lock()が呼ばれる
                                                 // ++count_の排他
        ++count_;

    }  // lockオブジェクトのデストラクタでmtx_.unlock()が呼ばれる
```

### 16.5.2 std::unique_lock <a id="SS_16_5_2"></a>
std::unique_lockとは、ミューテックスのロック管理を柔軟に行えるロックオブジェクトである。
std::lock_guardと異なり、ロックの手動解放や再取得が可能であり、特にcondition_variable::wait()と組み合わせて使用される。
wait()は内部でロックを一時的に解放し、通知受信後に再取得する。

下記の例では、IntQueue::push()、 IntQueue::pop_ng()、
IntQueue::pop_ok()の中で行われるIntQueue::q_へのアクセスで発生する競合を回避するためにIntQueue::mtx_を使用する。

下記のコード例では、[std::lock_guard](stdlib_and_concepts.md#SS_16_5_1)の説明で述べたようにmutex::lock()、mutex::unlock()を直接呼び出すのではなく、
std::unique_lockやstd::lock_guardによりmutexを使用する。

```cpp
    //  example/stdlib_and_concepts/lock_ownership_wrapper_ut.cpp 112

    class IntQueue {
    public:
        void push(int v)
        {
            {
                std::lock_guard<std::mutex> lg{mtx_};  // ロック取得
                q_.push(v);
            }  // ロック解放

            cv_.notify_one();  // 待機中のスレッドを1つ起床
                               // 注: ロック解放後に呼び出すことで、起床したスレッドがすぐにロックを取得できる
        }

        int pop_ng()
        {
            std::unique_lock<std::mutex> lock{mtx_};
            cv_.wait(lock);  // NG: Spurious Wakeup対策なし
                             // 起床時に条件を再確認しないため、
                             // q_.empty() が true のまま起床する可能性がある
            int v = q_.front();
            q_.pop();  // 条件未確認アクセス（危険）

            return v;
        }

        int pop_ok()
        {
            std::unique_lock<std::mutex> lock{mtx_};
            cv_.wait(lock, [&q_ = q_] { return !q_.empty(); });  // waitの述語が true になるまで待機(Spurious Wakeup対策)
            // wait()の動作:
            // 1. 述語を評価してtrueならすぐreturn
            // 2. falseなら: unlock() → 通知待機 → 通知受信 → lock() → 述語再評価
            // 3. 述語がtrueになるまで2を繰り返す

            int v = q_.front();
            q_.pop();  // ここでは、q_.empty()は必ずfalse
            return v;
        }
    private:
        std::mutex              mtx_{};
        std::condition_variable cv_{};
        std::queue<int>         q_{};
    };
```
```cpp
    //  example/stdlib_and_concepts/lock_ownership_wrapper_ut.cpp 168

    IntQueue           iq;
    constexpr int      end_data       = -1;
    constexpr uint32_t push_count_max = 10;

    // Producer
    std::thread t1([&iq] {
        for (uint32_t i = 0; i < push_count_max; ++i) {
            iq.push(100 + i);
        }

        iq.push(end_data);  // t2が-1を受信したらt2のループ終了
    });

    uint32_t pop_count = 0;

    std::thread t2([&iq, &pop_count] {
        for (;;) {
            if (int v = iq.pop_ok(); v == -1) {
                break;
            }
            else {
                ++pop_count;
            }
        }
    });

    t1.join();  // スレッドの終了待ち
    t2.join();  // スレッドの終了待ち

    ASSERT_EQ(push_count_max, pop_count);
```

一般に条件変数には、[Spurious Wakeup](glossary.md#SS_17_5_16)という問題があり、std::condition_variableも同様である。

上記の抜粋である下記のコード例では[Spurious Wakeup](glossary.md#SS_17_5_16)の対策が行われていないため、
意図通り動作しない可能性がある。

```cpp
    //  example/stdlib_and_concepts/lock_ownership_wrapper_ut.cpp 127

    int pop_ng()
    {
        std::unique_lock<std::mutex> lock{mtx_};
        cv_.wait(lock);  // NG: Spurious Wakeup対策なし
                         // 起床時に条件を再確認しないため、
                         // q_.empty() が true のまま起床する可能性がある
        int v = q_.front();
        q_.pop();  // 条件未確認アクセス（危険）

        return v;
    }
```

下記のIntQueue::pop_ok()は、pop_ng()にSpurious Wakeupの対策を施したものである。

```cpp
    //  example/stdlib_and_concepts/lock_ownership_wrapper_ut.cpp 141

    int pop_ok()
    {
        std::unique_lock<std::mutex> lock{mtx_};
        cv_.wait(lock, [&q_ = q_] { return !q_.empty(); });  // waitの述語が true になるまで待機(Spurious Wakeup対策)
        // wait()の動作:
        // 1. 述語を評価してtrueならすぐreturn
        // 2. falseなら: unlock() → 通知待機 → 通知受信 → lock() → 述語再評価
        // 3. 述語がtrueになるまで2を繰り返す

        int v = q_.front();
        q_.pop();  // ここでは、q_.empty()は必ずfalse
        return v;
    }
```

### 16.5.3 std::scoped_lock <a id="SS_16_5_3"></a>
std::scoped_lockとは、複数のミューテックスを同時にロックするためのロックオブジェクトである。
C++17で導入され、デッドロックを回避しながら複数のミューテックスを安全にロックできる。

複数のミューテックスを扱う際、異なるスレッドが異なる順序でロックを取得しようとすると、
デッドロックが発生する可能性がある。下記の例では、2つの銀行口座間で送金を行う際に、
両方の口座を同時にロックする必要がある。

```cpp
    //  example/stdlib_and_concepts/lock_ownership_wrapper_ut.cpp 205

    class BankAccount {
    public:
        explicit BankAccount(int balance) : balance_{balance} {}

        void transfer_ng(BankAccount& to, int amount)
        {
            std::lock_guard<std::mutex> lock1{mtx_};     // 自分のアカウントをロック
            std::lock_guard<std::mutex> lock2{to.mtx_};  // 相手のアカウントをロック
            // NG: 異なるスレッドが異なる順序でロックを取得するとデッドロックの可能性

            if (balance_ >= amount) {
                balance_ -= amount;
                to.balance_ += amount;
            }
        }

        void transfer_ok(BankAccount& to, int amount)
        {
            std::scoped_lock lock{mtx_, to.mtx_};  // 複数のmutexを安全にロック
            // デッドロック回避アルゴリズムにより、常に同じ順序でロックを取得

            if (balance_ >= amount) {
                balance_ -= amount;
                to.balance_ += amount;
            }
        }

        int balance() const
        {
            std::lock_guard<std::mutex> lock{mtx_};
            return balance_;
        }

    private:
        mutable std::mutex mtx_{};
        int                balance_;
    };
```
下記の例では、2つのスレッドがそれぞれ逆方向の送金を同時に行う。
transfer_ok()の代わりにtransfer_ng()を使用した場合、デッドロックが発生する可能性がある。

```cpp
    //  example/stdlib_and_concepts/lock_ownership_wrapper_ut.cpp 254

    BankAccount acc1{1000};
    BankAccount acc2{1000};

    constexpr int transfer_amount = 100;
    constexpr int transfer_count  = 10;

    // スレッド1: acc1 → acc2 へ送金
    std::thread t1([&acc1, &acc2] {
        for (int i = 0; i < transfer_count; ++i) {
            acc1.transfer_ok(acc2, transfer_amount);
        }
    });

    // スレッド2: acc2 → acc1 へ送金
    std::thread t2([&acc2, &acc1] {
        for (int i = 0; i < transfer_count; ++i) {
            acc2.transfer_ok(acc1, transfer_amount);
        }
    });

    t1.join();
    t2.join();

    // 総額は変わらない
    ASSERT_EQ(acc1.balance() + acc2.balance(), 2000);
```

transfer_ng()がデッドロックを引き起こすシナリオは、以下のようなものである。

1. スレッド1が acc1.transfer_ng(acc2, 100) を呼び出し、acc1.mtx_ をロック
2. スレッド2が acc2.transfer_ng(acc1, 100) を呼び出し、acc2.mtx_ をロック
3. スレッド1が acc2.mtx_ のロックを試みるが、スレッド2が保持しているため待機
4. スレッド2が acc1.mtx_ のロックを試みるが、スレッド1が保持しているため待機
5. 互いに相手のロック解放を待ち続け、永遠に進まない（デッドロック）

<!-- pu:essential/plant_uml/mutex_deadlock.pu--><p><img src="data:image/png;base64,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" /></p>


下記のBankAccount::transfer_ok()は、std::scoped_lockを使用して前述したデッドロックを回避したものである。

```cpp
    //  example/stdlib_and_concepts/lock_ownership_wrapper_ut.cpp 225

    void transfer_ok(BankAccount& to, int amount)
    {
        std::scoped_lock lock{mtx_, to.mtx_};  // 複数のmutexを安全にロック
        // デッドロック回避アルゴリズムにより、常に同じ順序でロックを取得

        if (balance_ >= amount) {
            balance_ -= amount;
            to.balance_ += amount;
        }
    }
```

## 16.6 スマートポインタとオブジェクトの所有権 <a id="SS_16_6"></a>
この節では、スマートポインタとそれに密接な関係を持つオブジェクトの所有権について解説する。

### 16.6.1 スマートポインタ <a id="SS_16_6_1"></a>
スマートポインタは、C++標準ライブラリが提供するメモリ管理クラス群を指す。
生のポインタの代わりに使用され、リソース管理を容易にし、
メモリリークや二重解放といった問題を防ぐことを目的としている。

スマートポインタは通常、所有権とスコープに基づいてメモリの解放を自動的に行う。
C++標準ライブラリでは、主に以下の3種類のスマートポインタが提供されている。

* [std::unique_ptr](stdlib_and_concepts.md#SS_16_6_1_1)
    - [std::make_unique](stdlib_and_concepts.md#SS_16_6_1_2)
* [std::shared_ptr](stdlib_and_concepts.md#SS_16_6_1_3)
    - [std::make_shared](stdlib_and_concepts.md#SS_16_6_1_3_1)
    - [std::enable_shared_from_this](stdlib_and_concepts.md#SS_16_6_1_3_2)
    - [std::weak_ptr](stdlib_and_concepts.md#SS_16_6_1_4)
* [std::auto_ptr](stdlib_and_concepts.md#SS_16_6_1_5)

#### 16.6.1.1 std::unique_ptr <a id="SS_16_6_1_1"></a>
std::unique_ptrは、C++11で導入されたスマートポインタの一種であり、std::shared_ptrとは異なり、
[オブジェクトの排他所有](stdlib_and_concepts.md#SS_16_6_2_1)を表すために用いられる。所有権は一つのunique_ptrインスタンスに限定され、
他のポインタと共有することはできない。ムーブ操作によってのみ所有権を移譲でき、
スコープを抜けると自動的にリソースが解放されるため、メモリ管理の安全性と効率性が向上する。

#### 16.6.1.2 std::make_unique <a id="SS_16_6_1_2"></a>
[std::make_unique\<T\>(Args...)](https://cpprefjp.github.io/reference/memory/make_unique.html)は、
クラスTをダイナミックに生成し、そのポインタを保持するshared_ptrオブジェクトを生成する。

使用例については、「[オブジェクトの排他所有](stdlib_and_concepts.md#SS_16_6_2_1)」を参照せよ。

#### 16.6.1.3 std::shared_ptr <a id="SS_16_6_1_3"></a>
std::shared_ptrは、同じくC++11で導入されたスマートポインタであり、[オブジェクトの共有所有](stdlib_and_concepts.md#SS_16_6_2_2)を表すために用いられる。
複数のshared_ptrインスタンスが同じリソースを参照でき、
内部の参照カウントによって最後の所有者が破棄された時点でリソースが解放される。
[std::weak_ptr](stdlib_and_concepts.md#SS_16_6_1_4)は、shared_ptrと連携して使用されるスマートポインタであり、オブジェクトの非所有参照を表す。
参照カウントには影響せず、循環参照を防ぐために用いられる。weak_ptrから一時的にshared_ptrを取得するにはlock()を使用する。

##### 16.6.1.3.1 std::make_shared <a id="SS_16_6_1_3_1"></a>
[std::make_shared\<T\>(Args...)](https://cpprefjp.github.io/reference/memory/make_shared.html)は、
クラスTをダイナミックに生成し、そのポインタを保持するshared_ptrオブジェクトを生成する。

使用例については、「[オブジェクトの共有所有](stdlib_and_concepts.md#SS_16_6_2_2)」を参照せよ。

##### 16.6.1.3.2 std::enable_shared_from_this <a id="SS_16_6_1_3_2"></a>
`std::enable_shared_from_this`は、`shared_ptr`で管理されているオブジェクトが、
自分自身への`shared_ptr`を安全に取得するための仕組みである。

この`std::enable_shared_from_this`が存在しない場合に発生するであろう問題のあるコードを以下に示す。

```cpp
    //  example/stdlib_and_concepts/enable_shared_from_this_ut.cpp 7

    class A {
    public:
        void register_self(std::vector<std::shared_ptr<A>>& vec) { vec.push_back(std::shared_ptr<A>{this}); }
    };
```
```cpp
    //  example/stdlib_and_concepts/enable_shared_from_this_ut.cpp 17

    auto sp1 = std::make_shared<A>();  // Aのポインタを管理するshared_ptr(sp1)が作られる
                                       // sp1が管理するポインタを便宜上、sp1_pointerと呼ぶことにする

    std::vector<std::shared_ptr<A>> vec;

    sp1->register_self(vec);  // vecに登録されるのはsp1_pointerを管理するshared_ptrであるが、
                              // vecに保持された「sp1_pointerを管理するshared_ptr」は、
                              // sp1と個別に生成されたため、sp1とuseカウンタを共有しない

    // ここまで来ると、
    // * sp1がスコープアウトするため、sp1がsp1_pointerを解放する。
    // * vecがスコープアウトするため、vecが保持するshared_ptrが、sp1_pointerを解放する。

    // 以上によりsp1_pointer二重解放されるため、未定義動作につながる
```

std::enable_shared_from_thisを継承し、`shared_from_this()`メソッドを使用し、この問題を解決したコード例を以下に示す。

std::enable_shared_from_thisは、内部にweak_ptrメンバを持っている。shared_ptrでオブジェクトが初めて管理される際、
shared_ptrのコンストラクタがenable_shared_from_thisの存在を検出し、内部のweak_ptrに制御ブロックへの参照を設定する。

`shared_from_this()`メソッドはこの内部のweak_ptrをlock()することで、
元のshared_ptrと制御ブロックを共有する新しいshared_ptrを生成する。
これにより、同一オブジェクトへの複数のshared_ptrが正しく参照カウントを共有できる。

```cpp
    //  example/stdlib_and_concepts/enable_shared_from_this_ut.cpp 38

    class A : public std::enable_shared_from_this<A> {
    public:
        void register_self(std::vector<std::shared_ptr<A>>& vec) { vec.push_back(shared_from_this()); }
    };
```
```cpp
    //  example/stdlib_and_concepts/enable_shared_from_this_ut.cpp 48

    auto sp1 = std::make_shared<A>();  // Aのポインタを管理するstd::shread_ptr(sp1)が作られる
                                       // sp1が管理するポインタを便宜上、sp1_pointerと呼ぶことにする

    std::vector<std::shared_ptr<A>> vec;

    sp1->register_self(vec);  // shared_from_this()により、
                              // sp1と同じuseカウンタを共有する新しいshared_ptrが生成されvecに格納される。

    // スコープアウト時には参照カウントが正しく管理されているため、
    // 最後のshared_ptrが破棄されるまでオブジェクトは解放されない
```

**[使用上の注意点]**

1. コンストラクタ内での使用禁止  
   コンストラクタ内でshared_from_this()を呼び出してはならない。なぜなら、コンストラクタ実行時点ではまだshared_ptrによる管理が完了しておらず、内部のweak_ptrが初期化されていないためである。この場合、std::bad_weak_ptrエクセプションがスローされる。
2. shared_ptrでの管理が必須  
   オブジェクトがshared_ptrで管理されていない状態(例えばスタック上のオブジェクトや生のnew)でshared_from_this()を呼び出すと、std::bad_weak_ptr例外がスローされるか、未定義動作となる。
3. make_sharedの使用推奨  
   std::enable_shared_from_thisを継承したクラスのインスタンスは、必ずstd::make_sharedまたはshared_ptrのコンストラクタで生成する必要がある。

C++17以降では、`weak_from_this()`メソッドも提供されている。これはshared_from_this()と同様の仕組みだが、
weak_ptrを返すため[オブジェクトの循環所有](stdlib_and_concepts.md#SS_16_6_2_3)を避けたい場合に有用である。

#### 16.6.1.4 std::weak_ptr <a id="SS_16_6_1_4"></a>
std::weak_ptrは、スマートポインタの一種である。

std::weak_ptrは参照カウントに影響を与えず、[std::shared_ptr](stdlib_and_concepts.md#SS_16_6_1_3)とオブジェクトを共有所有するのではなく、
その`shared_ptr`インスタンスとの関連のみを保持するのため、[オブジェクトの循環所有](stdlib_and_concepts.md#SS_16_6_2_3)の問題を解決できる。

[オブジェクトの循環所有](stdlib_and_concepts.md#SS_16_6_2_3)で示した問題のあるクラスの修正版を以下に示す
(以下の例では、Xは前のままで、Yのみ修正した)。

```cpp
    //  example/stdlib_and_concepts/weak_ptr_ut.cpp 9

    class Y;
    class X final {
    public:
        explicit X() noexcept { ++constructed_counter; }
        ~X() { --constructed_counter; }

        void Register(std::shared_ptr<Y> y) { y_ = y; }

        std::shared_ptr<Y> const& ref_y() const noexcept { return y_; }

        // 自身の状態を返す ("X alone" または "X with Y")
        std::string WhoYouAre() const;

        // y_が保持するオブジェクトの状態を返す ("None" またはY::WhoYouAre()に委譲)
        std::string WhoIsWith() const;

        static uint32_t constructed_counter;

    private:
        std::shared_ptr<Y> y_{};  // 初期化状態では、y_はオブジェクトを所有しない(use_count()==0)
    };

    class Y final {
    public:
        explicit Y() noexcept { ++constructed_counter; }
        ~Y() { --constructed_counter; }

        void Register(std::shared_ptr<X> x) { x_ = x; }

        std::weak_ptr<X> const& ref_x() const noexcept { return x_; }

        // 自身の状態を返す ("Y alone" または "Y with X")
        std::string WhoYouAre() const;

        // x_が保持するオブジェクトの状態を返す ("None" またはY::WhoYouAre()に委譲)
        std::string WhoIsWith() const;

        static uint32_t constructed_counter;

    private:
        std::weak_ptr<X> x_{};
    };

    // Xのメンバ定義
    std::string X::WhoYouAre() const { return y_ ? "X with Y" : "X alone"; }
    std::string X::WhoIsWith() const { return y_ ? y_->WhoYouAre() : std::string{"None"}; }
    uint32_t    X::constructed_counter;

    // Yのメンバ定義
    std::string Y::WhoYouAre() const { return x_.use_count() != 0 ? "Y with X" : "Y alone"; }
    // 注: weak_ptrはbool変換をサポートしないため、use_count() != 0 で有効性を判定
    std::string Y::WhoIsWith() const  // 修正版Y::WhoIsWithの定義
    {
        if (auto x = x_.lock(); x) {  // Xオブジェクトが解放されていた場合、xはstd::shared_ptr<X>{}となり、falseと評価される
            return x->WhoYouAre();
        }
        else {
            return "None";
        }
    }
    uint32_t Y::constructed_counter;
```

このコードからわかるように修正版YはXオブジェクトを参照するために、
`std::shared_ptr<X>`の代わりに`std::weak_ptr<X>`を使用する。
Xオブジェクトにアクセスする必要があるときに、
下記のY::WhoIsWith()関数の内部処理のようにすることで、`std::weak_ptr<X>`オブジェクトから、
それと紐づいた`std::shared_ptr<X>`オブジェクトを生成できる。

なお、上記コードは[初期化付きif文](core_lang_spec.md#SS_15_9_4_3)を使うことで、
生成した`std::shared_ptr<X>`オブジェクトのスコープを最小に留めている。

```cpp
    //  example/stdlib_and_concepts/weak_ptr_ut.cpp 63
    std::string Y::WhoIsWith() const  // 修正版Y::WhoIsWithの定義
    {
        if (auto x = x_.lock(); x) {  // Xオブジェクトが解放されていた場合、xはstd::shared_ptr<X>{}となり、falseと評価される
            return x->WhoYouAre();
        }
        else {
            return "None";
        }
    }
```

Xと修正版Yの単体テストによりメモリーリークが修正されたことを以下に示す。

```cpp
    //  example/stdlib_and_concepts/weak_ptr_ut.cpp 82

    {
        ASSERT_EQ(X::constructed_counter, 0);
        ASSERT_EQ(Y::constructed_counter, 0);

        auto x0 = std::make_shared<X>();       // Xオブジェクトを持つshared_ptrの生成
        ASSERT_EQ(X::constructed_counter, 1);  // Xオブジェクトは1つ生成された

        ASSERT_EQ(x0.use_count(), 1);
        ASSERT_EQ(x0->WhoYouAre(), "X alone");  // x0.y_は何も保持していないので、"X alone"
        ASSERT_EQ(x0->ref_y().use_count(), 0);  // X::y_は何も持っていない

        {
            auto y0 = std::make_shared<Y>();

            ASSERT_EQ(Y::constructed_counter, 1);       // Yオブジェクトは1つ生成された
            ASSERT_EQ(y0.use_count(), 1);
            ASSERT_EQ(y0->ref_x().use_count(), 0);      // y0.x_は何も持っていない
            ASSERT_EQ(y0->WhoYouAre(), "Y alone");      // y0.x_は何も持っていないので、"Y alone"

            x0->Register(y0);                           // これによりx0.y_はy0と同じオブジェクトを持つ
            ASSERT_EQ(x0->WhoYouAre(), "X with Y");     // x0.y_はYオブジェクトを持っている

            y0->Register(x0);  // これによりy0.x_はx0と同じXオブジェクトを持つことができる
            ASSERT_EQ(y0->WhoIsWith(), "X with Y");     // y0.x_が持っているXオブジェクトはYを持っている
            
            // x0->Register(y0), y0->Register(x0)により Xオブジェクト、Yオブジェクトは相互参照できる状態となった
            ASSERT_EQ(X::constructed_counter, 1);       // 新しいオブジェクトが生成されるわけではない
            ASSERT_EQ(Y::constructed_counter, 1);       // 新しいオブジェクトが生成されるわけではない

            ASSERT_EQ(y0->WhoYouAre(), "Y with X");     // y0.x_はXオブジェクトを持っている
            ASSERT_EQ(x0->WhoYouAre(), "X with Y");     // x0.y_はYオブジェクトを持っている(再確認)
            ASSERT_EQ(y0->WhoIsWith(), "X with Y");     // y0が参照するXオブジェクトはYを持っている
            // 現時点で、x0とy0がお互いを相互参照できることが確認できた

            // weak_ptrを使用した効果によりXオブジェクトの参照カウントは増加しない
            ASSERT_EQ(x0.use_count(), 1);               // y0.x_はweak_ptrなので参照カウントに影響しない
            ASSERT_EQ(y0.use_count(), 2);               // x0.y_はshared_ptrなので参照カウントが2
            ASSERT_EQ(y0->ref_x().use_count(), 1);      // y0.x_の参照カウントは1
            ASSERT_EQ(x0->ref_y().use_count(), 2);      // x0.y_の参照カウントは2
        }  //ここでy0がスコープアウトするため、y0にはアクセスできないが、
           // x0を介して、y0が持っていたYオブジェクトにはアクセスできる

        ASSERT_EQ(x0->ref_y().use_count(), 1);  // y0がスコープアウトしたため、Yオブジェクトの参照カウントが減った
        ASSERT_EQ(x0->ref_y()->WhoYouAre(), "Y with X");  // x0.y_はXオブジェクトを持っている
    }  // この次の行で、x0はスコープアウトし、以下の処理が実行される:
       //   1. x0のデストラクタが呼ばれ、x0.y_の参照カウントがデクリメント
       //   2. x0.y_の参照カウントが1→0になり、保持していたYオブジェクトを解放する
       //   3. Yオブジェクトのデストラクタ内でy_.x_(weak_ptr)が破棄されるが、weak_ptrなのでXオブジェクトの参照カウントには影響しない
       //   4. x0本体のデストラクタが完了し、Xオブジェクトの参照カウントが1→0になり、Xオブジェクトも解放される

    // 上記1-4によりダイナミックに生成されたオブジェクトは解放されたため、下記のテストが成立する
    ASSERT_EQ(X::constructed_counter, 0);
    ASSERT_EQ(Y::constructed_counter, 0);
```

上記コード例で見てきたように`std::weak_ptr`を使用することで:

- 循環参照によるメモリリークを防ぐことができる
- 必要に応じて`lock()`でオブジェクトにアクセスできる
- オブジェクトが既に解放されている場合は`lock()`が空の`shared_ptr`を返すため、安全に処理できる

#### 16.6.1.5 std::auto_ptr <a id="SS_16_6_1_5"></a>
`std::auto_ptr`はC++11以前に導入された初期のスマートポインタであるが、異常な[copyセマンティクス](class_design.md#SS_8_3_2)を持つため、
多くの誤用を生み出し、C++11から非推奨とされ、C++17から規格から排除された。


---

### 16.6.2 オブジェクトの所有権 <a id="SS_16_6_2"></a>

オブジェクトの所有権とは、
「誰がそのオブジェクトの寿命（生成から破棄まで）を管理し、解放する責任を持つか」という概念である。
例えば、以下のようなコードはオブジェクトの所有権が不明確である。

```cpp
    //  example/stdlib_and_concepts/ambiguous_ownership_ut.cpp 11

    class A {
        // 何らかの宣言
    };

    class X {
    public:
        explicit X(A* a) : a_{a} {}
        A* GetA() { return a_; }

    private:
        A* a_;
    };

    auto* a = new A;
    auto  x = X{a};
    // aがxに排他所有されているのか否かの判断は難しい

    auto x0 = X{new A};
    auto x1 = X{x0.GetA()};
    // x0生成時にnewされたオブジェクトがx0とx1に共有所有されているのか否かの判断は難しい
```

[スマートポインタ](stdlib_and_concepts.md#SS_16_6_1)を用いることで、所有権の明確化、メモリリークや二重解放の防止を実現できる。

オブジェクトの所有権のスタイルは、以下の3つに分類できる。

- [オブジェクトの排他所有](stdlib_and_concepts.md#SS_16_6_2_1)
- [オブジェクトの共有所有](stdlib_and_concepts.md#SS_16_6_2_2)
- [オブジェクトの循環所有](stdlib_and_concepts.md#SS_16_6_2_3)


#### 16.6.2.1 オブジェクトの排他所有 <a id="SS_16_6_2_1"></a>
オブジェクトの排他所有や、それを容易に実現するための
[std::unique_ptr](https://cpprefjp.github.io/reference/memory/unique_ptr.html)
の仕様を説明するために、下記のようにクラスA、Xを定義する。

```cpp
    //  example/stdlib_and_concepts/unique_ptr_ownership_ut.cpp 7

    class A final {
    public:
        explicit A(int32_t n) noexcept : num_{n} { last_constructed_num_ = num_; }
        ~A() { last_destructed_num_ = num_; }

        int32_t GetNum() const noexcept { return num_; }

        static int32_t LastConstructedNum() noexcept { return last_constructed_num_; }
        static int32_t LastDestructedNum() noexcept { return last_destructed_num_; }

    private:
        int32_t const  num_;
        static int32_t last_constructed_num_;
        static int32_t last_destructed_num_;
    };

    int32_t A::last_constructed_num_ = -1;
    int32_t A::last_destructed_num_  = -1;

    class X final {
    public:
        // Xオブジェクトの生成と、ptrからptr_へ所有権の移動
        explicit X(std::unique_ptr<A>&& ptr) : ptr_{std::move(ptr)} {}

        // ptrからptr_へ所有権の移動
        void MoveFrom(std::unique_ptr<A>&& ptr) noexcept { ptr_ = std::move(ptr); }

        // ptr_から外部への所有権の移動
        std::unique_ptr<A> Release() noexcept { return std::move(ptr_); }

        A const* GetA() const noexcept { return ptr_ ? ptr_.get() : nullptr; }

    private:
        std::unique_ptr<A> ptr_{};
    };
```

以下に示した上記クラスの単体テストにより、オブジェクトの所有権やその移動、
std::unique_ptr、std::move()、[rvalue](core_lang_spec.md#SS_15_7_1_2)の関係を解説する。

```cpp
    //  example/stdlib_and_concepts/unique_ptr_ownership_ut.cpp 48

    // ステップ0
    // まだ、クラスAオブジェクトは生成されていないため、
    // A::LastConstructedNum()、A::LastDestructedNum()は初期値である-1である。
    ASSERT_EQ(-1, A::LastConstructedNum());     // まだ、A::A()は呼ばれてない
    ASSERT_EQ(-1, A::LastDestructedNum());      // まだ、A::~A()は呼ばれてない
```

```cpp
    //  example/stdlib_and_concepts/unique_ptr_ownership_ut.cpp 57

    // ステップ1
    // a0、a1がそれぞれ初期化される。
    auto a0 = std::make_unique<A>(0);           // a0はA{0}を所有
    auto a1 = std::make_unique<A>(1);           // a1はA{1}を所有

    ASSERT_EQ(1,  A::LastConstructedNum());     // A{1}は生成された
    ASSERT_EQ(-1, A::LastDestructedNum());      // まだ、A::~A()は呼ばれてない
```

<!-- pu:essential/plant_uml/unique_ownership_1.pu--><p><img src="data:image/png;base64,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" /></p>

```cpp
    //  example/stdlib_and_concepts/unique_ptr_ownership_ut.cpp 67

    // ステップ2
    // xが生成され、オブジェクトA{0}の所有がa0からxへ移動する。
    ASSERT_EQ(0, a0->GetNum());                 // a0はA{0}を所有
    auto x = X{std::move(a0)};                  // xの生成と、a0からxへA{0}の所有権の移動
    ASSERT_FALSE(a0);                           // a0は何も所有していない
```

<!-- pu:essential/plant_uml/unique_ownership_2.pu--><p><img src="data:image/png;base64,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" /></p>

```cpp
    //  example/stdlib_and_concepts/unique_ptr_ownership_ut.cpp 75

    // ステップ3
    // オブジェクトA{1}の所有がa1からxへ移動する。
    // xは以前保持していたA{0}オブジェクトへのポインタをdeleteするため
    // (std::unique_ptrによる自動delete)、A::LastDestructedNum()の値が0になる。
    ASSERT_EQ(1, a1->GetNum());                 // a1はA{1}を所有
    x.MoveFrom(std::move(a1));                  // xによるA{0}の解放
                                                // a1からxへA{1}の所有権の移動
                                                // MoveFromの処理は ptr_ = std::move(a1)
    ASSERT_EQ(0, A::LastDestructedNum());       // A{0}は解放された
    ASSERT_FALSE(a1);                           // a1は何も所有していない
    ASSERT_EQ(1, x.GetA()->GetNum());           // xはA{1}を所有
```
<!-- pu:essential/plant_uml/unique_ownership_3.pu--><p><img src="data:image/png;base64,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" /></p>

```cpp
    //  example/stdlib_and_concepts/unique_ptr_ownership_ut.cpp 89

    // ステップ4
    // x.ptr_はstd::unique_ptr<A>であるため、ステップ3の状態では、
    // x.ptr_はA{1}オブジェクトのポインタを保持しているが、
    // x.Release()はそれをrvalueに変換し戻り値にする。
    // その戻り値をa2で受け取るため、A{1}の所有はxからa2に移動する。
    std::unique_ptr<A> a2{x.Release()};         // xからa2へA{1}の所有権の移動
    ASSERT_EQ(nullptr, x.GetA());               // xは何も所有していない
    ASSERT_EQ(1, a2->GetNum());                 // a2はA{1}を所有
```

<!-- pu:essential/plant_uml/unique_ownership_4.pu--><p><img src="data:image/png;base64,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" /></p>

```cpp
    //  example/stdlib_and_concepts/unique_ptr_ownership_ut.cpp 100

    // ステップ5
    // a2をstd::move()によりrvalueに変換し、ブロック内のa3に渡すことで、
    // A{1}の所有はa2からa3に移動する。
    {
        std::unique_ptr<A> a3{std::move(a2)};
        ASSERT_FALSE(a2);                       // a2は何も所有していない
        ASSERT_EQ(1, a3->GetNum());             // a3はA{1}を所有
```

<!-- pu:essential/plant_uml/unique_ownership_5.pu--><p><img src="data:image/png;base64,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" /></p>

```cpp
    //  example/stdlib_and_concepts/unique_ptr_ownership_ut.cpp 110

        // ステップ6
        // このブロックが終了することで、std::unique_ptrであるa3のデストラクタが呼び出される。
        // これはA{1}オブジェクトへのポインタをdeleteする。
    }                                      // a3によるA{1}の解放
    ASSERT_EQ(1, A::LastDestructedNum());  // A{1}が解放されたことの確認
```

<!-- pu:essential/plant_uml/unique_ownership_6.pu--><p><img src="data:image/png;base64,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" /></p>


また、以下に見るようにstd::unique_ptrはcopy生成やcopy代入を許可しない。

```cpp
    //  example/stdlib_and_concepts/unique_ptr_ownership_ut.cpp 124

    auto a0 = std::make_unique<A>(0);

    // auto a1 = a0;                            // 下記のようなメッセージでコンパイルエラー
    //      unique_ptr_ownership_ut.cpp:125:15: error: use of deleted function ‘std::unique_ptr ...

    auto a1 = std::move(a0);                    // すでに示したようにmove生成は可能
    
    auto a2 = std::unique_ptr<A>{};

    // a2 = a1;                                 // 下記のようなメッセージでコンパイルエラー
    //      unique_ptr_ownership_ut.cpp:131:10: error: use of deleted function ‘std::unique_ptr ...

    a2 = std::move(a1);                         // すでに示したようにmove代入は可能

    //
    auto x0 = X{std::make_unique<A>(0)};

    // auto x1 = x0;                            // Xはstd::unique_ptrをメンバとするため、
                                                // デフォルトのcopyコンストラクタによる生成は
                                                // コンパイルエラー
    auto x1 = std::move(x0);                    // デフォルトのmove生成は可能

    auto x2 = X{std::make_unique<A>(0)};

    // x2 = x1;                                 // Xはstd::unique_ptrをメンバとするため、
                                                // デフォルトのcopy代入子の呼び出しは
                                                // コンパイルエラー
    x2 = std::move(x1);                         // デフォルトのmove代入は可能
```

以上で示したstd::unique_ptrの仕様の要点をまとめると、以下のようになる。

* std::unique_ptrはダイナミックに生成されたオブジェクトを保持する。
* ダイナミックに生成されたオブジェクトを保持するstd::unique_ptrがスコープアウトすると、
  保持中のオブジェクトは自動的にdeleteされる。
* 保持中のオブジェクトを他のstd::unique_ptrにmoveすることはできるが、
  copyすることはできない。このため、下記に示すような不正な方法以外で、
  複数のstd::unique_ptrが1つのオブジェクトを共有することはできない。

```cpp
    //  example/stdlib_and_concepts/unique_ptr_ownership_ut.cpp 162

    // 以下のようなコードを書いてはならない

    auto a0 = std::make_unique<A>(0);
    auto a1 = std::unique_ptr<A>{a0.get()};  // a1もa0が保持するオブジェクトを保持するが、
                                             // 保持されたオブジェクトは二重解放される

    auto a_ptr = new A{0};

    auto a2 = std::unique_ptr<A>{a_ptr};
    auto a3 = std::unique_ptr<A>{a_ptr};  // a3もa2が保持するオブジェクトを保持するが、
                                          // 保持されたオブジェクトは二重解放される
```

こういった機能によりstd::unique_ptrはオブジェクトの排他所有を実現している。

---

#### 16.6.2.2 オブジェクトの共有所有 <a id="SS_16_6_2_2"></a>
オブジェクトの共有所有や、それを容易に実現するための
[std::shared_ptr](https://cpprefjp.github.io/reference/memory/shared_ptr.html)
の仕様を説明するために、下記のようにクラスA、Xを定義する。

```cpp
    //  example/stdlib_and_concepts/shared_ptr_ownership_ut.cpp 7

    class A final {
    public:
        explicit A(int32_t n) noexcept : num_{n} { last_constructed_num_ = num_; }
        ~A() { last_destructed_num_ = num_; }

        int32_t GetNum() const noexcept { return num_; }

        static int32_t LastConstructedNum() noexcept { return last_constructed_num_; }
        static int32_t LastDestructedNum() noexcept { return last_destructed_num_; }

    private:
        int32_t const  num_;
        static int32_t last_constructed_num_;
        static int32_t last_destructed_num_;
    };

    int32_t A::last_constructed_num_ = -1;
    int32_t A::last_destructed_num_  = -1;

    class X final {
    public:
        // Xオブジェクトの生成と、ptrからptr_へ所有権の移動もしくは共有
        explicit X(std::shared_ptr<A> ptr) : ptr_{std::move(ptr)} {}

        // ptrからptr_へ所有権の移動
        void Move(std::shared_ptr<A>&& ptr) noexcept { ptr_ = std::move(ptr); }

        int32_t UseCount() const noexcept { return ptr_.use_count(); }

        A const* GetA() const noexcept { return ptr_ ? ptr_.get() : nullptr; }

    private:
        std::shared_ptr<A> ptr_{};
    };
```

下記に示した上記クラスの単体テストにより、
オブジェクトの所有権やその移動、共有、
std::shared_ptr、std::move()、[rvalue](core_lang_spec.md#SS_15_7_1_2)の関係を解説する。

```cpp
    //  example/stdlib_and_concepts/shared_ptr_ownership_ut.cpp 47

    // ステップ0
    // まだ、クラスAオブジェクトは生成されていないため、
    // A::LastConstructedNum()、A::LastDestructedNum()は初期値である-1である。
    ASSERT_EQ(-1, A::LastConstructedNum());     // まだ、A::A()は呼ばれてない
    ASSERT_EQ(-1, A::LastDestructedNum());      // まだ、A::~A()は呼ばれてない
```

```cpp
    //  example/stdlib_and_concepts/shared_ptr_ownership_ut.cpp 56

    // ステップ1
    // a0、a1がそれぞれ初期化される。
    auto a0 = std::make_shared<A>(0);           // a0はA{0}を所有
    auto a1 = std::make_shared<A>(1);           // a1はA{1}を所有
    ASSERT_EQ(1, a0.use_count());               // A{0}の共有所有カウント数は1
    ASSERT_EQ(1, a1.use_count());               // A{1}の共有所有カウント数は1

    ASSERT_EQ(1,  A::LastConstructedNum());     // A{1}は生成された
    ASSERT_EQ(-1, A::LastDestructedNum());      // まだ、A::~A()は呼ばれてない
```

<!-- pu:essential/plant_uml/shared_ownership_1.pu--><p><img src="data:image/png;base64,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" /></p>


```cpp
    //  example/stdlib_and_concepts/shared_ptr_ownership_ut.cpp 68

    // ステップ2
    // x0が生成され、オブジェクトA{0}がa0とx0に共同所有される。
    ASSERT_EQ(0, a0->GetNum());                 // a0はA{0}を所有
    ASSERT_EQ(1, a0.use_count());               // A{0}の共有所有カウントは1
    auto x0 = X{a0};                            // x0の生成と、a0とx0によるA{0}の共有所有
    ASSERT_EQ(2, a0.use_count());               // A{0}の共有所有カウント数は2
    ASSERT_EQ(2, x0.UseCount());
    ASSERT_EQ(x0.GetA(), a0.get());
```

<!-- pu:essential/plant_uml/shared_ownership_2.pu--><p><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAeoAAAGyCAIAAACk0hD3AAA5zklEQVR4Xu3dC3hTVb428FAuBQql0EGRi1gYceBjQBw4dXCO4mUEEXWOPjgofILICM8MF0G03wyCIIIVQRjudJSLVjlcDo5yLIgKIxRQZKBSQISCE6gWZFqChbaBXr7XLFjZrCQlTdqdrL3f35PHZ2XtlZW9wn+/WQmlOiqIiEhDDrWDiIh0wPgmItKSN77LiYgo6jG+iYi0xPgmItIS45uISEuMbyIiLTG+iYi0xPgmItIS45uISEuMbyIiLTG+iYi0xPgmItIS45uISEuMbyIiLTG+iYi0xPgmItIS45uISEuMbyIiLTG+iYi0xPgmItIS45uISEuMbyIiLTG+iYi0xPgmItIS45uISEuMbyIiLTG+iYi0xPgmItIS4zsUx44d69Gjx4QJE9QDRERmsUh8l5SUrDNYu3btzp075dHc3NwXfRw+fNgwQWX+/e9/Hzx4cP/+/dnZ2fv27cvKysLD+/Tp06pVKzHgxIkTGzdu3LNnz5WPIyKqQRaJbyRskyZNEhISmjdv3rp168aNG7ds2bKsrEwcRVLf72P37t1XzvETvA2oXeXl06dPd/iIj4/PyMgQR2vXri0677333gsXLqiPJyKqARaJb6OLFy+2b9/+5Zdflj0HAzh79qwc8/nnn+/atQvRj3cC3P39738/Y8YMcaigoODo0aNOpxO7+Ly8vNOnT//nf/7n8OHDcejUqVPNmjXDZr+oqOjDDz9Egn/22WdyTiKimmPB+F6yZElcXJxIYcB2+Ipts8G7774rxhw5cqRu3brr1q274YYbxo8fj562bdumpqbKOY0KCwsbNmyYnp4u7rrdbtHAw3/5y18i671DiYhqjNXie+/evchWEcHS95dNnTq1RYsW8i62zHLM6NGjb7755jfffPOJJ57ArrxWrVoffPCBYQ6v+fPnN2rUyLhzP3HiBHbrjz766JkzZwwDiYhqkKXie/fu3S1btkxKSsLue8OGDerh8vJnnnmme/fuaq/Ht99+u2DBgosXL6L9yiuv1KtXLz8/Xx1UXr5///6EhIQXX3xR9mzatKlz585+n46IqOZYJL5LS0vT0tKw7+7Tp8/58+exy65bt64SqXv27ElMTMQhY6eiuLgY2R0TEzN58mTl0Llz52bPnt2kSZO+ffvKv5/MycnBWwX65Q+94EyufBwRUY2wQnwXFBTccsstderUmTRpktg+w/jx4xGsu3btKvck70MPPYRQfvDBBxHuVzzY4Nlnn23evHmDBg2mTZtm7EdYDx48GMHduHFjpL/xZ0s++OAD5ft04xcyREQ1xwrxDfPmzTtw4ICxp6ysDGn+/fffi7vYm2/atMk4wFd6evqcOXNOnTqlHigvnzlzJmZwuVzqASKiCLFIfBMR2Q3jm4hIS4xvIiItMb6JiLTE+CYi0hLjm4hIS4xvIiItMb6JiLTE+CYi0pKl4jsxMVH5J+xEwUDlqMUUNFYdhSacqhMsFd94ReQqiIKHynG5XIWFhUVFRW63u0q/d4xVR6EJp+oE71SypQ7RBy8kCg0qx+l05uXl5efn43KS/wuOYLDqKDThVJ3gnUq21CH64IVEoUHlZGdnHzlyJDc3F9dSlX5tJKuOQhNO1QneqWRLHaIPXkgUGlROZmZmVlYWriXshrAVUmsrMFYdhSacqhO8U8mWOkQfvJAoNKicjIwMXEvYDeHzbJV+MzCrjkITTtUJ3qlkSx2iD15IFBpUzsqVKzdu3Lhr1y5shfz+f/ICYdVRaMKpOsE7lWypQ/TBC4lCE86FxKqj0IRTdYJ3KtlSh+gjei6klJSUzz//XO0NTjiPDZIJTxEkt9t96tQptdd04VxIrLogmfAUQbJA1QneqWRLHaIP0y6kkydP7t+/X+01wJksWrRI7Q1OOI8NUshPcdWFV9WUKVNwMgcPHlQPmCucC4lVF6SQn+KqC68qC1Sd4J1KttQh+jDtQoqLi6u8EEOu1IrwHhukkJ/iqgsP5J///Kfa5am0pKSkOnXqPP/888qhb775prCwUOmsOeFcSKy6IIX8FFddeCAWrjrBO5VsqUP0UXMX0pYtW5YvXy7ertPT0/FEjz/+OErqhx9+kGPOnz+/fv36VatW5eXlBV+pxpkF8dg9e/a8/fbbGRkZFy5ckIdycnLeeustYydGHjt27Msvv5w3b54cVlJSgprAmWDbIjurdHo4evjw4c2bN7/zzjtHjx4VnX4X7vcEjLZt23bHHXe0b99ePVBRgfkx4SOPPNKyZcvS0lLjodmzZ//sZz+bOXNmUVGRsb+GhHMhseoEVl1VhVN1gncq2VKH6KOGLqRRo0Y5PGrVqjVjxoy2bduKu4ACEmO+//77Dh06iM74+HjH5UoVPXIq5a4ysxyDshP90KNHj4sXL6J/1qxZMTExojM5OVlcS2iPHTsWD+/Xr594OEq8S5cuYhjOZOfOnRWBTy8QDGjVqpUYX69evXfffRedfhfu8DkBCWN69+6NAffdd9/u3buVozBo0KBOnTpt3brV4fkJKuOhs2fPTp48uUmTJtddd938+fPdbrfxaLVzhHEhOVh1rLqQOMKoOsE7lWypQ/ThqJkLqVGjRiNHjjxz5szixYtPnz5d4XndlUJ88sknmzVrhnLBsDFjxsgBouzkMOWu78xiTOPGjf/+979jC4CtEO5+9NFHuGxQdkOGDMF1snbtWnRiUyMGo9RQi7LURowY0bVrV+xNsrOzW7dufdttt1UEPr1AMADbkM8++8zlcv3hD39ISEhAbYl+5YG+J1Dh2a/97ne/w6G77rpr+/bthuFeuFQaNmyYmpqKP7h27dr1799fHVFRUVBQ8Je//AWvEq5hbADVw9XHEcaFZPwDrUa+teH74gf6Y/VUGavOD8tUneCdSrbUIfow1mg16tWrV5s2bbAXkB+1fOsJA1JSUkQbRe87wC/fmSs8k0+dOlW0sQPC3bS0tArPn8uGDRvwLAMGDEAnrj0xePjw4fKxcMMNNzz11FOLPO6//35snVDiVT09DECJi/aJEydwF0Um+n0vJOUEKjwfeLEz6tixIz6MK4ekJUuW4LETJ07EhHfeeWdsbCwuG3VQRcWPP/6IfRZG/vrXv1aPVZ9wLiRWXQWrLiThVJ3gnUq21CH6qKELCX/Ao0ePbtCgAT48FhcXV/irp7i4OHzMlHd9B/jlO3OFz2PlXYysXbv23XffPWzYMNmJxsKFC+VgwObCcSXsSqp6esYB586dw13syJR+OVI5AQGXEC5jXE4PPfSQ379BuvXWW684S4djwYIFxgG4hKZNm4btG3ZzeFLjt7HVzhHGheRg1bHqQuIIo+oE71SypQ7Rh6NmLiTxAW3fvn2Yf/Xq1RX+6qlbt24PPPCAaOPTou8Av3xnrvCZXN5t0qTJhAkT0Dh69Kjs9H0ifIZdsWKFaJeVlYm/7anq6WHAM888I9oZGRm4K35i1/eBvj1GO3fuxCdZjBk8eLCx/+uvv1YeeMstt3Tv3l3e3bRpEy6ha6+9dvbs2SUlJbK/hjjCuJAcrDpWXUgcYVSd4J1KttQh+nDUwIW0bdu25s2bjx8/fuTIkQ7PF4IVnl1P7969X3rpJfHXO4DaFeUyefJkVICx0I1nZbzrd2Yxxu+F1KlTp86dO7/22mtoYH+BPYLvYFi2bBk2VmPGjMHn0J49e7Zo0QIbikCnF4jD8/daTz/99CuvvIIZ/uM//qPcUyu+C7/qVBWen3N44oknjD3PPfcc9nTGn6CYMWMGppI/3osTnj59OrZgckCNcoRxIRn/fKuL39rwffED/bH+VGSsOktXneCdSrbUIfowlmx1cblcqKemTZtiGzJ27FjROWnSJHxavOmmmw4cOCBHohRatWqFMh06dCgGX/VC8juzGOP3QsJOpGPHjnjeIUOGoJrF37n7rWP0dOjQoX79+vh0vHXrVtHp9/QCwbR4iqSkpEaNGvXt2/fEiROi33fhfk+gcqWlpbg477nnHmPn8ePHcekiVoydpgnnQmLVCay6qgqn6gTvVLKlDtFHTVxI1rbIh/gIHMLlobVwLiRWXVWpNceqq3rVCd6pZEsdog9eSFXl2ZZd4dprrxX9vJCC5GDVVZFScg5WXdWrTvBOJVvqEH04eCFVk+HDh8vPv3YQzoXEqqsurDq1tq7GO5VsqUP0wQuJQhPOhcSqo9CEU3WCdyrZUofogxdSMA4cOJCenr5+/Xr5M78UzoXEqgtGQUHBihUrjH/pSuFUneCdSrbUIfrghVQ5vEQjRoxwXJaUlISiUQfZUjgXEquuctgo9O3bt379+g6bfbV9VeFUneCdSrbUIfrghWTk+4vi/va3v+ElevXVV7EV2rFjR9u2bW+//fYrH2RT4VxIrDoj36rDpnvgwIFTp05lfCvCqTrBO5VsqUP0wQtJ8vuL4nr27NmrVy85Zs2aNTh66NAh78PsKpwLiVUn+a06Aa8q41sRTtUJ3qlkSx2iD15IQqBfFBcfHz958mQ57NSpUzj03nvveR9pV+FcSKw6IVDVCYxvX+FUneCdSrbUIfrghSSV+/tFcbGxsXPmzJFjSkpKcGj58uXeh9lVOBcSq04q91d1AuPbVzhVJ3inki11iD54IUl+f1FcUlLSuHHj5JjDhw/j0KZNm7wPs6twLiRWneS36gTGt69wqk7wTiVb6hB98EKS/P6iuKFDh7Zq1Ur+Rp4XXnihYcOGLpfL+EB7CudCYtVJfqtOYHz7CqfqBO9UsqUO0QcvJMnvL4rLzs6uX79+165dU1NTR4wYERMTE6lf1hNtwrmQWHWS36oTGN++wqk6wTuVbKlD9MELSfL7i+IqPL9Fs0ePHrGxsS1btsTuW/4GTpsL50Ji1UmBqq6C8e1POFUneKeSLXWIPnghUWjCuZBYdRSacKpO8E4lW+oQffBCotCEcyGx6ig04VSd4J1KttQh+uCFRKEJ50Ji1VFowqk6wTuVbKlD9MELiUITzoXEqqPQhFN1gncq2VKH6IMXEoUmnAuJVUehCafqBO9UsqUO0QcvJApNOBcSq45CE07VCd6pZEsdog9eSBSacC4kVh2FJpyqE7xTyZY6RB+8kCg04VxIrDoKTThVJ3inki11iD54IVFowrmQWHUUmnCqTvBOJVvqEH0kJiY6iKouLi4u5AuJVUehCafqBEvFN7hcLqfTmZ2dnZmZmZGRsdLGHJ73dgoSqgU1g8pB/aCK1MKqFKtOYtVVSThVV269+C4sLMzLy8NbWVZWFl6XjTaGC0ntosBQLagZVA7qB1WkFlalWHUSq65Kwqm6cuvFd1FRET6D5Obm4hXBe9ouG8OFpHZRYKgW1AwqB/WDKlILq1KsOolVVyXhVF259eLb7XbjTQyvBd7N8HnkiI3hQlK7KDBUC2oGlYP6QRWphVUpVp3EqquScKqu3HrxXVpailcB72N4OVwuV76N4UJSuygwVAtqBpWD+kEVqYVVKVadxKqrknCqrtx68U0SLiS1i6iGserMxPi2LF5IZD5WnZkY35bFC4nMx6ozE+PbsnghkflYdWZifFsWLyQyH6vOTIxvy+KFROZj1ZmJ8W1ZvJDIfKw6MzG+LYsXEpmPVWcmxrdl8UIi87HqzMT4tixeSGQ+Vp2ZGN+WxQuJzMeqMxPj27J4IZH5WHVmYnxbFi8kMh+rzkyMb8vihUTmY9WZifFtWbyQyHysOjMxvi2LFxKZoEuXLo4AcEgdTdWK8W1ZDsY31bzU1FQ1ti/DIXU0VSvGt2U5GN9U85xOZ0xMjJrcDgc6cUgdTdWK8W1ZDsY3maJXr15qeDsc6FTHUXVjfFuWg/FNpkhLS1PD2+FApzqOqhvj27IcjG8yRUFBQWxsrDG7cRed6jiqboxvy2J8k2kefvhhY3zjrjqCagDj27IY32SatWvXGuMbd9URVAMY35bF+CbTFBcXN23aVGQ3GrirjqAawPi2LMY3mWnYsGEivtFQj1HNYHxbFuObzLR582YR32iox6hmML4ti/FNZiorK2vjgYZ6jGoG49uyGN9kshQPtZdqDOPbshjfZLKvPNReqjGMb8tifBNZG+PbshjfRNbG+LYsxjeRtTG+LYvxTWRtjG/LYnwTWRvj27IY30TWxvi2LMY3kbUxvi2L8U3mi0uIE/903jISExPVRUYNxrdlORjfZDpU3ZKjS6x0w4pcLldhYWFRUZHb7S4tLVXXHDmMb8tifJP5LBnfTqczLy8vPz8fIY4EV9ccOYxvy2J8k/ksGd/Z2dlHjhzJzc1FgmMPrq45chjflsX4JvNZMr4zMzOzsrKQ4NiDYwOurjlyGN+Wxfgm81kyvjMyMpDg2IM7nU6Xy6WuOXIY35bF+CbzWTK+V65cuXHjxl27dmEDnp+fr645chjflsX4JvMxvs3E+LYsxjeZr3rje8GhBTN3zfTtX3xk8dzsub798lHzD8z37Q/txvimCGB8k/mqN74feOYBTDj5o8nGzv5/6V+nXp123drJntl7Zj8580k5DO2Y2jEYUEnEB39jfFMEML7JfNUY34tzFv+szc8QxL2f7m3sbxjfsPfwSz1/+tufOvfqXDe2Lp534NSBcsz0z6aj5w9z/+A7bVVvjG+KAMY3ma8a43vcO+Mw2y19bkm4NmHR4UWy35jU2GgnP5T80LiHlPhWhoVzY3xTBDC+yXzVGN/Jv0u+7ufXjf/v8Zhz1NJRst83l6dunurb6dsT2o3xTRHA+CbzVVd8//Wrv9ZrUO/h5x8WX6H8qu+vRP+8/fPwFNh0Gwf7je+69ev2/0t/35mremN8UwQwvsl81RXfg6YNwlT3j7wfoXzTrTfVqVdn9p7Z6L/9sdsbxjecvnW6cbDf+E5+KDnh2oRXd7zqO3mVboxvigDGN5mvuuK7Xbd2jis9NuUx9D849sHadWpPyphkHOw3vhH6rX/R+vV/vu47eZVuDsY3mc/B+CbTOaojvqdsmqLE8fX/5/q2v2yLxsJvFuLQE6lPGMf7jW+k/IAXBxh7QrsxvikCGN9kvmqJ73v/cG9M7ZiZX3r/wc4j/+8RzPzixheX+Ps7Sb/x7dsT2o3xTRHA+CbzhR/fiw4vim8e3/G2jsbO1MzUWrVqIdaX+Mtlxjfj22oY32S+8OP7qre4hLg7n7hzwdcLfA+JG94AJn44EWcyfP5w36NVvTG+KQIY32Q+E+J74MsDG8Y3bNv5p6/C/d4GzxgcUzum4286zj9YDb/5hPFNEcD4JvOZEN/iZvx3mMptcc5i3Hz7Q7sxvikCGN9kPtPi27Qb45sigPFN5mN8m4nxbVmMbzIf49tMjG/LYnyT+RjfZmJ8Wxbjm8zH+DYT49uyGN9kPsa3mRjflsX4JvMxvs3E+LYsxjeZj/FtJsa3ZTG+yXyMbzMxvi2L8U3mY3ybifFtWYxvMh/j20yMb8tifJP5GN9mYnxbFuObzMf4NhPj27IY32Q+xreZGN+Wxfgm8zG+zcT4tizGN5mP8W0mxrdlMb7JfIxvMzG+LYvxTeZjfJuJ8W1ZjG8yH+PbTIxvy2J8k/kY32ZifFsW45vMl5iY6LCWuLg4xjeZzcH4pkhwuVxOpzM7OzszMzMjI2Ol/rAKrAUrwrqwOnXBkcP4tizGN0VEYWFhXl4eNqpZWVlIvY36wyqwFqwI68Lq1AVHDuPbshjfFBFFRUX5+fm5ubnIO+xYd+kPq8BasCKsC6tTFxw5jG/LYnxTRLjdbmxRkXTYqzqdziP6wyqwFqwI68Lq1AVHDuPbshjfFBGlpaXIOOxSEXYulytff1gF1oIVYV1YnbrgyGF8Wxbjm8jaGN+WxfgmsjbGt2UxvomsjfFtWYxvImtjfFsW45vI2hjflsX4JrI2xrdlMb6JrI3xbVmMbyJrs1R8W++3nWFF6iKD5mB8E1mapeIbgSVXYQ1YUcj/4ovxTWRt3qCQLXWIPiwZ3yH/vgXGN5G1eYNCttQh+rBkfIf8284Y30TW5g0K2VKH6MOS8R3y7xpmfBNZmzcoZEsdog9LxnfI/6cPxjeRtXmDQrbUIfqwZHyvDPX/s8f4JrI2b1DIljpEH4xvI8Y3kbV5g0K21CH6YHwb2Se+S0tLf/zxR7W3UiUlJefPn1d7ibTiDQrZUofow+T4PnDgQHp6+vr164uLi9Vj1UTH+N6/f//bb7/9wQcfVOnnZPz6+OOPFy5cePToUdnjdruXLFmybNmysrIy0TNz5szY2Nhf//rXcowv31NasWJF7dq18aiq5j5R9PAGhWypQ/RhWnzjuUaMGOG4LCkpCdmqDqoOesU3IlV5WQ4fPqwOqgrEbsOGDbt3737hwgXR8+c//xkzL168WI5JSEhISUmRdxWVnNKxY8ccnpf3ykcQacMbFLKlDtGHowbie/Xq1UuXLi33vFLYqS1atGj79u1/+9vf8FyvvvpqQUHBjh072rZte/vtt6uPrA4iX6IwvletWvXmm2+KLfDZs2exR87MzExLS8OTpqam4jzxKomXRX1kFYmXetKkSWjjKbBlfuyxx4wDcBTPLtp4ibCt/vDDD+W/b6r8lIyPJdKONyhkSx2ij5qI73feeQfTIkTQHjVqVFxcXE5OTs+ePXv16iXHrFmzBmMOHTrkfVg1idr4Tk9Px/wIR7TFy4LTEy+LHIN3Poz5+uuvvQ8zHLrjSo8//rg66LKBAwfWqVPn448/bteuXYcOHfBuYTwqI3jmzJkxMTEOj+TkZJHglZ8S45u05g0K2VKH6KMm4ht+97vfNWvW7H//93+RDvPmzUNPfHz85MmT5YBTp07hqd977z3vY6pJ1MY3iJdl/fr1eFnmzp2LHrwsL774ohxw8uRJnMO6deu8j7lsy5YtY640depUddBl+NBz4403Yt9dv379vXv3Gg+dO3cOT7F8+XKE9aBBg4YMGYI/C/Fu+sEHH5Rf7ZQaNGiA0JdHifTiDQrZUofoo4biG9d8YmIiQgqbxHLPSxYbGztnzhw5oKSkRISI9zHVJJrjOy8vT74s4lsUvCyzZ8+WA4qLi3EOy5Yt8z7mstOnT++70jfffKMOMhg5ciSmuvnmmy9evGjsHz58eEJCwrffflvu+Zo7IyMjJSVlwIABGLxo0aLyq50S9vWtWrU6ceKEHECkEW9QyJY6RB81FN/w29/+FpNPmzZN3E1KSho3bpw8evjwYRzdtGmT7Kku0RzfIF6Wl19+WdwVL4s8ikTG0Y8++kj2SK+//rrjSu3bt1cHXbZhw4ZatWrdddddGPbnP//ZeGjKlCl169b96quv0B49ejR26HffffewYcMcl78VqfyU7rzzzi5duuC9RA4g0og3KGRLHaIPR83EN7bVmPm2227DZ20kNXqGDh2KXRs+uYsBL7zwQsOGDV0u1xUPqw6OKI5v7GHlyyL2zuJlkb+YRbwsZ86cueJhHvhAs+tK2ICrgzy+++675s2bd+vWze12Dx48GDmONJdH0YlzeOONN9Bu0qTJhAkT0MjJyZHxXfkpIfr/+te/XpqLSDfeoJAtdYg+aiK+jx8/jlx47LHHzp4927JlS6QVPqRnZ2fXr1+/a9euqampI0aMiImJGT9+vPrI6hC18e10OsXLgjct8bKUlpYigsXL8sorr8iXRX1kVWDOXr16xcbG4gUv9/yIS7t27ZDmubm5coxM6k6dOnXu3HnGjBloIOXFZ4LKT0k+lkhH3qCQLXWIPqo9vjHnPffck5CQgN0i7q5btw5PMWvWLLS3bNnSo0cPJAvCC3u6ixcvqg+uDtEZ33gDEy9LXl4e7v7P//wPnkv8HeDmzZuNL4v8ee3QTJo0CTMjkWWP+NnBO+64Q34JLiN4586dHTt2xOZ6yJAhvXv37tevnxhQySkxvklr3qCQLXWIPqo9viMuOuM7qjRr1mzUqFHFxcXqgUoh/bOysvASrV69Wj1GpAlvUMiWOkQfjG8jm8T3okWL8DngV7/6lXqgUkuXLq1Tp85vf/vb8P9lP1GkeINCttQh+mB8G9kkvgXlBwqvqsxD7SXSijcoZEsdog/Gt5Gt4pvIhrxBIVvqEH0wvo0Y30TW5g0K2VKH6IPxbcT4JrI2b1DIljpEH4xvI8Y3kbV5g0K21CH6YHwbMb6JrM0bFLKlDtEH49uI8U1kbd6gkC11iD4SExMd1hIXF8f4JiK/LBXf4HK5nE5ndnZ2ZmZmRkbGymri8OyCIwKrwFqwIqwLq1MXHBjjm8jarBbfhYWFeXl52KhmZWUh9TZWE0Sh2mUWrAJrwYqwLvmb84LB+CayNqvFd1FRUX5+fm5uLvIOO1bxy0jDhyhUu8yCVWAtWBHWVaV/4c34JrI2q8W32+3GFhVJh72q0+k8Uk0QhWqXWbAKrAUrwrrk/4E3GIxvImuzWnyXlpYi47BLRdi5XK78aoIoVLvMglVgLVgR1oXVqQsOjPFNZG1Wi+8aomMU6njORBQ8xndQdIxCHc+ZiILH+A6KjlGo4zkTUfAY30HRMQp1PGciCh7jOyg6RqGO50xEwWN8B0XHKNTxnIkoeIzvoOgYhTqeMxEFj/EdFB2jUMdzJqLgMb6DomMU6njORBQ8xndQdIxCHc+ZiILH+A6KjlGo4zkTUfAY30HRMQp1PGciCh7jOyg6RqGO50xEwWN8B0XHKNTxnIkoeIzvoOgYhTqeMxEFj/HtX5cuXRwB4JA6OjroeM5EFDLGt3+pqalqBF6GQ+ro6KDjORNRyBjf/jmdzpiYGDUFHQ504pA6OjroeM5EFDLGd0C9evVSg9DhQKc6LproeM5EFBrGd0BpaWlqEDoc6FTHRRMdz5mIQsP4DqigoCA2NtaYg7iLTnVcNNHxnIkoNIzvyjz88MPGKMRddUT00fGciSgEjO/KrF271hiFuKuOiD46njMRhYDxXZni4uKmTZuKHEQDd9UR0UfHcyaiEDC+r2LYsGEiCtFQj0UrHc+ZiKqK8X0VmzdvFlGIhnosWul4zkRUVYzvqygrK2vjgYZ6LFrpeM5EVFWM76tL8VB7o5uO50xEVcL4vrqvPNTe6KbjORNRlTC+iYi0xPgmItIS45uISEuMbyIiLTG+iYi0xPgmItIS45uISEuM76DUqxcv/hm6ZSQmJqqLJCKtML6Dgrzr3/9jK92wIpfLVVhYWFRU5Ha7S0tL1TUTUXRjfAfFkvHtdDrz8vLy8/MR4khwdc1EFN0Y30GxZHxnZ2cfOXIkNzcXCY49uLpmIopujO+gWDK+MzMzs7KykODYg2MDrq6ZiKIb4zsolozvjIwMJDj24E6n0+VyqWsmoujG+A6KJeN75cqVGzdu3LVrFzbg+fn56pqJKLoxvoPC+CaiaMP4Dkr1xvdjj306bNhnvv2PPvrJ//2/m3375aMGDvzUtz+0G+ObSHeM76BUb3yvWnUUr/Mzz+wwdq5Y8c2FC2XffOOSPWPH7pg7Nzs1de/jj/+U2vPm7S8rK8eASiI++Bvjm0h3jO+gVGN8P/rox6dOFZWWlv/97/8y9p87d/Hvf/9Wjtm06YT8E8H4UaO2o/+Pf8zE3dmz9/lOW9Ub45tIdzIiGN+Vqcb4njx5N17kzz8/VVBQ8vvffyL70ZmW9rVoL158EHfT0w8PGfKPCRN2/fBD8cGDBb7Dwrkxvol0J0Ob8V2ZaozvrVu/P3Hi3KRJX+Klnj59j+w35vKhQ679+y/lNW6zZn2Fo2PG/LQBNw4L58b4JtKdDG3Gd2WqK76feGJLSUlpevqRRx/9+OTJoh07Tor+QYM245WfP3+/uFtUdHH16qPyUcOGfYajM2Zkoe12l61Y8Y3vzFW9Mb6JdMf4Dkp1xfeSJT99K7J27THsoLG/vnChbMiQf6B/06bcc+cu/vGP28Qw9C9b5s3oxx//tOJyuG/dmpefXzJ8+Fbfyat0Y3wT6Y7xHZTqiu/Dh13ydRbeeOOnb0L++79zSkvLn312pxh26lTR+vVO+ajRo7dj5NSp/0Qbof+vfxUOHfpT6IdzY3wT6U7GCOO7MtUS3888s6Piym+ujx37MSfnLBoDBnyCQwsXHhD9mzd/hy32oEGXfkAQu/WSktLBg7egjZRfuvSQ7+RVvTG+iXTH+A5KtcT3++//q6ys/KmnvP9g5+23D+MFHzfupx8ArzAk+7hxOy9cKPvXv35MTz+yadMJnMAHH1z6KUPjsHBujG8i3cnQZnxXJvz4/v3vPzlzxr1vX76xc8SIbfgjENGs5PLkybuxMUeIFxSUYPeN7bnoZ3wTkcD4Dkr48X3VW2HhhYyM4+IfWPq94Q1g/Pid+AOaNesr36NVvTG+iXTH+A6KCfGdlnbw3LmLR4/+9FW439uCBQdKS8u/+iq/kogP/sb4JtId4zsoJsS3uBn/HaZye/TRn26+/aHdGN9EumN8B8W0+Dbtxvgm0h3jOyiMbyKKNozvoDC+iSjaML6DwvgmomjD+A4K45uIog3jOyiMbyKKNozvoDC+iSjaML6DwvgmomjD+A4K45uIog3jOyiMbyKKNozvoDC+iSjaML6DwvgmomjD+A4K45uIog3jOyiMbyKKNozvoDC+iSjaML6DwvgmomjD+A4K45uIog3jOyiMbyKKNozvoDC+iSjaML6DwvgmomjD+A5KYmKiw1ri4uIY30RaY3wHy+VyOZ3O7OzszMzMjIyMlfrDKrAWrAjrwurUBRNRdGN8B6uwsDAvLw8b1aysLKTeRv1hFVgLVoR1YXXqgokoujG+g1VUVJSfn5+bm4u8w451l/6wCqwFK8K6sDp1wUQU3RjfwXK73diiIumwV3U6nUf0h1VgLVgR1oXVqQsmoujG+A5WaWkpMg67VISdy+XK1x9WgbVgRVgXVqcumIiiG+ObiEhLjG8iIi0xvomItMT4JiLSEuObiEhLjG8iIi0xvomItMT4JiLSEuObiEhLjG8iIi0xvomItMT4JiLSEuObiEhLjG8iIi0xvomItMT4JiLSEuObiEhLjG8iIi0xvomItMT4JiLSEuObiEhLjG8iIi1ZKr5ffPFFhwHu8iiP8iiPVn5UX5aKbyIi+2B8ExFpifFNRKQlxjcRkZYY30REWmJ8ExFpifFNRKQlxjcRkZYY30REWmJ8ExFpifFNRKQlxjcRkZYY30REWmJ8X5KYmGj8nWREmkIl27Cqjau2D8b3JagA+QoQ6QuV7HK5CgsLi4qK7FPVxlW73e7S0lL1Crci7/JlSx1iD/YpdLI2VLLT6czLy8vPz7dPVRtXjRBHgqtXuBV5ly9b6hB7sE+hk7WhkrOzs48cOZKbm2ufqjauGgmOPbh6hVuRd/mypQ6xB/sUOlkbKjkzMzMrKwtZZp+qNq4ae3BswNUr3Iq8y5ctdYg92KfQydpQyRkZGcgy7EbtU9XGVTudTpfLpV7hVuRdvmypQ+zBPoVO1oZKXrly5caNG3ft2mWfqjauGhvw/Px89Qq3Iu/yZUsdYg/2KXSyNsY349t2Iljobrf71KlTai9Vt5SUlM8//1ztrRlz585dtWrVpk2b1AM1j/HN+LadCBb6lClT8OwHDx5UDwTwyCOPhJkLJ0+e3L9/v9J5/vz5jIyMpUuXfvjhh4WFhcrRMPl9xpCFNhte5EWLFok2GsuWLSs3XACi88CBA8ae0CxZsuSaa67BK9m8efPTp0+rh2uY5eO7oKBgxYoVyp8U4/sSdYg9RKrQ8dRJSUl16tR5/vnn1WMBGGMoNHFxccoMiGwkjuOyRo0aId2MA8Lk+4zhCG024+smljl9+vRAA0LmcrmaNm2alpaGdseOHSdMmKCOqGHGIItUVdeQ9evX9+3bt379+r5/UsZVM75tJ1KFvnnzZjw1NtQtW7YsLS1VD/vjW7tSTk7OW2+9hU30hQsXZOeWLVuWL18ud/fp6emY4fHHH8ckP/zwA3r27t0bGxvbp0+fffv2Yd+9e/fu3r1733bbbdjmVHi+2/nkk09WrVr13XffyTkrPHtVPN2ePXvefvvtqj4jGseOHfvyyy/nzZsn7ho3U8pdnAA+bWCS48ePV/ibTSgpKcHVi/PE3lx24iMFrnl05uXlKfHdunXr2rVrf/rpp3KwHBDofND44osv3nnnHbzI4qfTMPP7779fVFQkB7/++uuI7+LiYrTx9oA3RXnIHBaOb2y6Bw4cOHXqVN9LgPF9iTrEHiJV6IMGDerUqdPWrVsdnp98Ep0ODznG967f+J41a1ZMTIwYnJycLPJ01KhRoqdWrVozZsxAT9u2bUUPIEDR8/DDD7dr104kjuLf//539+7dxWDsedetWycPoQdnLqfq0aPHxYsXK4J7RjTGjh2LAf369RN3jSsy3j19+nS3bt3EY+vVq4cT8J0NkONdunQRnfHx8Tt37kTn999/36FDB9npuDK+kbPXXXfdtddeK9+W5ADjSKUfn5PEhC1atJDPKNcOd999N96MRXvbtm04GsL3POFwWDe+BfHz7Izvcsa3FJFCP3v2bMOGDVNTU3ECCND+/fuLfhEKcpjvXd/4RljjnWDIkCEIsrVr12IMdp3ob9So0ciRI8+cObN48WL5PawyQ2JiYqCvbv74xz8i+LZv344cf+CBBzDS5XKJQ5ikcePGYu+JDTjufvTRRxXBPSPuIjrxpoWdtd+j8u6IESMSEhJwTWJdSEZsun3Hi2Fdu3bFjj47Oxvbanx0QOeTTz7ZrFkzfJjAyYwZM8b4KLTT0tLw0Qcb8N/85jcifOWAQOeDxs9//nOkAz4NoI33BqfTiTddtBEcYjDWNWXKFNHG8nHovffek1OZwMH4ZnzbTUQKfcmSJXjeiRMnohbvvPPO2NhY8X1F5XxrV8AqNmzYkJKSMmDAAIxBeqKzV69ebdq0effdd43fzCgz1K1bFzt3edfo+uuvHz9+vGiLy0bmFNr4GCvaiD+HJxArgntG3B0+fHglR+Vd4wmUlJT4DhBuuOGGp556apHH/fffj08heGPAaeDVEAPw9mZ8lHx9Xn75ZbSfffZZtBHlV43vOXPmoFFWVob27NmzZVusvcLzYs6dO1e0xZO++eablyYyhYPxzfi2m4gU+q233uq40oIFC9RBPnxrVxg9ejQCCFvUYcOGyTF4P0B/gwYNkpOT5dcjygzY+CP75N0KTw2I8I2Li5PJfu7cOTwQG21xV5mkSs+IuwsXLjTe9TtVxZUnIPm+AvgQc+kVvCwnJ0d5rPFRso2V9u3bF3fxztekSZOrxrfvDEob+335N6LY9ePQqlWrxF1zOBjfjG+7Mb/Qv/76a6UKb7nllu7duxuG+OdbuwLSR/ycw9GjR+UY8e3Evn370LN69WoxUpnhueeeq1evHsbInhkzZtx44425ubk333zzf/3Xf4lO8S2B/NFpZZIqPaNyF+H76quvijZi1HgUr8mDDz4o2gcPHtyxY0eFz8Oha9euK1asEG1sh8VfaXbr1u2BBx4Qnbt37zY+ytjGpX69B7bwojPQ+QSaQTlhvH2Ktvhn69u3bxd3zeFgfDO+7cb8QkdoYrNs/NkJhKbD8zddDg/Z73tX/NyFsGbNGtHfqVOnzp07v/baa2jUqlVr2rRp27Zta968+fjx40eOHOm4/N10hWdL27t375deekl853v27Fk8sHHjxmPHjp0zZ86jjz6KwSL4li5divaTTz6J2a655pqePXuWXy4a5RISd4N8RuWxd911V4sWLZCYeCBGGo+Kb9UHDhyIo61bt8bS8LFAmQ2WLVuG/f6YMWNSU1Nxkpjtxx9/RKDjsYMHD548eTI2xcZplRP44osv8AYmOwOdT6AZjO2UlBR8mhHtN954o379+vI7H3M4GN+Mb7sxudCRQQiIe+65x9h5/PhxxC4iw+Eh+/3elbDxFP3YF3fs2BE7xyFDhiDd+vXr53K5nn766aZNm2JjjmiWM0yaNAnDbrrpJvnjcRg5bty4Nm3axMbG/uIXv0ByiU00INCRRwkJCf379ze+2Tj8xXeQz6g89ttvv7333nsbNWqUlJQ0ffr0+Ph449H58+e3b98eD7/vvvvEzw76nn+F56f6OnTogLhMTk7eunWr6MQ7YqtWrZDdQ4cOld+NVPicQIXn30nKzkDnY3xUoPahQ4fwrvzJJ5+gjUkGDBgg+k3jYHwzvu3GkoVOgWzYsEG8Exghc307QzBixAi8hWRlZdWtW3fv3r3q4Rpm+fj2i/F9iTrEHuxT6FTTiouL+/Tp88ILL0ycOFE9VvMY34xv27FPoZO1Mb4Z37Zjn0Ina2N8M75txz6FTtbG+GZ82459Cp2sjfHN+LYd+xQ6WRvjm/FtO4mJiQ4i/cXFxckgS0hIUA9blHHVjG87crlcTqczOzs7MzMzIyNjJZGejP/PdcEOVc3/07yt47uwsDAvLw9v3VlZWaiDjUR6QvWihlHJeZfZoaqNq8a1rF7eVsT49ioqKsJnrtzcXFQA3sN3EekJ1YsaRiXnX2aHqjauGteyenlbEeP7En73TdaQkJDgdDqxA0WK2aeqjavG1tvtdqtXuBUxvi9x2Obv6MnaUMkyyOxT1cZVM75txz6FTtbG+GZ82459Cp2sDZUsvwW2T1UbV83vvm3HPoVO1oZKlj+DYZ+qNq6aP3liO/YpdLI2VLL8CWj7VLVx1fy5b9uJVKG73e5Tp06pvRSqlJQU+X/jrFFz5849fvz4li1bNm3apB6LKAf/0Tz/1aXdRKrQp0yZgqc+ePCgeiCARx55JMy8OHny5P79++XdRR6LFy9+6623Pvvss6KiIsPYKlCmDV9oEzou/2+08N9ly5aVG0pcdBr//2ohW7JkyTXXXHP69Ok1a9Y0b94cDXVE5Fg+vgsKClasWKH8OTK+L1GH2ENECh3Pm5SUVKdOneeff149FoCMp5DFxcUZZ3BcKSEhYcaMGYbhwVKmDV9oE8rXRyxn+vTpfo+GAx/MmzZtmpaWJu527NhxwoQJVw6JJId143v9+vV9+/atX7++75+jcdWMb9uJSKFv3rwZz4sNdcuWLUtLS9XD/vgWrpSTk4MddEZGxoULF2QnPt0vX75c7u7T09Mdl/9H9eL/OywnLCws/PLLL//0pz/VqlXrhRdekDOUlJTgqli1ahW2w7Kz4sqZfaet8Gx1jx07hjnnzZsn7ir/Z2F51+124yMFJpH/q0m/EwY6k/Pnz+PCRn9eXp5cDhqtW7euXbv2p59+KkcaX71A54PGF1988c477+DFFH8Jhpnff/99+bnk9ddfR3wXFxeLu3iHwE5czhNxFo5vbLoHDhw4depU36uA8X2JOsQeIlLogwYN6tSp09atWx2ev3gRnQ4POcb3rt/4njVrVkxMjBicnJwsEnzUqFGiB4ks9tRt27YVPYBgrfA34ZQpU/CBAMmFNqKzS5cuYnx8fPzOnTvFGGVm32krPDOPHTsWA/r16yfuGp9I3j19+nS3bt3EY+vVq7du3boKf+cZ6Ey+//77Dh06yH6HIb6Rs9ddd92111773XffKU+qtI130cDyxYQtWrSQT9qjR4+LFy9iwN133413XPnAbdu24WgI3/PUEId141sQP1HD+C5nfEvmF/rZs2cbNmyYmpqKZ2/Xrl3//v1FvwgLOcz3rm98I6zxTjBkyBBk3Nq1azEGu1H0N2rUaOTIkWfOnFm8eLH8flaZwXdCBCI6MU+F53+a3rVrV2yis7OzsZm97bbbxBjfmX3nQQ/SE29O2Fz7DpB38RQJCQm46nDySEbsuJUBQqAzefLJJ5s1a7Z7926czJgxY+Sj0EhLS8PnG2zAf/Ob34jkNc4Z6HzQ+PnPf44IwAcCtPHe4HQ68eaKNtIBA7AovMPJB2L5OPTee+/JnshyML4Z33ZjfqEvWbIETzpx4kQU4p133hkbG1tQUKAO8uFbuAKWsGHDhpSUlAEDBmAMUhWdvXr1atOmzbvvvmv8ZiZQbEklJSXoXL58Odo33HDDU089tcjj/vvvxwZfZLHvzL7zoGf48OHGu36f9/rrrx8/frzoxFP7DhACnQlOA6sWY/A2Jh8lX4SXX34Z7WeffRZtRLmcM9D5oDFnzhw0ysrK0J49e7Zsi++769atO3fuXPlA8aRvvvmm7Ikshz7xfeONNzoCwCF19GWMb8m7fNlSh9iDw/RCv/XWW5WSXbBggTrIh2/hCqNHj0Y2Yfc6bNgwOQbvB+hv0KBBcnKy/K5WmcF3wi+++AKd//jHP9DG54MrTtHhyMnJqfA3s+886Fm4cKHxrt/njYuLmzVrluyXlPGBzkR5uHyUbOAPt2/fvriLt7cmTZoEE99+x8g2NvvGvxHFrh+HVq1aJXsiy6FPfIeG8S15ly9b6hB7MLnQv/76a6UEb7nllu7duxuG+OdbuAKCSfz8w9GjR+UYsT/dt28felavXi1GBootAbmM9xVsdcW2umvXritWrBCHsAOVf4voO7PviSk9yN9XX31VtJGk8igW/uCDD4r+gwcP7tixQ7SVhwc6k27duj3wwAOivXv3bvko48NxMV/vgXXJzkDnY3yg3zZOGO+RohPEv47Zvn277IksB+Ob8W03Jhf6c889h82yzCCYMWOGw/M3YA4P2e97V/w8hrBmzRrR36lTp86dO7/22mto1KpVa9q0adu2bWvevPn48eNHjhyJR3300UdiJLarvXv3fumll+TXwWJCPFZ8jwzyX74sW7YMW+wxY8akpqb27NmzRYsWP/74o9+ZlWnFzMZr7K677sLDkZh4IAbLo2+//TbaAwcOxKHWrVvj/MU7hzKh3zOp8Pw0Ah4+ePDgyZMn48zltMqz4yNFvXr1jJ2Bzsc4xm87JSWlXbt2ohPeeOON+vXrG7/2iSwH45vxbTdmFjriCcFxzz33GDuPHz+O2EWUODxkv9+7Evakoh+B27FjR+wohwwZgtTr16+fy+V6+umnmzZtio352LFj5QyTJk3CsJtuukn8nJycCiO7dOmCLXxubq4cXOH5QboOHTogoZKTk7du3Vrh+cFn35mVaSt8AvTbb7+99957GzVqlJSUNH369Pj4eHl0/vz57du3x8Pvu+8++bODvhP6nomAd75WrVohu4cOHSq/HlGevcLz7ySNnYHOxzjGb/vQoUN46/3kk09EPyYZMGCAaEcDB+Ob8W03lix0O9uwYYN8J5CQub6dIRgxYgTeQvA2vG/fvrp16+7du1cdETmWj2+/GN+XqEPswT6FTuErLi7u06fPV199hT3gxIkT1cMRxfhmfNuOfQqdrI3xzfi2HfsUOlkb45vxbTv2KXSyNsY349t27FPoZG2Mb8a37din0MnaGN+Mb9uxT6GTtTG+Gd+2Y59CJ2tjfDO+bScxMdFBpL+4uDgZZAkJCephizKumvFtRy6Xy+l0ZmdnZ2ZmZmRkrCTSk/H/uS7Yoar5f5q3dXwXFhbm5eXhrTsrKwt1sJFIT6he1DAqOe8yO1S1cdW4ltXL24oY315FRUX4zJWbm4sKwHv4LiI9oXpRw6jk/MvsUNXGVeNaVi9vK2J8e7ndbrxp488e7974/HWESE+oXtQwKrnwMjtUtXHVuJbVy9uKGN9epaWl+FPH+zb++F0ul9y5EOkF1YsaRiW7L7NDVRtXjWtZvbytiPFNRKQlxjcRkZYY30REWmJ8ExFpifFNRKQlxjcRkZYY30REWmJ8ExFpifFNRKQlxjcRkZYY30REWmJ8ExFpifFNRKQlxjcRkZYY30REWmJ8ExFpifFNRKQlxjcRkZYY30REWmJ8ExFpifFNRKQlxjcRkZYY30REWmJ8ExFpifFNRKQlxjcRkZb8xDcREWmE8U1EpCXGNxGRlv4/PBxMlAOM3i0AAAAASUVORK5CYII=" /></p>

```cpp
    //  example/stdlib_and_concepts/shared_ptr_ownership_ut.cpp 79

    // ステップ３
    // x1が生成され、オブジェクトA{0}の所有がa0からx1へ移動する。
    auto x1 = X{std::move(a0)};                 // x1の生成と、a0からx1へA{0}の所有権の移動
    ASSERT_EQ(x1.GetA(), x1.GetA());            // x0、x1がA{0}を共有所有
    ASSERT_EQ(2, x0.UseCount());                // A{0}の共有所有カウント数は2
    ASSERT_EQ(2, x1.UseCount());
    ASSERT_FALSE(a0);                           // a0は何も所有していない
```

<!-- pu:essential/plant_uml/shared_ownership_3.pu--><p><img src="data:image/png;base64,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" /></p>

```cpp
    //  example/stdlib_and_concepts/shared_ptr_ownership_ut.cpp 89

    // ステップ４
    // オブジェクトA{1}の所有がa1からx1へ移動する。
    // この時、x1::ptr_は下記のような手順で以前保持していたA{0}オブジェクトへの所有を放棄する。
    //  1. x1::ptr_の共有所有カウント(ptr_.use_count()の戻り値)をデクリメント
    //  2. 共有所有カウントが0ならば、ptr_で保持しているオブジェクト(この場合、A{0})をdelete
    //  3. x1::ptr_の管理対象をに新規オブジェクト(この場合、A{1})に変更
    //
    // ここでは、x0::ptr_がA{0}を所有しているため、共有所有カウントは1であり、
    // 従って、A{0}はdeleteされず、A::LastDestructedNum()の値は-1のまま。
    ASSERT_EQ(1, a1->GetNum());                 // a1はA{1}を所有
    ASSERT_EQ(0, x1.GetA()->GetNum());          // x1はA{0}を所有
    ASSERT_EQ(2, x1.UseCount());                // A{0}の共有所有カウント数は２
    x1.Move(std::move(a1));                     // x1はA{0}の代わりに、A{1}を所有
                                                // a1からx1へA{1}の所有権の移動
    ASSERT_EQ(-1, A::LastDestructedNum());      // x0がA{0}を所有するため、A{0}は未解放
    ASSERT_FALSE(a1);                           // a1は何も所有していない
    ASSERT_EQ(1, x1.GetA()->GetNum());          // x1はA{1}を所有
    ASSERT_EQ(1, x1.UseCount());                // A{1}の共有所有カウント数は1
```

<!-- pu:essential/plant_uml/shared_ownership_4.pu--><p><img src="data:image/png;base64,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" /></p>

```cpp
    //  example/stdlib_and_concepts/shared_ptr_ownership_ut.cpp 110

    // ステップ５
    // 現時点でx1はA{1}オブジェクトを保持している。
    // x1::Moveに空のstd::shared_ptrを渡すことにより、A{1}を解放する。
    x1.Move(std::shared_ptr<A>{});              // x1に空のstd::shared_ptr<A>を代入することで、
                                                // A{1}を解放
    ASSERT_EQ(nullptr, x1.GetA());              // x1は何も保持していない
    ASSERT_EQ(1, A::LastDestructedNum());       // A{1}が解放された
```

<!-- pu:essential/plant_uml/shared_ownership_5.pu--><p><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnYAAAHOCAIAAACaR9MrAABInklEQVR4Xu3deXQUVd7/8WYNJCwBRBFQCM6DA48HBn8gCjMj4oIiOIsPjgOOAqLkzICIRjlnFGSRVVEH2UdZBFTQcWMIiIKCCAqoSACVzWlEA2KgMRASSMjvS9/hdnG7O3TSqU5X9ft18setW7equ9Lfup++WT3FAADABh6zAwAAlAciFgAAWwQi9jQAAIgaEQsAgC2IWAAAbEHEAgBgCyIWAABbELEAANiCiAUAwBZELAAAtiBiAQCwBRELAIAtiFgAAGxBxAIAYAsiFgAAWxCxAADYgogFAMAWRCwAALYgYgEAsAURCwCALYhYAABsQcQCAGALIhYAAFsQsQAA2IKIBQDAFkQsAAC2IGIBALAFEQsAgC2IWAAAbEHElsXevXs7dOjw2GOPmTsAADjLJRGbn5//hsXrr7++YcMGvXf//v1PBNm5c6flBCX56aefduzYsW3btqysrK1bt27ZskUOv/nmm5s0aSJ7N2/erB9306ZN5sEAgETlkoiVFKxbt25qamrDhg2bNm1au3btxo0bFxUVqb2SprcGkWg89xxnSFSbXadPjxs3zhOkTp06mZmZsrdHjx66s0+fPubBAIBE5ZKItTp16tRll1325JNP6p4dYRw9elSP+eSTTzZu3CjxLGktm3/6058mTZqkdh0+fHjPnj1er1dWw9nZ2YcOHfrNb34zcOBAtbdt27ZLly7V5wEAQHFhxM6aNSslJUUlpTh58qRl8XmOl19+WY3ZtWtXtWrV3njjjebNm2dkZEhPs2bNJkyYoM9plZubm5ycvHDhQrVZv379d999d9myZV9++eW5AwEACc1tEfvFF19I/qmY1H44a8yYMY0aNdKbeXl5eswDDzzwq1/96sUXX7z77rtldVupUqV33nnHco6AqVOn1qpVS62Ajx8/bs3sP/zhD7KGNg8AACQkV0Xs5s2bGzdunJaWJqvY5cuXm7tPn37wwQfbt29v9vp9++2306ZNUwE5fvz46tWr5+TkmINOn962bVtqauoTTzyhe2TYsWPHCgoKVq5cKSm7du1ay3AAQOJyScQWFhbOnj1b1q8333yzrCxltVqtWjUjZT///PMGDRrILmun4cSJE5KvlStXHjlypLFLcvTZZ5+tW7du9+7dT548qToPHDjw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" /></p>


```cpp
    //  example/stdlib_and_concepts/shared_ptr_ownership_ut.cpp 120

    // ステップ６
    // 現時点でx0はA{0}オブジェクトを保持している。
    //
    // ここでは、x0からx2、x3をそれぞれcopy、move生成し、
    // この次のステップ７では、x2、x3がスコープアウトすることでA{0}を解放する。
    {
        ASSERT_EQ(0, x0.GetA()->GetNum());      // x0はA{0}を所有
        ASSERT_EQ(1, x0.UseCount());            // A{0}の共有所有カウント数は1
        auto x2 = x0;                           // x0からx2をcopy生成
        ASSERT_EQ(x0.GetA(), x2.GetA());
        ASSERT_EQ(2, x0.UseCount());            // A{0}の共有所有カウント数は２

        auto x3 = std::move(x0);                // x0からx2をmove生成、x0はA{0}の所有を放棄
        ASSERT_EQ(nullptr, x0.GetA());
        ASSERT_EQ(0, x2.GetA()->GetNum());      // x2はA{0}を保有
        ASSERT_EQ(x2.GetA(), x3.GetA());        // x2、x3はA{0}を共有保有
        ASSERT_EQ(2, x2.UseCount());            // A{1}の共有所有カウント数は２
```

<!-- pu:essential/plant_uml/shared_ownership_6.pu--><p><img src="data:image/png;base64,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S0SGwwj2FtKwXr16n3766fXr17EQxub27dtFfdUi+D/+4z/27Nlz+fLlf/zjHxEREb/99pvLZnfffffevXsLCwtlJREZDiPYW0jDadOmiTLWv9hcsmSJqK9aBL/99tuifO7cOWxu27bNZbORI0fKTSIyKEawt5zDUWy6q6+krGzm5eVhEytrl80WLFggN4nIoBjB3nIOR7FZp04d+beWExMT3cWu8+GvvvqqKH/xxRfYPHjwoMtm2k0iMihGsLfcheOjjz7atGlTpPCECRPCw8Pdxa7z4dWqVXv55ZffeustHP7f//3f4h9u4Ay9evWaOnWqy+/6iMigGMHecs5QsXnmzJknnniibt26UVFRM2bMqF+/vsvYdT4cUYtDcGCfPn3OnTsn6idPnoxldZs2bcRvtjGCicyBERxcmK1EIYURHFwYwUQhhREcXEaOHLl37161lohMihFMRKQbRjARkW4YwUREumEEExHphhFMRKQbRjARkW4YwUREumEEExHphhFMRKQbRrBpvfHGG2oVEQUZRrBpWSwWtYqIggwj2LQYwUTBjxFsWoxgouDHCDYtRjBR8GMEmxa/jiMKfoxgIiLdMIKJiHTDCCYi0g0jmIhIN4xg0+LXcUTBjxFsWvylNKLgxwg2LUYwUfBjBJsWI5go+DGCTYsRTBT8GMGmxa/jiIIfI5iISDeMYCIi3TCCiYh0wwgmoluLjY09ePCgWqurf//731arVa11b9euXV9++aVaq7cQjeCrV69u2bJl5cqVARhVR48eXb169WeffZafn6/u8yd+HWcav/3228aNGzGKjhw5ou7znezs7IyMDLX2JovFsnDhQrVWP4sXL27SpMmvv/6q7tBQpt6GDRsaN25c+SGBF4oRvHPnzoiICMtN/fr1u3HjhtrIF0pLS0eNGiUfKCoq6uTJk2ojv+EvpZnDRx99VKdOHTyb1e0GDx5cUlKiNvKF8PDwSkLWEkwRfPny5YYNGy5ZskTdcZO7qde2bduJEyeqrXVl8ghev379smXL8HygfOXKFYyh5OTkRx55JDo6+vjx49evX58zZw6eIbxOqkfeDpePgnJ8fDxOHhcXl5OTs3///latWv35z39WjvUfRrDhOA8kLBceeuih/v37nzt3DpV79+7F07pt2zb1yNuHd+UrVqw4duyY2MRqEWd+4YUX8KAXL14Uldeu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" /></p>


```cpp
    //  example/stdlib_and_concepts/shared_ptr_ownership_ut.cpp 142

        // ステップ７
        // このブロックが終了することで、x2、x3はスコープアウトする。
        // デストラクタ呼び出しの順序はコンストラクタ呼び出しの逆になるため、
        // 最初にx3::~X()が呼び出され、この延長でx3::ptr_のデストラクタが呼び出される。
        // これによりA{0}のの共有所有カウントは1になる。
        // 次にx2::~X()が呼び出され、この延長でx2::ptr_のデストラクタが呼び出される。
        // これによりA{0}のの共有所有カウントは0になり、A{0}はdeleteされる。
        // 
    }   // x2、x3のスコープアウト
    ASSERT_EQ(0, A::LastDestructedNum());  // A{0}が解放された
    
```

<!-- pu:essential/plant_uml/shared_ownership_7.pu--><p><img src="data:image/png;base64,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" /></p>

以上で示したstd::shared_ptrの仕様の要点をまとめると、以下のようになる。

* std::shared_ptrはダイナミックに生成されたオブジェクトを保持する。
* ダイナミックに生成されたオブジェクトを保持するstd::shared_ptrがスコープアウトすると、
  共有所有カウントはデクリメントされ、その値が0ならば保持しているオブジェクトはdeleteされる。
* std::shared_ptrを他のstd::shared_ptrに、
    * moveすることことで、保持中のオブジェクトの所有権を移動できる。
    * copyすることことで、保持中のオブジェクトの所有権を共有できる。
* 下記のようなコードはstd::shared_ptrの仕様が想定する[セマンティクス](glossary.md#SS_17_7_1)に沿っておらず、
  [未定義動作](core_lang_spec.md#SS_15_14_3)に繋がる。

```cpp
    //  example/stdlib_and_concepts/shared_ptr_ownership_ut.cpp 162

    // 以下のようなコードを書いてはならない

    auto a0 = std::make_shared<A>(0);
    auto a1 = std::shared_ptr<A>{a0.get()};  // a1もa0が保持するオブジェクトを保持するが、
                                             // 保持されたオブジェクトは二重解放される

    auto a_ptr = new A{0};

    auto a2 = std::shared_ptr<A>{a_ptr};
    auto a3 = std::shared_ptr<A>{a_ptr};  // a3もa2が保持するオブジェクトを保持するが、
                                          // 保持されたオブジェクトは二重解放される
```

こういった機能によりstd::shared_ptrはオブジェクトの共有所有を実現している。

---

#### 16.6.2.3 オブジェクトの循環所有 <a id="SS_16_6_2_3"></a>
[std::shared_ptr](https://cpprefjp.github.io/reference/memory/shared_ptr.html)の使い方を誤ると、
以下のコード例が示すようにメモリーリークが発生する。

なお、この節の題名である「オブジェクトの循環所有」という用語は、
この前後の節がダイナミックに確保されたオブジェクトの所有の概念についての解説しているため、
この用語を選択したが、文脈によっては、「オブジェクトの循環参照」といった方がふさわしい場合もある。

---

まずは、**メモリリークが発生しない**`std::shared_ptr`の正しい使用例を示す。

```cpp
    //  example/stdlib_and_concepts/shared_ptr_cycle_ut.cpp 8

    class Y;
    class X final {
    public:
        explicit X() noexcept { ++constructed_counter; }
        ~X() { --constructed_counter; }

        static uint32_t constructed_counter;

    private:
        std::shared_ptr<Y> y_{};  // 初期化状態では、y_はオブジェクトの所有しない(use_count()==0)
    };
    uint32_t X::constructed_counter;

    class Y final {
    public:
        explicit Y() noexcept { ++constructed_counter; }
        ~Y() { --constructed_counter; }

        static uint32_t constructed_counter;

    private:
        std::shared_ptr<X> x_{};  // 初期化状態では、x_はオブジェクトの所有しない(use_count()==0)
    };
    uint32_t Y::constructed_counter;
```

上記のクラスの使用例を示す。下記をステップ1とする。

```cpp
    //  example/stdlib_and_concepts/shared_ptr_cycle_ut.cpp 39

    {  // ステップ1
        ASSERT_EQ(X::constructed_counter, 0);
        ASSERT_EQ(Y::constructed_counter, 0);

        auto x0 = std::make_shared<X>();
        auto y0 = std::make_shared<Y>();

        ASSERT_EQ(x0.use_count(), 1);

        ASSERT_EQ(y0.use_count(), 1);

        ASSERT_EQ(X::constructed_counter, 1);
        ASSERT_EQ(Y::constructed_counter, 1);
```

<!-- pu:essential/plant_uml/shared_each_1.pu--><p><img src="data:image/png;base64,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bkl2aCMtpb20mra73SFEkJAohRAiDhKlEELEQaIUQog4SJRCCBEHiVIIIeIgUQohRBwkSiGEiINEKYQQcZAohRAiDhKlEELEQaIUQog4SJRCCBEHiVIIIeIgUQohRBwkSiGEiINEKYQQcZAohRAiDhKlEELEQaIUQog4SJRCCBEHiVIIIeIgUQohRBySSpSpqamhRIM6u80QQuxlJJUo8Y5tRaJAnfU/aAuxlxMdsDblFkkcElSUWVlZOTk5W7ZsQZe40m2VEOKvJjpgbcotkjgkqCgzMzPXrVuXnZ2NK4kr3VYJIf5qogPWptwiiUOCijI9PT0jIwNXElcSVLqtEkL81UQHrE25RRKHBBVlWloariSuZA2em5vrtkoI8VcTHbA25RZJHBJUlDNnzpw7d+6SJUsIKll9u60SQvzVRAesTblFEgeJUghRFkQHrE25RRIHiTJo7Ny586effnJzRVFMnjx57dq1bu7u7NixY+XKlW7uXkZBQcGvv/5q0lR4951lRXTA2pRbJHH4k0XJIzV9+vQ33niDu+Xu802QRbl+/fqnnnrKzfUN3d66detatWrl5uZ+8cUXw4cP/+2337wFXnzxxUciPPbYY2PHjr1mdz755BNb8uabb37ooYc8h/4Rirt3Tq34+N///vfHH3/87rvvsrKyVq9evXHjRrOLzCeffHLx4sW2MNMAOe+//77N8XL99df7rHb//v150g499NCcnByTk5GR8eWXX3rL3HbbbS1btjzooIM+/vhjb74funfv3qdPHzc3hiuvvPJ/ueNjxoyZNGnSxRdfPHDgwKuuuopR07FjR26lW64MiA5Ym3KLJA5/mii5VteuXUO7qFu3Lo5zC/kjiUXJtP/DDz+4uRGef/75Cy64oFy5cjTf3bc7DOxLLrnk1FNPzczM9Oa/8847DRs23H///Z955pn09PTevXtzKkp6A8wzzjijTp06J5xwQmpq6rRp084999wDDjigZ8+e3bp1o/Bbb71lSx5xxBHcUPvRIS0tjauMHz/+3nvv7devX5cuXdq2bcu1zj777JNOOum9994zxRi0J5544u6Hhp944olDDjnE+6svrmufHEPjxo3NLgJkuoXaYkyT06NHD9rodbqXmjVrtm/f3puDfHHWrbfeSiU7d+7cqVMnatWhQ4djjz2WCx1//PE42pQ855xz9tlnn3/9618ffvihyeE55Fqnn356s2bNomf0AXe5QoUKmIt7hH+XL1/O3XELRaAYynZzPWzYsAHh/uMf/+CunX/++SNHjrSvNwsLC/l41FFH0UXUkF5F9LSLln4TwfsilA7nhv7tb3+bM2eOzfxfiA5Ym3KLJA6hMhAl8/lrr71mPz733HN8JELhWqNGjdq6devChQuPPPJIHjvPQXtAKHlFSbfQe25uBEIDnu/rrrsuVKIot23bxthGiM6PAegor2gqVqyIEM8666waNWpwTlsMUQ4bNmzGjBmoh4HE2ENw4Ugky1HeuIlRd8cdd9iPDpyc8oRa9erVO++88ypXrrzffvu1aNECSd1yyy2EhKYYoQ213f3QMBLnWJYdNgetUKWXX355/vz5V199Ne54/PHH7V5izCpVqtx4442kqSFzCXYwux5++GGuju6bNGmCo7EJXqPmeJaJxESdK1asYDKghlWrVqXVhJDI9LDDDqMOlLcrVvj2228HDx7M4d6u4JH+4IMPrKZ90qtXL+/tABTMedxy8UT5wgsvUHmaz/SD4wjzDzzwQJ6iVatWsZc/navQ296PsWceOnQoHVgqrowOWJtyiyQOoTIQZbt27bi7+Is0MxiXuP/++xmTTZs2tWVeeukl8hkw0cN8E9pDUaIe+02TTbOa42l48803Ebe3MB//85//zJ49O+7v2Ak0Xn/9dUKnX375xWaSZjC/8sorxCkmp8irmzSdM2/ePMb/5s2byWE6oWk86+yieuZRNoUtLBtjM70gUwZ8dna2N3PlypUjRoxgkcjCk7COMzBQR0TAL4RghKumJKJEKyz3KlWqVLt27fr163///ff//Oc/q1evjkqwsD0nHwcNGmQ/OuCU7du3mzTrU4y5aNGi3Yv8zqWXXnrmmWc6mbSd0R47hulwKk98FBstEr2GIj8aQ3/U3/6t1ilTphAAIujLL7/8iiuuoEUUwyNXRVi6dOnup4kya9YsSnp9gY7Nk0YnvPjiizb/rrvuatSokf3iD9mZjvXirJ0///xzBkibNm2oMIHkggULuB3oqcjFBCUJb3/++Wd3RzhMlzL9cE+pEp1MOEkmDxXNPO6443gUsTwDBN3TFgJJbiseZI787LPP7rvvvpSUlCKv2Lp1ayaM//3nydEBa1NukcShLET56aefctpx48aRZixxp5lvGSrcJFuGO0SZV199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23/LzS3YsOGnb77J27r1lwkTVngLSJRC/AHsUJUoSyJWlGyvvbZh48b8G26Y/+qrGxAlunznneyVK7euWLH188+3/PTTr3Tm6tW5BIkjR/6f6W666b3u3dMJHjt3XtCp0weYcfXq/yJTs7dbtw9ZsLNwfuyxL0wOQSXhIYXNR8LPyZNXeTdnlT137rdUiXz8OHZsJqJ8/PHV3gKIctGiH0zEWsImUQrhRaL0RZGiRDdff/3TsmWbCgp2OktsYkDiTTqzf/+PYw+0W7t28zn2oYc+Nx+/++7nvLxfCSqRqclZuHAjmfaLTpy7dm3u5s078vMLSbCZwNNsDz742c6dYfuFAEt7at616/9J1myIklpxUWz+9NNrrIKdTaIUwotE6YsiRcnWu/cieuyFF9Z7M6dO/QJLzpz5JbvsorvI7amn1rBSJiY1HwkPJ01aif7MWpu4EvENGuSegfU7cWvs2dLTN3JC+xHJfvrpZqcMovzwwxxW9ITD33//M4v0Il83SZRCeJEofVGcKNnoMfsdIqtpFra//rqTlS8C+n+7vnwsciPiy8//bfr0It53t2nz9pNPrua6Tzyx28LZbMWJkmW7TY8fv4LDYzXtfEfJ0t4pYDaJUggvEqUv/IiSlfjGjfksxgkz7S7vm3G7EUJOm7YGS3788Q9eu7WOKHL48OWrVm3FtlOmrPLu4vx4je3ll79asybXpGN/68MJOTl1fvHF3eJcs+lljhB/AInSF35Eydajx0dmJYukWEGza8CA3b6jRHaoCkVGYsl13p8TtY58ybh58w4ut3jxD716LXQudN99n9h7ZJk3L9tbhqM2bPiJhX9xP8yUKIX4A9gRJ1GWRAmivP32j+yXjHZjzfvSS+vty2vv9swzax99dGW7du4hbN27p8+Y8WW3btH3M97t+uvfZZezdey421tvavLOO9l33OFK1m6TJq185JHdfjBU5CZRCuFFovRFCaJMyk2iFMKLROkLidLtESGChETpC4nS7REhgoRE6QuJ0u0RIYKEROkLidLtESGChETpC4nS7REhgoRE6QuJ0u0RIYKEROkLidLtESGChETpC4nS7REhgoRE6QuJ0u0RIYKEROkLidLtESGChETpC4nS7REhgoRE6QuJ0u0RIYKEROkLidLtESGChETpC4nS7REhgoRE6QuJ0u0RIYKEROkLidLtESGChETpC4nS7REhgoRE6QuJ0u0RIYKEROkLidLtESGChETpC4nS7REhgoRE6QuJ0u0RIYKEROkLidLtESGChETpi9TU1FCQSElJkSiFsEiUfsnNzc3KysrMzExPT09LS5uZ7NBGWkp7aTVtd7tDiCAhUfolLy8vJyeH8CojIwODzE12aCMtpb20mra73SFEkJAo/ZKfn88KNDs7G3cQZy1JdmgjLaW9tJq2u90hRJCQKP1SUFBAYIU1iLBYja5LdmgjLaW9tJq2u90hRJCQKP1SWFiIL4itEEdubu6WZIc20lLaS6tpu9sdQgQJiVIIIeIgUQohRBwkSiGEiINEKYQQcZAohRAiDhKlEELEQaIUQog4SJRCCBEHiVIIIeIgUQohRBwkSiGEiINEKYQQcZAohRAiDhKlEELEQaIUQog4SJRCCBEHiVIIIeIgUQohRBwkSiGEiINEKYQQcZAohRAiDhKlEELEQaIUQog4SJRCCBEHiVIIIeIgUQohRByKEKUQQogikSiFECIOEqUQQsTh/wOhlZKUWM37FwAAAABJRU5ErkJggg==" /></p>


上記の続きを以下に示し、ステップ2とする。

```cpp
    //  example/stdlib_and_concepts/shared_ptr_cycle_ut.cpp 55
        // ステップ2

        auto x1 = x0;  // x0が保有するオブジェクトをx1にも所有させる
        auto y1 = y0;  // y0が保有するオブジェクトをy1にも所有させる

        ASSERT_EQ(X::constructed_counter, 1);  // 新しいオブジェクトが生成されるわけではない
        ASSERT_EQ(Y::constructed_counter, 1);  // 新しいオブジェクトが生成されるわけではない

        ASSERT_EQ(x1.use_count(), 2);  // コピーしたため、参照カウントが増えた
        ASSERT_EQ(y1.use_count(), 2);  // コピーしたため、参照カウントが増えた
```

<!-- pu:essential/plant_uml/shared_each_2.pu--><p><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAjAAAAGICAIAAADQ4k29AAA9D0lEQVR4Xu3dC5xU8//H8SkRKsq6JlTucql+wg+RSyQRUcqlSIhIv4oSKiJFKF1U7n4plMsv2hKiLKWS1VbSBaNl9ctms9mstvn93+b77zun7+zUwZlpdns9H/PwOHPOd87M+c6cz/v7nTmt0P8AAEgDIXcFAADbA4EEAEgLsUCKAACQcgQSACAtEEgAgLRAIAEA0gKBBABICwQSACAtEEgAgLRAIAEA0gKBBABICwQSACAtEEgAgLRAIAEA0gKBBABICwQSACAtEEgAgLRAIAEA0gKBBABICwQSACAtEEgAgLRAIAEA0gKBBABICwQSACAtEEgAgLRAIAEA0gKBBABICwQSACAtEEgAgLRAIP0VX3/9daNGje6++253AwDgryongfTbb7+97jFp0qTZs2fbrbm5uf3iLFu2zLODrfnpp5+WLFmyaNGinJychQsXZmdn6+HNmjU78MADTYNVq1ZNmzZtwYIFWz4OAPAnlJNAUmbsueee1atX32effWrVqlWtWrWaNWtu2rTJbFX2XBhn/vz5W+7jDwo2d1UkMnDgwFCcPfbYIzMz02zdaaedzMrzzjvv999/dx8PAPChnASS18aNGw899NAHHnjArlmSwLp162ybOXPmzJ07V2GmbNPdK6644uGHHzab1q5du3LlynA4rJlWXl7emjVrGjdufNNNN2nT6tWr99prL03IioqKpkyZokyaOXOm3ScAwL9yGEhjxoypUqWKyRXRlGWLqY3H+PHjTZvly5fvvPPOr7/+eu3atXv27Kk1hxxyyKBBg+w+vQoLC3ffffdx48aZu8XFxWZBDz/uuOOUXrGmAADfylsgff7550oLEyrWD5sNGDBg//33t3c1rbFtunbtWr9+/WeeeaZ9+/aaOVWoUGHy5MmefcSMGDGiatWq3tnVqlWrNKNq06bNzz//7GkIAPgTylUgzZ8/v2bNmnXq1NEMaerUqe7mSKRbt24nnniiuzbqm2++GTly5MaNG7X80EMP7bLLLvn5+W6jSGTRokXVq1fv16+fXTN9+vRjjz221KcDAPhXTgKppKRk7Nixmhs1a9bs119/1Uxo5513dkJiwYIFGRkZ2uRd6diwYYPSqGLFiv3793c2rV+//vHHH99zzz2bN29ur1xYsWKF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KMgv73SMOlIdr45ax+52BwAEjUACAKQFAgkAkBYIJABAWiCQAABpgUACAKQFAgkAkBYIJABAWiCQAABpgUACAKQFAgkAkBYIJABAWiCQAABpgUACAKQFAgkAkBYIJABAWiCQAABpgUACAKQFAgkAkBYIJABAWiCQAABpgUACAKQFAgkAkBbKVSBlZGSEyhcdkXuQKUFPAki9chVIqjv2KMoHHVFBQUFhYWFRUVFxcXFJSYl7zMlBTwJIvdgJa5fcJmVHuSyj4XA4Ly8vPz9fxVSV1D3m5KAnAaRe7IS1S26TsqNcltGcnJzly5fn5uaqkmp07x5zctCTAFIvdsLaJbdJ2VEuy2hWVlZ2drYqqUb3Gtq7x5wc9CSA1IudsHbJbVJ2lMsympmZqUqq0X04HC4oKHCPOTnoSQCpFzth7ZLbpOwol2V0woQJ06ZNmzt3rob2+fn57jEnBz0JIPViJ6xdcpuUHZTRoNCTAFIvdsLaJbdJ2UEZDQo9Ca9Nmzb98ssv7lqUZvTo0cuWLXPXbmnDhg2LFy9216aZ4uLi33//3SzrBW+5MVliJ6xdcpuUHSkuo/pIjRs37q233tK75W4LyPYqoynuybVr177wwgvqT3dDcLZXT253Gzdu/PDDDydOnKijdrf5o49369ata9WqVVBQ8OWXXw4YMED79DZ49dVXn4h66qmnhg4desWWFixYYFtef/31jz32mOehf0Wi9855Vbr7888///e///3+++/D4fDSpUt//PFHs0krn3322Tlz5tjGilutUUfZNV5XXXWVz5fdq1cvfdL222+/vLw8syY7O3vFihXeNrfeemvLli332GOPTz/91Lvejy5duvTs2dNdG+fSSy997rnn3LW+Pfroo6NGjTr//PP79Olz2WWX6azp2LGj3kq3XRLETli75DYpO1JWRvVcnTt3Dm1Wp04dne1uoyBsrzKasp5UnDdv3nzXXXfVMz755JPu5uBsr55MAQ1jV69e7a6NUuU94YQTzKe0YsWK/fv3d1tspgKqN0KNc3JyvOvfe++9Bg0a7LLLLi+++GJWVlaPHj20K7X0TphOPvnk2rVrH3300RkZGc8///yZZ56522673X777bfccosav/POO7blgQceqBPH3nVkZmbqWYYPH/7AAw/ceeedN910U9u2bfVcp5122rHHHvvBBx+YZiqO9erV2/KhkWeeeWbvvff2Xs2v5918gv6/E0880WzShO+cc87Rq1X/mDVdu3bVMXqz06tmzZodOnTwrlHIKRtuvvlmvcgbb7yxU6dOelXXXXfd4Ycfric66qijlIWm5RlnnFGhQoULLrjgo48+Mmv0OdRznXTSSU2bNo3t0Qe9y5UrV1ZC6D1Szn322Wd6d9xGUWqmaHTXenzzzTcKtn/+8596184+++xBgwbZy3xKSkp0t27duuoivUL1qgJVx6Uj/S7Ke0GQOlxv6MEHHzx16lS78u+InbB2yW1SdoSSUEY1bnrzzTft3Zdeekl3NRLUcw0ePFhD+08++eSQQw7Rx87zoMCEtlMZTVlPamKk4acG3SEC6a/Sx099666Nateu3T777KNSWFhYqCqjyljqN0Xr1q1TDVXwOBcfqqM89TykcYOC59RTT913332vvPJK20yBdP/9948fP14lXgVLNU5BovUrV67Uo7zzAFW37t2727sO7VztNXU48sgjzzrrrGrVqu28884tWrRQGNxwww2a4phmGqrr1W750IjCUo/V+MauUfnWS3rttddmzJhx+eWXq0Y//fTTdqvmTHvuuec111yjZb1CpbX6x2x6/PHH9eyK1caNGysLVbWVH3rlyjMFtplFLVq0SKGrV1i9enUdtaZECq39999fr0Ht7TddsmrVqr59++rh3q5Q6Zg5c6aNQ5+6devmfTtEb6j247bbViC98sorevE6fMW8skTT1t13312foiVLlmir/us8i3rbezd+zxroqAMDyaTYCWuX3CZlRygJZbR9+/Z6d1W/tKyRgp7ioYce0jnZpEkT22bixIlarxMm9rCAhLZTGU1ZT5pNpvClVSCpxNtfAuzyxo0bdda9/fbbGoh4G+vuf/7znylTpmzz39tq4Dx58mRNBX777Te7Ussqmq+//rrG3WZNqc9ultV106dPV5396aeftEahrkNTTdEmvTxTMkxj3VXFGTlypLmrp9amSZMmmbteGvyqsObm5npXKroGDhzYsmVLjRg0TdFjVRAHRqmOa0rx8ssvm5YKJJXvSy+9tGrVqgcddNAxxxzzww8/nH766cpClWylnd2n7t5zzz32rkO1e/369Wb51ltvVTLNnj17yyZ/uPDCC0855RRnpQ5WVTW+Vuqo9eI13o+f/Wg2For+YwDFjF6//WtSY8aM0YRGQXjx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" /></p>


上記の続きを以下に示し、ステップ3とする。

```cpp
    //  example/stdlib_and_concepts/shared_ptr_cycle_ut.cpp 67
        // ステップ3

        auto x2 = std::move(x1);  // x1が保持する所有権をx2に移動(この後x1はオブジェクトを所有しない)
        auto y2 = std::move(y1);  // y1が保持する所有権をy2に移動(この後y1はオブジェクトを所有しない)

        ASSERT_EQ(x1.use_count(), 0);  // ムーブしたため、参照カウントが0に
        ASSERT_EQ(y1.use_count(), 0);  // ムーブしたため、参照カウントが0に

        ASSERT_EQ(x0.use_count(), 2);  // x0からムーブしていないので参照カウントは不変
        ASSERT_EQ(y0.use_count(), 2);  // y0からムーブしていないので参照カウントは不変
```

<!-- pu:essential/plant_uml/shared_each_3.pu--><p><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAqgAAAGyCAIAAACnf6FrAAA69klEQVR4Xu3dC3hU1b338SFWboEQmqIcBLm12pM+Lzfh5DwglmKrVQ600GIVPCqXengogpdUfdRyUZCglKAoCB4uKhasYIGWcJMoNICg1kCIFyLY0RwjasJgJJCr79+ssmazJjNsdM+GPfv7eebxWXuttWdmr6xZv71ykcBXAADANwJmBQAASFwEPwAAPhIO/joAAJCgCH4AAHyE4AcAwEcIfgAAfITgBwDARwh+AAB8hOAHAMBHCH4AAHyE4AcAwEcIfgAAfITgBwDARwh+AAB8hOAHAMBHCH4AAHyE4AcAwEcIfgAAfITgBwDARwh+AAB8hOAHAMBHCH4AAHyE4AcAwEcIfgAAfITgBwDARwh+AAB8hOAHAMBHCH4AAHyE4AcAwEcI/m/i0KFDffr0uf/++80GAADObQkS/CdOnHjJYtWqVbt27dKtxcXFUyIcOHDA8gSxfP7552+//fb+/fsLCgr27duXn58vp//85z+/6KKLpLW6unr79u2vvvpqZWWleSYAAOeYBAl+yeZWrVqlpqa2adOmffv2LVu2bNeuXW1trWqVjB8U4Y033jj1Ob4mNxBmVV3dww8/HIiQkpKSk5Nz9OjRyy67TA6bN2/erVu38vJy82QAAM4lCRL8VrIF79q16/Tp03XN21FIbOs+r7322p49e+SmQe4h5PA3v/nNI488oprKysoOHjwYDAaLi4tLSko+++yz/v37/8///I80ffzxx7L7Lyoqku2+xP/LL7+snxAAgHNQAgb/woULk5OTVX6Lqqoqc7d+0p/+9CfVR5L7/PPPf+mllzp16pSZmSk1HTt2zMrK0s9pJdt62d8vX75c12zYsGHSpEkpKSlyW2DpCADAOSfRgv+tt96SVFbhrX180kMPPdS2bVt9WFFRoftMnDixR48eixcvvummm44ePdqoUaN169ZZniPsiSeeaNGihfW7BaNGjWrfvv11111XU1Nj6QgAwDknoYL/jTfeaNeuXefOnWXHL7tws7mu7vbbb+/du7dZW++DDz548sknq6urpTxz5szGjRuXlpaanerq9u/fn5qaOmXKFKNe9vqBQODVV1816gEAOKckSPDLVnvRokWy1//5z39+7Ngx2dmff/75Rvb/4x//SEtLkyZrpeH48eOS+klJSVOnTjWavvzyy+zs7FatWl177bVVVVWqcu3atZdddtnTTz997733SvDLS5x6EgAA55ZECP6ysrJevXp95zvfmTx5stqyi8zMTNn379mzp64+s3/xi19InA8ZMkRuC0452eKuu+5q06ZNs2bNZsyYYa2XmL/55psl8lu2bCn3DTr16+qfecyYMVIvJ06bNs1yEgAA56JECH4xb968wsJCa01tba3cB3z88cfqcNGiRZs3b7Z2iLR8+fK5c+cePnzYbKirmz17tjxDKBQyGwAA8JQECX4AAGAHwQ8AgI8Q/AAA+AjBDwCAjxD8AAD4CMEPAICPEPwAAPgIwQ8AgI8Q/AAA+AjBDwCAjxD8AAD4CMEPAICPEPwAAPgIwQ8AgI8Q/AAA+AjBDwCAjxD8AAD4CMEPAICPEPzeUFJSUlBQYNae6osvvli7du2yZct27dpltgEAUI/g94bk5OT58+ebtRZbt25NTU0NnDR48ODq6mqzEwDA9/wV/JKd+/fvb/AwNzd36dKlhYWFulUcP358w4YNK1eulA23tb5BJ06c2LRp03PPPRcMBq2VW7ZskWcoLi7WlTHehpSLiorefPPNZ599dv369ZWVlVIpzylZPmLECGk9fPiwPtHq8ssvz8jIePvtt48dO5adnS39161bZ3YCAPiev4Jf4tC6b9aHt912m9ooN2rUaNasWapVIrZbt26qPiUlZefOnfrESJ9++mnPnj1V58aNG69evVoqP/vss969e6tK2bKryrrob0OV09PT1SmiT58+VVVVHTt21DV79uzRPYV+krr62xRVOHLkiDTplwMAQCP4vz5s0aLFhAkTysrKFixYIBGuWseNG9e9e/eDBw/u27evffv2/fr10ydGks6pqam7d++W24Urr7xSdudSOX78eLljyMvLkzuAwYMHp6WlSSTXRX8bqtyyZcs1a9bIxl02/XK4cePGyFNUjRH8SkVFxciRIzt06KAvBAAAjeD/+nDAgAGSlM8//7z15+KdOnUaM2bM/HqDBg1KSko6ceKEbjVcfPHFmZmZqqx33tbKAwcOyMtt2LChLvrbUOUHH3xQlWWvL4cLFy6MPCWa119/PT09vX///h999JHZBgAAwa8OS0tLJ06c2KxZs4yMDNkxq9bmzZurXbVWVFSkzzUkJyfPnj07RmV5ebk8g2zi66K/jRhNRn2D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" /></p>


上記の続きを以下に示し、ステップ4とする。

```cpp
    //  example/stdlib_and_concepts/shared_ptr_cycle_ut.cpp 79

    }  // この次の行で、x0、x2、y0、y2はスコープアウトし、X、Yオブジェクトは解放される

    ASSERT_EQ(X::constructed_counter, 0);  // Xオブジェクトの解放の確認
    ASSERT_EQ(Y::constructed_counter, 0);  // Yオブジェクトの解放の確認
```

<!-- pu:essential/plant_uml/shared_each_4.pu--><p><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAjAAAAD8CAIAAADmJgneAAAtwUlEQVR4Xu2debxV0/vHT4nQKCIVKhJK4itToiiSiMgsUxqU6leZQkUklDQpmZpkSkiUKWRKRWlCCRlKIvVVQjp+7+9Zr1brrnP2uefWud19d5/3H15rPWvtYT177+fzPPvsm9i/QgghRAiI+QYhhBCiIJAgCSGECAVbBCkuhBBCbHckSEIIIUKBBEkIIUQokCAJIYQIBRIkIYQQoUCCJIQQIhRIkIQQQoQCCZIQQohQIEESQggRCiRIQgghQoEESQghRCiQIAkhhAgFEiQhhBChQIIkhBAiFEiQhBBChAIJkhBCiFAgQRJCCBEKJEhCCCFCgQRJCCFEKJAgCSGECAUSJCGEEKFAgiSEECIUSJCEEEKEAgmSEEKIUCBBEkIIEQokSEIIIUKBBEkIIUQokCBtDV9//XXdunVvvfVWf0AIIcTWEhFB+vPPPyc6TJgw4aOPPrKjP/zwQ68kFi9e7OwgHb/88suiRYsWLFgwf/78efPmzZ07l82bNGlSqVIlO+e3337juBs2bHC2E0IIkQciIkhoRpkyZcqWLVu+fPnKlSuXKlWqYsWKmzZtMqNoz5lJzJ49O+c+/gfC5pvi8b59+8aSKF269KuvvmomcKDmzZvvsssuy5cvz7mpEEKITImIILls3LjxwAMPvOuuu6xlUQBr1661c2bMmDFz5kzEDG2je+GFF953331maPXq1UuXLl22bBmV1ooVK1atWlW/fv22bdvabfv06dO+ffudd95ZgiSEEFtNBAXp4YcfLlGihNEV+Pvvv/3qZjPjx483c5YsWYKcTJw4sUqVKt27d8dywAEH9OvXz+7T5ffff999993HjRtnum+88UbNmjV/++03dihBEkKIrSZqgjRnzhzUwoiKZflmKGUqVKhgu3/88Yed06lTpzp16jz22GOtWrWicipSpMikSZOcfWxh6NChJUuWNNXV999/j3TNmzfPyJ4ESQghtppICdLs2bMrVqxYtWpVKqQpU6b4w/F4ly5djj76aN+a4Jtvvhk2bNjGjRtp33PPPbvsssuvv/7qT4rHFyxYULZs2V69epnuZZddhv4dmABBatSoEYqYcwshhBAZERFB+ueff0aOHIk2NGnSZP369VRCO++8s6dJn3766Z577smQa/TYsGEDalS0aNHevXt7Q+vWrRs4cGCZMmWaNm1KPWSM06dPH59g3LhxCNLw4cNXrFiRczshhBAZEQVBWr169VFHHVWsWLGePXuaEge6d+9OnTRz5sx4QkuaN2+OzJx99tnIVY6NHbp161a+fPnddtvt7rvvdu3IzxVXXIEUlSpVCj2zauTN0Ss7IYTYFqIgSDBkyJCFCxe6lk2bNqFPViGon15//XV3QjJUOQ8++ODKlSv9gXi8f//+7GHNmjX+gBBCiCwREUESQghR2JEgCSGECAUSJCGEEKFAgiSEECIUSJCEEEKEAgmSEEKIUCBBEkIIEQokSEIIIUKBBEkIIUQoiKYg9erVy/3fTNh/C7Xwjm5neiVIcz6FcVQIEXKiKUhiGyGa+6ZCjsRJiPATKUFS0MkW0ROk6K1IiOgRKUGKXtApKImNniejtyIhoocEKdQU1IoK6rj5R/RWJET0kCCFmoJaUUFVZvlHQXlSCJE5EqRQE70VFRTRk1ghokekBCl6QUeCJITYcYiUIEWP6EmsiACLFy9evXq1b93h6du37yuvvOJbN7Nu3bpJkyb51gz466+/fFP22JRg1qxZf/755z///PPHH3989913/qTtiARp61mwYMHYsWO5ybiK/pjImP/+978vvfTSqFGjPvroI39MbBt///23b0rw22+/TZ48mRvYH9gMQeqTTz758ssv/YF4fOLEibvtttuYMWN++eWXZs2affjhh3aoS5culyYYNmzYgTmxsfibb76pVKnSzJkz7VaZsGHDhp9++olbhfb06dO//fZbb8KcOXO8xX7xxRec6rPPPjt+/PjRo0fzXzv07rvvPvfcc7bL8/vUU0/NnTvXWiz9+/c/8sgjfWsqHn/88ViCr7/+mu6gQYOmTZtmR5944omDDjqoXLlyI0aMsMZMWLZsWZkyZV5//XV/YDNvvPEG/vz111/9AQeUZsWKFSnntGzZ8umnn95pp5169ux54oknTpkyZdddd0Wc3DmrVq3iem2fFESCtDXwuLZr187cf1C1alVyRn9SYWa7VWZvvfVW2bJlrSfPOuusjRs3+pPEVtGwYUPirG+Nx4mYFStWxNtFihR59NFH/eF4fM2aNU2aNDnmmGNMbLWQO59//vlsWKdOnTvuuKNDhw7ESuIXQd9MOOCAA9q2bfuf//znhhtuIOIT5oYOHUow3XPPPSdMmGDmoILsYfbs2Vv268CTddVVV5177rmnnHIK+6levfree+9dvHhxc3sQOpnTqFGjiy++2N2K82TUFQDo06fPzjvvzBkefPDBu+++e9GiRa2MIWmc28MPP2y63bp14yY0o0TtH374gZUinEuXLu3atetee+2FMC9atAgVN/NfffXVatWqValShfXut99+6MG+++5bokQJzqFHjx7xRE1zxBFH0K1du/YLL7wQT2hegwYNOPM2bdqYnWTITTfdxH7wJ48kmoF7V65c6U5A6Znw888/u0YL53z99dfvsccexoFkBsOHD7ej7KpevXp169bFOYcffviFF17Yvn37ypUrP5DA+pPl4CKW+cEHH9ht8wkJUi4888wzjz32GM8J7bVr1z700EPvv//+yJEjubr9+vXj9uUicV+edNJJ/paFmVg+/HaV0pMkZcceeyxP+/r16wcOHMhxt+61Rq5kXWLJuG2As22S9KlTp3788cdmmQZSe8qR77//3lqSIaC8/PLLn3/+uWukBCH2kelbS8qD0mDn7733HpNxrBl98803cWanTp3Yrd3ccOWVVxKYCLtEH6QiuYo6++yzCU/IkmenhuBiNW7cuFixYoRj4iMX8fbbb0dCzAQeBM6BCqlFixbMJNLhCuSK+VxrM+fTTz/lxLjiW/abk4suuqh169a33XbbkCFD6tevT1XxyCOPUNPMmDHDSMJxxx3HmXtbHXLIId27d/eM8URxcMstt+yzzz5ekYFylC5dmvqDCo9wbOsn1m5idzIUhWbOZ599duONN7JbTpL7Cm1G/FgjarHlAIlki9v71ltvNd2FCxdSOLoTcuXHH39ESskeDjvsMAo1/MlpuIoSTytI3D9syJXiuOQNrPHOO+9E3Tt37mwmcGs1b94c57AHZJt6F2WtWbMmbsfy4IMPuntjvWgzHnONWSdSgpT1oAPjxo3j2qBAtMk1yIOWLFlywgknkO/YOTxyzPGiSaEmlg+ClNKT8cTbGDOBcMOE559/3t0qW2R9RezQRjHbpsIzwYvqwQzNnDnTlICsNyjBZI7JYSlZbNo+Z86c8uXLG2P//v2NMeVBaZC9muOiNEg7xpNPPtlazJzYZg+Q1JsnhXiEkUBv7AbCKMZZs2a5Rhg9enSZzVBemOLDcuaZZ8YTgoSd+E6Jg0IgTgRuJlMo2NfaH330EftPfueWzKBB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3oQCIfmsCuOoN0EIEUIiJUjRCzoEU9+0XZAnhRDbn0gJUvSCTkGtqKCOm39Eb0VCRA8JUqgpqBUV1HHzj+itSIjoIUEKNQW1ooI6bv4RvRUJET0kSKGmoH7LkSeFENufSAmSgk62kCeFENufSAmSEEKIwosESQiRC5s2bfrvf//rW0UqRowYsXjxYt+akw0bNixcuNC3hoy//vrr77//Nm1OOOdgfiFB2noWLFgwduzYSZMm/fHHH/6YyBgi3UsvvTRq1KiPPvrIHxPbDFoyffr0Z5999ueff/bHMoNg1LJly8qVK69Zs+bzzz/v06fPxo0b3QnsfHCCRx555MEHH7wwJ59++qmdec011zzwwAPOplvDr7/+6psSeGdF97fffmPVP/7447Jly7744ouffvrJDGF8/PHHZ8yYYSdzE2J55513rMXl0ksvzfC0b7rpplgsts8++6xYscJY5s6d+9VXX7lzOnbs2Lx589KlS3/88ceuPRM6dOjQvXt335rEueee+8QTT/jWjBkwYMBDDz10+umn9+jR47zzzps6derVV1/NpfTn5QMSpK2Bh7xdu3axzVStWjXXnGjriPxvOW+99VbZsmWtJ8866ywvrGSLCHuSNHblypW+NcGff/552mmnGd8SAT/88EN/xmYIoE2bNj3iiCPmz5/v2t98880jjzxyl112GTNmzPvvv9+tWzd2xUy3YDr22GOrVKly6KGH7rnnniQWJ5988m677da5c+frrruOya+99pqdWalSJR4c2/V49dVXOcqQIUPuuuuuG2+8sW3bthdddBHHqlevXq1atd5++20zjeBYs2bNnJvGH3vssb322stNDTmuva8MRx99tBni+T311FM5WyvSnTp1Yo2udrpUrFjxiiuucC2IHNrQvn17TrJNmzatW7fmrK666qrq1atzoEMOOQQtNDNPOumkIkWKnHHGGe+9956xPPXUUxzrmGOOady48ZY9ZgBXuXjx4igE1wid++STT7g6/qQETEMafavDN998g7Adf/zxXLVTTjmlX79+ZBtm6J9//qFbrVo1XMQZ4lUElXWx0u8S2JmAw7mg+++//5QpU6xxW4iUIOVH0OFGf+GFF2x33LhxdEeOHMltx2UjWfvggw8OOOAAbrst22SPWAF97bbdPHniiScSzhYtWrR+/fqBAweyXipOZ6OsUVCe3A5w+5Hd+9YE9957L7GJYPHDDz/g59q1a/szEqxdu5YYivC4sQaWLFniBvRdd90V4TnhhBP23nvvSy65xE5jz3feeef48eMJ8QQsYhxCgn3p0qVs5dYBRLeuXbvargc7jyWEs0aNGg0bNixVqtTOO+/crFkzxODaa6+lxDHTSNU525ybxhFLtn355ZethfDNKT3//PPTpk07//zz8cOjjz5qR6mZypQpc/nll9PmDIsWLcrjbIa4Dzk6slq/fn20kKiNfnDm6BmCbaqoBQsWILqcIekUq6YkQrQqVKjAOTDfvumC77//vmfPnmzuuoLr8u677+a1Zu3SpYt7OQCpYz/+vNwE6ZlnnuHkWT4yj5ZQtu6+++7cRTyGjPJf7yh42+0m77l37944MCuaFClBiuVD0GnVqhVX95dffolvfj779u3LM9mgQQM759lnn8X++eefb9ksS+THijIhP46b0pNx5/U0SSVGIoi7VbbI64oI8bbqtW2qN566yZMnr1692p1M96WXXnrllVdyfXnLGlFcSgFqF2ukTdCcOHEiebexpDy6aZOuvv7663jJePLFF19kacQUhjg9EzLMZCCGXnzxxaZtKoaUdynJL4EV0XKNCxcu5AI1b9780ksvpUxhWwJi3wTEcUqKp59+2sxEkAjf5557bsmSJffbb7/DDjts+fLlpBrly5cnZKN2dp90b7vtNtv1IHavW7fOtDt27IgypXyLe+aZZx533HGekbUTVZNjJQ7n5Mn3k6sfqjEWxbVAZjh/KgNjf/jhhyloEMKzzz77nHPOYUVMI16fl2DWrFk5d7OFCRMmMNONy8ieecGIE4gS1n7rrbceddRR9s5HVIxjXbx3bvPmzePxueCCCzhhCqPp06dzOZCBlMUxMynXSPL8gXgclyLzXFNOCSdTHmHkpmKZBx98MLciasrjiayyFgojLit6Qy7y2Wef3X333SVKlEh5xJYtWyLMv//+uz+QRyRIucB9zG4ffPBB2jxLXGmuB4+KW0P89NNPzCGgbNksS+THijIhP46b0pN2lFDOQ8JTkde0MUPyuiLm27LDtglPsQRkxMRcMzp//nyTGsOBBx6Y5sd/Zu67775mZs2aNU2o+vbbbykpjJG8dfTo0fGAo5s2j72ZXKlSJQoagqnpAj40DTM5nhCA/v37m/aqVatiOWsIA8JGuLnllls8+9Sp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" /></p>


このような動作により、`std::make_shared<>`で生成されたX、Yオブジェクトは解放される。

---

次は**メモリリークが発生する**`std::shared_ptr`の誤用を示す。まずはクラスの定義から。

```cpp
    //  example/stdlib_and_concepts/shared_ptr_cycle_ut.cpp 91

    class Y;
    class X final {
    public:
        explicit X() noexcept { ++constructed_counter; }
        ~X() { --constructed_counter; }

        void Register(std::shared_ptr<Y> y) { y_ = y; }

        std::shared_ptr<Y> const& ref_y() const noexcept { return y_; }

        // 自身の状態を返す ("X alone" または "X with Y")
        std::string WhoYouAre() const;

        // y_が保持するオブジェクトの状態を返す ("None" またはY::WhoYouAre()に委譲)
        std::string WhoIsWith() const;

        static uint32_t constructed_counter;

    private:
        std::shared_ptr<Y> y_{};  // 初期化状態では、y_はオブジェクトを所有しない(use_count()==0)
    };

    class Y final {
    public:
        explicit Y() noexcept { ++constructed_counter; }
        ~Y() { --constructed_counter; }

        void Register(std::shared_ptr<X> x) { x_ = x; }

        std::shared_ptr<X> const& ref_x() const noexcept { return x_; }

        // 自身の状態を返す ("Y alone" または "Y with X")
        std::string WhoYouAre() const;

        // x_が保持するオブジェクトの状態を返す ("None" またはY::WhoYouAre()に委譲)
        std::string WhoIsWith() const;

        static uint32_t constructed_counter;

    private:
        std::shared_ptr<X> x_{};  // 初期化状態では、x_はオブジェクトを所有しない(use_count()==0)
    };

    // Xのメンバ定義
    std::string X::WhoYouAre() const { return y_ ? "X with Y" : "X alone"; }
    std::string X::WhoIsWith() const { return y_ ? y_->WhoYouAre() : std::string{"None"}; }
    uint32_t    X::constructed_counter;

    // Yのメンバ定義
    std::string Y::WhoYouAre() const { return x_ ? "Y with X" : "Y alone"; }
    std::string Y::WhoIsWith() const { return x_ ? x_->WhoYouAre() : std::string{"None"}; }
    uint32_t    Y::constructed_counter;
```

上記のクラスの動作を以下に示したコードで示す。

```cpp
    //  example/stdlib_and_concepts/shared_ptr_cycle_ut.cpp 151

    {
        ASSERT_EQ(X::constructed_counter, 0);
        ASSERT_EQ(Y::constructed_counter, 0);

        auto x0 = std::make_shared<X>();       // Xオブジェクトを持つshared_ptrの生成
        ASSERT_EQ(X::constructed_counter, 1);  // Xオブジェクトは1つ生成された

        ASSERT_EQ(x0.use_count(), 1);
        ASSERT_EQ(x0->WhoIsWith(), "None");     // x0.y_は何も保持していないので、"None"
        ASSERT_EQ(x0->ref_y().use_count(), 0);  // X::y_は何も持っていない

```

x0のライフタイムに差を作るために新しいスコープを導入し、そのスコープ内で、y0を生成し、
`X::Register`、`Y::Register`を用いて、循環を作ってしまう例(メモリーリークを起こすバグ)を示す。

```cpp
    //  example/stdlib_and_concepts/shared_ptr_cycle_ut.cpp 165

        {
            auto y0 = std::make_shared<Y>();

            ASSERT_EQ(Y::constructed_counter, 1);   // Yオブジェクトは1つ生成された
            ASSERT_EQ(y0.use_count(), 1);
            ASSERT_EQ(y0->ref_x().use_count(), 0);  // y0.x_は何も持っていない
            ASSERT_EQ(y0->WhoYouAre(), "Y alone");  // y0.x_は何も持っていないので、"Y alone"

            x0->Register(y0);                       // これによりx0.y_はy0と同じYオブジェクトを持つ
            ASSERT_EQ(x0->WhoIsWith(), "Y alone");  // x0が持つYオブジェクトはまだXを持っていない状態

            y0->Register(x0);                       // これによりy0.y_はx0と同じオブジェクトを持つ
            // 上記で生成されたXオブジェクト、Yオブジェクトは、x0->Register(y0), y0->Register(x0)により
            // 相互に参照しあう状態になる
            ASSERT_EQ(X::constructed_counter, 1);   // 新しいオブジェクトが生成されるわけではない
            ASSERT_EQ(Y::constructed_counter, 1);   // 新しいオブジェクトが生成されるわけではない

            ASSERT_EQ(y0->WhoYouAre(), "Y with X"); // y0.x_はXオブジェクトを持っている
            ASSERT_EQ(x0->WhoYouAre(), "X with Y"); // x0.y_はYオブジェクトを持っている

            ASSERT_EQ(y0->WhoIsWith(), "X with Y"); // y0.x_はXオブジェクトを持っている
            ASSERT_EQ(x0->WhoIsWith(), "Y with X"); // x0.y_はYオブジェクトを持っている

            // 現時点で、x0とy0がお互いを持ち合う状態であることが確認できた
```

<!-- pu:essential/plant_uml/shared_cyclic.pu--><p><img src="data:image/png;base64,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" /></p>

下記のコードでは、y0がスコープアウトするが、そのタイミングでは、x0はまだ健在であるため、
Yオブジェクトの参照カウントは1になる(x0::y_が存在するため0にならない)。

```cpp
    //  example/stdlib_and_concepts/shared_ptr_cycle_ut.cpp 192

            ASSERT_EQ(x0.use_count(), 2);           // x0、y0が相互に参照するので参照カウントが2に
            ASSERT_EQ(y0.use_count(), 2);           // x0、y0が相互に参照するので参照カウントが2に
            ASSERT_EQ(y0->ref_x().use_count(), 2);  // y0.x_の参照カウントは2
            ASSERT_EQ(x0->ref_y().use_count(), 2);  // x0.y_の参照カウントは2
        }  //ここでy0がスコープアウトするため、y0にはアクセスできないが、
           //x0を介して、y0が持っていたYオブジェクトにはアクセスできる

        ASSERT_EQ(x0->ref_y().use_count(), 1);  // y0がスコープアウトしたため、Yオブジェクトの参照カウントが減った
        ASSERT_EQ(x0->ref_y()->WhoYouAre(), "Y with X");  // x0.y_はXオブジェクトを持っている
```

<!-- pu:essential/plant_uml/shared_cyclic_2.pu--><p><img src="data:image/png;base64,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2bzkkkuciZGSXvMSzVrcAwuLEv32228PFL1qXb9+/ffffz98bymMmNTdP89bKZ+e/fzzzxUPeq4T/jTFoMm9Huvf//535Bcq1LKunvOitEvB37x587p165b49CjyvUlNJY13pjWcLrvssvASadeunc7T3dR0ULGt3umHoqz1GmOFZat57bXXOl+GueCCC3R6Xbp0cXf169dPJZHPb6JBTForEM8xqXmk83clNaeM3FviEoj/mNTd84wzzmjQoIHmQ+a+8lDypaSkOOupqaluqDj3wfXr1wfCPqLZsmVL9xOYumOW8krv+eeff/311zvrmzZtcl/NO/fcc2+88UZn/c0331Tja9asKfQ+jcKIOHQ3jfISlR6TkddQUx/NF5XfzubQoUN1Yu7bdT179tSs0U0OZarzeqYuhfHxHI2oTp066aE7d+6sMdawYUO1s3z58vA6XirkvUk1ogfVzGnZsmXmvkOCweBxxx131llnmTu8OR/iDX8mES4yJiMpIy+++OLwkldffVVHPfDAA26JnnM4Uar41ET/l19+Ka59uLLUvOWWW0499VT9rDUg3c/xiiaRxx9/vFL/8OrRIiatFYjnmNTiTCWTRiZF7ipxCcR/TMrEiRMDYZMbL4EiXpsdO3Y88cQTFVGDBg3SVC9QFCqa+pxwwgkqcZ5uO+8Fiu7dml/eddddY8aMadOmjQ7ctWuX21Q4503EpKQktdy4cWPdjJwgcd4c6tWr18iRI5VPasR5razE03CaCl8P31S1K6+88qGHHnJmVEa/HKXHZGHENdywYUPNmjX1bEAdTE5OVsy4LxHrOYEmLjfddNP333+vR/zxxx81TezTp09xW0XUnWeffVZZGyj6pE9e0URct+bExMTatWt/+OGH4ZWVZHUjON3/fTGpR9eUV09E1ILOVoPcrHHIZ5995nyWqizfINRzpjfeeEM/I9XXUV4/9LLEpPPm7ty5c9WmUu3pp5/WZdFIcP8P6klVoOjDxlo/s4hK1C+Nnx07duhKuo9expovvvhioOiTX/r3kUceKSx6fqDH1c9IZ6LnZE5rFYWYtFYgzmPyytuvrFm75qT0SZG7SlwCVsTk4MGD69Sp4/UhRlegiNfmV199dcUVV+hWpbnRqFGj1KBCRfOn22+/vX79+rprG79cRnt1P1KWtG7d+r333gvfZXjiiSdOP/10zaKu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" /></p>

ここでの状態をまとめると、

- y0がもともと持っていたXオブジェクトは健在(このオブジェクトはx0が持っているものでもあるため、use_countは2のまま)
- x0が宣言されたスコープが残っているため、当然ながらx0は健在
- x0はYオブジェクトを持ったままではあるが、y0がスコープアウトしたため、Yオブジェクトのuse_countは1に減った

  
次のコードでは、x0がスコープアウトし、y0がもともと持っていたXオブジェクトは健在であるため、
Xオブジェクトの参照カウントも1になる。このため、x0、y0がスコープアウトした状態でも、
X、Yオブジェクトの参照カウントは0にならず、従ってこれらのオブジェクトは解放されない
(shared_ptrは参照カウントが1->0に変化するタイミングで保持するオブジェクトを解放する)。

```cpp
    //  example/stdlib_and_concepts/shared_ptr_cycle_ut.cpp 204
    }  // この次の行で、x0はスコープアウトするため、x0にはアクセスできず、すでにy0にもアクセスできない
    // ここではx0、y0がもともと持っていたXオブジェクト、Yオブジェクトへのポインタを完全に失ってしまった状態

    ASSERT_EQ(X::constructed_counter, 1);  // Xオブジェクトは未開放であり、リークが発生
    ASSERT_EQ(Y::constructed_counter, 1);  // Yオブジェクトは未開放であり、リークが発生
```

<!-- pu:essential/plant_uml/shared_cyclic_3.pu--><p><img src="data:image/png;base64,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" /></p>

X、Yオブジェクトへの[ハンドル](glossary.md#SS_17_5_8)を完全に失った状態であり、X、Yオブジェクトを解放する手段はない。

この問題を回避するために、[std::weak_ptr](stdlib_and_concepts.md#SS_16_6_1_4)が定義されている。

---

## 16.7 Polymorphic Memory Resource(pmr) <a id="SS_16_7"></a>
Polymorphic Memory Resource(pmr)は、
動的メモリ管理の柔軟性と効率性を向上させるための、C++17から導入された仕組みである。

[std::pmr::polymorphic_allocator](stdlib_and_concepts.md#SS_16_7_2)はC++17で導入された標準ライブラリのクラスで、
C++のメモリリソース管理を抽象化するための機能を提供する。

例えば、std::vectorは以下のように宣言されていた。

```cpp
namespace std {
  template <class T, class Allocator = allocator<T>>
  class vector;
}
```

C++17では以下のエイリアスが追加された。

```cpp
namespace std::pmr {
  template <class T>
  using vector = std::vector<T, polymorphic_allocator<T>>;
}
```

他のコンテナに関してもほぼ同様のエイリアスが追加された。

C++17で導入されたstd::pmr名前空間は、カスタマイズ可能なメモリ管理を提供し、
特に標準ライブラリのコンテナと連携して効率化を図るための統一フレームワークを提供する。
std::pmrは、
カスタマイズ可能なメモリ管理を標準ライブラリのデータ構造に統合するための統一的なフレームワークであり、
特に標準ライブラリのコンテナと連携して、動的メモリ管理を効率化することができる。

std::pmrは以下のようなメモリ管理のカスタマイズを可能にする。

* メモリアロケータをポリモーフィック(動的に選択可能)にする。
* メモリ管理ポリシーをstd::pmr::memory_resourceで定義する。
* メモリリソースを再利用して効率的な動的メモリ管理を実現する。

std::pmrの主要なコンポーネントは以下の通りである。

* [std::pmr::memory_resource](stdlib_and_concepts.md#SS_16_7_1)  
* [std::pmr::polymorphic_allocator](stdlib_and_concepts.md#SS_16_7_2)  
* [pool_resource](stdlib_and_concepts.md#SS_16_7_3)

### 16.7.1 std::pmr::memory_resource <a id="SS_16_7_1"></a>
std::pmr::memory_resourceは、
ユーザー定義のメモリリソースをカスタマイズし、
[std::pmr::polymorphic_allocator](stdlib_and_concepts.md#SS_16_7_2)を通じて利用可能にする[インターフェースクラス](core_lang_spec.md#SS_15_4_11)である。

std::pmr::memory_resourceから派生した具象クラスの実装を以下に示す。

```cpp
    //  example/stdlib_and_concepts/pmr_memory_resource_ut.cpp 64

    template <uint32_t MEM_SIZE>
    class memory_resource_variable final : public std::pmr::memory_resource {
    public:
        memory_resource_variable() noexcept
        {
            header_->next    = nullptr;
            header_->n_units = sizeof(buff_) / Inner_::unit_size;
        }

        size_t get_count() const noexcept { return unit_count_ * Inner_::unit_size; }
        bool   is_valid(void const* mem) const noexcept
        {
            return (&buff_ < mem) && (mem < &buff_.buffer[ArrayLength(buff_.buffer)]);
        }

        // ...

    private:
        using header_t = Inner_::header_t;

        Inner_::buffer_t<MEM_SIZE> buff_{};
        header_t*                  header_{reinterpret_cast<header_t*>(buff_.buffer)};
        mutable SpinLock           spin_lock_{};
        size_t                     unit_count_{sizeof(buff_) / Inner_::unit_size};
        size_t                     unit_count_min_{sizeof(buff_) / Inner_::unit_size};

        void* do_allocate(size_t size, size_t) override
        {
            auto n_units = (Roundup(Inner_::unit_size, size) / Inner_::unit_size) + 1;

            auto lock = std::lock_guard{spin_lock_};

            auto curr = header_;

            for (header_t* prev{nullptr}; curr != nullptr; prev = curr, curr = curr->next) {
                auto opt_next = std::optional<header_t*>{sprit(curr, n_units)};

                if (!opt_next) {
                    continue;
                }

                auto next = *opt_next;
                if (prev == nullptr) {
                    header_ = next;
                }
                else {
                    prev->next = next;
                }
                break;
            }

            if (curr != nullptr) {
                unit_count_ -= curr->n_units;
                unit_count_min_ = std::min(unit_count_, unit_count_min_);
                ++curr;
            }

            if (curr == nullptr) {
                throw std::bad_alloc{};
            }

            return curr;
        }

        void do_deallocate(void* mem, size_t, size_t) noexcept override
        {
            header_t* to_free = Inner_::set_back(mem);

            to_free->next = nullptr;

            auto lock = std::lock_guard{spin_lock_};

            unit_count_ += to_free->n_units;
            unit_count_min_ = std::min(unit_count_, unit_count_min_);

            if (header_ == nullptr) {
                header_ = to_free;
                return;
            }

            if (to_free < header_) {
                concat(to_free, header_);
                header_ = to_free;
                return;
            }

            header_t* curr = header_;

            for (; curr->next != nullptr; curr = curr->next) {
                if (to_free < curr->next) {  // 常に curr < to_free
                    concat(to_free, curr->next);
                    concat(curr, to_free);
                    return;
                }
            }

            concat(curr, to_free);
        }

        bool do_is_equal(memory_resource const& other) const noexcept override { return this == &other; }
    };
```

### 16.7.2 std::pmr::polymorphic_allocator <a id="SS_16_7_2"></a>
std::pmr::polymorphic_allocatorはC++17で導入された標準ライブラリのクラスで、
C++のメモリリソース管理を抽象化するための機能を提供する。
[std::pmr::memory_resource](stdlib_and_concepts.md#SS_16_7_1)を基盤とし、
コンテナやアルゴリズムにカスタムメモリアロケーション戦略を容易に適用可能にする。
std::allocatorと異なり、型に依存せず、
ポリモーフィズムを活用してメモリリソースを切り替えられる点が特徴である。

すでに示したmemory_resource_variable([std::pmr::memory_resource](stdlib_and_concepts.md#SS_16_7_1))の単体テストを以下に示すことにより、
polymorphic_allocatorの使用例とする。

```cpp
    //  example/stdlib_and_concepts/pmr_memory_resource_ut.cpp 208

    constexpr uint32_t            max = 1024;
    memory_resource_variable<max> mrv;
    memory_resource_variable<max> mrv2;

    ASSERT_EQ(mrv, mrv);
    ASSERT_NE(mrv, mrv2);

    {
        auto remaings1 = mrv.get_count();

        ASSERT_GE(max, remaings1);

        // std::basic_stringにカスタムアロケータを適用
        using pmr_string = std::basic_string<char, std::char_traits<char>, std::pmr::polymorphic_allocator<char>>;
        std::pmr::polymorphic_allocator<char> allocator(&mrv);

        // カスタムアロケータを使って文字列を作成
        pmr_string str("custom allocator!", allocator);
        auto       remaings2 = mrv.get_count();
        // アサーション: 文字列の内容を確認

        ASSERT_GT(remaings1, remaings2);
        ASSERT_EQ("custom allocator!", str);

        ASSERT_TRUE(mrv.is_valid(str.c_str()));  // strの内部メモリがmrvの内部であることの確認

        auto str3 = str + str + str;
        ASSERT_EQ(str.size() * 3 + 1, str3.size() + 1);
        ASSERT_THROW(str3 = pmr_string(2000, 'a'), std::bad_alloc);  // メモリの枯渇テスト
    }

    ASSERT_GE(max, mrv.get_count());  // 解放後のメモリの回復のテスト
```

### 16.7.3 pool_resource <a id="SS_16_7_3"></a>
pool_resourceは[std::pmr::memory_resource](stdlib_and_concepts.md#SS_16_7_1)を基底とする下記の2つの具象クラスである。

* std::pmr::synchronized_pool_resourceは下記のような特徴を持つメモリプールである。
    * 非同期のメモリプールリソース
    * シングルスレッド環境での高速なメモリ割り当てに適する
    * 排他制御のオーバーヘッドがない
    * 以下に使用例を示す。

```cpp
    //  example/stdlib_and_concepts/pool_resource_ut.cpp 10

    std::pmr::unsynchronized_pool_resource pool_resource(
        std::pmr::pool_options{
            .max_blocks_per_chunk        = 10,   // チャンクあたりの最大ブロック数
            .largest_required_pool_block = 1024  // 最大ブロックサイズ
        },
        std::pmr::new_delete_resource()  // フォールバックリソース
    );

    // vectorを使用したメモリ割り当てのテスト
    {
        std::pmr::vector<int> vec{&pool_resource};

        // ベクターへの要素追加
        vec.push_back(42);
        vec.push_back(100);

        // メモリ割り当てと要素の検証
        ASSERT_EQ(vec.size(), 2);
        ASSERT_EQ(vec[0], 42);
        ASSERT_EQ(vec[1], 100);
    }
```

* std::pmr::unsynchronized_pool_resource は下記のような特徴を持つメモリプールである。
    * スレッドセーフなメモリプールリソース
    * 複数のスレッドから同時にアクセス可能
    * 内部で排他制御を行う
    * 以下に使用例を示す。

```cpp
    //  example/stdlib_and_concepts/pool_resource_ut.cpp 38

    std::pmr::synchronized_pool_resource shared_pool;

    auto thread_func = [&shared_pool](int thread_id) {
        std::pmr::vector<int> local_vec{&shared_pool};

        // スレッドごとに異なる要素を追加
        local_vec.push_back(thread_id * 10);
        local_vec.push_back(thread_id * 20);

        ASSERT_EQ(local_vec.size(), 2);
    };

    // 複数スレッドでの同時使用
    std::thread t1(thread_func, 1);
    std::thread t2(thread_func, 2);

    t1.join();
    t2.join();
```


## 16.8 コンテナ <a id="SS_16_8"></a>
データを格納し、
効率的に操作するための汎用的なデータ構造を提供するC++標準ライブラリの下記のようなクラス群である。

* [シーケンスコンテナ(Sequence Containers)](stdlib_and_concepts.md#SS_16_8_1)
* [連想コンテナ(Associative Containers)(---)
* [無順序連想コンテナ(Unordered Associative Containers)](stdlib_and_concepts.md#SS_16_8_3)
* [コンテナアダプタ(Container Adapters)](stdlib_and_concepts.md#SS_16_8_4)
* [特殊なコンテナ](stdlib_and_concepts.md#SS_16_8_5)

### 16.8.1 シーケンスコンテナ(Sequence Containers) <a id="SS_16_8_1"></a>
データが挿入順に保持され、順序が重要な場合に使用する。

| コンテナ                 | 説明                                                                |
|--------------------------|---------------------------------------------------------------------|
| `std::vector`            | 動的な配列で、ランダムアクセスが高速。末尾への挿入/削除が効率的     |
| `std::deque`             | 両端に効率的な挿入/削除が可能な動的配列                             |
| `std::list`              | 双方向リスト。要素の順序を維持し、中間の挿入/削除が効率的           |
| [std::forward_list](stdlib_and_concepts.md#SS_16_8_1_1) | 単方向リスト。軽量だが、双方向の操作はできない                      |
| `std::array`             | 固定長配列で、サイズがコンパイル時に決まる                          |
| `std::string`            | 可変長の文字列を管理するクラス(厳密には`std::basic_string`の特殊化) |

#### 16.8.1.1 std::forward_list <a id="SS_16_8_1_1"></a>

```cpp
    //  example/stdlib_and_concepts/container_ut.cpp 14

    std::forward_list<int> fl{1, 2, 3};

    // 要素の挿入
    EXPECT_EQ(fl.front(), 1);
    fl.push_front(0);
    EXPECT_EQ(fl.front(), 0);

    auto it = fl.begin();
    EXPECT_EQ(*++it, 1);
    EXPECT_EQ(*++it, 2);
    EXPECT_EQ(*++it, 3);
```

### 16.8.2 連想コンテナ(Associative Containers) <a id="SS_16_8_2"></a>
データがキーに基づいて自動的にソートされ、検索が高速である。

| コンテナ           | 説明                                             |
|--------------------|--------------------------------------------------|
| `std::set`         | 要素がソートされ、重複が許されない集合           |
| `std::multiset`    | ソートされるが、重複が許される集合               |
| `std::map`         | ソートされたキーと値のペアを保持。キーは一意     |
| `std::multimap`    | ソートされたキーと値のペアを保持。キーは重複可能 |

### 16.8.3 無順序連想コンテナ(Unordered Associative Containers) <a id="SS_16_8_3"></a>
ハッシュテーブルを基盤としたコンテナで、順序を保証しないが高速な検索を提供する。

| コンテナ                  | 説明                                                   |
|---------------------------|--------------------------------------------------------|
| [std::unordered_set](stdlib_and_concepts.md#SS_16_8_3_1) | ハッシュテーブルベースの集合。重複は許されない         |
| `std::unordered_multiset` | ハッシュテーブルベースの集合。重複が許される           |
| [std::unordered_map](stdlib_and_concepts.md#SS_16_8_3_2) | ハッシュテーブルベースのキーと値のペア。キーは一意     |
| `std::unordered_multimap` | ハッシュテーブルベースのキーと値のペア。キーは重複可能 |
| [std::type_index](stdlib_and_concepts.md#SS_16_8_3_3)    | 型情報型を連想コンテナのキーとして使用するためのクラス |

#### 16.8.3.1 std::unordered_set <a id="SS_16_8_3_1"></a>

```cpp
    //  example/stdlib_and_concepts/container_ut.cpp 32

    std::unordered_set<int> uset{1, 2, 3};

    // 要素の挿入
    uset.insert(4);
    uset.insert(5);

    // 存在確認
    EXPECT_NE(uset.find(1), uset.end());
    EXPECT_NE(uset.find(4), uset.end());
    EXPECT_EQ(uset.find(6), uset.end());

    // サイズの確認
    EXPECT_EQ(uset.size(), 5);
```

#### 16.8.3.2 std::unordered_map <a id="SS_16_8_3_2"></a>

```cpp
    //  example/stdlib_and_concepts/container_ut.cpp 52

    std::unordered_map<int, std::string> umap;

    // 要素の挿入
    umap[1] = "one";
    umap[2] = "two";
    umap[3] = "three";

    // 要素の確認
    EXPECT_EQ(umap[1], "one");
    EXPECT_EQ(umap[2], "two");
    EXPECT_EQ(umap[3], "three");

    // 存在確認
    EXPECT_NE(umap.find(1), umap.end());
    EXPECT_EQ(umap.find(4), umap.end());
```

#### 16.8.3.3 std::type_index <a id="SS_16_8_3_3"></a>
std::type_indexはコンテナではないが、
型情報型を連想コンテナのキーとして使用するためのクラスであるため、この場所に掲載する。

```cpp
    //  example/stdlib_and_concepts/container_ut.cpp 74

    std::unordered_map<std::type_index, std::string> type_map;

    // std::type_indexを使って型をキーとしてマッピング
    type_map[typeid(int)]         = "int";
    type_map[typeid(double)]      = "double";
    type_map[typeid(std::string)] = "string";

    // マッピングの確認
    EXPECT_EQ(type_map[typeid(int)], "int");
    EXPECT_EQ(type_map[typeid(double)], "double");
    EXPECT_EQ(type_map[typeid(std::string)], "string");

    // 存在しない型の確認
    EXPECT_EQ(type_map.find(typeid(float)), type_map.end());
```


### 16.8.4 コンテナアダプタ(Container Adapters) <a id="SS_16_8_4"></a>
特定の操作のみを公開するためのラッパーコンテナ。

| コンテナ              | 説明                                     |
|-----------------------|------------------------------------------|
| `std::stack`          | LIFO(後入れ先出し)操作を提供するアダプタ |
| `std::queue`          | FIFO(先入れ先出し)操作を提供するアダプタ |
| `std::priority_queue` | 優先度に基づく操作を提供するアダプタ     |

### 16.8.5 特殊なコンテナ <a id="SS_16_8_5"></a>
上記したようなコンテナとは一線を画すが、特定の用途や目的のために設計された一種のコンテナ。

| コンテナ             | 説明                                                       |
|----------------------|------------------------------------------------------------|
| `std::span`          | 生ポインタや配列を抽象化し、安全に操作するための軽量ビュー |
| `std::bitset`        | 固定長のビット集合を管理するクラス                         |
| `std::basic_string`  | カスタム文字型をサポートする文字列コンテナ                 |

## 16.9 std::optional <a id="SS_16_9"></a>
C++17から導入されたstd::optionalには、以下のような2つの用途がある。
以下の用途2から、
このクラスがオブジェクトのダイナミックなメモリアロケーションを行うような印象を受けるが、
そのようなことは行わない。
このクラスがオブジェクトのダイナミックな生成が必要になった場合、プレースメントnewを実行する。
ただし、std::optionalが保持する型自身がnewを実行する場合は、この限りではない。

1. 関数の任意の型の[戻り値の無効表現](stdlib_and_concepts.md#SS_16_9_1)を持たせる
2. [オブジェクトの遅延初期化](stdlib_and_concepts.md#SS_16_9_2)する(初期化処理が重く、
   条件によってはそれが無駄になる場合にこの機能を使う)

### 16.9.1 戻り値の無効表現 <a id="SS_16_9_1"></a>

```cpp
    //  example/stdlib_and_concepts/optional_ut.cpp 11

    /// @brief 指定されたファイル名から拡張子を取得する。
    /// @param filename ファイル名（パスを含む場合も可）
    /// @return 拡張子を文字列として返す。拡張子がない場合は std::nullopt を返す。
    std::optional<std::string> file_extension(std::string const& filename)
    {
        size_t pos = filename.rfind('.');
        if (pos == std::string::npos || pos == filename.length() - 1) {
            return std::nullopt;  // 値が存在しない
        }
        return filename.substr(pos + 1);
    }
```
```cpp
    //  example/stdlib_and_concepts/optional_ut.cpp 28

    auto ret0 = file_extension("xxx.yyy");

    ASSERT_TRUE(ret0);  // 値を保持している
    ASSERT_EQ("yyy", *ret0);

    auto ret1 = file_extension("xxx");

    ASSERT_FALSE(ret1);  // 値を保持していない
    // ASSERT_THROW(*ret1, std::exception);  // 未定義動作(エクセプションは発生しない)
    ASSERT_THROW(ret1.value(), std::bad_optional_access);  // 値非保持の場合、エクセプション発生
```


### 16.9.2 オブジェクトの遅延初期化 <a id="SS_16_9_2"></a>

```cpp
    //  example/stdlib_and_concepts/optional_ut.cpp 43

    class HeavyResource {
    public:
        HeavyResource() : large_erea_{0xdeadbeaf}
        {  // large_erea_[0]を44にする
            initialied = true;
        }
        bool     is_ready() const noexcept { return large_erea_[0] == 0xdeadbeaf; }
        uint32_t operator[](size_t index) const noexcept { return large_erea_[index]; }

        static bool initialied;

    private:
        uint32_t large_erea_[1024];
    };
    bool HeavyResource::initialied;
```
```cpp
    //  example/stdlib_and_concepts/optional_ut.cpp 64

    std::optional<HeavyResource> resource;

    // resourceの内部のHeavyResourceは未初期化
    ASSERT_FALSE(resource.has_value());
    ASSERT_FALSE(HeavyResource::initialied);
    ASSERT_NE(0xdeadbeaf, (*resource)[0]);  // 未定義動作

    // resourceの内部のHeavyResourceの遅延初期化
    resource.emplace();  // std::optionalの内部でplacement newが実行される

    // ここから下は定義動作
    ASSERT_TRUE(HeavyResource::initialied);  // resourceの内部のHeavyResourceは初期化済み
    ASSERT_TRUE(resource.has_value());

    ASSERT_TRUE(resource->is_ready());
    ASSERT_EQ(0xdeadbeaf, (*resource)[0]);
```


## 16.10 std::variant <a id="SS_16_10"></a>
std::variantは、C++17で導入された型安全なunionである。
このクラスは複数の型のうち1つの値を保持することができ、
従来のunionに伴う低レベルな操作の安全性の問題を解消するために設計された。

std::variant自身では、オブジェクトのダイナミックな生成が必要な場合でも通常のnewを実行せず、
代わりにプレースメントnewを用いる
(以下のコード例のようにstd::variantが保持する型自身がnewを実行する場合は、この限りではない)。

以下にstd::variantの典型的な使用例を示す。

```cpp
    //  example/stdlib_and_concepts/variant_ut.cpp 13

    std::variant<int, std::string, double> var  = 10;
    auto                                   var2 = var;  // コピーコンストラクタの呼び出し

    ASSERT_EQ(std::get<int>(var), 10);  // 型intの値を取り出す

    // 型std::stringの値を取り出すが、その値は持っていないのでエクセプション発生
    ASSERT_THROW(std::get<std::string>(var), std::bad_variant_access);

    var = "variant";  // "variant"はstd::stringに変更され、varにムーブされる
    ASSERT_EQ(std::get<std::string>(var), "variant");

    ASSERT_NE(var, var2);  // 保持している値の型が違う

    var2.emplace<std::string>("variant");  // "variant"からvar2の値を直接生成するため、
                                           // 文字列代入より若干効率的
    ASSERT_EQ(var, var2);

    var = 1.0;
    ASSERT_FLOAT_EQ(std::get<2>(var), 1.0);  // 2番目の型の値を取得
```

std::variantとstd::visit([Visitor](design_pattern.md#SS_9_4_5)パターンの実装の一種)を組み合わせた場合の使用例を以下に示す。

```cpp
    //  example/stdlib_and_concepts/variant_ut.cpp 37

    void output_from_variant(std::variant<int, double, std::string> const& var, std::ostringstream& oss)
    {
        std::visit([&oss](auto&& arg) { oss.str().empty() ? oss << arg : oss << "|" << arg; }, var);
    }
```
```cpp
    //  example/stdlib_and_concepts/variant_ut.cpp 47

    std::ostringstream                     oss;
    std::variant<int, double, std::string> var = 42;

    output_from_variant(var, oss);
    ASSERT_EQ("42", oss.str());

    var = 3.14;
    output_from_variant(var, oss);
    ASSERT_EQ("42|3.14", oss.str());

    var = "Hello, world!";
    output_from_variant(var, oss);
    ASSERT_EQ("42|3.14|Hello, world!", oss.str());
```


## 16.11 オブジェクトの比較 <a id="SS_16_11"></a>
### 16.11.1 std::rel_ops <a id="SS_16_11_1"></a>
クラスに`operator==`と`operator<`の2つの演算子が定義されていれば、
それがメンバか否かにかかわらず、他の比較演算子 !=、<=、>、>= はこれらを基に自動的に導出できる。
std::rel_opsでは`operator==`と`operator<=` を基に他の比較演算子を機械的に生成する仕組みが提供されている。

次の例では、std::rel_opsを利用して、少ないコードで全ての比較演算子をサポートする例を示す。

```cpp
    //  example/stdlib_and_concepts/comparison_stdlib_ut.cpp 12

    class Integer {
    public:
        Integer(int x) noexcept : x_{x} {}

        // operator==とoperator<だけを定義
        int get() const noexcept { return x_; }

        // メンバ関数の比較演算子
        bool operator==(Integer const& other) const noexcept { return x_ == other.x_; }
        bool operator<(Integer const& other) const noexcept { return x_ < other.x_; }

    private:
        int x_;
    };
```

```cpp
    //  example/stdlib_and_concepts/comparison_stdlib_ut.cpp 32

    using namespace std::rel_ops;  // std::rel_opsを使うために名前空間を追加

    auto a = Integer{5};
    auto b = Integer{10};
    auto c = Integer{5};

    // std::rel_opsとは無関係に直接定義
    ASSERT_TRUE(a == c);   // a == c
    ASSERT_FALSE(a == b);  // !(a == b)
    ASSERT_TRUE(a < b);    // aはbより小さい
    ASSERT_FALSE(b < a);   // bはaより小さくない

    // std::rel_ops による!=, <=, >, >=の定義
    ASSERT_TRUE(a != b);   // aとbは異なる
    ASSERT_TRUE(a <= b);   // aはb以下
    ASSERT_TRUE(b > a);    // bはaより大きい
    ASSERT_FALSE(a >= b);  // aはb以上ではない
```

なお、std::rel_opsはC++20から導入された[<=>演算子](core_lang_spec.md#SS_15_6_4_1)により不要になったため、
非推奨とされた。

### 16.11.2 std::tuppleを使用した比較演算子の実装方法 <a id="SS_16_11_2"></a>
クラスのメンバが多い場合、[==演算子](core_lang_spec.md#SS_15_6_3)で示したような方法は、
可読性、保守性の問題が発生する場合が多い。下記に示す方法はこの問題を幾分緩和する。

```cpp
    //  example/stdlib_and_concepts/comparison_stdlib_ut.cpp 56

    struct Point {
        int x;
        int y;

        bool operator==(Point const& other) const noexcept { return std::tie(x, y) == std::tie(other.x, other.y); }

        bool operator<(Point const& other) const noexcept { return std::tie(x, y) < std::tie(other.x, other.y); }
    };
```
```cpp
    //  example/stdlib_and_concepts/comparison_stdlib_ut.cpp 70

    auto a = Point{1, 2};
    auto b = Point{1, 3};
    auto c = Point{1, 2};

    using namespace std::rel_ops;  // std::rel_opsを使うために名前空間を追加

    ASSERT_TRUE(a == c);
    ASSERT_TRUE(a != b);
    ASSERT_TRUE(a < b);
    ASSERT_FALSE(a > b);
```

## 16.12 その他 <a id="SS_16_12"></a>
### 16.12.1 SSO(Small String Optimization) <a id="SS_16_12_1"></a>
一般にstd::stringで文字列を保持する場合、newしたメモリが使用される。
64ビット環境であれば、newしたメモリのアドレスを保持する領域は8バイトになる。
std::stringで保持する文字列が終端の'\0'も含め8バイト以下である場合、
アドレスを保持する領域をその文字列の格納に使用すれば、newする必要がない(当然deleteも不要)。
こうすることで、短い文字列を保持するstd::stringオブジェクトは効率的に動作できる。

SOOとはこのような最適化を指す。

### 16.12.2 heap allocation elision <a id="SS_16_12_2"></a>
C++11までの仕様では、new式によるダイナミックメモリアロケーションはコードに書かれた通りに、
実行されなければならず、ひとまとめにしたり省略したりすることはできなかった。
つまり、ヒープ割り当てに対する最適化は認められなかった。
ダイナミックメモリアロケーションの最適化のため、この制限は緩和され、
new/deleteの呼び出しをまとめたり省略したりすることができるようになった。

```cpp
    //  example/stdlib_and_concepts/heap_allocation_elision_ut.cpp 4

    void lump()  // 実装によっては、ダイナミックメモリアロケーションをまとめらる場合がある
    {
        int* p1 = new int{1};
        int* p2 = new int{2};
        int* p3 = new int{3};

        // 何らかの処理

        delete p1;
        delete p2;
        delete p3;

        // 上記のメモリアロケーションは、実装によっては下記のように最適化される場合がある

        int* p = new int[3]{1, 2, 3};
        // 何らかの処理

        delete[] p;
    }

    int emit()  // ダイナミックメモリアロケーションの省略
    {
        int* p = new int{10};
        delete p;

        // 上記のメモリアロケーションは、下記の用にスタックの変数に置き換える最適化が許される

        int n = 10;

        return n;
    }
```

この最適化により、std::make_sharedのようにstd::shared_ptrの参照カウントを管理するメモリブロックと、
オブジェクトの実体を1つのヒープ領域に割り当てることができ、
ダイナミックメモリアロケーションが1回に抑えられるため、メモリアクセスが高速化される。

---

[インデックス](seminer_intro.md#SS_1_2)/[章の先頭](stdlib_and_concepts.md#SS_16)/[次の章](glossary.md#SS_17)

---


<a id="SS_16_999"></a>

