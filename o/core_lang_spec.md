<!-- essential/md/core_lang_spec.md -->
# 15 C++コア言語仕様 <a id="SS_15"></a>
この章では、C++コア言語仕様について説明する。

___

__この章の構成__

15.1 [型システムと算術の基礎](core_lang_spec.md#SS_15_1)  
&emsp;15.1.1 [基本型](core_lang_spec.md#SS_15_1_1)  
&emsp;15.1.2 [組み込み型](core_lang_spec.md#SS_15_1_2)  
&emsp;15.1.3 [算術型](core_lang_spec.md#SS_15_1_3)  
&emsp;15.1.4 [汎整数型](core_lang_spec.md#SS_15_1_4)  
&emsp;15.1.5 [整数型](core_lang_spec.md#SS_15_1_5)  
&emsp;&emsp;15.1.5.1 [ビットシフトにおける未定義動作](core_lang_spec.md#SS_15_1_5_1)  

&emsp;15.1.6 [算術変換](core_lang_spec.md#SS_15_1_6)  
&emsp;15.1.7 [汎整数型昇格](core_lang_spec.md#SS_15_1_7)  
&emsp;15.1.8 [汎整数型拡張](core_lang_spec.md#SS_15_1_8)  
&emsp;15.1.9 [浮動小数点型昇格](core_lang_spec.md#SS_15_1_9)  
&emsp;15.1.10 [デフォルト引数昇格](core_lang_spec.md#SS_15_1_10)  
&emsp;15.1.11 [縮小型変換](core_lang_spec.md#SS_15_1_11)  
&emsp;15.1.12 [浮動小数点型](core_lang_spec.md#SS_15_1_12)  
&emsp;&emsp;15.1.12.1 [浮動小数点型のダイナミックレンジ](core_lang_spec.md#SS_15_1_12_1)  
&emsp;&emsp;15.1.12.2 [浮動小数点の誤差](core_lang_spec.md#SS_15_1_12_2)  
&emsp;&emsp;15.1.12.3 [イプシロン](core_lang_spec.md#SS_15_1_12_3)  
&emsp;&emsp;15.1.12.4 [浮動小数点の演算エラー](core_lang_spec.md#SS_15_1_12_4)  

15.2 [リテラル](core_lang_spec.md#SS_15_2)  
&emsp;15.2.1 [生文字列リテラル](core_lang_spec.md#SS_15_2_1)  
&emsp;15.2.2 [2進数リテラル](core_lang_spec.md#SS_15_2_2)  
&emsp;15.2.3 [数値リテラル](core_lang_spec.md#SS_15_2_3)  
&emsp;15.2.4 [ワイド文字列](core_lang_spec.md#SS_15_2_4)  
&emsp;15.2.5 [16進浮動小数点数リテラル](core_lang_spec.md#SS_15_2_5)  
&emsp;15.2.6 [ユーザー定義リテラル](core_lang_spec.md#SS_15_2_6)  
&emsp;&emsp;15.2.6.1 [ユーザ定義リテラル演算子](core_lang_spec.md#SS_15_2_6_1)  
&emsp;&emsp;15.2.6.2 [std::string型リテラル](core_lang_spec.md#SS_15_2_6_2)  
&emsp;&emsp;15.2.6.3 [std::chronoのリテラル](core_lang_spec.md#SS_15_2_6_3)  
&emsp;&emsp;15.2.6.4 [std::complexリテラル](core_lang_spec.md#SS_15_2_6_4)  

15.3 [列挙型とバイト表現](core_lang_spec.md#SS_15_3)  
&emsp;15.3.1 [enum](core_lang_spec.md#SS_15_3_1)  
&emsp;15.3.2 [enum class](core_lang_spec.md#SS_15_3_2)  
&emsp;15.3.3 [スコープドenum](core_lang_spec.md#SS_15_3_3)  
&emsp;15.3.4 [underlying type](core_lang_spec.md#SS_15_3_4)  
&emsp;15.3.5 [std::byte](core_lang_spec.md#SS_15_3_5)  
&emsp;15.3.6 [using enum](core_lang_spec.md#SS_15_3_6)  

15.4 [型とインスタンス](core_lang_spec.md#SS_15_4)  
&emsp;15.4.1 [トリビアル型](core_lang_spec.md#SS_15_4_1)  
&emsp;15.4.2 [トリビアルに破壊可能な型](core_lang_spec.md#SS_15_4_2)  
&emsp;15.4.3 [標準レイアウト型](core_lang_spec.md#SS_15_4_3)  
&emsp;15.4.4 [集成体](core_lang_spec.md#SS_15_4_4)  
&emsp;15.4.5 [POD](core_lang_spec.md#SS_15_4_5)  
&emsp;15.4.6 [不完全型](core_lang_spec.md#SS_15_4_6)  
&emsp;15.4.7 [完全型](core_lang_spec.md#SS_15_4_7)  
&emsp;15.4.8 [ポリモーフィックなクラス](core_lang_spec.md#SS_15_4_8)  
&emsp;15.4.9 [RTTI](core_lang_spec.md#SS_15_4_9)  
&emsp;&emsp;15.4.9.1 [dynamic_cast](core_lang_spec.md#SS_15_4_9_1)  
&emsp;&emsp;15.4.9.2 [typeid](core_lang_spec.md#SS_15_4_9_2)  
&emsp;&emsp;15.4.9.3 [std::type_info](core_lang_spec.md#SS_15_4_9_3)  

&emsp;15.4.10 [Run-time Type Information](core_lang_spec.md#SS_15_4_10)  
&emsp;15.4.11 [インターフェースクラス](core_lang_spec.md#SS_15_4_11)  
&emsp;15.4.12 [constインスタンス](core_lang_spec.md#SS_15_4_12)  

15.5 [定数式とコンパイル時評価](core_lang_spec.md#SS_15_5)  
&emsp;15.5.1 [constexpr](core_lang_spec.md#SS_15_5_1)  
&emsp;15.5.2 [constexpr変数](core_lang_spec.md#SS_15_5_2)  
&emsp;15.5.3 [constexpr関数](core_lang_spec.md#SS_15_5_3)  
&emsp;15.5.4 [コア定数式](core_lang_spec.md#SS_15_5_4)  
&emsp;15.5.5 [リテラル型](core_lang_spec.md#SS_15_5_5)  
&emsp;15.5.6 [constexprインスタンス](core_lang_spec.md#SS_15_5_6)  
&emsp;15.5.7 [consteval](core_lang_spec.md#SS_15_5_7)  
&emsp;15.5.8 [constinit](core_lang_spec.md#SS_15_5_8)  
&emsp;15.5.9 [constexprラムダ](core_lang_spec.md#SS_15_5_9)  

15.6 [オブジェクト生成と初期化](core_lang_spec.md#SS_15_6)  
&emsp;15.6.1 [特殊メンバ関数](core_lang_spec.md#SS_15_6_1)  
&emsp;&emsp;15.6.1.1 [初期化子リストコンストラクタ](core_lang_spec.md#SS_15_6_1_1)  
&emsp;&emsp;15.6.1.2 [継承コンストラクタ](core_lang_spec.md#SS_15_6_1_2)  
&emsp;&emsp;15.6.1.3 [委譲コンストラクタ](core_lang_spec.md#SS_15_6_1_3)  

&emsp;15.6.2 [explicit コンストラクタと型変換制御](core_lang_spec.md#SS_15_6_2)  
&emsp;&emsp;15.6.2.1 [explicit](core_lang_spec.md#SS_15_6_2_1)  
&emsp;&emsp;15.6.2.2 [暗黙の型変換](core_lang_spec.md#SS_15_6_2_2)  
&emsp;&emsp;15.6.2.3 [暗黙の型変換抑止](core_lang_spec.md#SS_15_6_2_3)  
&emsp;&emsp;15.6.2.4 [explicit(COND)](core_lang_spec.md#SS_15_6_2_4)  
&emsp;&emsp;15.6.2.5 [explicit type operator()](core_lang_spec.md#SS_15_6_2_5)  

&emsp;15.6.3 [==演算子](core_lang_spec.md#SS_15_6_3)  
&emsp;&emsp;15.6.3.1 [メンバ==演算子](core_lang_spec.md#SS_15_6_3_1)  
&emsp;&emsp;15.6.3.2 [非メンバ==演算子](core_lang_spec.md#SS_15_6_3_2)  

&emsp;15.6.4 [比較演算子](core_lang_spec.md#SS_15_6_4)  
&emsp;&emsp;15.6.4.1 [<=>演算子](core_lang_spec.md#SS_15_6_4_1)  
&emsp;&emsp;15.6.4.2 [三方比較演算子](core_lang_spec.md#SS_15_6_4_2)  
&emsp;&emsp;15.6.4.3 [spaceship operator](core_lang_spec.md#SS_15_6_4_3)  

&emsp;15.6.5 [リスト初期化](core_lang_spec.md#SS_15_6_5)  
&emsp;15.6.6 [一様初期化](core_lang_spec.md#SS_15_6_6)  
&emsp;15.6.7 [非静的なメンバ変数の初期化](core_lang_spec.md#SS_15_6_7)  
&emsp;&emsp;15.6.7.1 [NSDMI](core_lang_spec.md#SS_15_6_7_1)  
&emsp;&emsp;15.6.7.2 [初期化子リストでの初期化](core_lang_spec.md#SS_15_6_7_2)  
&emsp;&emsp;15.6.7.3 [コンストラクタ内での非静的なメンバ変数の初期値の代入](core_lang_spec.md#SS_15_6_7_3)  

&emsp;15.6.8 [オブジェクトのライフタイム](core_lang_spec.md#SS_15_6_8)  
&emsp;15.6.9 [プレースメントnew](core_lang_spec.md#SS_15_6_9)  
&emsp;15.6.10 [new (std::nothrow)](core_lang_spec.md#SS_15_6_10)  

15.7 [値カテゴリとリファレンス](core_lang_spec.md#SS_15_7)  
&emsp;15.7.1 [expression](core_lang_spec.md#SS_15_7_1)  
&emsp;&emsp;15.7.1.1 [lvalue](core_lang_spec.md#SS_15_7_1_1)  
&emsp;&emsp;15.7.1.2 [rvalue](core_lang_spec.md#SS_15_7_1_2)  
&emsp;&emsp;15.7.1.3 [xvalue](core_lang_spec.md#SS_15_7_1_3)  
&emsp;&emsp;15.7.1.4 [prvalue](core_lang_spec.md#SS_15_7_1_4)  
&emsp;&emsp;15.7.1.5 [glvalue](core_lang_spec.md#SS_15_7_1_5)  

&emsp;15.7.2 [decltypeとexpression](core_lang_spec.md#SS_15_7_2)  

15.8 [リファレンス](core_lang_spec.md#SS_15_8)  
&emsp;15.8.1 [lvalueリファレンス](core_lang_spec.md#SS_15_8_1)  
&emsp;15.8.2 [rvalueリファレンス](core_lang_spec.md#SS_15_8_2)  
&emsp;&emsp;15.8.2.1 [lvalueからの代入](core_lang_spec.md#SS_15_8_2_1)  
&emsp;&emsp;15.8.2.2 [rvalueからの代入](core_lang_spec.md#SS_15_8_2_2)  
&emsp;&emsp;15.8.2.3 [std::move(lvalue)からの代入](core_lang_spec.md#SS_15_8_2_3)  

&emsp;15.8.3 [forwardingリファレンス](core_lang_spec.md#SS_15_8_3)  
&emsp;15.8.4 [ユニバーサルリファレンス](core_lang_spec.md#SS_15_8_4)  
&emsp;15.8.5 [perfect forwarding](core_lang_spec.md#SS_15_8_5)  
&emsp;15.8.6 [リファレンスcollapsing](core_lang_spec.md#SS_15_8_6)  
&emsp;15.8.7 [リファレンス修飾](core_lang_spec.md#SS_15_8_7)  
&emsp;&emsp;15.8.7.1 [rvalue修飾](core_lang_spec.md#SS_15_8_7_1)  
&emsp;&emsp;15.8.7.2 [lvalue修飾](core_lang_spec.md#SS_15_8_7_2)  

15.9 [構文と制御構造](core_lang_spec.md#SS_15_9)  
&emsp;15.9.1 [属性構文](core_lang_spec.md#SS_15_9_1)  
&emsp;15.9.2 [範囲for文](core_lang_spec.md#SS_15_9_2)  
&emsp;15.9.3 [構造化束縛](core_lang_spec.md#SS_15_9_3)  
&emsp;15.9.4 [初期化付きif/switch文](core_lang_spec.md#SS_15_9_4)  
&emsp;&emsp;15.9.4.1 [初期化付きfor文(従来のfor文)](core_lang_spec.md#SS_15_9_4_1)  
&emsp;&emsp;15.9.4.2 [初期化付きwhile文(従来のwhile文)](core_lang_spec.md#SS_15_9_4_2)  
&emsp;&emsp;15.9.4.3 [初期化付きif文](core_lang_spec.md#SS_15_9_4_3)  
&emsp;&emsp;15.9.4.4 [初期化付きswitch文](core_lang_spec.md#SS_15_9_4_4)  

15.10 [言語拡張機能](core_lang_spec.md#SS_15_10)  
&emsp;15.10.1 [コルーチン](core_lang_spec.md#SS_15_10_1)  
&emsp;&emsp;15.10.1.1 [co_await](core_lang_spec.md#SS_15_10_1_1)  
&emsp;&emsp;15.10.1.2 [co_return](core_lang_spec.md#SS_15_10_1_2)  
&emsp;&emsp;15.10.1.3 [co_yield](core_lang_spec.md#SS_15_10_1_3)  

&emsp;15.10.2 [モジュール](core_lang_spec.md#SS_15_10_2)  
&emsp;15.10.3 [ラムダ式](core_lang_spec.md#SS_15_10_3)  
&emsp;&emsp;15.10.3.1 [クロージャ](core_lang_spec.md#SS_15_10_3_1)  
&emsp;&emsp;15.10.3.2 [クロージャ型](core_lang_spec.md#SS_15_10_3_2)  
&emsp;&emsp;15.10.3.3 [一時的ラムダ](core_lang_spec.md#SS_15_10_3_3)  
&emsp;&emsp;15.10.3.4 [transient lambda](core_lang_spec.md#SS_15_10_3_4)  

&emsp;15.10.4 [指示付き初期化](core_lang_spec.md#SS_15_10_4)  

15.11 [テンプレートと型推論](core_lang_spec.md#SS_15_11)  
&emsp;15.11.1 [SFINAE](core_lang_spec.md#SS_15_11_1)  
&emsp;15.11.2 [メタ関数](core_lang_spec.md#SS_15_11_2)  
&emsp;15.11.3 [コンセプト](core_lang_spec.md#SS_15_11_3)  
&emsp;15.11.4 [パラメータパック](core_lang_spec.md#SS_15_11_4)  
&emsp;15.11.5 [畳み込み式](core_lang_spec.md#SS_15_11_5)  
&emsp;15.11.6 [ジェネリックラムダ](core_lang_spec.md#SS_15_11_6)  
&emsp;15.11.7 [クラステンプレートのテンプレート引数の型推論](core_lang_spec.md#SS_15_11_7)  
&emsp;15.11.8 [CTAD(Class Template Argument Deduction)](core_lang_spec.md#SS_15_11_8)  
&emsp;15.11.9 [テンプレートの型推論ガイド](core_lang_spec.md#SS_15_11_9)  
&emsp;15.11.10 [変数テンプレート](core_lang_spec.md#SS_15_11_10)  
&emsp;15.11.11 [エイリアステンプレート](core_lang_spec.md#SS_15_11_11)  
&emsp;15.11.12 [constexpr if文](core_lang_spec.md#SS_15_11_12)  
&emsp;15.11.13 [autoパラメータによる関数テンプレートの簡易定義](core_lang_spec.md#SS_15_11_13)  
&emsp;15.11.14 [auto](core_lang_spec.md#SS_15_11_14)  
&emsp;15.11.15 [decltype](core_lang_spec.md#SS_15_11_15)  
&emsp;15.11.16 [decltype(auto)](core_lang_spec.md#SS_15_11_16)  
&emsp;15.11.17 [戻り値型を後置する関数宣言](core_lang_spec.md#SS_15_11_17)  
&emsp;15.11.18 [関数の戻り値型auto](core_lang_spec.md#SS_15_11_18)  
&emsp;15.11.19 [後置戻り値型auto](core_lang_spec.md#SS_15_11_19)  

15.12 [name lookupと継承構造](core_lang_spec.md#SS_15_12)  
&emsp;15.12.1 [ルックアップ](core_lang_spec.md#SS_15_12_1)  
&emsp;15.12.2 [name lookup](core_lang_spec.md#SS_15_12_2)  
&emsp;15.12.3 [two phase name lookup](core_lang_spec.md#SS_15_12_3)  
&emsp;15.12.4 [実引数依存探索](core_lang_spec.md#SS_15_12_4)  
&emsp;15.12.5 [ADL](core_lang_spec.md#SS_15_12_5)  
&emsp;15.12.6 [関連名前空間](core_lang_spec.md#SS_15_12_6)  
&emsp;15.12.7 [修飾付き関数呼び出し](core_lang_spec.md#SS_15_12_7)  
&emsp;15.12.8 [hidden-friend関数](core_lang_spec.md#SS_15_12_8)  
&emsp;15.12.9 [name-hiding](core_lang_spec.md#SS_15_12_9)  
&emsp;15.12.10 [ダイヤモンド継承](core_lang_spec.md#SS_15_12_10)  
&emsp;15.12.11 [仮想継承](core_lang_spec.md#SS_15_12_11)  
&emsp;15.12.12 [仮想基底](core_lang_spec.md#SS_15_12_12)  
&emsp;15.12.13 [ドミナンス](core_lang_spec.md#SS_15_12_13)  
&emsp;&emsp;15.12.13.1 [ダイヤモンド継承を含まない場合](core_lang_spec.md#SS_15_12_13_1)  
&emsp;&emsp;15.12.13.2 [ダイヤモンド継承かつそれが仮想継承でない場合](core_lang_spec.md#SS_15_12_13_2)  
&emsp;&emsp;15.12.13.3 [ダイヤモンド継承かつそれが仮想継承である場合](core_lang_spec.md#SS_15_12_13_3)  

&emsp;15.12.14 [using宣言](core_lang_spec.md#SS_15_12_14)  
&emsp;15.12.15 [usingディレクティブ](core_lang_spec.md#SS_15_12_15)  

15.13 [エクセプション](core_lang_spec.md#SS_15_13)  
&emsp;15.13.1 [try-catch](core_lang_spec.md#SS_15_13_1)  
&emsp;15.13.2 [関数tryブロック](core_lang_spec.md#SS_15_13_2)  
&emsp;15.13.3 [エクセプションのthrow](core_lang_spec.md#SS_15_13_3)  
&emsp;15.13.4 [エクセプションの再throw](core_lang_spec.md#SS_15_13_4)  
&emsp;15.13.5 [catch-all](core_lang_spec.md#SS_15_13_5)  
&emsp;15.13.6 [noexcept](core_lang_spec.md#SS_15_13_6)  
&emsp;15.13.7 [エクセプション安全性の保証](core_lang_spec.md#SS_15_13_7)  
&emsp;&emsp;15.13.7.1 [no-fail保証](core_lang_spec.md#SS_15_13_7_1)  
&emsp;&emsp;15.13.7.2 [強い安全性の保証](core_lang_spec.md#SS_15_13_7_2)  
&emsp;&emsp;15.13.7.3 [基本的な安全性の保証](core_lang_spec.md#SS_15_13_7_3)  

&emsp;15.13.8 [exception-unfriendly](core_lang_spec.md#SS_15_13_8)  

15.14 [言語仕様の定義要素](core_lang_spec.md#SS_15_14)  
&emsp;15.14.1 [ill-formed](core_lang_spec.md#SS_15_14_1)  
&emsp;15.14.2 [well-formed](core_lang_spec.md#SS_15_14_2)  
&emsp;15.14.3 [未定義動作](core_lang_spec.md#SS_15_14_3)  
&emsp;15.14.4 [未規定動作](core_lang_spec.md#SS_15_14_4)  
&emsp;15.14.5 [未定義動作と未規定動作](core_lang_spec.md#SS_15_14_5)  
&emsp;15.14.6 [被修飾型](core_lang_spec.md#SS_15_14_6)  
&emsp;15.14.7 [実引数/仮引数](core_lang_spec.md#SS_15_14_7)  
&emsp;15.14.8 [単純代入](core_lang_spec.md#SS_15_14_8)  
&emsp;15.14.9 [one-definition rule](core_lang_spec.md#SS_15_14_9)  
&emsp;15.14.10 [ODR](core_lang_spec.md#SS_15_14_10)  
&emsp;15.14.11 [型特性キーワード](core_lang_spec.md#SS_15_14_11)  
&emsp;&emsp;15.14.11.1 [alignof](core_lang_spec.md#SS_15_14_11_1)  
&emsp;&emsp;15.14.11.2 [alignas](core_lang_spec.md#SS_15_14_11_2)  
&emsp;&emsp;15.14.11.3 [addressof](core_lang_spec.md#SS_15_14_11_3)  

&emsp;15.14.12 [演算子のオペランドの評価順位](core_lang_spec.md#SS_15_14_12)  

15.15 [その他](core_lang_spec.md#SS_15_15)  
&emsp;15.15.1 [RVO(Return Value Optimization)](core_lang_spec.md#SS_15_15_1)  
&emsp;15.15.2 [トライグラフ](core_lang_spec.md#SS_15_15_2)  
  
  

___


[インデックス](seminer_intro.md#SS_1_2)/[章の最後](core_lang_spec.md#SS_15_999)/[次の章](stdlib_and_concepts.md#SS_16)

___

## 15.1 型システムと算術の基礎 <a id="SS_15_1"></a>

### 15.1.1 基本型 <a id="SS_15_1_1"></a>
基本型(fundamental types)は、C++の標準で定義されている型で、
特別なキーワードを使用して直接宣言できる型の総称である。
[組み込み型](core_lang_spec.md#SS_15_1_2)とも呼ばれることもある。

基本型は以下のに示した型によって構成される。

* [算術型](core_lang_spec.md#SS_15_1_3)
* [汎整数型](core_lang_spec.md#SS_15_1_4)
* [浮動小数点型](core_lang_spec.md#SS_15_1_12)
* void
* 上記した型のポインタ型

注:  
リファレンスは基本型に含まれない。

### 15.1.2 組み込み型 <a id="SS_15_1_2"></a>
組み込み型(built-in types)は[基本型](core_lang_spec.md#SS_15_1_1)(fundamental types)の別称。

### 15.1.3 算術型 <a id="SS_15_1_3"></a>
算術型とは下記の型の総称である。

* [汎整数型](core_lang_spec.md#SS_15_1_4)(bool, char, int, unsigned int, long long等)
* [浮動小数点型](core_lang_spec.md#SS_15_1_12)(float、double、long double)

算術型のサイズは下記のように規定されている。

* 1 == sizeof(bool) == sizeof(char)
* sizeof(char) <= sizeof(short) <= sizeof(int) <= sizeof(long) <= sizeof(long long)
* 4 <= sizeof(long)
* 8 <= sizeof(long long)
* 4 == sizeof(float)
* 8 == sizeof(double) <= sizeof(long double)

### 15.1.4 汎整数型 <a id="SS_15_1_4"></a>
汎整数型とは下記の型の総称である。

* 論理型(bool)
* 文字型(char、wchar_t等)
* [整数型](core_lang_spec.md#SS_15_1_5)(int、unsigned int、long等)

### 15.1.5 整数型 <a id="SS_15_1_5"></a>
整数型とは下記の型の総称である。

* signed char
* unsigned char
* short
* unsigned short
* int
* unsigned int
* long
* unsigned long
* long long
* unsigned long long

#### 15.1.5.1 ビットシフトにおける未定義動作 <a id="SS_15_1_5_1"></a>

__[動作の分類]__

| 条件                     | unsigned                   | signed (C++17以前) | signed (C++20以降)   |
|--------------------------|:---------------------------|--------------------|----------------------|
| シフト量が負             | 未定義動作                 | 未定義動作         | 未定義動作           |
| シフト量 ≥ ビット数      | 未定義動作                 | 未定義動作         | 未定義動作           |
| 負の値の左シフト         | N/A                        | 未定義動作         | 未定義動作           |
| 左シフトでオーバーフロー | 定義済み(ラップアラウンド) | 未定義動作         | 未定義動作           |
| 負の値の右シフト         | N/A                        | 実装定義           | 定義済み(算術シフト) |
| 正の値の右シフト         | 定義済み（論理シフト）     | 定義済み           | 定義済み             |

__[具体例]__

| コード例                        | 動作                       | 説明                                                 |
|---------------------------------|----------------------------|------------------------------------------------------|
| `x << -1`                       | 未定義動作                 | 負のシフト量(型に関わらず)                           |
| `x << 32`                       | 未定義動作                 | シフト量がビット数以上(intが32ビットの場合)          |
| `int x = -1; x << 1`            | 未定義動作                 | 負の値の左シフト                                     |
| `int x = INT_MAX; x << 1`       | 未定義動作                 | オーバーフロー                                       |
| `unsigned x = UINT_MAX; x << 1` | 定義済み                   | ラップアラウンド(結果は最大値の2倍を2^nで割った余り) |
| `int x = -8; x >> 1`            | 実装定義(上記テーブル参照) | 負の値の右シフト                                     |
| `unsigned x = 8; x >> 1`        | 定義済み                   | 論理シフト                                           |

__[安全なビットシフトのガイドライン]__

| 推奨事項                      | 理由                          |
|-------------------------------|-------------------------------|
| 符号なし整数型を使用(注)      | 未定義動作を回避しやすい      |
| シフト量の範囲チェック        | 0 ≤ シフト量 < ビット数を保証 |
| 負の値をシフトしない          | 未定義動作の原因              |
| オーバーフローの可能性を考慮  | 特にsigned型での左シフト      |
| 静的解析ツールを活用          | コンパイル時に検出可能        |
(注) 符号なし[整数型](core_lang_spec.md#SS_15_1_5)変数(us)をオペランドにした左ビットシフトがオーバーフローした場合、
     usが整数昇格によりintに変換されるため、未定義動作になる可能性がある。

### 15.1.6 算術変換 <a id="SS_15_1_6"></a>
C++における算術変換とは、算術演算の1つのオペランドが他のオペランドと同じ型でない場合、
1つのオペランドを他のオペランドと同じ型に変換するプロセスのことを指す。

算術変換は、[汎整数型昇格](core_lang_spec.md#SS_15_1_7)と通常算術変換に分けられる。

```cpp
    //  example/core_lang_spec/integral_promotion_ut.cpp 11

    bool           bval{};
    char           cval{};
    short          sval{};
    unsigned short usval{};
    int            ival{};
    unsigned int   uival{};
    long           lval{};
    unsigned long  ulval{};
    float          fval{};
    double         dval{};

    auto ret_0 = 3.14159 + 'a';  // 'a'は汎整数拡張でintになった後、さらに通常算術変換でdoubleに
    static_assert(std::is_same<decltype(ret_0), double>::value, "");

    auto ret_1 = dval + ival;  // ivalは通常算術変換でdoubleに
    static_assert(std::is_same<decltype(ret_1), double>::value, "");

    auto ret_2 = dval + fval;  // fvalは通常算術変換でdoubleに
    static_assert(std::is_same<decltype(ret_2), double>::value, "");

    auto ret_3 = ival = dval;  // dvalは通常算術変換でintに
    static_assert(std::is_same<decltype(ret_3), int>::value, "");

    bval = dval;  // dvalは通常算術変換でboolに
    ASSERT_FALSE(bval);

    auto ret_4 = cval + fval;  // cvalは汎整数拡張でintになった後、さらに通常算術変換でfloatに
    static_assert(std::is_same<decltype(ret_4), float>::value, "");

    auto ret_5 = sval + cval;  // svalとcvalは汎整数拡張でintに
    static_assert(std::is_same<decltype(ret_5), int>::value, "");

    auto ret_6 = cval + lval;  // cvalはは汎整数拡張でintになった後、通常算術変換でlongに
    static_assert(std::is_same<decltype(ret_6), long>::value, "");

    auto ret_7 = ival + ulval;  // ivalは通常算術変換でunsigned longに
    static_assert(std::is_same<decltype(ret_7), unsigned long>::value, "");

    auto ret_8 = usval + ival;  // usvalは汎整数拡張でintに
                                // ただし、この変換はunsigned shortとintのサイズに依存する
    static_assert(std::is_same<decltype(ret_8), int>::value, "");

    auto ret_9 = uival + lval;  // uivalは通常算術変換でlongに
                                // ただし、この変換はunsigned intとlongのサイズに依存する
    static_assert(std::is_same<decltype(ret_9), long>::value, "");
```

[一様初期化](core_lang_spec.md#SS_15_6_6)を使用することで、
変数定義時の算術変換による意図しない値の変換([縮小型変換](core_lang_spec.md#SS_15_1_11))を防ぐことができる。

```cpp
    //  example/core_lang_spec/integral_promotion_ut.cpp 62

    int i{-1};
    // int8_t i8 {i};  縮小型変換によりコンパイル不可
    int8_t i8 = i;  // intからint8_tへの型変換
    // これには問題ないが

    ASSERT_EQ(-1, i8);

    // uint8_t ui8 {i};  縮小型変換によりコンパイル不可
    uint8_t ui8 = i;  // intからuint8_tへの型変換
    // おそらく意図通りではない

    ASSERT_EQ(255, ui8);
```

以下に示すように、算術変換の結果は直感に反することがあるため、注意が必要である。

```cpp
    //  example/core_lang_spec/integral_promotion_ut.cpp 81

    int          i{-1};
    unsigned int ui{1};

    // ASSERT_TRUE(i < ui);
    ASSERT_TRUE(i > ui);  // 算術変換の影響で、-1 < 1が成立しない

    signed short   s{-1};
    unsigned short us{1};

    ASSERT_TRUE(s < us);  // 汎整数拡張により、-1 < 1が成立
```

### 15.1.7 汎整数型昇格 <a id="SS_15_1_7"></a>
bool、char、signed char、unsigned char、short、unsigned short型の変数が、
算術のオペランドとして使用される場合、

* その変数の型の取り得る値全てがintで表現できるのならば、int型に変換される。
* そうでなければ、その変数はunsigned int型に変換される。

この変換を汎整数型昇格(integral promotion)と呼ぶ。

従って、sizof(short) < sizeof(int)である処理系では、
bool、char、signed char、unsigned char、short、unsigned short型の変数は、
下記のようにintに変換される。

```cpp
    //  example/core_lang_spec/integral_promotion_ut.cpp 100

    bool bval;
    static_assert(std::is_same<int, decltype(bval + bval)>::value, "");

    char cval;
    static_assert(std::is_same<int, decltype(cval + cval)>::value, "");

    unsigned char ucval = 128;
    static_assert(std::is_same<int, decltype(ucval + ucval)>::value, "");
    ASSERT_EQ(256, ucval + ucval);  // 汎整数拡張により256になる

    static_assert(std::is_same<int, decltype(cval + ucval)>::value, "");

    short sval;
    static_assert(std::is_same<int, decltype(sval + sval)>::value, "");

    unsigned short usval;
    static_assert(std::is_same<int, decltype(usval + usval)>::value, "");

    static_assert(std::is_same<int, decltype(sval + usval)>::value, "");
```

### 15.1.8 汎整数型拡張 <a id="SS_15_1_8"></a>
汎整数型拡張とは[汎整数型昇格](core_lang_spec.md#SS_15_1_7)と同じ概念を指す。

### 15.1.9 浮動小数点型昇格 <a id="SS_15_1_9"></a>
浮動小数点型昇格とは、float型とdouble型の演算で、
float型オブジェクトがdoulbe型に変換されることを指す。

```cpp
    //  example/core_lang_spec/integral_promotion_ut.cpp 126

    double d = 0.05;  // 0.05は循環少数
    float  f = 0.05f;

    bool b1 = d == f;  // fはdoubleに昇格
    ASSERT_FALSE(b1);  // 0.05は循環少数であるため、0.5と0.5fは異なる。

    bool b2 = std::abs(d - f) <= std::numeric_limits<decltype(d - f)>::epsilon();
    ASSERT_FALSE(b2);  // dとfの差はdoubleのイプシロンには収まらない。
```

### 15.1.10 デフォルト引数昇格 <a id="SS_15_1_10"></a>
デフォルト引数昇格(Default Argument Promotions)とは、可変長引数`(...)`や、
プロトタイプを持たない関数に[算術型](core_lang_spec.md#SS_15_1_3)引数を渡す際に適用される昇格ルールの総称である。

デフォルト引数昇格には以下が含まれる。

- [汎整数型昇格](core_lang_spec.md#SS_15_1_7)
- [浮動小数点型昇格](core_lang_spec.md#SS_15_1_9)

### 15.1.11 縮小型変換 <a id="SS_15_1_11"></a>
縮小型変換(Narrowing Conversion) とは、あるデータ型から別のデータ型に変換する際に、
変換先の型が元の型の表現範囲を完全にカバーしていない場合に発生する変換を指す。
主に[整数型](core_lang_spec.md#SS_15_1_5)や[浮動小数点型](core_lang_spec.md#SS_15_1_12)などの値を小さな範囲の型に変換する際に起こる。

```cpp
    //  example/core_lang_spec/etc_ut.cpp 19

    int32_t large  = 300;
    int8_t  small  = large;  // 縮小型変換
    bool    b      = large;
    double  d      = large;  // 単単なる型変換(縮小ではない)
    int32_t large2 = d;      // 縮小型変換

    // large = int32_t{d};   縮小型変換回避のためリスト初期化の使用。コンパイルエラー
```

[リスト初期化](core_lang_spec.md#SS_15_6_5)を使うことで、このような変換によるバグの発生を防ぐことができる。


### 15.1.12 浮動小数点型 <a id="SS_15_1_12"></a>
浮動小数点型は以下の型の総称である。

* `float`
* `double`
* `long double`

浮動小数点の仕様は、IEEE 754標準に準拠している。
この標準は、浮動小数点演算の表現方法、精度、丸め方法、および例外処理を規定しており、
広く使用されている。

#### 15.1.12.1 浮動小数点型のダイナミックレンジ <a id="SS_15_1_12_1"></a>

| 型                          | 正の最小値                    | 正の最大値                    |
|:----------------------------|:------------------------------|:------------------------------|
| `float`                     | 1.175494351 e-38              | 3.402823466 e+38              |
| `double`                    | 2.2250738585072014 e-308      | 1.7976931348623158 e+308      |
| `long double`               | 3.36210314311209350626 e-4932 | 1.18973149535723176502 e+4932 |
| `int32_t`                   | -2,147,483,648                | 2,147,483,647                 |
| `int64_t`                   | -9,223,372,036,854,775,808    | 9,223,372,036,854,775,807     |

ここで`long double`の最小値と最大値は、システムやコンパイラに依存して異なる場合がある点に留意する。

#### 15.1.12.2 浮動小数点の誤差 <a id="SS_15_1_12_2"></a>
浮動小数点変数の10進数の表現が2進数では循環小数となる場合があり、
正確に表現できないことがある。これにより、計算結果がわずかに異なる値を返す場合がある。
浮動小数点誤差は、特に計算の繰り返しや桁数の多い計算で顕著になる。

以下のコードにより誤差が容易に発生することを示す。

```cpp
    //  example/core_lang_spec/float_ut.cpp 12

    // 下記の0.01は2進数では循環小数となるため、実数の0.01とは異なる。
    constexpr auto a = 0.01F;  // 0.0000001010001111...
    constexpr auto b = 0.04F;  // 0.0000101000111101...

    //  ASSERT_EQ(0.05F, a + b);  // NG  a + b == 0.05Fは一般には成立しない。
    ASSERT_NE(0.05F, a + b);
```

#### 15.1.12.3 イプシロン <a id="SS_15_1_12_3"></a>
イプシロン(epsilon)とは、ある浮動小数点数に対して「1」を加えた時に、
異なる値として識別できる最小の差分を指す。
つまり、イプシロンは浮動小数点数の精度を示す尺度である。

任意の浮動小数点変数a, bがあり、`|a - b| <= epsilon`であった場合、
浮動小数点の仕組みではa、bの差が無いものと考えて、aとbが同値であると考えることが一般的である。

イプシロンを使用した浮動小数点変数の同値判定のコード例を以下に示す。

```cpp
    //  example/core_lang_spec/float_ut.cpp 24

    // 下記の0.01は2進数では循環小数となるため、実数の0.01とは異なる。
    constexpr auto a = 0.01F;  // 0.0000001010001111...
    constexpr auto b = 0.04F;  // 0.0000101000111101...

    bool is_equal = 0.05F == (a + b);
    ASSERT_FALSE(is_equal);  // is_equalはtrueにはならない

    bool is_nearly_equal = std::abs(0.05F - (a + b)) <= std::numeric_limits<float>::epsilon();
    ASSERT_TRUE(is_nearly_equal);  // 浮動小数点の同値はこのように判定する
```

#### 15.1.12.4 浮動小数点の演算エラー <a id="SS_15_1_12_4"></a>
浮動小数点の演算は以下のようなエラーを生じることがある。

| エラーの種類   | 説明                                                                           | 例                           |
|:---------------|:-------------------------------------------------------------------------------|:-----------------------------|
| 丸め誤差       | 有限桁数による四捨五入の誤差が発生し、正確な値とわずかに異なる場合がある。     | `0.1 + 0.2 != 0.3`           |
| 桁落ち         | 非常に小さい数と大きい数の加算時に、小さい数が無視され、精度が低下する。       | `1e20 + 1 - 1e20 == 0`       |
| 累積誤差       | 繰り返し演算で小さな誤差が積み重なり、最終的に大きなズレが生じることがある。   | ループ内での浮動小数点の加算 |
| ゼロ除算       | 0での除算により計算が定義されず、例外が発生または±無限大が返される。           | `1.0 / 0.0`                  |
| オーバーフロー | 型が表現可能な最大値を超えると無限大（`inf`）として扱われる。                  | `std::pow(10.0, 308)`        |
| アンダーフロー | 型の最小値より小さい数値は0または非常に小さな値として表現され、精度が失われる。| `std::pow(10.0, -308)`       |
| NaN            | 実数では表現できない。                                                         | `std::sqrt(-1)`              |

浮動小数点の演算エラーの検出コード例を以下に示す。

```cpp
    //  example/core_lang_spec/float_ut.cpp 43

    std::feclearexcept(FE_ALL_EXCEPT);  // エラーをクリア

    div(1.0F, 0.0F);  // 関数の中で0除算するが、終了シグナルは発生しない
    ASSERT_TRUE(std::fetestexcept(FE_ALL_EXCEPT) & FE_DIVBYZERO);  // 0除算

    std::feclearexcept(FE_ALL_EXCEPT);  // エラーをクリア

    div(std::numeric_limits<double>::max(), 1);

    auto const excepts = std::fetestexcept(FE_ALL_EXCEPT);

    ASSERT_FALSE(excepts & FE_DIVBYZERO);  // 0除算
    ASSERT_TRUE(excepts & FE_INEXACT);     // 演算が不正確
    ASSERT_FALSE(excepts & FE_INVALID);    // 不正な操作
    ASSERT_TRUE(excepts & FE_OVERFLOW);    // 演算がオーバーフローを起こした
    ASSERT_FALSE(excepts & FE_UNDERFLOW);  // 演算がアンダーフローを起こした

    std::feclearexcept(FE_ALL_EXCEPT);  // エラーをクリア

    auto const a = 1.0F / global_zero;  // global_zero == 0
    ASSERT_TRUE(std::isinf(a));

    auto const b = std::sqrt(-1);
    auto const c = std::sqrt(-1);
    ASSERT_TRUE(std::isnan(b));
    ASSERT_FALSE(b == c);  // NaN == NaNは常にfalse
```

なお、上記のコードで使用した`std::fetestexcept`は一般にスレッドセーフである。
`std::fetestexcept`がスレッドセーフでない処理系では、浮動小数演算エラーの検出は、
実質的には不可能になってしまうため、
浮動小数演算を複数コンテキストで行うソフトウェアの開発する場合、
処理系の選択に注意が必要である。

## 15.2 リテラル <a id="SS_15_2"></a>
プログラムに具体的な値を与えるための基本的な即値を指す。
例えば、1, 2, 1.0, true/false, nullptr, "literal string"など。

### 15.2.1 生文字列リテラル <a id="SS_15_2_1"></a>
下記の例にあるように正規表現をそのまま文字列リテラルとして表現するために、
C++11から導入された導入されたリテラル。

```cpp
    //  example/core_lang_spec/literal_ut.cpp 15

        std::regex raw_re{R"(\d+)"};     // 生文字リテラルで正規表現パターン。\のエスケープが不要
        std::regex normal_re{"(\\d+)"};  // 生文字リテラルで正規表現パターン。\のエスケープが必要

        std::string test_str = "The year is 2024";  // テスト対象の文字列

        {
            std::smatch match;
            ASSERT_TRUE(std::regex_search(test_str, match, raw_re));  // 正規表現で数字部分を検索
            ASSERT_EQ(match.str(), "2024");  // マッチした部分が "2024" であることをチェック
        }
        {
            std::smatch match;
            ASSERT_TRUE(std::regex_search(test_str, match, normal_re));  // 正規表現で数字部分を検索
            ASSERT_EQ(match.str(), "2024");  // マッチした部分が "2024" であることをチェック
        }
```

### 15.2.2 2進数リテラル <a id="SS_15_2_2"></a>
C++14以降では、0bまたは 0B をプレフィックスとして使うことで、2進数リテラルを表現できる。

```cpp
    //  example/core_lang_spec/literal_ut.cpp 36

    int bin_value = 0b1101;  // 2進数リテラル  2進数1101 は10進数で 13
    ASSERT_EQ(bin_value, 13);
```

### 15.2.3 数値リテラル <a id="SS_15_2_3"></a>
C++14では区切り文字'を使用し、数値リテラルを記述できるようになった。

```cpp
    //  example/core_lang_spec/literal_ut.cpp 42

    // 区切り文字を使った数値リテラル
    int large_number = 1'000'000;  // 10進数は3桁で区切るとわかりやすい
    ASSERT_EQ(large_number, 1000000);

    int bin_with_separator = 0b1011'0010;  // 10進数は4桁で区切るとわかりやすい
    ASSERT_EQ(bin_with_separator, 178);    // 2進数 1011 0010 は 10進数で 178

    int hex_with_separator = 0x00'00'ff'ff;  // 16進数は2桁で区切るとわかりやすい
    ASSERT_EQ(hex_with_separator, 65535);    // 16進数 0x00010011 == 65535
```

### 15.2.4 ワイド文字列 <a id="SS_15_2_4"></a>
ワイド文字列リテラルを保持する型は下記のように定義された。

* char16_t: UTF-16エンコーディングのコード単位を扱う型。 u"..." というリテラルでUTF-16文字列を表す。
* char32_t: UTF-32エンコーディングのコード単位を扱う型。 U"..." というリテラルでUTF-32文字列を表す。
* char8_t: UTF-8エンコーディングのコード単位を扱う型。 u8"..." というリテラルでUTF-8文字列を表す。

```cpp
    //  example/core_lang_spec/literal_ut.cpp 59

        // UTF-16 文字列リテラル（uプレフィックスを使用）
        char16_t       utf16_str[]  = u"こんにちは";
        std::u16string utf16_string = u"こんにちは";  // UTF-16 std::u16string 型

        // UTF-32 文字列リテラル（Uプレフィックスを使用）
        char32_t       utf32_str[]  = U"こんにちは";
        std::u32string utf32_string = U"こんにちは";  // UTF-32 std::u32string 型

    #if __cplusplus >= 202002L  // c++20
        // UTF-8 文字列リテラル（u8プレフィックスを使用）
        const char8_t* utf8_str    = u8"こんにちは";
        std::u8string  utf8_string = u8"こんにちは";  // UTF-8 std::string 型

    #else // c++17
        // UTF-8 文字列リテラル（u8プレフィックスを使用）
        const char* utf8_str    = "こんにちは";
        std::string utf8_string = "こんにちは";  // UTF-8 std::string 型
    #endif
```

### 15.2.5 16進浮動小数点数リテラル <a id="SS_15_2_5"></a>
16進浮動小数点数リテラルは、
C++17から導入された浮動小数点数を16進数で表現する方法である。
特に、ハードウェアや低レベルのプログラミングで、
浮動小数点数の内部表現を直接扱う際に便利である

```
    一般的な形式:
        0x[数字].[数字]p[指数]
        0x: 16進数を表すプレフィックス
        [数字]: 16進数の数字 (0-9, a-f, A-F)
        .: 小数点
        p: 指数部を表す
        [指数]: 10進数の指数

    例:
        0x1.2p3は下記に解説する

    リテラルの構成:
        0x: 16進数の開始を示す。
        1.2: 仮数部を表す。この部分は16進数。
        p3: 指数部を表す。この場合、2の3乗を意味すため、つまり8。

        1.2(16進数) =  1 + 2 / 16 = 1.125(10進数)
        1.125 * 8 = 9.0
```

```cpp
    //  example/core_lang_spec/literal_ut.cpp 87

    // float型
    float hex_float = 0x1.2p3;
    EXPECT_FLOAT_EQ(hex_float, 9.0f);  // 正しい期待値は9.0f

    // double型
    double hex_double = 0x1.2p3;
    EXPECT_DOUBLE_EQ(hex_double, 9.0);  // 正しい期待値は9.0

    // 指数部が負の場合 (double型)
    double negative_exp = 0x1.2p-2;
    EXPECT_DOUBLE_EQ(negative_exp, 0.28125);  // 期待値は正しい

    // 小数点以下の部分がない場合 (double型)
    double integer_part = 0x1p3;
    EXPECT_DOUBLE_EQ(integer_part, 8.0);  // 期待値は正しい

    EXPECT_FLOAT_EQ(static_cast<float>(hex_double), hex_float);  // double型をfloatにキャスト
```

### 15.2.6 ユーザー定義リテラル <a id="SS_15_2_6"></a>
[ユーザ定義リテラル演算子](core_lang_spec.md#SS_15_2_6_1)により定義されたリテラルを指す。

#### 15.2.6.1 ユーザ定義リテラル演算子 <a id="SS_15_2_6_1"></a>
ユーザ定義リテラル演算子とは以下のようなものである。

```cpp
    //  example/core_lang_spec/user_defined_literal_ut.cpp 4

    constexpr int32_t one_km = 1000;

    // ユーザ定義リテラル演算子の定義
    constexpr int32_t operator""_kilo_meter(unsigned long long num_by_mk) { return num_by_mk * one_km; }
    constexpr int32_t operator""_meter(unsigned long long num_by_m) { return num_by_m; }
```
```cpp
    //  example/core_lang_spec/user_defined_literal_ut.cpp 15

    int32_t km = 3_kilo_meter;  // ユーザ定義リテラル演算子の利用
    int32_t m  = 3000_meter;    // ユーザ定義リテラル演算子の利用

    ASSERT_EQ(m, km);
```

#### 15.2.6.2 std::string型リテラル <a id="SS_15_2_6_2"></a>
"xxx"sとすることで、std::string型のリテラルを作ることができる。

```cpp
    //  example/core_lang_spec/user_defined_literal_ut.cpp 26

    using namespace std::literals::string_literals;

    auto a = "str"s;  // aはstd::string
    auto b = "str";   // bはconst char*

    static_assert(std::is_same_v<decltype(a), std::string>);
    ASSERT_EQ(std::string{"str"}, a);

    static_assert(std::is_same_v<decltype(b), char const*>);
    ASSERT_STREQ("str", b);
```

#### 15.2.6.3 std::chronoのリテラル <a id="SS_15_2_6_3"></a>
std::chronoのリテラルは以下のコードのように使用できる。

```cpp
    //  example/core_lang_spec/literal_ut.cpp 109

    using namespace std::chrono_literals;

    static_assert(1s == 1000ms);  // 1秒 (1s) は 1000 ミリ秒 (1000ms) と等しい

    static_assert(1min == 60s);  // 1分 (1min) は 60秒 (60s) と等しい

    static_assert(1h == 3600s);  // 1時間 (1h) は 3600秒 (3600s) と等しい

    static_assert(1.5s == 1500ms);  // 小数点を使った時間リテラル
```

#### 15.2.6.4 std::complexリテラル <a id="SS_15_2_6_4"></a>
std::complexリテラル以下のコードのように使用できる。

```cpp
    //  example/core_lang_spec/literal_ut.cpp 124

    using namespace std::complex_literals;  // 複素数リテラルを使うための名前空間

    auto a = 1.0 + 2.0i;  // std::complex<double>
    auto b = 3.0 + 4.0i;  // std::complex<double>

    auto result = a + b;
    EXPECT_EQ(result.real(), 4.0);
    EXPECT_EQ(result.imag(), 6.0);
    EXPECT_EQ(result, 4.0 + 6.0i);
```

## 15.3 列挙型とバイト表現 <a id="SS_15_3"></a>
### 15.3.1 enum <a id="SS_15_3_1"></a>
C++03までのenumは定数を分かりやすい名前で定義するための記法である。
このドキュメントでは、[スコープドenum](core_lang_spec.md#SS_15_3_3)に対して、C++03までのenumを非スコープドenum、
通常のenum、あるいは単にenumと呼ぶことがある。
C++03までのenumには、以下のような問題があった。

* スコープの制限: 名前付きスコープ内に定義するためには、クラスのメンバとして定義しなければならない。
* 型安全性: enumの値は整数型と暗黙の変換が行われてしまう。
* 名前空間の汚染: グローバルスコープに定義されたenumは、名前空間を汚染する。

```cpp
    //  example/core_lang_spec/enum_ut.cpp 14

    enum DayOfWeek { Sunday, Monday, Tuesday, Wednesday, Thursday, Friday, Saturday };

    ASSERT_TRUE(1 == Monday);  // intへの暗黙の変換

    enum Color { Red, Green, Blue };

    ASSERT_TRUE(Green == Monday);  // 別のenumが比較できてしまう
```

### 15.3.2 enum class <a id="SS_15_3_2"></a>
enum classは通常の[enum](core_lang_spec.md#SS_15_3_1)の問題を解決するためにC++11から導入された。

```cpp
    //  example/core_lang_spec/enum_ut.cpp 29

    enum class DayOfWeek { Sunday, Monday, Tuesday, Wednesday, Thursday, Friday, Saturday };

    // ASSERT_TRUE(1 == Monday);  // intへの暗黙の変換できないため、コンパイルエラー
    ASSERT_TRUE(1 == static_cast<int>(DayOfWeek::Monday));

    enum class Color { Red, Green, Blue };

    // ASSERT_TRUE(Green == Monday);  // 別のenumが比較できないため、コンパイルエラー
    ASSERT_TRUE(static_cast<DayOfWeek>(Color::Green) == DayOfWeek::Monday);
```

```cpp
    //  example/core_lang_spec/enum_ut.cpp 41

    // DayOfWeek d0 {0}; intからの暗黙の型変換は許可されないため、コンパイルエラー
    DayOfWeek d0{static_cast<DayOfWeek>(0)};
    DayOfWeek d1{};  // デフォルト初期化
    ASSERT_EQ(d1, DayOfWeek::Sunday);

    DayOfWeek d2{DayOfWeek::Tuesday};  // 値あり初期化
```

### 15.3.3 スコープドenum <a id="SS_15_3_3"></a>
[enum class](core_lang_spec.md#SS_15_3_2)はスコープドenum(scoped enum)と呼ばれることがある。


### 15.3.4 underlying type <a id="SS_15_3_4"></a>
underlying typeとは、enumやenum classの[汎整数型](core_lang_spec.md#SS_15_1_4)を指定できるようにするために、
C++11で導入されたシンタックスである。enumのサイズをユーザが定義できるため、
特定のバイナリプロトコルとの互換性が必要な場合や、特定のハードウェアと連携する際に特に有効である。

```cpp
    //  example/core_lang_spec/enum_ut.cpp 54

    enum NormalEnum {  // underlying typeの指定しない従来のenum
    };

    enum NormalEnumUnderlyingType : int8_t {  // enum underlying typeがint8_tに指定された従来のenum
    };

    // enum class
    enum class EnumClass {  // underlying typeの指定しないenum class
    };

    enum class EnumClassUnderlyingType : int64_t {  // enum underlying typeがint64_tに指定されたenum
                                                    // class
    };

    static_assert(4 ==  sizeof(NormalEnum));  // 列挙子の値を表現するのに十分なサイズの整数型で処理系依存
    static_assert(4 ==  sizeof(EnumClass));   // 列挙子の値を表現するのに十分なサイズの整数型で処理系依存
    static_assert(sizeof(int8_t) == sizeof(NormalEnumUnderlyingType));
    static_assert(sizeof(int64_t) == sizeof(EnumClassUnderlyingType));
```

C++17までは、型安全の観点から、初期化においては、以下のコードコメントのような仕様であったが、
C++17から導入された[std::byte](core_lang_spec.md#SS_15_3_5)の利便性のため、
underlying typeを指定したenumやenum class変数のunderlying typeインスタンスによる初期化が認められるようになった。

```cpp
    //  example/core_lang_spec/enum_ut.cpp 80

    enum class Color : int { Red, Green, Blue };

    // Color red{0}; C++14まではコンパイルエラー

    Color red{0};  // underlying typeの効果でC++17からコンパイルできる。

    long a{1};
    // Color green{a};  // 縮小型変換が発生するため、コンパイルエラー

```

上記コードにもあるが、underlying typeインスタンスによる初期化を行う場合は、
意図しない縮小型変換によるバグの発生を防ぐためにも、
[一様初期化](core_lang_spec.md#SS_15_6_6)を使用するべきだろう。

一部の例外を除くとunderlying typeを指定しないenumやenum classはコンパイル時にサイズが確定できないため、
前方宣言できないが、underlying typeを指定したenum、enum classは前方宣言することができる。

```cpp
    //  example/core_lang_spec/enum_ut.cpp 97

    // in calender.h
    enum class DayOfWeek : int8_t;  // DayOfWeekの前方宣言

    bool calender(DayOfWeek);  // 前方宣言の効果でこのヘッダでの#include "day_of_week.h"が不要

    // in day_of_week.h
    enum class DayOfWeek : int8_t { Sunday, Monday, Tuesday, Wednesday, Thursday, Friday, Saturday };
```

### 15.3.5 std::byte <a id="SS_15_3_5"></a>
C++17で導入されたstd::byte型は、バイト単位のデータ操作に使用され、
[整数型](core_lang_spec.md#SS_15_1_5)としての意味を持たないため、型安全性を確保する。
uint8_t型と似ているが、uint8_t型の演算による[汎整数型昇格](core_lang_spec.md#SS_15_1_7)を発生させないため、
可読性、保守性の向上が見込める。

```cpp
    //  example/core_lang_spec/enum_ut.cpp 113

    uint8_t u8_0     = 0x80;
    auto    result_0 = u8_0 << 1;  // 汎整数拡張のためresult_0の型はintになる

    static_assert(std::is_same_v<decltype(result_0), int>);
    ASSERT_EQ(0x100, result_0);  // これがわかりずらいバグにつながることがある

    auto u8_1     = std::byte{0x80};
    auto result_1 = u8_1 << 1;  // 汎整数拡張は発生せず、result_1の型はstd::byteになる

    static_assert(std::is_same_v<decltype(result_1), std::byte>);

    // 整数型を取り出すためには、暗黙の型変換ではなく、
    // 明示的なto_integerの呼び出しが必要になることもコードの安全性につながる
    ASSERT_EQ(0x00, std::to_integer<int>(result_1));  // 0x100はstd::byteでは0
```

### 15.3.6 using enum <a id="SS_15_3_6"></a>
名前空間のように、

```cpp
    using enum EnumType;
```

もしくは

```cpp
    using EnumType::enumerator
```

とすることで、スコープによる修飾を省略するための記法である。

```cpp
    //  example/core_lang_spec/enum_ut.cpp 158

    enum class Color { Red, Green, Yellow };

    constexpr std::string_view to_str(Color color)
    {
    #if __cplusplus >= 202002L  // c++20
        using enum Color;       // 名前修飾の省略可能にする

        switch (color) {
        case Red:
            return "Red";
        case Green:
            return "Green";
        case Yellow:
            return "Yellow";
        }

    #else  // c++17
        switch (color) {
        case Color::Red:
            return "Red";
        case Color::Green:
            return "Green";
        case Color::Yellow:
            return "Yellow";
        }
    #endif
        assert(false);
        return "";
    }
```
```cpp
    //  example/core_lang_spec/enum_ut.cpp 194

    #if __cplusplus >= 202002L  // c++20
        using Color::Red;  // Redに関しては名前修飾なしで使用する

        ASSERT_EQ("Red", to_str(Red));
        ASSERT_EQ("Yellow", to_str(Color::Yellow));

    #else  // c++17
        ASSERT_EQ("Red", to_str(Color::Red));
        ASSERT_EQ("Yellow", to_str(Color::Yellow));
    #endif
```

```cpp
    //  example/core_lang_spec/enum_ut.cpp 213

    class Signal {
    public:
        enum class Color { Red, Green, Yellow };
        using enum Color;

        void Set(Color);

    private:
        // ...
    };
```
```cpp
    //  example/core_lang_spec/enum_ut.cpp 229

    Signal s{};

    s.Set(Signal::Color::Red);  // 名前修飾が長すぎる感じがする
    s.Set(Signal::Red);         // using enum colorがあるために、簡潔に書ける

    using Signal::Red;  // Redに関しては名前修飾なしで使用する
                        // この記述によりこの名前空間でのRed識別子が使えなくなる
    s.Set(Red);
```

この記法は、簡潔に記述できるものの、一方では過度な使用は、
C++03までのenumが持っていた問題を再発生させてしまうため、
ブロックスコープ以外での使用に関しては控え目に使用するべきだろう。

## 15.4 型とインスタンス <a id="SS_15_4"></a>
### 15.4.1 トリビアル型 <a id="SS_15_4_1"></a>
トリビアル型とは、

* 全ての[特殊メンバ関数](core_lang_spec.md#SS_15_6_1)がデフォルトである。
* バーチャル関数や仮想継承を持たない。
* 基底クラスがある場合、基底クラスもトリビアルである。

である。その結果、トリビアル型とは、[トリビアルに破壊可能な型](core_lang_spec.md#SS_15_4_2)となる。

「型Tがトリビアルであること」と「以下の行がコンパイルできること」は等価である。

```cpp
    static_assert(std::is_trivial_v<T>);
```

下記のコードはその使用例である。

```cpp
    //  example/core_lang_spec/trivial_ut.cpp 63

    static_assert(std::is_trivial_v<int>);
    static_assert(std::is_trivial_v<int*>);
    static_assert(std::is_trivial_v<int[1]>);
    static_assert(!std::is_trivial_v<int&>);

    enum class SizeUndefined { su_0, su_1 };

    struct Trivial {      // トリビアルだが標準レイアウトではない
        int&          a;  // リファレンスは標準レイアウトではない
        SizeUndefined b;
    };

    static_assert(!std::is_standard_layout_v<Trivial>);
    static_assert(std::is_trivial_v<Trivial>);
    static_assert(!is_pod_v<Trivial>);
```

### 15.4.2 トリビアルに破壊可能な型 <a id="SS_15_4_2"></a>
「トリビアルに破壊可能な型(Trivially Destructible)」とは、以下の条件を満たす型を指す。

* デストラクタがユーザー定義されていない
  (つまりコンパイラが生成したデフォルトのデストラクタを使用している)。
* 型に含まれるすべてのメンバ変数や基底クラスも「トリビアルに破壊可能」である。

```cpp
    //  example/core_lang_spec/trivial_ut.cpp 84

    static_assert(std::is_trivially_destructible_v<int>);
    static_assert(std::is_trivially_destructible_v<int*>);
    static_assert(std::is_trivially_destructible_v<int[1]>);
    static_assert(std::is_trivially_destructible_v<int&>);

    enum class SizeUndefined { su_0, su_1 };

    struct Trivial {  // トリビアルに破壊可能でないため、トリビアル型ではない
        int           a;
        SizeUndefined b;
        ~Trivial() {}
    };

    static_assert(std::is_standard_layout_v<Trivial>);
    static_assert(!std::is_trivial_v<Trivial>);
    static_assert(!std::is_trivially_destructible_v<Trivial>);
```

### 15.4.3 標準レイアウト型 <a id="SS_15_4_3"></a>
「型Tが標準レイアウトであること」と「以下の行がコンパイルできること」は等価である。

```cpp
    static_assert(std::is_standard_layout_v<T>);
```

下記のコードはその使用例である。

```cpp
    //  example/core_lang_spec/trivial_ut.cpp 42

    static_assert(std::is_standard_layout_v<int>);
    static_assert(std::is_standard_layout_v<int*>);
    static_assert(std::is_standard_layout_v<int[1]>);
    static_assert(!std::is_standard_layout_v<int&>);

    enum class SizeUndefined { su_0, su_1 };

    struct StanderdLayout {  // 標準レイアウトだがトリビアルではない
        StanderdLayout() : a{0}, b{SizeUndefined::su_0} {}
        int           a;
        SizeUndefined b;
    };

    static_assert(std::is_standard_layout_v<StanderdLayout>);
    static_assert(!std::is_trivial_v<StanderdLayout>);
    static_assert(!is_pod_v<StanderdLayout>);
```

### 15.4.4 集成体 <a id="SS_15_4_4"></a>
型Tが集成体であるための条件を以下に示す。

* 型Tが`class`、`struct`、`union`であった場合、以下の条件を満たせばTは集成体である。
    * 以下に示したユーザ定義による特殊関数が存在しない。
        * ユーザー定義のコンストラクタ(デフォルトコンストラクタ、コピーコンストラクタ、ムーブコンストラクタ)
        * デストラクタ
        * コピー代入演算子
        * ムーブ代入演算子

    * すべての非静的メンバがpublicであるか、それらに外部からアクセスできる。
    * 仮想関数や仮想基底クラスを持たないこと
    * 仮想関数が定義されておらず、仮想基底クラス（仮想継承）を使用していない。
    * 基底クラスを持たない。

* 集成体の配列や、組み込み型の配列は集成体である。

### 15.4.5 POD <a id="SS_15_4_5"></a>
PODとは、 Plain Old Dataの略語であり、
「型TがPODであること」と「以下の行がコンパイルできること」は等価である。

```cpp
    static_assert(std::is_pod_v<T>);  // is_podはC++20から非推奨
```

「型が[トリビアル型](core_lang_spec.md#SS_15_4_1)且つ[標準レイアウト型](core_lang_spec.md#SS_15_4_3)であること」と
「型が[POD](core_lang_spec.md#SS_15_4_5)であること」は等価であるため、C++20では、
[PODという用語は非推奨](https://cpprefjp.github.io/lang/cpp20/deprecate_pod.html)となった。
従って、std::is_pod_vは以下のように置き換えられるべきである。

```cpp
    //  example/core_lang_spec/trivial_ut.cpp 9

    template <typename T>  // std::is_povはC++20から非推奨
    constexpr bool is_pod_v = std::is_trivial_v<T>&& std::is_standard_layout_v<T>;
```

下記のコードは置き換えられたstd::is_pod_vの使用例である。

```cpp
    //  example/core_lang_spec/trivial_ut.cpp 18

    static_assert(is_pod_v<int>);
    static_assert(is_pod_v<int const>);
    static_assert(is_pod_v<int*>);
    static_assert(is_pod_v<int[3]>);
    static_assert(!is_pod_v<int&>);  // リファレンスはPODではない

    struct Pod {};

    static_assert(is_pod_v<Pod>);
    static_assert(is_pod_v<Pod const>);
    static_assert(is_pod_v<Pod*>);
    static_assert(is_pod_v<Pod[3]>);
    static_assert(!is_pod_v<Pod&>);

    struct NonPod {  // コンストラクタがあるためPODではない
        NonPod();
    };

    static_assert(!is_pod_v<NonPod>);
```

上記からわかる通り、POD型とは概ね、C言語と互換性のある型を指すと思って良い。


### 15.4.6 不完全型 <a id="SS_15_4_6"></a>
不完全型とは、型のサイズや構造が不明な型を指す。
以下のis_completeで示したテンプレート定数で、不完全型か否かを判定できる。

```cpp
    //  example/core_lang_spec/incomplete_type_ut.cpp 4

    template <typename T, typename = void>
    struct is_complete : std::false_type {
    };

    template <typename T>  // sizeof(T) が有効であれば、Tは完全型であると判定
    struct is_complete<T, std::void_t<decltype(sizeof(T))>> : std::true_type {
    };

    template <typename T>
    constexpr bool is_complete_v = is_complete<T>::value;
```
```cpp
    //  example/core_lang_spec/incomplete_type_ut.cpp 21

    class A;  // Aの前方宣言
              // これ以降、Aは不完全型となる

    // auto a = sizeof(A);  Aが不完全型であるため、コンパイルエラー
    static_assert(!is_complete_v<A>);
```
```cpp
    //  example/core_lang_spec/incomplete_type_ut.cpp 31

    class A {  // この宣言により、この行以降はAは完全型になる
    public:
        // 何らかの宣言
    };

    auto a = sizeof(A);  // Aが完全型であるため、コンパイル可能
    static_assert(is_complete_v<A>);
```

### 15.4.7 完全型 <a id="SS_15_4_7"></a>
[不完全型](core_lang_spec.md#SS_15_4_6)ではない型を指す。

### 15.4.8 ポリモーフィックなクラス <a id="SS_15_4_8"></a>
ポリモーフィックなクラスとは仮想関数を持つクラスや、
ポリモーフィックなクラスから派生したクラスを指す。
なお、純粋仮想関数を持つクラスは、
仮想クラスと呼ばれれる(「[インターフェースクラス](core_lang_spec.md#SS_15_4_11)」参照)。
ポリモーフィックなクラスと、
非ポリモーフィックなクラスは[RTTI](core_lang_spec.md#SS_15_4_9)との組み合わせで動作の違いが顕著となる。

非ポリモーフィックなクラスは非静的なメンバ変数が定義された順にメモリ上に配置されたレイアウトを持つ
(CPUアーキテクチャに依存したパディング領域が変数間に挿入されることもある)。
このようなクラスは[POD](core_lang_spec.md#SS_15_4_5)
(C++20では、[PODという用語は非推奨](https://cpprefjp.github.io/lang/cpp20/deprecate_pod.html)
となり、[トリビアル型](core_lang_spec.md#SS_15_4_1)と[標準レイアウト型](core_lang_spec.md#SS_15_4_3)に用語が分割された)とも呼ばれ、
C言語の構造体のレイアウトと互換性を持つことが一般的である。

ポリモーフィックなクラスは、
仮想関数呼び出しを行う(「[オーバーライドとオーバーロードの違い](programming_convention.md#SS_2_13_1)」に注意)
ためのメモリレイアウトが必要になる。
それを示すために、まずは下記のようにクラスX、Y、Zを定義する。

```cpp
    //  example/core_lang_spec/class_layout_ut.cpp 4

    class X {
    public:
        virtual int64_t GetX() { return x_; }
        virtual ~X() {}

    private:
        int64_t x_{1};
    };

    class Y : public X {
    public:
        virtual int64_t GetX() override { return X::GetX() + y_; }
        virtual int64_t GetY() { return y_; }
        virtual ~Y() override {}

    private:
        int64_t y_{2};
    };

    class Z : public Y {
    public:
        virtual int64_t GetX() override { return Y::GetX() + z_; }
        virtual int64_t GetY() override { return Y::GetY() + z_; }
        virtual int64_t GetZ() { return z_; }
        virtual ~Z() override {}

    private:
        int64_t z_{3};
    };
```

通常のC++コンパイラが作り出すX、Y、Zの概念的なメモリレイアウトは下記のようになる。

下図中のvtbl(virtual table または virtual function table)とは、
仮想関数ポインタを保持するための構造体であり、仮想関数呼び出しを解決するための仕組みである。

<!-- pu:essential/plant_uml/class_layout.pu--><p><img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAeAAAAJMCAIAAACtgOLKAABeDklEQVR4Xuy9CVgUV76/Xw1CAw3SiIIQjCJRrxvGJYMmMcF9kusSo6LiihtuhDBBieIa9KIijBoUN4yCiHhzk8l4B9wyMQZz8zP/PIPraEx8hoyRjFHTIwZlUf7fcJLqTlWDdNMnVBWf9/k8PqdOnTrVTZ96ORbFQagGAACgSARpBQAAAGUAQQMAgEIxC/oRAAAABQBBAwCAQoGgAQBAoUDQAACgUCBoAABQKBA0AAAoFAgaAAAUCgQNAAAKBYIGAACFAkEDAIBCgaABAEChQNAAAKBQIGgAAFAoEDQAACgUCBoAABQKBA0AAAoFggYAAIUCQQMAgEKBoAEAQKFA0AAAoFAgaAAAUCgQNAAAKBQIGgAAFAoEDQAACgWCBgAAhQJBAwCAQoGgAQBAoUDQAACgUCBoAABQKBA0AAAoFAgaAAAUCgQNAAAKhYugfX19BQCUBI1J6TAFQPFwETRdD2JvACgBGpMmk6m0tLSsrKy8vLyqqko6agFQHuYBLJakTWwHggZKg8ZkcXFxSUnJ7du3SdPkaOmoBUB5mAewWJI2sR0IGigNGpPnz5+/evXq9evXydE0j5aOWgCUh3kAiyVpE9uBoIHSoDFZWFhYVFREjqZ5NE2ipaMWAOVhHsBiSdrEdiBooDRoTObn55OjaR5dXFxsMpmkoxYA5WEewGJJ2sR2IGigNGhM5ubmHjly5MyZMzSJvn37tnTUAqA8zANYLEmb2A4EDZQGBA3UiHkAiyVpE9txrKArKysfWbxQAOwAggZqxDyAxZK0ie04VtDUW0ZGhrS2AZw4cYI6vHbtmlhTUVGxc+fOvXv3PsJ3Ao0CQQM1Yh7AYknaxHYULuiLFy96eHj06dOH5uasZsmSJXSWHTt2/Loh0A4QNFAj5gEslqRNbKchgi4vLz927Nj+/fu/+eYbViMX9FdffZWVlZWfn08zX7Hyo48+oinwpUuXLBparyR2795N3a5YsYLKp0+fdnZ2njhxoqQN0BIQNFAj5gEslqRNbMduQX///fc9e/YUanB1dX3vvfeqZYJOTU11cnJibcLCwpijY2JiWI1Op9uwYQNrabVSZNKkSc2aNTtx4kT79u07dux49+5dSQOgJQQIGqgQ8wAWS9ImtiPYK+i5c+cajUa6hG7evDlo0KDIyMjqXwuadDx58uTp06dTg3fffZd2HT58mOo9PT0XLlz4ww8/bN++nSzPGlutFCktLe3QoQPNnd3c3IqKiiR7gcaAoIEaMQ9gsSRtYjt2C/rJJ5+Mj49n5QcPHrCCpaCra15eQUFBQkLChAkTaBfJlyrDw8PbtGlz4MCBqqoqsaXVSktI39TD008/XVsDoBkgaKBGzANYLEmb2I7dgjYYDKmpqZJKiaBfe+01mvbS/HrWrFnirjt37lC9u7t7WFjY/fv3WUurlSJ0rep0uoEDB1InS5YskewFGgOCBmrEPIDFkrSJ7dgt6F69eo0cOZKVL1269Omnn1bLBO3t7Z2YmEiFr7/+WtxVXl5O/547d45qDh06xFparWTcuHGjVatWPXv2rKiomDZtGpmaLl3LBkBjQNBAjZgHsFiSNrEduwWdnZ1Nx06aNGn9+vVBQUFdunSpqqqSCJoqu3XrlpKSQgUS69q1az/55BOybXx8PLtlcfToUWpmtZLx8OHD8PBwvV5/4cIF2rx792779u2p8bfffiu2ARoDggZqxDyAxZK0ie3YLWgiPT09JCTEw8PjpZdeYk/aSQT92Wefde7cmRpMnz592LBhw4cPN5lMc+bM8fHxocl1XFwca2a1krFixQrqkxQv1rAn7V588UXcjNYqEDRQI+YBLJakTWynIYIGgAcQNFAj5gEslqRNbAeCBkoDggZqxDyAxZK0ie1A0EBpQNBAjZgHsFiSNrEdCBooDQgaqBHzABZL0ia2A0EDpQFBAzViHsBiSdrEdiBooDQgaKBGzANYLEmb2A4EDZQGBA3UiHkAiyVpE9vx9fUVAFASBoMBggaqg4ugCZPJVFxcfP78+cLCwvz8/FwAGhv8VW+gOngJurS0tKSkhKYqRUVFdFUcAaCxoXFIo5HGJI1MGp/SIQuA8uAl6LKyMvpf5PXr1+l6oDnLGQAaGxqHNBppTNLIpPEpHbIAKA8ugjYYDdJbgAA0Kkajsbi4mObOZGeaPpeXl0tHLQDKg4ug6XrY8fUOBFFOaExC0EB1QNBIkwgEDdQIBI00idCYxD1ooDogaKRJhMYknuIAqgOCRppEaEw66jnoiRMn3rlzR1oLAAcgaKRBGRY97M3/eVNeT8n4MmP7V9vl9Y0SwXG/6k1dtWnT5sMPP5TuAMDRQNCKyKSkSauOrpLXS5Ly/1JWHlkpr69nGng4i6QT+qzpxcub1b3rt49jBU04OTm98cYb9+/fl+4GwHFA0IpIPV2m99DXp1ltaeDhLJJO6njldez67eNwQTNCQ0PPnj0rbQGAg4CgHR+yUtKHSX/I+cPMP85ce3Kt5a6tl7fGZcfN3jJ7/afr5QeKh6/5aM2yw8tmpM6I2ROz7co2Vj8jbQZ9YX838nfUYOPnG3/u8O9bX3vnNeqQJrbi4XTSpX9aOmHlBMturR9e5+uZ8l9TqHNxM2pj1NDZQyWd0ObE1RNfz3pd/maFJiBoQq/Xb9y48eHDh9J2ADQYCNrxobdv9Deyq7eZS7NZm2ax+rQv0tp2b/vzVe2hn5sx1/IQ0WVUDngqgDUj2oW2y/gyg+p9nzCvEUj+pRpSZNB/BLEaN0+3hHcT2OGDZwzW6XShA0MtX5X88DpeD0uPwT0MRgP7DpH01yRq5uHtIemECuIvjlq+WbarKQiaMXDgwOLiYmlTABoGBO340Nv39PGMz43fVLSp/4T+Hs09SIVUHz45nDS6+L8X02booFDyGjUQD7EUtJvBbf6O+ekX02kSTZuxe2PlzSgvRL4Q1DmI5q0rC1b6tPYJ6R3C2nj7eccfjKfZsfyFWR5ex+thWbBzAR0SkxlD5VF/GNXMtRm1lHRCm16+Xm8ceIN2kdDFNys/XeNG4Cxooea3yXNycqStAWgAELTjQ2//1cWvsvK60+tok90oaBHYYujsoayeTUjFGwjCrwVNNmRlmjvT5uS1k+XNKL5Bvs9FPEc1lO4DuuucdCRlavPCxBfENpaRHF7H62Ghs9N/BcJGhVE5sEPgM8OfkXdCm2PeHPNzJx/W+qYaPQJ/7BA0Vk5XO/QJSj9UhwJBOz6ChZi2nN9CmzQR3lHz47VxS8fJ6yWHWJbr3uXq7moeKTWs+WgN/Rv5VqTYxjKSw+t4PWJeXvAyNVvy/hLaG5cdJ+/EcrOON9XoETjPoO27xSHgbw+pHPoETSZTaWlpWVlZeXl5VVWV9DNuGOYTiSVpE9sRmrygB0UNYuWYPTG0yZ4UbtOlTc+hPeX17JDaLFzHrqDOQVEbo1h5+9Xt4k/tatOiZFcdr0fM2pNrdTpdu9B2Ldu0ZA81y1+eOA2P3Rtb25tq9AjcBN2QHxIKELTKETiv8WI+kViSNrEdockLmqTWf0L/0YtGN2/VvF2Pdkxt09ZPo13Pjn32lTde8fL1CukVIv4eh1C7hS03aTLb9YWuI+NGsh8bTtswzcXNZdD0Qa8ufpV6o3NtPrdZcrhlpIfX/nos0/m5ztSM2ljt5Kc36/Tzm/X2827fs73VN9XoEfgIuoGP2QkQtMoROK/xYj6RWJI2sR2hyQuaFEZTTnJZt/Bu606vE3dFLI+geo/mHr1f7i0+68YOqY+gh8cMd3V39W/vL/5WC+3yD/Z30bsEPx0cfzBefrhl5IfX9nosM3vLbCdnJ/E5PEkndLrwyeHUiZvBLXRgqOXjenW8kt8+gqMF7ZBfVIGg1Y7AeY0X84nEkrSJ7UDQyhET76RfSrc671ZaHCtoR/2qNwStdgTHrfFiFfOJxJK0ie1A0E1H0GqJAwXtwMWSIGi148BxZRXzicSStIntNHFBvzDxBXa3AVFOeF9I9gFBqx3e48p8IrEkbWI7TVzQiALD+0Kyj0YRdEJCwmeffSatra6urKx8ZGEES06fPp2VlXXlyhXpjiYP73FlPpFYkjaxHQgaUVp4X0j28RsI+rvvvrtw4YJlDZ00IyPDsqbu+hUrVgg1hIWFParF4LVx4sQJ6vPatWtiTUVFxc6dO/fu3WtrV8qE97gyn0gsSZvYDgSNKC28LyT7+A0EbTAYJNqtTcS11bdo0SIqKurHH3+8f/++dN/juHjxooeHR58+fWh6zmqWLFnykx927Ph1Q7XCe1yZTySWpE1sB4JGlBbeF5J9OFbQu3btKigoEDezsrLi4+PpFJGRkWTemzdvsnqq2bp16/Hjx3NycizntnJBk1WpRuzhzp07VFleXk7z4ry8vG+//VZsyabJn3/++dtvv20+vobdu3dTDzQNr665VeLs7Dxx4kRJG/XCe1yZTySWpE1sBysMAKVBE0muF5J9CA4V9MiRI+nSq6iooDK9R+rcx8dH/AqQPVkzKtOkmFW6uroeOHBArJcIurS0VDxcqPmNjFu3btF0mG3Sl/S9994Tj42Li9PpdMOHD7fsgTFp0qRmzZqR1tu3b9+xY8e7d+9KW6gWQY2CJkwmU3FxMX2ihYWF+fn5uQA0NlyfV7UPwaGC/vOf/0wd/uUvf6FyUlKSXq8nnwoy7VKNn5/fyZMnySajRo0yGo1UYPVWb3FY1s+fP7958+Y0EaaeR4wYQd8P6CvJ2gQEBJw6dYrm1786uAYSfYcOHWju7ObmVlRUJN2tZtQqaPpISkpK6BXT50FXxREAGhuuv/FlH44VdFVV1RNPPEHTVSp37dp1woQJ1da0SzUpKSms/OWXX9ImfXGstmRY1j/55JPx8fGszCbp4rHR0dHiIXIWLlxIbZ5++ml6kdJ9akatgi4rK6PXev36dXrRNGc5A0Bjw3XNBPtwrKCJxMRET09PerPU84kTJ6qtadey5t69e7SZnZ1ttSXDst5gMKSmprKy5Nht27aJh0ggf+l0uoEDB1KzJUuWSHerGVUK2tW1uQCAkqD/yHNddcw+BEcL+tq1a6TCZ555pn379o9qLm9Bpl2qWbRoESsfPXqUNtlj0fKWDMt6mgKPHj2alfPz8x97LHHjxo1WrVr17NmzoqJi2rRp9PLYpFsbCGoUNL3oceOOI4hyInBeFtI+HC5oYvDgwdTt2rVr2SbNeYcNG/bWW2+JD7oJNSs9zZkzJzk5OSAgoG/fvo9qUTnDsn7Pnj20GRUVRf37+fk9++yzdR/78OHD8PBwvV7PnsW+e/cufecgX1s+AaJqIGgEcUCajqDz8vKcnZ1FA65YscLDw6NTp04XL15kNXTS+fPnkyi9vLyGDx9+/fp1sd6qZCX1mzZtomPpfyTjxo2zfHTP6rHsl1zEW97Vvzxp9+KLL2rjZjQEjSAOiMB53V774CHox8KWSJXWAruAoBHEARE4r9trH40iaOBAIGgEcUAEzuv22gcErXYgaARxQHhfSPYBQasd3uPKfCKxJG1iOxA0orTwvpDsA4JWO7zHlflEYknaxHYgaERp4X0h2QcErXZ4jyvzicSStIntaEzQaWnntm27GBHxU3nq1L/u3Pn3ZcvOyJshSg7vC8k+IGi1w3tcmU8klqRNbEdjgt68+Tx9WbZvv0Tl/PxvHjyoWriwUN4MUXJ4X0j2gXUf1Q7vVRIh6HrlzJmbpaUVycl/o3eXmXlZ3gBReARFCvoR1n1UP1yfDoKg65VZsz6+e7eC3trFi3fYvQ5EXVGsoLHuo9rh+nw9BF3fnD3705q5Bw58Jd+FKD+KFTTWfVQ7XH9DFYKuV9LTf1rq5fLlH8rLH7722ml5A0ThUaagfb28zLczgQrhvUoiBP34zJ37yY8/VhYWlkyd+tGdOw9I0xERJ+TNECVHUKSg6VVVHzqEqDcC50W4IOjHJCLi+Llzt+/dq5w162PaTEk5S1+iffuuyFsiSg4EjfAIBK3E7Nz5d0nS0y/ImyHKCQSN8IjAeZVECNqeiF8rEZOpXN4MUU4gaIRHBM6rJIqGgaARLQeCRnhE4LxKIgSNNIlA0AiP8B5XEDTSJML7QrIPLQn65KpVubGxtzIzxZoTy5dnzJ59LT1drKnIzd0ZHb13wYJHeXnyHqymbP/+gqVL98ybdzgh4d/79skbSPLdrl0XUlNZ2SEvoO7wHlcQNNIkwvtCsg/NCDp+xAihhtZG4/e/OPpiWpqHXt8nJKQyN5fVLBk9mtrsmDNH3oPVHE1M9Pf2Zj0T7q6u6TNnyptZxqDXk5RZueEv4LHhPa4gaKRJhPeFZB+CVgTt5e4ePWTImeRkekf7Y2LE+t1z51LNirFjqXw6KcnZyWnic8/JD7easykpbi4uQ0JDi1JSHuTkXN2yhU4R2rbtjR07WAOqPJKYmBcXR7NmVkOnptNFPv88Ofrm7t3VDXsB9QnvcQVBI00ivC8k+9CMoDsFBs4fNqwwKYne0bFlyyx3Terfv5mz84nly9v7+3cMCLhrcZvip1mxxVdAsjkmLIwOuZ+TY9mbGPIvyZod0tzd/f/WrqXKtq1asRri8+Rk1rKOF9DwCJzHFQSNNInwvpDsw9JHqk7atGkkQR+DYWSfPg/z8sRbCpTSrKwOAQE0daXpMM2FLY9iJq1ts6WX1+JRo1i5/MABmhSzXExLo5q5Q4b0aNv2Wnr6+dTUIF/f5zp1EjsRb3Gw1PECGh7e44qLoLHKLVAavNfttQ9BE4L+dM0ao8FAdtbpdEcTE6lmcPfuy8eMERss/P3v6Z0+3a5d1cGD8sNri4uzc+rUqaz8wzvviB8l82+7Vq1mDhzIlP2fvXo56XQk8Wprgq629wXUJ4IaBf0Iq9wC5cH1eVX70IagewUHD+/d+0FOzpiwMJqlbomKotn0ruhotvdIYiKJe2C3bvRml4weLT+8trT3958eHi6pFP3rodeLymZ89fbblg3E2P0C6hNBpYLGKrdAaXD9jS/7EDQhaL2LS3JkJBUqc3PH9u1Lb8rP2/tBzb3jGzt2tGrevGdwcEVu7rQXXyRRHqmZYtcnb77yCk2i2c1lljs182jm3x5t2+5bsIDVP8zLYz8SrJYJuiEvoD5Rq6Cxyi1QGlzXTLAPbQi6U2Cgj8GwOiIiafz4LkFBNH2m90WmJp+Gd+1K+mYPJt/dt48mxaTLb395DIPNfMV+JJulWVkkVnL0jAEDNk6Z8saIEYE+Pt4eHn/bsIH2vjN/vrura+zLL6+bNOnZTp1aG43sp38GvX5Yjx5vjR9P3y1I3HW/gIZHrYIuLy+nSQq9XJqt0P8orwLQ2HBddcw+tCHo48uX9wkJIV228PSM6Nfv8qZN5FMyZsxLL9EbTJkyRWzJHnR7sUsXdi+4bkFX1zg6YdSoYD8/0nSQr++8oUO/ycgQ99JMuWNAgJuLS1iHDqdWr2aVK8aO9dDr6XvGxbQ0Ktf9AhoetQq6qqqKrgGap9DFYDKZbgPQ2NA4pNFIY5JGJo1P6ZBtDLQhaKu5l50tr9Re1CpoAMBj0bCgm0ggaAA0CwSt9kDQAGgWCFrtgaAB0CwQtNoDQQOgWSBotQeCBkCzQNBqDwQNgGbBqjVqh/caLxA0AI0JVq1RO1zXeIGgAWhMsGqN2uG6xgsEDUBjglVr1A7XNV4gaAAaDV8vL+lNTaAqjEYj1zVeIGgAGg0BT3GoPPQJQtAAaBMIWu2BoAHQLBC02kOfIO5BA6BNIGi1hz5BPMUBgDaBoNUe+gTxHDQA2gSCVnsE/Ko3AFpFG4I+uWpVbmzsrcxMsebE8uUZs2dfS08Xaypyc3dGR+9dsOBRXp68B0lKs7IOxMZ+n5lJjVm3DeyQXyBoADSLBgQdP2KEUENro/H7Xxx9MS3NQ6/vExJSmZvLapaMHk1tdsyZI+9BnjFhYdQ4yNd3zuDB/Tt3bniH/AJBA6BZNCBoL3f36CFDziQn03vZHxMj1u+eO5dqVowdW/3Ln2qd+Nxz8sOt5k+LFl364x8n9+/vYzDkL1nS8A75BYIGQLNoQNCdAgPnDxtWmJRE7+XYsmWWuyb179/M2fnE8uXt/f07BgTc3bdP3MUm3bVt1pY6OmysQNAAaJb6WEnhSZs2jaRJU92Rffo8zMsTb0FU19xK7hAQQFNdNxeXopQUy6PsE3QdHTZWIGgANEt9rKTkfLpmjdFgIDvrdLqjiYlUM7h79+VjxogNFv7+9/Qen27XrurgQfnhdsThHTYwEDQAmkXtgu4VHDy8d+8HOTljwsJoVrslKopm07uio9neI4mJJO6B3brR21wyerT8cFvj8A4bHggaAM2idkHrXVySIyOpUJmbO7ZvX3o7ft7e5GuqubFjR6vmzXsGB1fk5k578UUS65GaKbbdcXiHDgkEDYBmUbugOwUG+hgMqyMiksaP7xIURNNnekdk6jvvvBPetSvp+0JqKjW7u29fe39/0uu3O3awA3+65WzLPeiHeXl1d9hYgaAB0Cx1W0n5Ob58eZ+QEHdX1xaenhH9+l3etGnjlCmtjcaYl16it5YyZYrYkj0Y92KXLuzesa2CXjF2bN0dNlYgaAA0S91WUmnuZWfLK7UaCBoAzaJJQTepQNAAaBYIWu2BoAHQLBC02gNBA6BZIGi1B4IGQLNA0GoPBA2AZoGg1R4IGgDNAkGrPRA0AJoFglZ7IGgANIuvr68A1IzBYICgAdAsJpOpuLj4/PnzhYWF+fn5uUBt4K96A6BZSktLS0pKaPJVVFRE1/kRoDboU6PPjj5B+hzp05R+wA0DggagMSkrK6P/F1+/fp2ucJqFnQFqgz41+uzoE6TPkT5N6QfcMCBoABqT8vJymnbRtU3zL/o/8lWgNuhTo8+OPkH6HOnTlH7ADQOCBqAxqaqqoquaZl50eZtMpttAbdCnRp8dfYL0OdKnKf2AGwYEDQAACgWCBgAAhQJBAwCAQoGgAQBAoUDQAACgUCBoAABQKBA0AAAoFAgaAAAUCgQNAAAKBYIGAACFAkEDAIBCgaABAEChQNAAAKBQIGgAAFAoEDQAACgUCBoAABQKBA0AAAoFggYAAIUCQQMAgEKBoAEAQKFA0AAAoFAgaAAAUChcBO3r6ysAoCRoTEqHKQCKh4ug6XoQewNACdCYNJlMpaWlZWVl5eXlVVVV0lELgPIwD2CxJG1iOxA0UBo0JouLi0tKSm7fvk2aJkdLRy0AysM8gMWStIntQNBAadCYPH/+/NWrV69fv06Opnm0dNQCoDzMA1gsSZvYDgQNlAaNycLCwqKiInI0zaNpEi0dtQAoD/MAFkvSJrYDQQOlQWMyPz+fHE3z6OLiYpPJJB21ACgP8wAWS9ImtgNBA6VBYzI3N/fIkSNnzpyhSfTt27eloxYA5WEewGJJ2sR2IGigNCBooEbMA1gsSZvYjsMFXVlZ+cjitQJgKxA0UCPmASyWpE1sx+GCpg4zMjKktfbyxRdfUG/nzp0Ta+g1Z2Zm7tmz5xG+DWgUCBqoEfMAFkvSJrajcEH/61//8vPz69ix44MHD1jN1q1b6RQpKSm/bgi0AwQN1Ih5AIslaRPbaaCgy8vLjx07tn///m+++YbVyAX91VdfZWVl5efnV1RUiJUfffTR3r17L126ZNHQeuUHH3xAfa5cuZLKJSUl3t7eAwYMeITps3aBoIEaMQ9gsSRtYjsNEfT333/fs2dPoQZXV9f33nuvWibo1NRUJycn1iYsLIw5OiYmhtXodLoNGzawllYrGTNmzNDr9ZcvXx43bpyPj88///lPy71AYwgQNFAh5gEslqRNbEdogKDnzp1rNBrpKrp58+agQYMiIyOrfy1o0vHkyZOnT59ODd59913adfjwYar39PRcuHDhDz/8sH37drI8a2y1knH37t3g4OCQkBDq4eDBg5a7gPaAoIEaMQ9gsSRtYjsNEfSTTz4ZHx/PyuI9YktBV9e8woKCgoSEhAkTJtAuki9VhoeHt2nT5sCBA1VVVWJLq5Uip06dosPZ9wCgbSBooEbMA1gsSZvYTkMEbTAYUlNTJZUSQb/22mvOzs40v541a5a4686dO1Tv7u4eFhZ2//591tJqpSWSnoFWgaCBGjEPYLEkbWI7DRF0r169Ro4cycqXLl369NNPq2Ua9fb2TkxMpMLXX38t7iovL6d/z507RzWHDh1iLa1WWgJBNxEgaKBGzANYLEmb2E5DBJ2dnU2HT5o0af369UFBQV26dKmqqpJolCq7deuWkpJCBZ1Ot3bt2k8++aRVq1bx8fELFy6kxkePHqVmVislQNBNBAgaqBHzABZL0ia20xBBE+np6SEhIR4eHi+99BJ70k6i0c8++6xz587UYPr06cOGDRs+fLjJZJozZ46Pjw9NruPi4lgzq5USIOgmAgQN1Ih5AIslaRPbaaCgf0sKCgrEp62BhoGggRoxD2CxJG1iOyoSNGgiQNBAjZgHsFiSNrEdCBooDQgaqBHzABZL0ia2A0EDpQFBAzViHsBiSdrEdiBooDQgaKBGzANYLEmb2A4EDZQGBA3UiHkAiyVpE9uBoIHSgKCBGjEPYLEkbWI7vr6+AgBKwmAwQNBAdXARNGEymYqLi8+fP19YWJifn58LQGODv+oNVAcvQZeWlpaUlNBUpaioiK6KIwA0NjQOaTTSmKSRSeNTOmQBUB68BF1WVkb/i7x+/TpdDzRnOQNAY0PjkEYjjUkamTQ+pUMWAOXBRdAGo0F6CxCARsVoNBYXF9PcmexM0+fy8nLpqAVAeXARNF0PO77egSDKCY1JCBqoDggaaRKBoIEagaCRJhEak7gHDVQHBI00idCYxFMcQHVA0EiTCI1JRz0HPXHixDt37khrAeAABI00KMOih735P2/K6ykZX2Zs/2q7vL5RIjjuV72pqzZt2nz44YfSHQA4GghaEZmUNGnV0VXyeklS/l/KyiMr5fX1TAMPZ5F0Qp81vXh5s7p3/fZxrKAJJyenN9544/79+9LdADgOCFoRqafL9B76+jSrLQ08nEXSSR2vvI5dv30cLmhGaGjo2bNnpS0AcBAQtONDVkr6MOkPOX+Y+ceZa0+utdy19fLWuOy42Vtmr/90vfxA8fA1H61ZdnjZjNQZMXtitl3ZxupnpM2gL+zvRv6OGmz8fOPPHf5962vvvEYd0sRWPJxOuvRPSyesnGDZrfXD63w9U/5rCnUubkZtjBo6e6ikE9qcuHri61mvy9+s0AQETej1+o0bNz58+FDaDoAGA0E7PvT2jf5GdvU2c2k2a9MsVp/2RVrb7m1/vqo99HMz5loeIrqMygFPBbBmRLvQdhlfZlC97xPmNQLJv1RDigz6jyBW4+bplvBuAjt88IzBOp0udGCo5auSH17H62HpMbiHwWhg3yGS/ppEzTy8PSSdUEH8xVHLN8t2NQVBMwYOHFhcXCxtCkDDgKAdH3r7nj6e8bnxm4o29Z/Q36O5B6mQ6sMnh5NGF//3YtoMHRRKXqMG4iGWgnYzuM3fMT/9YjpNomkzdm+svBnlhcgXgjoH0bx1ZcFKn9Y+Ib1DWBtvP+/4g/E0O5a/MMvD63g9LAt2LqBDYjJjqDzqD6OauTajlpJOaNPL1+uNA2/QLhK6+Gblp2vcCJwFLdT8NnlOTo60NQANAIJ2fOjtv7r4VVZed3odbbIbBS0CWwydPZTVswmpeANB+LWgyYasTHNn2py8drK8GcU3yPe5iOeohtJ9QHedk46kTG1emPiC2MYyksPreD0sdHb6r0DYqDAqB3YIfGb4M/JOaHPMm2N+7uTDWt9Uo0fgjx2Cxsrpaoc+QemH6lAgaMdHsBDTlvNbaJMmwjtqfrw2buk4eb3kEMty3btc3V3NI6WGNR+toX8j34oU21hGcngdr0fMywtepmZL3l9Ce+Oy4+SdWG7W8aYaPQLnGbR9tzgE/O0hlUOfoMlkKi0tLSsrKy8vr6qqkn7GDcN8IrEkbWI7QpMX9KCoQawcsyeGNtmTwm26tOk5tKe8nh1Sm4Xr2BXUOShqYxQrb7+6XfypXW1alOyq4/WIWXtyrU6naxfarmWbluyhZvnLE6fhsXtja3tTjR6Bm6Ab8kNCAYJWOQLnNV7MJxJL0ia2IzR5QZPU+k/oP3rR6Oatmrfr0Y6pbdr6abTr2bHPvvLGK16+XiG9QsTf4xBqt7DlJk1mu77QdWTcSPZjw2kbprm4uQyaPujVxa9Sb3Suzec2Sw63jPTw2l+PZTo/15maURurnfz0Zp1+frPeft7te7a3+qYaPQIfQTfwMTsBglY5Auc1XswnEkvSJrYjNHlBk8Joykku6xbebd3pdeKuiOURVO/R3KP3y73FZ93YIfUR9PCY4a7urv7t/cXfaqFd/sH+LnqX4KeD4w/Gyw+3jPzw2l6PZWZvme3k7CQ+hyfphE4XPjmcOnEzuIUODLV8XK+OV/LbR3C0oB3yiyoQtNoROK/xYj6RWJI2sR0IWjli4p30S+lW591Ki2MF7ahf9Yag1Y7guDVerGI+kViSNrEdCLrpCFotcaCgHbhYEgStdhw4rqxiPpFYkjaxnSYu6BcmvsDuNiDKCe8LyT4gaLXDe1yZTySWpE1sp4kLGlFgeF9I9tFYgk5ISPjss8+ktdXVlZWVjyykYMnp06ezsrKuXLki3dG04T2uzCcSS9ImtgNBI0oL7wvJPn4bQX/33XcXLlywrKHzZmRkWNbUXb9ixQqhhrCwsEe1GNwqX3zxBXV47tw5sYYOz8zM3LNnj039KBbe48p8IrEkbWI7EDSitPC+kOzjtxG0wWCQaLc2EddW36JFi6ioqB9//PH+/fvSfXXyr3/9y8/Pr2PHjg8ePGA1W7f+9MuuKSkpv26oVniPK/OJxJK0ie1A0IjSwvtCsg+HC3rXrl0FBQXiZlZWVnx8PJ0lMjKSzHvz5k1WTzUkyuPHj+fk5Fy7dk1sLxd0ZWUl1Yg93LlzhyrLy8tPnDiRl5f37bffii1pL3X1+eefv/322+bjq6s/+OADOnzlypVULikp8fb2HjBgwCNNTJ+rVSporDAAlAbNIrleSPYhOFrQI0eOpKuvoqKCyvQ2qX8fHx/xi0D2ZM2oTJNiVunq6nrgwAGxXiLo0tJS8XCh5pcybt261adPH7ZJX9X33ntPPDYuLk6n0w0fPtyyB2LGjBl6vf7y5cvjxo2j1/PPf/5T0kC9CGoUNGEymYqLi+njLCwszM/PzwWgseH6vKp9CI4W9J///Gfq8y9/+QuVk5KSSIvkU0GmXarx8/M7efIkCWXUqFFGo5EKrN7qLQ7L+vnz5zdv3vz06dPU84gRI+j7AX0xWZuAgIBTp07R/PpXB1dX3717Nzg4OCQkhNocPHhQslfVqFXQ9I2X/jtDr7ioqIiuiiMANDZcf+PLPhwu6KqqqieeeGLSpElU7tq164QJE6qtaVewuAv85Zdf0iZ9fay2ZFjWP/nkk/Hx8azMJunisdHR0eIhEkjcQs19EukOlaNWQZeVldFrvX79Or1omrOcAaCx4bpmgn04XNBEYmKip6cnvV/q/MSJE9XWtGtZc+/ePdrMzs622pJhWW8wGFJTU1lZcuy2bdvEQ+TU1rmqUaWgXV2bCwAoCfpfPNdVx+xD4CDoa9eu6XS6Z555pn379o9qrnBBZkaqWbRoESsfPXqUNtlj0fKWDMv6p59+evTo0aycn5//2GNFHttAjQhqFDS96HHjjiOIciJwXhbSPngImhg8eDD1vHbtWrZJc95hw4a99dZblZWVrEaoWexpzpw5ycnJAQEBffv2fVSLyhmW9Xv27KHNqKgo6t/Pz+/ZZ5+t+1iRxzZQIxA0gjggTUrQeXl5zs7O4jNwK1as8PDw6NSp08WLF1kNnXf+/Pk0xfby8ho+fPj169fFeqsOldRv2rSJjqX/lIwbN87y0T2rx4o8toEagaARxAEROK/bax+cBP1Y2Cqp0lrOFBQUfPPNN9JalQNBI4gDInBet9c+GkvQwFFA0AjigAic1+21Dwha7UDQCOKA8L6Q7AOCVju8x5X5RGJJ2sR2IGhEaeF9IdkHBK12eI8r84nEkrSJ7UDQiNLC+0KyDwha7fAeV+YTiSVpE9vRmKDT0s5t23YxIuKn8tSpf9258+/Llp2RN0OUHN4Xkn1A0GqH97gyn0gsSZvYjsYEvXnzefqybN9+icr5+d88eFC1cGGhvBmi5PC+kOwD6z6qHd6rJELQ9cqZMzdLSyuSk//26Ke/B3FZ3gBReARFCvoR1n1UP1yfDoKg65VZsz6+e7eC3trFi3fYvQ5EXVGsoLHuo9rh+nw9BF3fnD3704K5Bw58Jd+FKD+KFTTWfVQ7XH9DFYKuV9LTf/qbm5cv/1Be/vC1107LGyAKjzIF7evlZb6dCVQI71USIejHZ+7cT378sbKwsGTq1I/u3HlAmo6IOCFvhig5giIFTa+q+tAhRL0ROC/CBUE/JhERx8+du33vXuWsWR/TZkrKWfoS7dt3Rd4SUXIgaIRHIGglZufOv0uSnn5B3gxRTiBohEcEzqskQtD2RPxaiZhM5fJmiHICQSM8InBeJVE0DASNaDkQNMIjAudVEiFopEkEgkZ4hPe4gqCRJhHeF5J9aEnQJ1etyo2NvZWZyTa/WL8+Y/bscxs3ig0e5eVlzpu3Z948KsgPt5qy/fsLli6lQw4nJPx73z55A0m+27XrQmoqK59YvpxewLX0dHFvRW7uzujovQsW1P8FPDa8xxUEjTSJ8L6Q7EMzgo4fMUKoobXR+H2No/+1a5eft3fHgIAHOTmszdaZM6lBypQp8sOt5mhior+3N+uWcHd1TZ85U97MMga9nqTMyhfT0jz0+j4hIZW5uaxmyejR1M+OOXPkB9od3uMKgkaaRHhfSPYhaEXQXu7u0UOGnElOpne0PyaGVX6weDFtrhw3jsolO3d6e3gM6Nq1nrPXsykpbi4uQ0JDi1JSSPFXt2yh/kPbtr2xYwdrQJVHEhPz4uJo1sxq6Lx0usjnnydH39y9m2p2z51LNSvGjqXy6aQkZyenic89Jz9XQ8J7XHERNNboAkqD96pj9iFoRdCdAgPnDxtWmJRE7+jYsmVi/YwBA/QuLpc3bRrXr5+PwfDPjAxxF/tcatscExbW3t///i+zb0nIvyRrdkhzd/f/W7uWKtu2asVqiM+Tk1nLSf37N3N2PrF8OfVG0/m79bhPYlMENQr6EdboAsqD60/b7cNSSapO2rRp5EFS8Mg+fR7m5Yl3FUiIwX5+If7+9E4Pvv665SHMpLVttvTyWjxqFCuXHzhAk2KWi2lpVDN3yJAebdteS08/n5oa5Ov7XKdOYifiLQ6W0qysDgEBNHem+ThNxi13OSRqFTTW6AJKg+vzqvahDUF/umaN0WAgO+t0uqOJiVQzuHv35WPGsL2nVq8Wau48yA+sIy7OzqlTp7LyD++8w/Qt+rddq1YzBw5kyv7PXr2cdDqSeLU1QVMW/v73VP90u3ZVBw/KT9TAqFXQWKMLKA2uv/FlH9oQdK/g4OG9ez/IyRkTFkYT1S1RUTSb3hUdLTaw6s26097ff3p4uKRS7MdDrxeVzfjq7bctG4g5kphI3zYGdutGu5aMHi3psOER1ChoV9fmki8fAI0L71XH7EPQhKD1Li7JkZFUqMzNHdu3L70pP29v8eGNamvefGzefOUVmkSzm8ssd2rm0ayfHm3b7luwgNU/zMtjPxKslp3oxo4drZo37xkcXJGbO+3FF8nUR2om+A6MoEZBC3iKA1FYBM6L2tiHNgTdKTDQx2BYHRGRNH58l6Agmj7T+yJTm/buZQ2sCpp946xtszQri8RKjp4xYMDGKVPeGDEi0MfH28Pjbxs20N535s93d3WNffnldZMmPdupU2ujkf30z6DXD+vR463x4+lbBYk7vGtX+ubBnoymBjQrJ19/+8tzIA4JBI0gDggEzS/Hly/vExJCxmzh6RnRr9/lTZtIqSTNr2tuO1TbJejqGkcnjBoV7OdHmg7y9Z03dOg3Fg+BUIcdAwLcXFzCOnQ4tXo1q1wxdqyHXk/fMC6mpVFZ+PVj1+xJuxe7dHHgzWgIGkEcEIHzqmP2oQ1BW8297GyxXLB0qaVbtRQIGkEcEIHzqmP2oWFBN5FA0AjigAicVx2zDwha7YGgEcQB4X0h2QcErfbwHlcQNNIkwvtCsg8IWu3hPa4gaKRJhPeFZB8QtNrDe1xB0I/Ptm0XN2woEjc3bz5vuYmoIrwvJPuAoNUe3uMKgn58Tp68UVHxMCrqJJUXLiykL1FOzlV5M0TJ4X0h2QfWfVQ7vFdJhKAfn0WLPqMvy549l6n87rvXSNYzZ34sb4YoOYIiBf0I6z6qH65PB0HQ9cqFC3f+8Y/SiIjjN2/eP3WqRN4AUXgUK2is+6h2uD5fD0HXK+vXF9FXJjPzMv27bNnn8gaIwqNYQWPdR7XD9TdUIeh6hebON278aDKV0zxavhdRfpQpaF8vL/PtTKBCeK+SCEHXN3v2/DR93rnzknwXovwIihS0gKc4VB6B8yJcEHR986c//aOsrHLKlL/KdyHKDwSN8AgE3fiZO/eTgwe/qqx8+L//W8xqdu78uyTp6RfkByLKCQSN8IjAeZVECPrxWbCgkL5QZ8/enj79I1Yjfq1ETKZy+YGIcgJBIzwicF4lUTQMBF1XJk78UF6JqCgQNMIjAudVEiFopEkEgkZ4hPe4gqCRJhHeF5J9aEbQJ1etyo2NvZWZyTa/WL8+Y/bscxs3ig0e5eVlzpu3Z948KsgPl6Q0K+tAbOz3mZnUmPpsYG9cw3tcQdBIkwjvC8k+tCHo+BEjhBpaG43f1zj6X7t2+Xl7dwwIEP+299aZM4Vf/4XAOjImLIwaB/n6zhk8uH/nzg3sjWt4jysIGmkS4X0h2Yc2BO3l7h49ZMiZ5GR6O/tjYljlB4sX0+bKceOoXLJzp7eHx4CuXes54f3TokWX/vjHyf37+xgM+UuWNLA3ruE9riBopEmE94VkH9oQdKfAwPnDhhUmJdHbObZsmVg/Y8AAvYvL5U2bxvXrR6r9p8XfjRVqqG3TaurorRHDe1xB0EiTCO8LyT4eayVVJG3atGbOziTNkX36PMzLq8zNZfV39+0L9vML8fent3nw9dctD7FD0HX01ojhPa64CBqr3AKlwXvdXvsQHmcl5efTNWuMBgPZWafTHU1MpJrB3bsvHzOG7T21ejW9x8jnn5cfaEcc25tDIqhR0I+wyi1QHlyfV7UPDQi6V3Dw8N69H+TkjAkLc3Nx2RIVRbPpXdHRYgN6jxmzZ8sPtC+O7a3hUaugscotUBpcf+PLPjQgaL2LS3JkJBUqc3PH9u1L78jP21t83KLa0Up1bG8Nj1oFjVVugdLgumaCfWhA0J0CA30MhtUREUnjx3cJCqLpM70pMrVp717WwKpShRpq26wjVntrxKhV0OXl5TRJoZdLsxX6H+VVABobrquO2Uc9raTkHF++vE9IiLurawtPz4h+/S5v2rRxypTWRuPXb7/NGlhVKgRdT3gJuqqqiq4BmqfQxWAymW4D0NjQOKTRSGOSRiaNT+mQbQzqaSXV5V52tlguWLr0G8c9EufY3hoetQoaAPBYtCrophMIGgDNAkGrPRA0AJoFglZ7IGgANAsErfZA0ABoFgha7YGgAdAsELTaA0EDoFmwao3a4b3GCwQNQGOCVWvUDtc1XiBoABoTrFqjdriu8QJBA9CYYNUatcN1jRcIGoBGw9fLS3pTE6gKo9HIdY0XCBqARkPAUxwqD32CEDQA2gSCVnsgaAA0CwSt9tAniHvQAGgTCFrtoU8QT3EAoE0gaLWHPkE8Bw2ANoGg1R4Bv+oNgFbRmKBPrlqVGxt7KzOTbX6xfn3G7NnnNm4UGzzKy8ucN2/PvHlUkB9uNWX79xcsXUqHHE5I+Pe+ffIGkny3a9eF1NRqB539sYGgAdAsWhJ0/IgRQg2tjcbvaxz9r127/Ly9OwYEiH/ke+vMmdQgZcoU+eFWczQx0d/bm3VLuLu6ps+cKW9mGYNez/5oYcPPXp9A0ABoFi0J2svdPXrIkDPJyfSm9sfEsMoPFi+mzZXjxlG5ZOdObw+PAV271nMCezYlxc3FZUhoaFFKCkn26pYt1H9o27Y3duxgDajySGJiXlwczZpZDZ2XThf5/PPk6Ju7dzfk7PUMBA2AZtGSoDsFBs4fNqwwKYne1LFly8T6GQMG6F1cLm/aNK5fPx+D4Z8Wf/KVzYtr2xwTFtbe3//+L/NfSci/JGt2SHN39/9bu5Yq27ZqxWqIz5OTq+s8u0MiQNAAaBVLH6k9adOmNXN2JgmO7NPnYV5eZW4uq7+7b1+wn1+Ivz+92YOvv255CDNpbZstvbwWjxrFyuUHDtCkmOViWhrVzB0ypEfbttfS08+npgb5+j7XqZPYCbvFwVLH2R0SCBoAzaIZQX+6Zo3RYCA763S6o4mJVDO4e/flY8awvadWrxZq7jzID6wjLs7OqVOnsvIP77zD9C36t12rVjMHDmTK/s9evZx0OpJ4tUzQ1faevZ6BoAHQLJoRdK/g4OG9ez/IyRkTFubm4rIlKopm07uio8UGcm8+Nu39/aeHh0sqxX489HpR2Yyv3n7bsoHVoxweAYIGQKsIWhG03sUlOTKSCpW5uWP79qX35eftLT4+UW2XIt985RWaRLObyyx3aubRrJ8ebdvuW7CA1T/My7u5ezcrWz2R1UqHBIIGQLNoRtCdAgN9DIbVERFJ48d3CQqi6TO9NTK1ae9e1sCqImsmvrXegy7NyuoZHEyOnjFgwMYpU94YMSLQx8fbw+NvGzbQ3nfmz3d3dY19+eV1kyY926lTa6Pxbs1T0ga9fliPHm+NHy/eBK/t7A4JBA2AZtGMoI8vX94nJISM2cLTM6Jfv8ubNpFSSZpf19x2qK5FkXULurrG0QmjRgX7+ZGmg3x95w0d+o3FYxjUYceAADcXl7AOHU6tXs0qV4wd66HX0zcM9rNEsWf52R0SCBoAzaIZQVvNvexssVywdKmlW3/j8Ds7BA2AZtG2oJtCIGgANAsErfZA0ABoFgha7YGgAdAsELTaA0EDoFkgaLUHggZAs0DQag8EDYBmgaDVHggaAM0CQas9EDQAmsXX11cAasZgMEDQAGgWk8lUXFx8/vz5wsLC/Pz8XKA28Fe9AdAspaWlJSUlNPkqKiqi6/wIUBv0qdFnR58gfY70aUo/4IYBQQPQmJSVldH/i69fv05XOM3CzgC1QZ8afXb0CdLnSJ+m9ANuGBA0AI1JeXk5Tbvo2qb5F/0f+SpQG/Sp0WdHnyB9jvRpSj/ghgFBA9CYVFVV0VVNMy+6vE0m022gNuhTo8+OPkH6HOnTlH7ADQOCBgAAhQJBAwCAQoGgAQBAoUDQAACgUCBoAABQKBA0AAAoFAgaAAAUCgQNAAAKBYIGAACFAkEDAIBCgaABAEChQNAAAKBQIGgAAFAoEDQAACgUCBoAABQKBA0AAAoFggYAAIUCQQMAgEKBoAEAQKFA0AAAoFAgaAAAUCgQNAAAKBQugvb19RUAUBI0JqXDFADFw0XQdD2IvQGgBGhMmkym0tLSsrKy8vLyqqoq6agFQHmYB7BYkjaxHQgaKA0ak8XFxSUlJbdv3yZNk6OloxYA5WEewGJJ2sR2IGigNGhMnj9//urVq9evXydH0zxaOmoBUB7mASyWpE1sB4IGSoPGZGFhYVFRETma5tE0iZaOWgCUh3kAiyVpE9uBoIHSoDGZn59PjqZ5dHFxsclkko5aAJSHeQCLJWkT24GggdKgMZmbm3vkyJEzZ87QJPr27dvSUQuA8jAPYLEkbWI7EDRQGhA0UCPmASyWpE1sx+GCrqysfGTxWgGwFQgaqBHzABZL0ia243BBU4cZGRnS2gZw69atDBm7d++WtgNaAYIGasQ8gMWStIntKF/QRUVFzZo18/T0bNmyZVBQ0FNPPeXi4mI0GqXtgFaAoIEaMQ9gsSRtYjsNFHR5efmxY8f279//zTffsBq5oL/66qusrKz8/PyKigqx8qOPPtq7d++lS5csGlqvlLB582Y6xa5du6Q7gFaAoIEaMQ9gsSRtYjsNEfT333/fs2dPoQZXV9f33nuvWibo1NRUJycn1iYsLIw5OiYmhtXodLoNGzawllYrJbz//vu0d9asWdIdQEMIEDRQIeYBLJakTWxHaICg586dazQa6Sq6efPmoEGDIiMjq38taNLx5MmTp0+fTg3effdd2nX48GGq9/T0XLhw4Q8//LB9+3ayPGtstdKSK1euNG/evE+fPg8ePJDuAxoCggZqxDyAxZK0ie00RNBPPvlkfHw8K4vStBR0dc0rLCgoSEhImDBhAu0i+VJleHh4mzZtDhw4UFVVJba0Wily7969rl27tmzZsri4WLoPaAsIGqgR8wAWS9ImttMQQRsMhtTUVEmlRNCvvfaas7Mzza9nzZol7rpz5w7Vu7u7h4WF3b9/n7W0WikSERHh5OR07NgxST3QHhA0UCPmASyWpE1spyGC7tWr18iRI1n50qVLn376abVM0N7e3omJiVT4+uuvxV3l5eX077lz56jm0KFDrKXVSgZ9G6DKdevWWVYCrQJBAzViHsBiSdrEdhoi6OzsbDp80qRJ69evDwoK6tKlS1VVlUTQVNmtW7eUlBQq6HS6tWvXfvLJJ61atYqPj1+4cCE1Pnr0KDWzWsn4+OOPmzVr9swzzxQUFHzwwQfk7v3792dmZuJeh1aBoIEaMQ9gsSRtYjsNETSRnp4eEhLi4eHx0ksvsSftJIL+7LPPOnfuTA2mT58+bNiw4cOHm0ymOXPm+Pj40OQ6Li6ONbNayYiNjRWswX7eCLSHAEEDFWIewGJJ2sR2hIYJGgCHA0EDNWIewGJJ2sR2IGigNCBooEbMA1gsSZvYDgQNlAYEDdSIeQCLJWkT24GggdKAoIEaMQ9gsSRtYjsQNFAaEDRQI+YBLJakTWwHggZKA4IGasQ8gMWStIntQNBAaUDQQI2YB7BYkjaxHV9fXwEAJWEwGCBooDq4CJowmUzFxcXnz58vLCzMz8/PBaCxwV/1BqqDl6BLS0tLSkpoqlJUVERXxREAGhsahzQaaUzSyKTxKR2yACgPXoIuKyuj/0Vev36drgeas5wBoLGhcUijkcYkjUwan9IhC4Dy4CJog9EgvQUIQKNiNBqLi4tp7kx2pulzeXm5dNQCoDy4CJquhx1f70AQ5YTGJAQNVAcEjTSJQNBAjUDQSJMIjUncgwaqA4JGmkRoTOIpDqA6IGikSYTGpKOeg544ceKdO3ektQBwAIJGGpRh0cPe/J835fWUjC8ztn+1XV7fKBEc96ve1FWbNm0+/PBD6Q4AHA0ErYhMSpq06ugqeb0kKf8vZeWRlfL6eqaBh7NIOqHPml68vFndu377OFbQhJOT0xtvvHH//n3pbgAcBwStiNTTZXoPfX2a1ZYGHs4i6aSOV17Hrt8+Dhc0IzQ09OzZs9IWADgICNrxISslfZj0h5w/zPzjzLUn11ru2np5a1x23Owts9d/ul5+oHj4mo/WLDu8bEbqjJg9MduubGP1M9Jm0Bf2dyN/Rw02fr7x5w7/vvW1d16jDmliKx5OJ136p6UTVk6w7Nb64XW+nin/NYU6FzejNkYNnT1U0gltTlw98fWs1+VvVmgCgib0ev3GjRsfPnwobQdAg4GgHR96+0Z/I7t6m7k0m7VpFqtP+yKtbfe2P1/VHvq5GXMtDxFdRuWApwJYM6JdaLuMLzOo3vcJ8xqB5F+qIUUG/UcQq3HzdEt4N4EdPnjGYJ1OFzow1PJVyQ+v4/Ww9Bjcw2A0sO8QSX9NomYe3h6STqgg/uKo5Ztlu5qCoBkDBw4sLi6WNgWgYUDQjg+9fU8fz/jc+E1Fm/pP6O/R3INUSPXhk8NJo4v/ezFthg4KJa9RA/EQS0G7Gdzm75iffjGdJtG0Gbs3Vt6M8kLkC0Gdg2jeurJgpU9rn5DeIayNt593/MF4mh3LX5jl4XW8HpYFOxfQITGZMVQe9YdRzVybUUtJJ7Tp5ev1xoE3aBcJXXyz8tM1bgTOghZqfps8JydH2hqABgBBOz709l9d/Corrzu9jjbZjYIWgS2Gzh7K6tmEVLyBIPxa0GRDVqa5M21OXjtZ3oziG+T7XMRzVEPpPqC7zklHUqY2L0x8QWxjGcnhdbweFjo7/VcgbFQYlQM7BD4z/Bl5J7Q55s0xP3fyYa1vqtEj8McOQWPldLVDn6D0Q3UoELTjI1iIacv5LbRJE+EdNT9eG7d0nLxecohlue5dru6u5pFSw5qP1tC/kW9Fim0sIzm8jtcj5uUFL1OzJe8vob1x2XHyTiw363hTjR6B8wzavlscAv72kMqhT9BkMpWWlpaVlZWXl1dVVUk/44ZhPpFYkjaxHaHJC3pQ1CBWjtkTQ5vsSeE2Xdr0HNpTXs8Oqc3CdewK6hwUtTGKlbdf3S7+1K42LUp21fF6xKw9uVan07ULbdeyTUv2ULP85YnT8Ni9sbW9qUaPwE3QDfkhoQBBqxyB8xov5hOJJWkT2xGavKBJav0n9B+9aHTzVs3b9WjH1DZt/TTa9ezYZ1954xUvX6+QXiHi73EItVvYcpMms11f6DoybiT7seG0DdNc3FwGTR/06uJXqTc61+ZzmyWHW0Z6eO2vxzKdn+tMzaiN1U5+erNOP79Zbz/v9j3bW31TjR6Bj6Ab+JidAEGrHIHzGi/mE4klaRPbEZq8oElhNOUkl3UL77bu9DpxV8TyCKr3aO7R++Xe4rNu7JD6CHp4zHBXd1f/9v7ib7XQLv9gfxe9S/DTwfEH4+WHW0Z+eG2vxzKzt8x2cnYSn8OTdEKnC58cTp24GdxCB4ZaPq5Xxyv57SM4WtAO+UUVCFrtCJzXeDGfSCxJm9gOBK0cMfFO+qV0q/NupcWxgnbUr3pD0GpHcNwaL1Yxn0gsSZvYDgTddAStljhQ0A5cLAmCVjsOHFdWMZ9ILEmb2E4TF/QLE19gdxsQ5YT3hWQfELTa4T2uzCcSS9ImttPEBY0oMLwvJPtoLEEnJCR89tln0trq6srKykcWUrDk9OnTWVlZV65cke5o2vAeV+YTiSVpE9uBoBGlhfeFZB+/jaC/++67CxcuWNbQeTMyMixr6q5fsWKFUENYWNijWgxeG7du3cqQsXv3bmk7dcJ7XJlPJJakTWwHgkaUFt4Xkn38NoI2GAwZv9ZubSKurb5FixZRUVE//vjj/fv3pfseR1FRUbNmzTw9PVu2bBkUFPTUU0+5uLgYjUZpO3XCe1yZTySWpE1sB4JGlBbeF5J9OFzQu3btKigoEDezsrLi4+PpLJGRkWTemzdvsnqq2bp16/Hjx3Nycq5duya2lwu6srKSasQe7ty5Q5Xl5eUnTpzIy8v79ttvxZa0l7r6/PPP3377bfPxMjZv/ulRfXqd0h3qhPe4Mp9ILEmb2A5WGABKg2aRXC8k+xAcLeiRI0fS1VdRUUFlepvUv4+Pj/hFIHuyZlSmSTGrdHV1PXDggFgvEXRpaal4uFDzSxm3bt3q06cP26Sv6nvvvSceGxcXp9Pphg8fbtmDJe+//z41mDVrlnSHahHUKGjCZDIVFxfTx1lYWJifn58LQGPD9XlV+xAcLeg///nP1Odf/vIXKiclJen1evKpINMu1fj5+Z08eZKEMmrUKKPRSAVWb/UWh2X9/Pnzmzdvfvr0aep5xIgR9P2AvpisTUBAwKlTp2h+/auDf+HKlSt0IMn9wYMH0n2qRa2Cpm+8JSUl9IqLioroqjgCQGPD9Te+7MPhgq6qqnriiScmTZpE5a5du06YMKHamnapJiUlhZW//PJL2qSvj9WWDMv6J598Mj4+npXZJF08Njo6WjxEwr179+j1tGzZkr47SvepGbUKuqysjF7r9evX6UXTnOUMAI0N1zUT7MPhgiYSExM9PT3p/VLnJ06cqLamXcsaUidtZmdnW23JsKw3GAypqamsLDl227Zt4iESIiIinJycjh07Jt2hclQpaFfX5gIASoL+F8911TH7EDgI+tq1azqd7plnnmnfvv2jmitckGmXahYtWsTKR48epU32WLS8JcOy/umnnx49ejQr5+fnP/ZYgoROe9etWyfdoX4ENQqaXvS4cccRRDkROC8LaR88BE0MHjyYel67di3bpDnvsGHD3nrrrcrKSlYj1Cz2NGfOnOTk5ICAgL59+z6qReUMy/o9e/bQZlRUFPXv5+f37LPP1n3sxx9/3KxZM/qGUVBQ8MEHHxw6dGj//v2ZmZnauNcBQSOIA9KkBJ2Xl+fs7Cw+A7dixQoPD49OnTpdvHiR1dB558+fT1NsLy+v4cOHX79+Xay3KllJ/aZNm+hY+k/JuHHjLB/ds3psbOxPq4TLOXz4sLSpChEgaARpeATO6/bah8BH0I+FrZIqrQW2A0EjiAMicF631z4aS9DAUUDQCOKACJzX7bUPCFrtQNAI4oDwvpDsA4JWO7zHlflEYknaxHYgaERp4X0h2QcErXZ4jyvzicSStIntQNCI0sL7QrIPCFrt8B5X5hOJJWkT29GYoNPSzm3bdjEi4qfy1Kl/3bnz78uWnZE3Q5Qc3heSfUDQaof3uDKfSCxJm9iOxgS9efN5+rJs336Jyvn53zx4ULVwYaG8GaLk8L6Q7APrPqod3qskQtD1ypkzN0tLK5KT/0bvLjPzsrwBovAIihT0I6z7qH64Ph0EQdcrs2Z9fPduBb21ixfvsHsdiLqiWEFj3Ue1w/X5egi6vjl79qcFcw8c+Eq+C1F+FCtorPuodrj+hioEXa+kp//0NzcvX/6hvPzha6+dljdAFB5lCtrXy8t8OxOoEN6rJELQj8/cuZ/8+GNlYWHJ1Kkf3bnzgDQdEXFC3gxRcgRFCppeVfWhQ4h6I3BehAuCfkwiIo6fO3f73r3KWbM+ps2UlLP0Jdq374q8JaLkQNAIj0DQSszOnX+XJD39grwZopxA0AiPCJxXSYSg7Yn4tRIxmcrlzRDlBIJGeETgvEqiaBgIGtFyIGiERwTOqyRC0EiTCASN8AjvcQVBI00ivC8k+9CSoE+uWpUbG3srM1OsoXLG7NmS7J47V35sbSnbv79g6dI98+YdTkj497598gaSfLdr14XUVFY+sXw5ne5aerq4tyI3d2d09N4FCx7l5cmPtS+8xxUEjTSJ8L6Q7EMzgo4fMUKoobXR+P0vji5KSWnm7Ozp5tbSyyvI1/ep1q1dnJ2NBoP8cKs5mpjo7+3NuiXcXV3TZ86UN7OMQa8nKbPyxbQ0D72+T0hIZW4uq1kyejT1s2POHPmBdof3uIKgkSYR3heSfWhG0F7u7tFDhpxJTqZ3tD8mRt6Asjkqivbuio6W75LnbEqKm4vLkNBQsvyDnJyrW7ZQ/6Ft297YsYM1oMojiYl5cXE0a2Y1dF7qP/L558nRN3fvphqarVPNirFjqXw6KcnZyWnic8/Jz9WQ8B5XXASNNbqA0uC96ph9CFoRdKfAwPnDhhUmJdE7OrZsmbzB+4sW6XS6WYMGiTXsc6ltc0xYWHt///s5OfKuKORfkjU7pLm7+/+tXUuVbVu1YjXE58nJrOWk/v1pFn9i+XLqrWNAwN163CexKYIaBf0Ia3QB5cH1p+32YakkVSdt2jTyoI/BMLJPn4d5eeJdBZYrmzeTRvuEhDywEC4zaW2bLb28Fo8axcrlBw6It7AvpqVRzdwhQ3q0bXstPf18amqQr+9znTqJnYi3OFhKs7I6BATQ3Jnm4zQZt9zlkKhV0FijCygNrs+r2oc2BP3pmjVGg4HsTHPko4mJVDO4e/flY8awvfeys7u2aUPCLd62TX5sbXFxdk6dOpWVf3jnHaZv0b/tWrWaOXAgU/Z/9urlpNORxKutCZqy8Pe/p/qn27WrOnhQfqIGRq2CxhpdQGlw/Y0v+9CGoHsFBw/v3Ztmx2PCwmiiuiUqimbT4r3miH79SKBW73vUkfb+/tPDwyWVon899HpR2Yyv3n7bsoGYI4mJ9G1jYLdutGvJ6NGSDhseQY2CdnVtLvnyAdC48F51zD4ETQha7+KSHBlJhcrc3LF9+9Kb8vP2ZnczaBZMm+smTZIfVXfefOUVmkSzm8ssd2rm0cy/Pdq23bdgAat/mJfHfiRYLRP0jR07WjVv3jM4uCI3d9qLL5Kpj9RM8B0YQY2CFvAUB6KwCJwXtbEPbQi6U2Cgj8GwOiIiafz4LkFBNH2m90Wmzl+yhMrPhIQULF36weLFh+Li9sfEZM6bx+51sG+cYieSzdKsLBIrOXrGgAEbp0x5Y8SIQB8fbw+Pv23YQHvfmT/f3dU19uWXSf3PdurU2mhkP/0z6PXDevR4a/x4+lZB4g7v2pW+ebAno6kBzcrJ19/+8hyIQwJBI4gDAkHzy/Hly/uEhJAxW3h6RvTrd3nTJlIqSXN6eDjTroTDCQnVMiNLNqtrHJ0walSwnx9pOsjXd97Qod9kZIh7aabcMSDAzcUlrEOHU6tXs8oVY8d66PX0DeNiWhqVqcOUKVPEQ9iTdi926eLAm9ECBI0gDY/AedUx+5AoSUu5l50tr9ReIGgEcUAEzquO2YeGBd1EAkEjiAMicF51zD4gaLUHgkYQB4T3hWQfELTaw3tcQdBIkwjvC8k+IGi1h/e4gqCRJhHeF5J9QNBqD+9xBUE/Ptu2XdywoUjc3Lz5vOUmoorwvpDsA4JWe3iPKwj68Tl58kZFxcOoqJNUXriwkL5EOTlX5c0QJYf3hWQfWPdR7fBeJRGCfnwWLfqMvix79lym8rvvXiNZz5z5sbwZouQIihT0I6z7qH64Ph0EQdcrFy7c+cc/SiMijt+8ef/UqRJ5A0ThUaygse6j2uH6fD0EXa+sX19EX5nMzMv077Jln8sbIAqPYgWNdR/VDtffUIWg6xWaO9+48aPJVE7zaPleRPlRpqB9vbzMtzOBCuG9SiIEXd/s2fPT9HnnzkvyXYjyIyhS0AKe4lB5BM6LcEHQ9c2f/vSPsrLKKVP+Kt+FKD8QNMIjEHTjZ+7cTw4e/Kqy8uH//m8xq9m58++SpKdfkB+IKCcQNMIjAudVEiHox2fBgkL6Qp09e3v69I9Yjfi1EjGZyuUHIsoJBI3wiMB5lUTRMBB0XZk48UN5JaKiQNAIjwicV0mEoJEmEQga4RHe4wqCRppEeF9I9qEZQZ9ctSo3NvZWZqZYQ+WM2bMl2T13rvxYeUqzsg7Exn6fmfkoL4/12ZDeuIb3uIKgkSYR3heSfWhD0PEjRgg1tDYav//F0UUpKc2cnT3d3Fp6eQX5+j7VurWLs7PRYJAfLs+YsDDqjY6aM3hw/86dG9gb1/AeVxA00iTC+0KyD20I2svdPXrIkDPJyfR29sfEyBtQNkdF0d5d0dHyXfL8adGiS3/84+T+/X0MhvwlS+QNbOqNa3iPKy6CxhpdQGnwXnXMPgRNCLpTYOD8YcMKk5Lo7Rxbtkze4P1Fi3Q63axBg8Qa9qHUtll35L01YgQ1CvoR1ugCyoPrT9vto/5WUnLSpk1r5uxMs92Rffo8zMurzM213Htl8+bm7u59QkIe5OSIlXYL2mpvjRi1ChprdAGlwfV5Vfuop5WUnE/XrDEaDGRnmtUeTUykmsHduy8fM4btvZed3bVNm5ZeXsXbtsmPtTWO7c0hUaugsUYXUBpcf+PLPjQg6F7BwcN796b57JiwMDcXly1RUTSbFu8OR/Tr56TTWb3vYUcc25tDokpBu7o2Z/9nAUAh8F51zD4E9Qta7+KSHBlJhcrc3LF9+9I78vP2ZvcfUqdOpc11kybJj7Ijju3NURHUKGgBT3EgCovAeVEb+9CAoDsFBvoYDKsjIpLGj+8SFETTZ3pTZOr8JUuo/ExISMHSpR8sXnwoLm5/TEzmvHns7gT7ril2ItmU5+PVq+vorREDQSOIAwJBc8rx5cv7hIS4u7q28PSM6Nfv8qZNG6dMaW00Tg8PZ9qVcDghoVpmZMmmPLEvv2zuwgLWWyNGgKARpOEROK86Zh9CnVZSb+5lZ8srNRkIGkEcEIHzqmP2oVVBN51A0AjigAicVx2zDwha7YGgEcQB4X0h2QcErfbwHlcQNNIkwvtCsg8IWu3hPa4gaKRJhPeFZB8QtNrDe1xB0I/PnDmnLP/84JYt+POD6gvvC8k+IGi1h/e4gqAfn5Ur/7+KioelpRW3bt2vrHx448aP8jaIwsP7QrIPrPuodnivkghB25B16/728OGjDRuK5LsQhUdQpKAfYd1H9cP16SAIur5ZsKCwrKzyxInr8l2I8qNYQWPdR7XD9fl6CLpeGT/+xOXLppKSHydP/qt8L6L8KFbQWPdR7XD9DVUIul45dOjrysqHS5eeke9CVBFlCtrXy8t8OxOoEN6rJELQj8+yZWcePnx08uSN9euLNm06t23bxQkTTsibIUqOoEhBC3iKQ+UROC/CBUE/PgUF34hfHMaUKbjRobJA0AiPQNBKjOVj0Szp6Xg4WtGBoBEeETivkghB2xPxayViMpXLmyHKCQSN8IjAeZVE0TAQNKLlQNAIjwicV0mEoJEmEQga4RHe4wqCRppEeF9I9qExQZ9ctSo3NvZWZqZYQ+WM2bMl2T13rvzY2lK2f3/B0qV75s07nJDw73375A0k+W7XrgupqVT4Yv16Ote5jRvFXY/y8jLnzaOuqCA/0L7wHlcQNNIkwvtCsg8tCTp+xAihhtZG4/e/OLooJaWZs7Onm1tLL68gX9+nWrd2cXY2Ggzyw63maGKiv7c365Zwd3VNnzlT3swyBr2evEyFf+3a5eft3TEggP2JccrWmTOpk5QpU+RH2R3e4wqCRppEeF9I9qElQXu5u0cPGXImOZne1P6YGHkDyuaoKNq7Kzpavkuesykpbi4uQ0JDyfIk2atbtlD/oW3b3tixgzWgyiOJiXlxcTRrZjV0Xuo/8vnnydE3d+/+YPFi2lw5bhztKtm509vDY0DXrg6cPldD0AjikPC+kOxDS4LuFBg4f9iwwqQkelPHli2TN3h/0SKdTjdr0CCx5qdZscVXQLI5Jiysvb///V/mv5KQf0nW7JDm7u7/t3YtVbZt1YrVEJ8nJ1PNjAED9C4ulzdtGtevn4/B8M+MDHlXDYnAeVxB0EiTCO8LyT4sfaT2pE2b1szZmSQ4sk+fh3l5lbm5lnuvbN5MGu0TEiLecKiWGVmy2dLLa/GoUaxcfuCAeAv7Yloa1cwdMqRH27bX0tPPp6YG+fo+16mT2Am7xcFyd9++YD+/EH9/qj/4+utivaPCe1xxETRWuQVKg/e6vfYhaEXQn65ZYzQYyM40Rz6amEg1g7t3Xz5mDNt7Lzu7a5s2JNzibdvkx9YWF2fn1KlTWfmHd94RP0rm33atWs0cOJAp+z979XLS6Uji1TJBU06tXi3U3PeQn6LhEdQo6EdY5RYoD67Pq9qHZgTdKzh4eO/eNDseExbm5uKyJSqKZtPiveaIfv1IoFbve9SR9v7+08PDJZWifz30elHZjK/eftuygdWjHB5BpYLGKrdAaXD9jS/7ELQiaL2LS3JkJBUqc3PH9u1L78vP25vdzaBZMG2umzRJflTdefOVV2gSzW4us9ypmUcz1fZo23bfggWs/mFe3s3du1nZqoutVjokahU0VrkFSoPrmgn2oRlBdwoM9DEYVkdEJI0f3yUoiKbP9NbI1PlLllD5mZCQgqVLP1i8+FBc3P6YmMx589i9DjbzFTuRbJZmZfUMDiZHzxgwYOOUKW+MGBHo4+Pt4fG3DRto7zvz57u7usa+/DKp/9lOnVobjXdrnpI26PXDevR4a/x4y5vgELSU8vJymqTQy6XZCv2P8ioAjQ3XVcfsQzOCPr58eZ+QEDJmC0/PiH79Lm/aREolaU4PD2falXA4IaFaZmTJZnWNoxNGjQr28yNNB/n6zhs69BuLxzDIuR0DAtxcXMI6dDi1ejWrXDF2rIdeT98w2M8SxZ4h6F9RVVVF1wDNU+hiMJlMtwFobGgc0mikMUkjk8andMg2BhIfaSz3srPllY0Smr9bmt2BUaugAQCPRduCbgqBoAHQLBC02gNBA6BZIGi1B4IGQLNA0GoPBA2AZoGg1R4IGgDNAkGrPRA0AJoFq9aoHd5rvEDQADQmWLVG7XBd4wWCBqAxwao1aofrGi8QNACNCVatUTtc13iBoAFoNHy9vKQ3NYGqMBqNXNd4gaABaDQEPMWh8tAnCEEDoE0gaLUHggZAs0DQag99grgHDYA2gaDVHvoE8RQHANoEglZ76BPEc9AAaBMIWu0R8KveAGgVjQn65KpVubGxtzIzxRoqZ8yeLcnuuXPlx9aWsv37C5Yu3TNv3uGEhH/X/NXBuvPdrl0XUlNZueFnf2wgaAA0i5YEHT9ihFBDa6Px+18cXZSS0szZ2dPNraWXV5Cv71OtW7s4OxsNBvnhVnM0MdHf25t1S7i7uqbPnClvZhmDXi/++cEGnr0+gaAB0CxaErSXu3v0kCFnkpPpTe2PiZE3oGyOiqK9u6Kj5bvkOZuS4ubiMiQ0lDz7ICfn6pYt1H9o27Y3duz4/9u7/5Ao7ziA43dz16VPTd1NXYdxu4520AiZOS63/rBaCW3NQFEw+rXtj2nEkJGuzMHNwhHzqBX1T0OWq+P6Z4yB1fbXhhTUHxMk2CgChyAMth0z3CTDffALz47nTnEq+H2+e7/4/HH33I+H48u9/foYpJ4gB290dqba2mTXrI7IeeX9m7dskUb/eumS4w3/09nnOQQaMJZJgY4Gg621tYPd3fKhvj1xIvsJXx096vV6392+3T6i9sWz3a2PxdaVlf115Ur2W8lIfyXW6iXP5OffPnVKDoZKStQRcbenJ/P52WdfkvEQaMBUmT1y+yQOHHg6L6/Yst6qqnqSSj1OJjMf/fnsWcloVSTyd0ZwVUlnu/vc6tXtdXXq9uTVq/ZF5HuJhBx5b8eOilDo4fnzw7295YHAa9Go/Sb2JQ57cp59SYZAA8YyJtC3Tp4ssiyps+xSb3Z2ypHXN27sqq9Xjz7q739p7VoJ7siFC9mvnW18eXm9+/er23/09al82/19oaTknW3bVLLfqKx8yuuViE/nCvTCzj7PIdCAsYwJdGU4/OamTbI/rY/FVvp8nx06JLtp+2pvY3W1BDTndY85Zl1Z2cGaGsdBu78Ffr+dbOXBuXOZT7BnYWef53gINGAqjymB9vt8Pc3NcuNxMtmwebN8rtLCQnU9QXbBcveTvXuzXzX3fLhnj2yi1cVlNb/P7KNVfytCoS8OH1bHn6RS9p8EHYFe8NnnOQQaMJYxgY4Gg8WWFW9s7G5q2lBeLttn+WhS6oFjx+T2K5HI9ePHv25vv9bW9uWRI5+3tKirDWrna7+J4+745csvh8PS6Le3bv10374Pdu8OFhcXFhT8ePq0PNrX2pq/YsX7u3ZJfF+NRp8vKvpz5l9JW35/bUXFx01N8qPi+3h8jrMvyRBowFjGBPq7rq6qSESK+eyqVY3V1T+dOSNJlWgerKlR2XX4pqNjOqvIjrvTM43uqKsLl5ZKpssDgZadO3+5eNF+VHbKL65Zs9Lni61f/0M8rg5+1NBQ4PfLD4x7iYTk+99TZlBnX5LxEGjAVB5TAp1zHvX3Zx80bAg0YCyzA/1/GAINGItAu30INGAsAu32IdCAsQi024dAA8Yi0G4fAg0Yi0C7fQg0YCwC7fYh0ICxCLTbh0ADxgoEAh64mWVZBBowVjqdHhkZGR4eHhwcHBgYSMJt+F+9AWONj4+PjY3J5mtoaEi+5zfgNrJqsnaygrKOsprOBV4cAg0sp4mJCfm9eHR0VL7hsgu7A7eRVZO1kxWUdZTVdC7w4hBoYDlNTk7Ktku+27L/kt+R78NtZNVk7WQFZR1lNZ0LvDgEGlhOU1NT8q2WnZd8vdPp9G9wG1k1WTtZQVlHWU3nAi8OgQYATRFoANAUgQYATRFoANAUgQYATRFoANAUgQYATRFoANAUgQYATRFoANAUgQYATRFoANAUgQYATRFoANAUgQYATRFoANAUgQYATRFoANAUgQYATRFoANAUgQYATRFoANAUgQYATRFoANAUgQYATRFoANBUjkADALRCoAFAUwQaADT1D4KR0x6revAqAAAAAElFTkSuQmCC" /></p>

各クラスがvtblへのポインタを保持するため、このドキュメントで使用している[g++](glossary.md#SS_17_6_1)では、
sizeof(X)は8ではなく16、sizeof(Y)は16ではなく24、sizeof(Z)は24ではなく32となる。

g++の場合、以下のオプションを使用し、クラスのメモリレイアウトをファイルに出力することができる。

```cpp
    //  example/core_lang_spec/Makefile 23

    CCFLAGS_ADD:=-fdump-lang-class
```

X、Y、Zのメモリレイアウトは以下の様に出力される。

```
    Vtable for X
    X::_ZTV1X: 5 entries
    0     (int (*)(...))0
    8     (int (*)(...))(& _ZTI1X)
    16    (int (*)(...))X::GetX
    24    (int (*)(...))X::~X
    32    (int (*)(...))X::~X

    Class X
       size=16 align=8
       base size=16 base align=8
    X (0x0x7f54bbc23a80) 0
        vptr=((& X::_ZTV1X) + 16)

    Vtable for Y
    Y::_ZTV1Y: 6 entries
    0     (int (*)(...))0
    8     (int (*)(...))(& _ZTI1Y)
    16    (int (*)(...))Y::GetX
    24    (int (*)(...))Y::~Y
    32    (int (*)(...))Y::~Y
    40    (int (*)(...))Y::GetY

    Class Y
       size=24 align=8
       base size=24 base align=8
    Y (0x0x7f54bbc3f000) 0
        vptr=((& Y::_ZTV1Y) + 16)
      X (0x0x7f54bbc23d20) 0
          primary-for Y (0x0x7f54bbc3f000)

    Vtable for Z
    Z::_ZTV1Z: 7 entries
    0     (int (*)(...))0
    8     (int (*)(...))(& _ZTI1Z)
    16    (int (*)(...))Z::GetX
    24    (int (*)(...))Z::~Z
    32    (int (*)(...))Z::~Z
    40    (int (*)(...))Z::GetY
    48    (int (*)(...))Z::GetZ

    Class Z
       size=32 align=8
       base size=32 base align=8
    Z (0x0x7f54bbc3f068) 0
        vptr=((& Z::_ZTV1Z) + 16)
      Y (0x0x7f54bbc3f0d0) 0
          primary-for Z (0x0x7f54bbc3f068)
        X (0x0x7f54bbc43060) 0
            primary-for Y (0x0x7f54bbc3f0d0)
```

このようなメモリレイアウトは、

```cpp
    //  example/core_lang_spec/class_layout_ut.cpp 40

    auto z_ptr = new Z;
```

のようなオブジェクト生成に密接に関係する。その手順を下記の疑似コードにより示す。

```cpp
    // ステップ1  メモリアロケーション
    void* ptr = malloc(sizeof(Z));

    // ステップ2  ZオブジェクトのX部分の初期化
    X* x_ptr = (X*)ptr;
    x_ptr->vtbl = &vtbl_for_X       // Xのコンストラクタ呼び出し処理
    x_ptr->x_ = 1;                  // Xのコンストラクタ呼び出し処理

    // ステップ3  ZオブジェクトのY部分の初期化
    Y* y_ptr = (Y*)ptr;
    y_ptr->vtbl = &vtbl_for_Y       // Yのコンストラクタ呼び出し処理
    y_ptr->y_ = 2;                  // Yのコンストラクタ呼び出し処理

    // ステップ4  ZオブジェクトのZ部分の初期化
    Z* z_ptr = (Z*)ptr;
    z_ptr->vtbl = &vtbl_for_Z       // Zのコンストラクタ呼び出し処理
    z_ptr->z_ = 3;                  // Zのコンストラクタ呼び出し処理
```

オブジェクトの生成がこのように行われるため、Xのコンストラクタ内で仮想関数GetX()を呼び出した場合、
その時のvtblへのポインタはXのvtblを指しており(上記ステップ2)、X::GetX()の呼び出しとなる
(Z::GetX()の呼び出しとはならない)。

なお、オブジェクトの解放は生成とは逆の順番で行われる。

### 15.4.9 RTTI <a id="SS_15_4_9"></a>
RTTI(Run-time Type Information)とは、プログラム実行中のオブジェクトの型を導出するための機能であり、
具体的には下記の3つの要素を指す。

* [dynamic_cast](core_lang_spec.md#SS_15_4_9_1)
* [typeid](core_lang_spec.md#SS_15_4_9_2)
* [std::type_info](core_lang_spec.md#SS_15_4_9_3)


#### 15.4.9.1 dynamic_cast <a id="SS_15_4_9_1"></a>
dynamic_castは、実行時の型チェックと安全なダウンキャストを行うためのキャスト演算子であるため、
[ポリモーフィックなクラス](core_lang_spec.md#SS_15_4_8)とは密接な関係を持つ。


下記のような[ポリモーフィックなクラス](core_lang_spec.md#SS_15_4_8)に対しては、

```cpp
    //  example/core_lang_spec/rtti_ut.cpp 8

    class Polymorphic_Base {  // ポリモーフィックな基底クラス
    public:
        virtual ~Polymorphic_Base() = default;
    };

    class Polymorphic_Derived : public Polymorphic_Base {  // ポリモーフィックな派生クラス
    };
```

dynamic_castは下記のように振舞う。

```cpp
    //  example/core_lang_spec/rtti_ut.cpp 25

    auto b = Polymorphic_Base{};
    auto d = Polymorphic_Derived{};

    Polymorphic_Base& b_ref_d = d;
    Polymorphic_Base& b_ref_b = b;

    // ポインタへのdynamic_cast
    auto* d_ptr = dynamic_cast<Polymorphic_Derived*>(&b_ref_d);
    ASSERT_EQ(d_ptr, &d);

    auto* d_ptr2 = dynamic_cast<Polymorphic_Derived*>(&b_ref_b);
    ASSERT_EQ(d_ptr2, nullptr);  // キャストできない場合、nullptrが返る

    // リファレンスへのdynamic_cast
    auto& d_ref = dynamic_cast<Polymorphic_Derived&>(b_ref_d);
    ASSERT_EQ(&d_ref, &d);

    // キャストできない場合、エクセプションのが発生する
    ASSERT_THROW(dynamic_cast<Polymorphic_Derived&>(b_ref_b), std::bad_cast);
```


一方で、下記のような非[ポリモーフィックなクラス](core_lang_spec.md#SS_15_4_8)に対しては、

```cpp
    //  example/core_lang_spec/rtti_ut.cpp 102

    class NonPolymorphic_Base {  // 非ポリモーフィックな基底クラス
    };

    class NonPolymorphic_Derived : public NonPolymorphic_Base {  // 非ポリモーフィックな派生クラス
    };
```

dynamic_castは下記のように振舞う。

```cpp
    //  example/core_lang_spec/rtti_ut.cpp 115

    auto b = NonPolymorphic_Base{};
    auto d = NonPolymorphic_Derived{};

    NonPolymorphic_Base& b_ref_d = d;
    NonPolymorphic_Base& b_ref_b = b;

    #if 0  // 非ポリモーフィックなクラスへのdynamic_castはill-formedになる
    auto* d_ptr = dynamic_cast<NonPolymorphic_Derived*>(&b_ref_d);
    auto* d_ptr2 = dynamic_cast<NonPolymorphic_Derived*>(&b_ref_b);
    
    //virtual関数を持たないため、リファレンスへのdynamic_castはコンパイルできない
    auto& d_ref = dynamic_cast<NonPolymorphic_Derived&>(b_ref_d);
    ASSERT_THROW(dynamic_cast<NonPolymorphic_Derived&>(b_ref_b), std::bad_cast);
    #endif
```

#### 15.4.9.2 typeid <a id="SS_15_4_9_2"></a>
typeidは[RTTI](core_lang_spec.md#SS_15_4_9)オブジェクトの型情報
([std::type_info](core_lang_spec.md#SS_15_4_9_3))を実行時に取得するための演算子である。
dynamic_castとは違い、
typeidのオペランドは[ポリモーフィックなクラス](core_lang_spec.md#SS_15_4_8)のインスタンスでなくても良い。
以下の例では[基本型](core_lang_spec.md#SS_15_1_1)に対するtypeidが返す[std::type_info](core_lang_spec.md#SS_15_4_9_3)の振る舞いを表す。

```cpp
    //  example/core_lang_spec/rtti_ut.cpp 52

    int   i{};
    long  j{};
    auto& i_ref = i;

    auto const& type_info_i     = typeid(i);
    auto const& type_info_i_ref = typeid(i_ref);

    ASSERT_NE(typeid(i), typeid(j));
    ASSERT_EQ(type_info_i, type_info_i_ref);
    ASSERT_STREQ(type_info_i.name(), "i");  // 実装定義の型名(clang++/g++ではintはi)
```

下記のような[ポリモーフィックなクラス](core_lang_spec.md#SS_15_4_8)のインスタンスに関して、

```cpp
    //  example/core_lang_spec/rtti_ut.cpp 8

class Polymorphic_Base {  // ポリモーフィックな基底クラス
public:
    virtual ~Polymorphic_Base() = default;
};

class Polymorphic_Derived : public Polymorphic_Base {  // ポリモーフィックな派生クラス
};
```

typeidが返す[std::type_info](core_lang_spec.md#SS_15_4_9_3)オブジェクトは下記のように振舞う。

```cpp
    //  example/core_lang_spec/rtti_ut.cpp 65

    auto b = Polymorphic_Base{};
    auto d = Polymorphic_Derived{};

    Polymorphic_Base& b_ref_d = d;
    Polymorphic_Base& b_ref_b = b;

    // ポリモーフィックなクラスインスタンスに対するtypeidが返す
    // std::type_infoオブジェクトが示す型は、オペランドの実際の型である。
    // * b_ref_dの表層の型:Polymorphic_Base
    // * b_ref_dの実際の型:Polymorphic_Derived
    // 下記のアサーションはこのことを表す。
    ASSERT_EQ(typeid(b_ref_d), typeid(d));  // b_ref_dとdの実際の型が同じであることを示す
    ASSERT_EQ(typeid(b_ref_b), typeid(b));  // b_ref_bとbの表層の型が同じであることを示す
```

一方で、下記のような非[ポリモーフィックなクラス](core_lang_spec.md#SS_15_4_8)に対しては、

```cpp
    //  example/core_lang_spec/rtti_ut.cpp 102

    class NonPolymorphic_Base {  // 非ポリモーフィックな基底クラス
    };

    class NonPolymorphic_Derived : public NonPolymorphic_Base {  // 非ポリモーフィックな派生クラス
    };
```

typeidが返す[std::type_info](core_lang_spec.md#SS_15_4_9_3)オブジェクトは下記のように振舞う。

```cpp
    //  example/core_lang_spec/rtti_ut.cpp 139

    auto b = NonPolymorphic_Base{};
    auto d = NonPolymorphic_Derived{};

    NonPolymorphic_Base& b_ref_d = d;
    NonPolymorphic_Base& b_ref_b = b;

    // 非ポリモーフィックなクラスインスタンスに対するtypeidが返す
    // std::type_infoオブジェクトが示す型は、オペランドの表層の型である。
    // * b_ref_dの表層の型:Polymorphic_Base
    // * b_ref_dの実際の型:Polymorphic_Derived
    // 下記のアサーションはこのことを表す。
    ASSERT_EQ(typeid(b_ref_d), typeid(b));  // b_ref_dとdの表層の型が同じであることを示す
    ASSERT_EQ(typeid(b_ref_b), typeid(b));  // b_ref_bとbの表層の型が同じであることを示す
```

従って、このような場合のtypeidは静的な型(表層の型)に対しての情報を返すため、
コンパイル時にのみ評価され、ランタイム時に評価されない。

[ポリモーフィックなクラス](core_lang_spec.md#SS_15_4_8)のオブジェクトをオペランドとするtypeidの実行は、
そのオペランドの実際のオブジェクトの型を取得することはすでに示した。
このような場合、オペランド式は実行時に評価される。以下のコードはそのことを表している。

```cpp
    //  example/core_lang_spec/rtti_ut.cpp 87

    Polymorphic_Base    base;
    Polymorphic_Derived derived;
    Polymorphic_Base*   base_ptr = &derived;

    ASSERT_EQ(typeid(Polymorphic_Derived), typeid(*base_ptr));
    ASSERT_EQ(typeid(Polymorphic_Base), typeid(*(base_ptr = &base)));  // 注意

    // ポリモーフィックなクラスは対しては、typeid内の式が実行される
    ASSERT_EQ(base_ptr, &base);  // base_ptr = &baseが実行される
```


一方、非[ポリモーフィックなクラス](core_lang_spec.md#SS_15_4_8)のオブジェクトをオペランドとするtypeidのオペランド式は、
コンパイル時に処理されるため、その式は実行されない。以下のコードはそのことを表している。

```cpp
    //  example/core_lang_spec/rtti_ut.cpp 161

    NonPolymorphic_Base    base;
    NonPolymorphic_Derived derived;
    NonPolymorphic_Base*   base_ptr = &derived;

    ASSERT_NE(typeid(NonPolymorphic_Derived), typeid(*base_ptr));
    ASSERT_EQ(typeid(NonPolymorphic_Base), typeid(*(base_ptr = &base)));  // 注意

    // 非ポリモーフィックなクラスに対しては、typeid内の式は実行されない
    ASSERT_EQ(base_ptr, &derived);  // base_ptr = &baseは実行されない
```

#### 15.4.9.3 std::type_info <a id="SS_15_4_9_3"></a>
type_infoクラスは、[typeid](----)演算子によって返される、型の情報が格納された型である。

std::type_infoはコンパイラの実装で定義された型名を含んでいる。
以下のコードで示したように`std::type_info::name()`によりその型名を取り出すことができる。

```cpp
    //  example/core_lang_spec/rtti_ut.cpp 179

    auto s = std::string{"str"};
    auto v = std::string_view{"str"};
    auto b = std::byte{0b1001};

    ASSERT_STREQ(typeid(s).name(), "Ss");       // 実装定義の型名
    ASSERT_STREQ(typeid(b).name(), "St4byte");  // 実装定義の型名
    ASSERT_STREQ(typeid(v).name(), "St17basic_string_viewIcSt11char_traitsIcEE");
```

`std::type_info::name()`が返すCスタイルの文字列リテラルを、
「人間が認知できる元の型名に戻す関数」を通常のコンパイラは独自に提供する。
このドキュメントのコードのコンパイルに使用している[g++](glossary.md#SS_17_6_1)/[clang++](glossary.md#SS_17_6_2)では、
そのような関数は、`abi::__cxa_demangle`である。

`std::type_info::name()`と`abi::__cxa_demangle`を利用して、
オブジェクトの[被修飾型](core_lang_spec.md#SS_15_14_6)名をstd::stringオブジェクトとして取り出す関数とその使用例を以下に示す。

```cpp
    //  example/core_lang_spec/rtti_ut.cpp 191

    #include <cxxabi.h>  // g++/clang++実装依存ヘッダ abi::__cxa_demangleの宣言

    #include <memory>
    #include <string>

    template <typename T>
    std::string type2str(T&& obj)
    {
        int status;

        // objに基づく型情報を取得
        auto demangled = std::unique_ptr<char, decltype(&std::free)>{abi::__cxa_demangle(typeid(obj).name(), 0, 0, &status),
                                                                     &std::free};

        return demangled ? demangled.get() : "unknown";
    }
```
```cpp
    //  example/core_lang_spec/rtti_ut.cpp 213

    int   i{};
    auto  s     = std::string{"str"};
    auto& s_ref = s;
    auto  v     = std::string_view{"str"};

    ASSERT_EQ(type2str(i), "int");
    ASSERT_EQ(type2str(s), "std::string");
    ASSERT_EQ(type2str(s_ref), "std::string");
    ASSERT_EQ(type2str(v), "std::basic_string_view<char, std::char_traits<char> >");

    auto b = Polymorphic_Base{};
    auto d = Polymorphic_Derived{};

    Polymorphic_Base& b_ref_d = d;
    Polymorphic_Base& b_ref_b = b;

    ASSERT_EQ(type2str(b_ref_d), "Polymorphic_Derived");  // b_ref_dの実際の型はPolymorphic_Derived
    ASSERT_EQ(type2str(b_ref_b), "Polymorphic_Base");     // b_ref_bの実際の型はPolymorphic_Base
```

### 15.4.10 Run-time Type Information <a id="SS_15_4_10"></a>
「[RTTI](core_lang_spec.md#SS_15_4_9)」を参照せよ。


### 15.4.11 インターフェースクラス <a id="SS_15_4_11"></a>
インターフェースクラスとは、純粋仮想関数のみを持つ抽象クラスのことを指す。
インターフェースクラスは、クラスの実装を提供することなく、
クラスのインターフェースを定義するために使用される。
インターフェースクラスは、クラスの仕様を定義するために使用されるため、
多くの場合、抽象基底クラスとして使用される。

```cpp
    //  example/core_lang_spec/interface_class.cpp 8

    class InterfaceClass {  // インターフェースクラス
    public:
        virtual void DoSomething(int32_t) = 0;
        virtual bool IsXxx() const        = 0;
        virtual ~InterfaceClass()         = 0;
    };

    class NotInterfaceClass {  // メンバ変数があるためインターフェースクラスではない
    public:
        NotInterfaceClass();
        virtual void DoSomething(int32_t) = 0;
        virtual bool IsXxx() const        = 0;
        virtual ~NotInterfaceClass()      = 0;

    private:
        int32_t num_;
    };
```

### 15.4.12 constインスタンス <a id="SS_15_4_12"></a>
constインスタンスは、ランタイムまたはコンパイル時に初期化され、
その後、状態が不変であるインスタンスである。
必ずしも以下に示すようにconstインスタンスがコンパイル時に値が定まっているわけではない。
[constexprインスタンス](core_lang_spec.md#SS_15_5_6)はconstインスタンスである。
C++03までのコンパイラに、
最適化の一環で`static const`インスタンスを[constexprインスタンス](core_lang_spec.md#SS_15_5_6)と扱うものもあった。


```cpp
    //  example/core_lang_spec/const_ut.cpp 12

    using namespace std;
    auto const str = string{"str"};  // strはプログラムがこの行を通過するときに初期化

    char const* c_str = str.c_str();

    static_assert(!is_const_v<decltype(c_str)>);
    c_str = nullptr;                                                  // c_strは変数としてconstではない
    static_assert(is_const_v<remove_reference_t<decltype(*c_str)>>);  // *cは_strはconst
    static_assert(is_same_v<char const&, decltype(*c_str)>);          // *c_strはconstリファレンス

    char const* const cc_str = c_str;

    static_assert(is_const_v<decltype(cc_str)>);
    // cc_str = nullptr;  // cc_strは変数としてconstであるためコンパイルエラー
    static_assert(is_const_v<remove_reference_t<decltype(*cc_str)>>);  // *cc_strはconst
    static_assert(is_same_v<char const&, decltype(*cc_str)>);          // *cc_strはconstリファレンス

    constexpr int c_int = 1;
    static_assert(is_const_v<decltype(c_int)>);  // c_intはcons
```

## 15.5 定数式とコンパイル時評価 <a id="SS_15_5"></a>

### 15.5.1 constexpr <a id="SS_15_5_1"></a>
constexprはC++11で導入されたキーワードで、
関数や変数をコンパイル時に評価可能にする。
これにより、定数計算がコンパイル時に行われ、
実行時のパフォーマンスが向上し、コンパイル時にエラーを検出できることがある。

### 15.5.2 constexpr変数 <a id="SS_15_5_2"></a>
C++11以前で定数を定義する方法は、

* マクロ定数
* [enum](core_lang_spec.md#SS_15_3_1)
* static const(定数となるか否かは、コンパイラの実装依存に依存する)

の方法があったが、それぞれの方法には下記のような問題がある。

* マクロにはスコープが無く、`#undef`できてしまう。
* enumには整数の定義に限られる。
* static constに関しては、コンパイラの実装依存に依存する。

こういった問題を解決できるのがconstexpr変数である。constexpr変数とは下記のような定数を指す。

```cpp
    //  example/core_lang_spec/constexpr_ut.cpp 11

    template <int N>
    struct Templ {
        static constexpr auto value = N;  // valueは定数
    };
```
```cpp
    //  example/core_lang_spec/constexpr_ut.cpp 20

    constexpr int a = 5;  // aは定数であるため下記のような使い方ができる
    static_assert(a == 5);

    constexpr int b = 5;  // bは定数でないため、下記のような使い方ができない
    // static_assert(b == 5);  // コンパイルエラー

    constexpr double PI{3.14159265358979323846};  // PIはconstexpr

    auto templ = Templ<a>{};  // aはconstexprなのでaの初期化が可能

    static_assert(templ.value == 5);
```

上記コード例で`constexpr T xxx = V` のように宣言または定義されたxxxは、
値を変更できない定数であるが、C++言語仕様上は変数(コンパイル時に値が変わり得るという意味で)である。  

constexpr変数がif文のオカレンスになる場合、[constexpr if文](core_lang_spec.md#SS_15_11_12)することで、
[ill-formed](core_lang_spec.md#SS_15_14_1)を使用した場合分けが可能になる。


### 15.5.3 constexpr関数 <a id="SS_15_5_3"></a>
関数に`constexpr`をつけて宣言することで定数を定義することができる。
constexpr関数の呼び出し式の値がコンパイル時に確定する場合、
その値はconstexpr変数となるため、関数呼び出しが発生しないため、実行効率が向上する。
一方で、constexpr関数の呼び出し式の値が、コンパイル時に確定しない場合、
通常の関数呼び出しと同じになる。

```cpp
    //  example/core_lang_spec/constexpr_ut.cpp 39

    constexpr int f(int a) noexcept { return a * 3; }  // aがconstexprならばf(a)もconstexpr
    int g(int a) noexcept { return a * 3; }            // aがconstexprであってもg(a)は非constexpr
```
```cpp
    //  example/core_lang_spec/constexpr_ut.cpp 49

    auto x = int{0};

    constexpr auto a = f(3);     // f(3)はconstexprなのでaの初期化が可能
    // constexpr auto b = f(x);  // xは非constexprなのでbの初期化はコンパイルエラー
    auto const c = f(3);         // cはconstexpr定数と定義とすべき
    // constexpr auto d = g(3);  // g(3)は非constexprなのでdの初期化はコンパイルエラー
    auto const e = g(x);         // eはここで初期化して、この後不変
```

C++11の規約では、constexpr関数の制約は厳しく、
for/if文や条件分岐のような処理を含むことができなかったため、
下記のコード例で示した通り、条件演算子とリカーシブコールをうことが多かった。

```cpp
    //  example/core_lang_spec/constexpr_ut.cpp 64

    constexpr uint64_t bit_mask(uint32_t max) { return max == 0 ? 0 : (1ULL << (max - 1)) | bit_mask(max - 1); }
    constexpr uint64_t bit_mask_0 = bit_mask(4);  // C++11ではコンパイルエラー
    static_assert(0b1111 == bit_mask_0);
```
このため、可読性、保守性があったため、C++14で制約が緩和され、
さらにC++17では for/if文などの一般的な制御構文も使えるようになった。

```cpp
    //  example/core_lang_spec/constexpr_ut.cpp 70

    constexpr uint64_t bit_mask_for(uint32_t max)
    {
        uint64_t ret = 0;

        for (auto i = 0u; i < max; ++i) {
            ret |= 1ULL << i;
        }

        return ret;
    }
    constexpr uint64_t bit_mask_1 = bit_mask_for(4);  // C++17からサポート
    static_assert(0b1111 == bit_mask_1);
```

### 15.5.4 コア定数式 <a id="SS_15_5_4"></a>
コア定数式(core constant expression)とは以下の条件を満たす式である。

1. 以下のいずれかに該当する式であること  
   - リテラル
   - constexpr変数への参照
   - 定数式で初期化された参照
   - constexprサブオブジェクトへの参照
   - constexpr関数呼び出し
   - sizeof演算子の適用結果
   - typeid演算子の適用結果(式の値が[ポリモーフィックなクラス](core_lang_spec.md#SS_15_4_8)である場合を除く)

2. 以下のすべてを満たすこと:  
   - 浮動小数点の比較演算を含まない
   - インクリメント/デクリメント演算を含まない
   - 代入演算を含まない
   - 動的メモリ割り当てを含まない
   - 仮想関数の呼び出しを含まない
   - 未定義動作を引き起こさない
   - エクセプションを投げない
   - アドレス取得演算子の使用が定数式の評価に限定される

3. その式の評価において:  
   - すべてのサブ式も定数式である
   - 使用されるすべての変数は定数式で初期化されている
   - 呼び出されるすべての関数はconstexpr関数である

このドキュメントでは慣用的に[constexpr変数](core_lang_spec.md#SS_15_5_2)と呼んでいる概念が、コア定数式である。

### 15.5.5 リテラル型 <a id="SS_15_5_5"></a>
constexpr導入後のC++11の標準では、下記の条件を満たすクラスは、

* constexprコンストラクタを持つ
* すべてのメンバ変数がリテラル型である
* 仮想関数や仮想基底クラスを持たない

constexpr変数もしくはconstexprインスタンスをコンストラクタに渡すことにより、
[constexprインスタンス](core_lang_spec.md#SS_15_5_6)を生成できる。

このようなクラスは慣習的にリテラル型(literal type)と呼ばれる。

以下にリテラル型を例示する。

```cpp
    //  example/core_lang_spec/constexpr_ut.cpp 87

    class Integer {
    public:
        constexpr Integer(int32_t integer) noexcept : integer_{integer} {}
        constexpr operator int() const noexcept { return integer_; }  // constexprメンバ関数はconst
        constexpr int32_t Allways2() const noexcept { return 2; }     // constexprメンバ関数はconst
        static constexpr int32_t Allways3() noexcept { return 3; }    // static関数のconstexpr化

    private:
        int32_t integer_;
    };
```
```cpp
    //  example/core_lang_spec/constexpr_ut.cpp 105

    constexpr auto i5 = 5;                // i5はconstexprインスタンス
    constexpr auto int_5 = Integer{i5};   // int_5はconstexprインスタンス
    static_assert(int_5 == 5);            // intへの暗黙の型変換

    auto i3  = 3;                         // i3はconstexpr定数ではない
    auto int_3 = Integer{i3};             // int_3はconstexprインスタンスではない
    // static_assert(int_3 == 5);         // int_3がconstexprではないため、コンパイルエラー
    static_assert(int_3.Allways2() == 2); // int_3はconstexprインスタンスではないが、
                                          // int_3.Allways2()はconstexprt定数
    static_assert(int_3.Allways3() == 3); // int_3はconstexprインスタンスではないが、
                                          // int_3.Allways3()はconstexprt定数
```

### 15.5.6 constexprインスタンス <a id="SS_15_5_6"></a>
[constexpr変数](core_lang_spec.md#SS_15_5_2)を引数にして、[リテラル型](core_lang_spec.md#SS_15_5_5)のconstexprコンストラクタを呼び出せば、
constexprインスタンスを生成できる。このリテラル型を使用して下記のように[ユーザー定義リテラル](core_lang_spec.md#SS_15_2_6)
を定義することで、constexprインスタンスをより簡易に使用することができるようになる。

```cpp
    //  example/core_lang_spec/constexpr_ut.cpp 122

    constexpr Integer operator"" _i(unsigned long long int value)  // ユーザ定義リテラルの定義
    {
        return Integer(static_cast<int32_t>(value));
    }
```
```cpp
    //  example/core_lang_spec/constexpr_ut.cpp 132

    constexpr auto i = 123_i;
    static_assert(i == 123);
    static_assert(std::is_same_v<decltype(i), Integer const>);
```

### 15.5.7 consteval <a id="SS_15_5_7"></a>
constevalはC++20から導入されたキーワードであり、
呼び出しが必ずコンパイル時に評価されなければならない関数を定義するために使用される。
この関数は、コンパイル時に評価できない引数や式が与えられるとコンパイルエラーとなる。
constexpr関数が「コンパイル時に評価されることもできる」のに対し、
consteval関数は「必ずコンパイル時に評価されなければならない」という点で異なる。

この特性により、ランタイム評価を完全に排除した定数生成専用関数を記述でき、
パフォーマンスの最適化や定数検証（static_assertなど）に利用できる。
consteval関数の呼び出しは、その結果が定数式でなければコンパイルエラーとなる。

```cpp
    //  example/core_lang_spec/constexpr_ut.cpp 154

    #if __cplusplus >= 202002L  // c++20
    consteval uint64_t bit_mask(uint32_t max)  // コンパイル時、評価ができなければエラー

    #else // C++17
    constexpr uint64_t bit_mask(uint32_t max)  // コンパイル時、評価されるとは限らない
    #endif
    {
        if (max == 0) {
            return 0;
        }
        else {
            return (1ULL << (max - 1)) | bit_mask(max - 1);
        }
    }
```
```cpp
    //  example/core_lang_spec/constexpr_ut.cpp 176

    static_assert(0b1111'1111 == bit_mask(8));

    // auto i = 8UL;         // bit_maskがconstevalであるため、コンパイルエラー
    constexpr auto i = 8UL;  // iがconstexprであるためbit_maskがコンパイル時評価されるため、
    auto bm = bit_mask(i);   // bit_mask(i)の呼び出しは効率的になる
                             // bmをconsexprにするとさらに効率的になる

    ASSERT_EQ(0b1111'1111, bm);
```

### 15.5.8 constinit <a id="SS_15_5_8"></a>
constinitはC++20から導入されたキーワードであり、
静的記憶域期間（static、namespaceスコープ）またはthread_local変数が、
コンパイル時に初期化されることを保証するために使用される。
これにより、「[Static Initialization Order Fiasco(静的初期化順序問題)](programming_convention.md#SS_2_13_5)」を回避できる。

このキーワードを付与すると、初期化が動的である場合にはコンパイルエラーとなる。
ただし、constexprと異なり、変数自体がconstになるわけではないため、再代入は可能である。
また、constinitはローカル(自動変数)には意味を持たない。

```cpp
    //  example/core_lang_spec/constexpr_ut.cpp 192

    #if __cplusplus >= 202002L  // c++20

    // constinit は静的・スレッドローカル変数の初期化が動的でないことを保証する。
    // この変数は const にはならず、後から変更可能である。
    constinit float pi = 3.14f;

    // C++17以前ではconstinitが存在しないため、constexprを使用する。
    // ただしconstexprでは変数がconstになり、再代入はできない点が異なる。
    constinit uint32_t mask = bit_mask(16);

    #else  // C++17

    // C++17ではconstinitが存在しないため、constexprを代用する。
    // ただしconstexprでは変数がconstとなり、再代入はできない。
    constexpr float    pi   = 3.14f;
    constexpr uint32_t mask = bit_mask(16);
    #endif
```

### 15.5.9 constexprラムダ <a id="SS_15_5_9"></a>
constexprラムダはC++17から導入された機能であり、以下の条件を満たした[ラムダ式](core_lang_spec.md#SS_15_10_3)である。

* 引数やラムダ式内の処理がコンパイル時に評価可能である必要がある。
  すべての処理はconstexpr関数のようにコンパイル時に確定する必要があり、
  動的な処理やランタイムでしか決定できないものは含めることができない。

* ラムダ内で使用される関数や式もconstexprでなければならない。
  たとえば、関数の呼び出しや算術演算は、コンパイル時に評価可能なものであることが求められる。

* ラムダキャプチャはconstexprに適合している必要がある。
  キャプチャする変数もコンパイル時に確定できるものに限られる。
  動的な変数をキャプチャすると、コンパイルエラーとなる。

* エクセプション処理 (try/catch/throw) が禁止されている。
  constexprラムダでは、エクセプション処理を含むことはできない。

* 動的メモリの割り当て(new/delete) が禁止されている。
  これらの操作はコンパイル時には行えないため、constexprラムダでは使用できない。

```cpp
    //  example/core_lang_spec/constexpr_ut.cpp 217

    constexpr auto factorial = [](int n) {  // constexpr ラムダの定義
        int result = 1;
        for (int i = 2; i <= n; ++i) {
            result *= i;
        }
        return result;
    };

    constexpr int fact_5 = factorial(5);  // コンパイル時に計算される
    static_assert(fact_5 == 120);
```
```cpp
    //  example/core_lang_spec/constexpr_ut.cpp 234

    constexpr auto factorial = [](auto self, int n) -> int {  // リカーシブconstexprラムダ
        return (n <= 1) ? 1 : n * self(self, n - 1);
    };

    constexpr int fact_5 = factorial(factorial, 5);  // コンパイル時の評価
    static_assert(fact_5 == 120);
```

## 15.6 オブジェクト生成と初期化 <a id="SS_15_6"></a>
### 15.6.1 特殊メンバ関数 <a id="SS_15_6_1"></a>
特殊メンバ関数とは下記の関数を指す。

* デフォルトコンストラクタ
* copyコンストラクタ
* copy代入演算子
* moveコンストラクタ
* move代入演算子
* デストラクタ

以下のメンバ関数は特殊関数ではないが、C++20から特殊関数と同様に`=default`とすることで自動生成される。

* [==演算子](core_lang_spec.md#SS_15_6_3)  
  クラス内のすべてのメンバが==をサポートしている場合、`= default`とすることで自動生成される。
* [<=>演算子](core_lang_spec.md#SS_15_6_4_1)  
  すべてのメンバが[<=>演算子](core_lang_spec.md#SS_15_6_4_1)での比較可能である場合、`= default`とすることで自動生成される。 

ユーザがこれらを一切定義しない場合、または一部のみを定義する場合、
コンパイラは、下記のテーブル等で示すルールに従い、特殊関数メンバの宣言、定義の状態を定める。

左1列目がユーザによる各関数の宣言を表し、2列目以降はユーザ宣言の影響による各関数の宣言の状態を表す。  
下記表において、

* 「`= default`」とは、「コンパイラによってその関数が`= default`と宣言された」状態であることを表す。
* 「~~= default~~」とは、`= default`と同じであるが、バグが発生しやすいので推奨されない。
* 「宣言無し」とは、「コンパイラによってその関数が`= default`と宣言された状態ではない」ことを表す。
    * 「moveコンストラクタが`= default`と宣言された状態ではない」且つ
      「copyコンストラクタが宣言されている」場合、
      rvalueを使用したオブジェクトの初期化には、
      moveコンストラクタの代わりにcopyコンストラクタが使われる。
    * 「move代入演算子が`= default`と宣言された状態ではない」且つ
      「copy代入演算子が宣言されている」場合、
      rvalueを使用したオブジェクトの代入には、
      move代入演算子の代わりにcopy代入演算子が使われる。
* 「= delete」とは「コンパイラによってその関数が= deleteと宣言された」状態であることを表す。

|  user-defined  |default ctor|   dtor  |  copy ctor  | copy assign |move ctor|move assign|   `==`   |   `<=>`  |
|:--------------:|:----------:|:-------:|:-----------:|:-----------:|:-------:|:---------:|:--------:|:--------:|
|   undeclared   |  = default |= default|  = default  |  = default  |= default| = default |undeclared|undeclared|
|non-default ctor| undeclared |= default|  = default  |  = default  |= default| = default |undeclared|undeclared|
|  default ctor  |      -     |= default|  = default  |  = default  |= default| = default |undeclared|undeclared|
|      dtor      |  = default |    -    |~~= default~~|~~= default~~|= default| = default |undeclared|undeclared|
|    copy ctor   |  = default |= default|      -      |~~= default~~|= default| = default |undeclared|undeclared|
|   copy assign  |  = default |= default|~~= default~~|      -      |= default| = default |undeclared|undeclared|
|    move ctor   |  = default |= default|   = delete  |   = delete  |    -    | = default |undeclared|undeclared|
|   move assign  |  = default |= default|   = delete  |   = delete  |= default|     -     |undeclared|undeclared|
|      `==`      |      -     |    -    |      -      |      -      |    -    |     -     |     -    |undeclared|
|      `<=>`     |      -     |    -    |      -      |      -      |    -    |     -     |undeclared|     -    |


**テーブル注**  

* C++14以前と、C++17以降での仕様の差は以下のようになる。
    * C++14以前では、コピーコンストラクタやコピー代入演算子をユーザ定義すると、
      ムーブコンストラクタ／ムーブ代入演算子は自動生成されず` = delete`となる。
    * C++17以降では、コピー系をユーザ定義していても、ムーブ系は自動生成される(` = default`と同等になる)ことがある。
      コンパイラは「コピー系の存在」だけではムーブ系を削除しない。
      ただし、ムーブ不可能なメンバや基底がある場合は、結果的に` = delete`になる。
    * C++17以降では、` = default`された特殊メンバ関数は明示的に`noexcept`推定され、ムーブセマンティクスの活用がしやすくなる。
    * C++20以降では、比較演算子(`==, <=>`)も`= default`によって自動生成可能だが、特殊メンバ関数とは分類が異なるが、
      上記テーブルでは同じように扱う。
* ctor: コンストラクタを指す。
* dtor: デストラクタを指す。
* assign: 代入演算子（assignment）を指す。
* user-defined: この列の関数がユーザによって定義されていることを指す。
  従って、non-default ctorは、デフォルトコンストラクタでないコンストラクタが定義されている行を指す。
* undeclared: 特定の特殊メンバ関数がユーザによって宣言されていないことを指し、
  コンパイラによる自動生成もされていないことを指す。
* 「~~= default~~」とは、`= default`と同様に自動生成されるが、
  場合によっては不適切な挙動を引き起こす可能性があるため、推奨されない。


上記表より、下記のようなことがわかる。

* ユーザが上記6メンバ関数を一切宣言しない場合、それらはコンパイラにより暗黙に宣言、定義される。
* ユーザがcopyコンストラクタを宣言した場合、デフォルトコンストラクタは暗黙に宣言、定義されない。
* moveコンストラクタ、move代入演算子は、
  以下のいずれもが明示的に宣言されていない場合にのみ暗黙に宣言、定義される。
    * copyコンストラクタ
    * copy代入演算子(operator =)
    * moveコンストラクタ
    * move代入演算子
    * デストラクタ

* ユーザがmoveコンストラクタまたはmove代入演算子を宣言した場合、
  copyコンストラクタ、copy代入演算子は`= delete`される。


これらの特殊メンバ関数に対しての設計のガイドラインには、以下のようなものがある。

* [0の原則(Rule of Zero)](class_design.md#SS_8_4_1)
* [5の原則(Rule of Five)](class_design.md#SS_8_4_2)

この2つの原則(ガイドライン)の使い分けに関しては、

* リソース管理を外部([RAII(scoped guard)](design_pattern.md#SS_9_1_3)クラス)に任せられる場合: 0の法則を採用し、特殊メンバ関数を明示的に定義しない。
* リソースをクラス内で直接管理する場合: 5の法則を採用し、すべての特殊メンバ関数を適切に定義する。

とすることで安全で保守性性の高いコードを設計できる。

#### 15.6.1.1 初期化子リストコンストラクタ <a id="SS_15_6_1_1"></a>
初期化子リストコンストラクタ([リスト初期化](core_lang_spec.md#SS_15_6_5)用のコンストラクタ)とは、
{}による[リスト初期化](core_lang_spec.md#SS_15_6_5)をサポートするためのコンストラクタである。
下記コードでは、 E::E(std::initializer_list\<uint32_t>)が初期化子リストコンストラクタである。

```cpp
    //  example/core_lang_spec/constructor_ut.cpp 6

    class E {
    public:
        E() : str_{"default constructor"} {}

        // 初期化子リストコンストラクタ
        explicit E(std::initializer_list<uint32_t>) : str_{"initializer list constructor"} {}

        explicit E(uint32_t, uint32_t) : str_{"uint32_t uint32_t constructor"} {}

        std::string const& GetString() const { return str_; }

    private:
        std::string const str_;
    };

    TEST(Constructor, initializer_list_constructor)
    {
        E const e0;
        ASSERT_EQ("default constructor", e0.GetString());

        E const e1{};
        ASSERT_EQ("default constructor", e1.GetString());

        E const e2{3, 4};  // E::E(uint32_t, uint32_t)の呼び出しと区別が困難
        ASSERT_EQ("initializer list constructor", e2.GetString());

        E const e3(3, 4);  // E::E(std::initializer_list<uint32_t>)の呼び出しと区別が困難
        ASSERT_EQ("uint32_t uint32_t constructor", e3.GetString());
    }
```

デフォルトコンストラクタと初期化子リストコンストラクタが、
それぞれに定義されているクラスの初期化時に空の初期化子リストが渡された場合、
デフォルトコンストラクタが呼び出される。

初期化子リストコンストラクタと、
「その初期化子リストの要素型と同じ型の仮引数のみを受け取るコンストラクタ
(上記コードのE::E(uint32_t, uint32_t))」
の両方を持つクラスの初期化時にどちらでも呼び出せる初期化子リストが渡された場合({}を使った呼び出し)、
初期化子コンストラクタが呼び出される。

#### 15.6.1.2 継承コンストラクタ <a id="SS_15_6_1_2"></a>
継承コンストラクタとは、基底クラスで定義したコンストラクタ群を、
派生クラスのインターフェースとしても使用できるようにするための機能である。
下記コードのように、継承コンストラクタは派生クラス内でusingを用いて宣言される。

```cpp
    //  example/core_lang_spec/constructor_ut.cpp 40

    class Base {
    public:
        explicit Base(int32_t b) noexcept : b_{b} {}
        virtual ~Base() = default;
        // ...
    };

    class Derived : public Base {
    public:
        using Base::Base;  // 継承コンストラクタ
    #if 0
        Derived(int32_t b) : Base{b} {}  // オールドスタイル
    #endif
    };

    void f() noexcept
    {
        Derived d{1};  // Derived::Derived(int32_t)が使える
        // ...
    }
```

#### 15.6.1.3 委譲コンストラクタ <a id="SS_15_6_1_3"></a>
委譲コンストラクタとは、コンストラクタから同じクラスの他のコンストラクタに処理を委譲する機能である。
以下のコード中では、委譲コンストラクタを使い、
A::A(uint32_t)の処理をA::A(std::string const&)へ委譲している。

```cpp
    //  example/core_lang_spec/constructor_ut.cpp 72

    class A {
    public:
        explicit A(std::string str) : str_{std::move(str)}
        {
            // ...
        }

        explicit A(uint32_t num) : A{std::to_string(num)}  // 委譲コンストラクタ
        {
        }

    private:
        std::string str_;
    };
```

### 15.6.2 explicit コンストラクタと型変換制御 <a id="SS_15_6_2"></a>

#### 15.6.2.1 explicit <a id="SS_15_6_2_1"></a>
explicitは、コンストラクタに対して付与することで、
コンストラクタによる暗黙の型変換を禁止するためのキーワードである。
暗黙の型変換とは、ある型の値を別の型の値に自動的に変換する言語機能を指す。
explicitキーワードを付けることで、意図しない型変換を防ぎ、コードの堅牢性を高めることがでできる。

この節で説明するexplicitの機能は下記のような項目に渡って説明を行う。

- [暗黙の型変換](core_lang_spec.md#SS_15_6_2_2)
- [暗黙の型変換抑止](core_lang_spec.md#SS_15_6_2_3)
- [explicit(COND)](core_lang_spec.md#SS_15_6_2_4)
- [explicit type operator()](core_lang_spec.md#SS_15_6_2_5)

#### 15.6.2.2 暗黙の型変換 <a id="SS_15_6_2_2"></a>
この節で扱う暗黙の型変換とは、
以下に示したような「非explicitなコンストラクタを持つクラス」による暗黙の型変換を指し、
[汎整数型昇格](core_lang_spec.md#SS_15_1_7)や[算術変換](core_lang_spec.md#SS_15_1_6)等を指さない。

```cpp
    //  example/core_lang_spec/implicit_conversion_ut.cpp 8

    class Person {
    public:
        Person(char const* name, uint32_t age = 0) : name_{name}, age_{age} {}
        Person(Person const&)            = default;
        Person& operator=(Person const&) = default;

        std::string const& GetName() const noexcept { return name_; }
        uint32_t           GetAge() const noexcept { return age_; }

    private:
        std::string name_;  // コピーをするため非const
        uint32_t    age_;
    };

    #if __cplusplus <= 201703L  // c++17
    bool operator==(Person const& lhs, Person const& rhs) noexcept
    {
        return std::tuple(lhs.GetName(), lhs.GetAge()) == std::tuple(rhs.GetName(), rhs.GetAge());
    }

    #else  // c++20
    auto operator<=>(Person const& lhs, Person const& rhs) noexcept
    {
        return std::tuple(lhs.GetName(), lhs.GetAge()) <=> std::tuple(rhs.GetName(), rhs.GetAge());
    }

    // <=>から自動的に==が生成されないため、明示的に定義する必要がある
    bool operator==(Person const& lhs, Person const& rhs) noexcept { return (lhs <=> rhs) == 0; }
    #endif
```

上記のクラスPersonを使用して、下記のようなコードをコンパイルできるようにする機能である。

```cpp
    //  example/core_lang_spec/implicit_conversion_ut.cpp 40

    void f(Person const& person) noexcept
    {
        // ...
    }

    void using_implicit_coversion()
    {
        f("Ohtani");  // "Ohtani"はPerson型ではないが、コンパイル可能
    }
```

この記法は下記コードの短縮形であり、コードの見た目をシンプルに保つ効果がある。

```cpp
    //  example/core_lang_spec/implicit_conversion_ut.cpp 54

    void not_using_implicit_coversion()
    {
        f(Person{"Ohtani"});  // 本来は、fの引数はPerson型
    }
```

この記法は下記のようにstd::string等のSTLでも多用され、その効果は十分に発揮されているものの、

```cpp
    //  example/core_lang_spec/implicit_conversion_ut.cpp 66

    auto otani = std::string{"Ohtani"};

    // ...

    if (otani == "Ohtani") {  // 暗黙の型変換によりコンパイルできる
        // ...
    }
```

以下のようなコードがコンパイルできてしまうため、わかりづらいバグの元にもなる。

```cpp
    //  example/core_lang_spec/implicit_conversion_ut.cpp 80

    auto otani = Person{"Ohtani", 26};

    // ...

    if (otani == "Otani") {  // このコードがコンパイルされる。
        // ...
    }

    if (otani == Person{"Otani"}) {  // 暗黙の型変換を使わない記法
        // ...
    }
```

下記のようにコンストラクタにexplicitを付けて宣言することにより、この問題を防ぐことができる。

```cpp
    //  example/core_lang_spec/implicit_conversion_ut.cpp 112

    class Person {
    public:
        explicit Person(char const* name, uint32_t age = 0) : name_{name}, age_{age} {}
        Person(Person const&)            = default;
        Person& operator=(Person const&) = default;

        // ...
    };

    void prohibit_implicit_coversion()
    {
    #if 0  // explicit付きのコンストラクタを持つPersonと違い、コンパイルできない。
        f("Ohtani");
    #else
        f(Person{"Ohtani"});
    #endif

        auto otani = Person{"Ohtani", 26};

        // ...

    #if 0
        if (otani == "Otani") {  // このコードもコンパイルできない。
            // ...
        }
    #else
        if (otani == Person{"Otani", 26}) {  // この記述を強制できる。
            // ...
        }
    #endif
    }
```

std::stringは暗黙の型変換を許して良く、(多くの場合)Personには暗黙の型変換をしない方が良い理由は、

* std::stringの役割は文字列の管理と演算のみであるため、
  std::stringを文字列リテラルと等価なもののように扱っても違和感がない
* Personは、明らかに文字列リテラルと等価なものではない

といった[セマンティクス](glossary.md#SS_17_7_1)的観点によるものである。

クラスPersonと同様に、
ほとんどのユーザ定義クラスには非explicitなコンストラクタによる暗黙の型変換は必要ない。

#### 15.6.2.3 暗黙の型変換抑止 <a id="SS_15_6_2_3"></a>
explicit宣言されていないコンストラクタを持つクラスは、
下記のコードのように[暗黙の型変換](core_lang_spec.md#SS_15_6_2_2)が起こる。

```cpp
    //  example/core_lang_spec/explicit_ut.cpp 10

    struct A {
        A(int a) : x{a} {}
        int x;
    };

    A f(A a) { return a; };
```
```cpp
    //  example/core_lang_spec/explicit_ut.cpp 21

    A a = 1;  // A::Aがexplicitでないため、iはA{1}に変換される
    ASSERT_EQ(a.x, 1);

    auto b = f(2);  // A::Aがexplicitでないため、2はA{2}に変換される
    ASSERT_EQ(b.x, 2);
```

暗黙の型変換はわかりづらいバグを生み出してしまうことがあるため、
下記のように適切にexplicitを使うことで、このような変換を抑止することができる。

```cpp
    //  example/core_lang_spec/explicit_ut.cpp 34

    struct A {
        explicit A(int a) : x{a} {}  // 暗黙の型変換の抑止
        int x;
    };

    A f(A a) { return a; };
```
```cpp
    //  example/core_lang_spec/explicit_ut.cpp 45

    // A a = 1;    // A::Aがexplicitであるため、コンパイルエラー
    // auto b = f(2);  // A::Aがexplicitであるため、コンパイルエラー
```

C++03までは、[一様初期化](core_lang_spec.md#SS_15_6_6)がサポートされていなかったため、
explicitは単一引数のコンストラクタに使用されることが一般的であった。

C++11からサポートされた[一様初期化](core_lang_spec.md#SS_15_6_6)を下記のように使用することで、
暗黙の型変換を使用できる。

```cpp
    //  example/core_lang_spec/explicit_ut.cpp 56

    struct A {
        A(int a, int b) : x{a}, y{b} {}
        int x;
        int y;
    };

    A    f(A a) { return a; };
    bool operator==(A lhs, A rhs) { return std::tuple(lhs.x, lhs.x) == std::tuple(rhs.x, rhs.x); }
```
```cpp
    //  example/core_lang_spec/explicit_ut.cpp 70

    A a = {1, 2};  // A::Aがexplicitでないため、iはA{1, 2}に変換される
    ASSERT_EQ(a, (A{1, 2}));

    auto b = f({2, 1});  // A::Aがexplicitでないため、2はA{2,1}に変換される
    ASSERT_EQ(b, (A{2, 1}));
```

以下に示す通り、コンストラクタの引数の数によらず、
C++11からは暗黙の型変換を抑止したい型のコンストラクタにはexplicit宣言することが一般的となっている。

```cpp
    //  example/core_lang_spec/explicit_ut.cpp 82

    struct A {
        explicit A(int a, int b) : x{a}, y{b} {}
        int x;
        int y;
    };

    A    f(A a) { return a; };
    bool operator==(A lhs, A rhs) { return std::tuple(lhs.x, lhs.x) == std::tuple(rhs.x, rhs.x); }
```
```cpp
    //  example/core_lang_spec/explicit_ut.cpp 96

    // A a = {1, 2};  // A::Aがexplicitであるため、コンパイルエラー
    // auto b = f({2, 1});  // A::Aがexplicitであるため、コンパイルエラー
```

#### 15.6.2.4 explicit(COND) <a id="SS_15_6_2_4"></a>
C++20から導入されたexplicit(COND)は、
コンストラクタや変換演算子に対して、
特定の条件下で暗黙の型変換を許可または禁止する機能である。
CONDには、型特性や定数式などの任意のconstexprな条件式を指定できる。
以下にこのシンタックスの単純な使用例を示す。

```cpp
    //  example/core_lang_spec/explicit_ut.cpp 162

    template <typename T>  // Tが整数型の場合、暗黙の型変換を許可
    struct S {
    #if __cplusplus >= 202002L  // c++20
        explicit(!std::is_integral_v<T>) S(T x) : value{x} {}

    #else  // c++17
        // T が整数型でない場合に有効なコンストラクタ
        template <typename U = T, std::enable_if_t<!std::is_integral_v<U>>* = nullptr>
        explicit S(U x) : value{x} { }

        // T が整数型の場合に有効な非explicitコンストラクタ
        // T が整数型の場合に有効な非explicitコンストラクタ
        template <typename U = T, std::enable_if_t<std::is_integral_v<U>>* = nullptr>
        S(U x) : value{x} { }
    #endif

        T value;
    };

    template <typename T>  // 推論ガイド
    S(T)->S<T>;
```
```cpp
    //  example/core_lang_spec/explicit_ut.cpp 190

    S s = 1;      // Tがintであるため、explicit宣言されていないため、暗黙の型変換は許可
    // S t = 1.0; // Tが整数型でないため暗黙の型変換は禁止であるため、コンパイルエラー
    S t{1.0};     // Tが整数型でないが、明示的な初期化は問題ない

    ASSERT_EQ(s.value, 1);
```

テンプレートのパラメータの型による暗黙の型変換の可否をコントロールする例を以下に示す。

```cpp
    //  example/core_lang_spec/explicit_ut.cpp 203

    template <typename T>
    struct Optional {
    #if __cplusplus >= 202002L  // c++20
        explicit(std::is_same_v<T, std::nullptr_t>) Optional(const T& value)
            : has_value_(!std::is_same_v<T, std::nullptr_t>), value_(value) { }

    #else  // c++17
        // Tがnullptr_tではない場合に有効なコンストラクタ
        template <typename U = T, std::enable_if_t<!std::is_same_v<U, std::nullptr_t>>* = nullptr>
        Optional(const U& value) : has_value_(true), value_(value) { }

        // Tがnullptr_tの場合に有効なexplicitコンストラクタ
        template <typename U = T, std::enable_if_t<std::is_same_v<U, std::nullptr_t>>* = nullptr>
        explicit Optional(const U& value) : has_value_(false), value_(value) { }
    #endif

        explicit operator bool() const noexcept { return has_value_; }  // bool型への変換
                 operator T() const noexcept { return value_; }         // T型への変換

    private:
        bool has_value_;
        T    value_;
    };
    template <typename T>  // 推論ガイド
    Optional(T)->Optional<T>;
```
```cpp
    //  example/core_lang_spec/explicit_ut.cpp 235

    Optional a = 2;   // T == intであるため、暗黙の型変換を許可
    ASSERT_TRUE(a);   // has_value_がtrueであるため
    ASSERT_EQ(a, 2);  // T型への暗黙的変換をチェック

    // Optional n = nullptr; // T == std::nullptr_tのため暗黙の型変換抑止により、コンパイルエラー
    Optional n{nullptr};  // 通常の初期化
    ASSERT_FALSE(n);
```

こういった工夫により、コードの過度な柔軟性を適度に保つことができ、
可読性の向上につながる。

#### 15.6.2.5 explicit type operator() <a id="SS_15_6_2_5"></a>
型変換演算子のオーバーロードの戻り値をさらに別の型に変換すると、
きわめてわかりづらいバグを生み出してしまうことがあるため、
この機能を使用すると型変換演算子のオーバーロードの型変換の抑止することができる。

```cpp
    //  example/core_lang_spec/explicit_ut.cpp 110

    struct A {
        explicit A(int a) : x{a} {}  // 暗黙の型変換の抑止
        operator bool() const noexcept { return x; }
        int x;
    };
```
```cpp
    //  example/core_lang_spec/explicit_ut.cpp 123

    auto a = A{2};

    ASSERT_TRUE(a);
    ASSERT_EQ(1, a);  // aをboolに変換するとtrue、trueをintに変換すると1

    int b = a + 1;  // aをboolに変換するとtrue、trueをintに変換すると1であるため、bは2
    ASSERT_EQ(b, 2);

```

以下に示すようにexplicitを使うことで、このような暗黙の型変換を抑止できる。

```cpp
    //  example/core_lang_spec/explicit_ut.cpp 137

    struct A {
        explicit A(int a) : x{a} {}  // 暗黙の型変換の抑止
        explicit operator bool() const noexcept { return x; }// 暗黙の型変換の抑止
        int x;
    };
```
```cpp
    //  example/core_lang_spec/explicit_ut.cpp 150

    auto a = A{2};

    // ASSERT_EQ(1, a);  // operator boolがexplicitであるため、コンパイルエラー
    // int b = a + 1;  // operator boolがexplicitであるため、コンパイルエラー
```

### 15.6.3 ==演算子 <a id="SS_15_6_3"></a>
クラスの==演算子の実装方法には、
[メンバ==演算子](core_lang_spec.md#SS_15_6_3_1)、[非メンバ==演算子](core_lang_spec.md#SS_15_6_3_2)の2つの方法がある。

#### 15.6.3.1 メンバ==演算子 <a id="SS_15_6_3_1"></a>
メンバ==演算子には、[非メンバ==演算子](core_lang_spec.md#SS_15_6_3_2)に比べ、下記のようなメリットがある。

* メンバ変数へのアクセスが容易であるため、より実装が単純になりやすい。
* メンバ変数へのアクセスが容易であるため、パフォーマンスが向上する。
* インライン化し易い。

```cpp
    //  example/core_lang_spec/comparison_operator_old_ut.cpp 12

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

すべてのメンバ変数に==演算子が定義されている場合、
C++20以降より、`=default`により==演算子を自動生成させることができるようになった。

```cpp
    //  example/core_lang_spec20/comparison_operator_ut.cpp 11

    class Integer {
    public:
        Integer(int x) noexcept : x_{x} {}

        bool operator==(Integer const& other) const noexcept = default;  // 自動生成

    private:
        int x_;
    };
```

#### 15.6.3.2 非メンバ==演算子 <a id="SS_15_6_3_2"></a>
非メンバ==演算子には、[メンバ==演算子](core_lang_spec.md#SS_15_6_3_1)に比べ、下記のようなメリットがある。

* クラスをよりコンパクトに記述できるが、その副作用として、
  アクセッサやfriend宣言が必要になることがある。

```cpp
    //  example/core_lang_spec/comparison_operator_old_ut.cpp 53

    class Integer {
    public:
        Integer(int x) noexcept : x_{x} {}

        // operator==とoperator<だけを定義
        int get() const noexcept { return x_; }

        // メンバ関数の比較演算子に見えるが、非メンバ関数
        friend bool operator==(Integer const& lhs, Integer const& rhs) noexcept { return lhs.x_ == rhs.x_; }

        friend bool operator<(Integer const& lhs, Integer const& rhs) noexcept { return lhs.x_ < rhs.x_; }

    private:
        int x_;
    };
```

* [暗黙の型変換](core_lang_spec.md#SS_15_6_2_2)を利用した以下に示すようなシンプルな記述ができる場合がある。

```cpp
    //  example/core_lang_spec/comparison_operator_old_ut.cpp 75

    auto a = Integer{5};

    ASSERT_TRUE(5 == a);  // 5がInteger{5}に型型変換される
```

すべてのメンバ変数に==演算子が定義されている場合、
C++20以降より、`=default`により==演算子を自動生成させることができるようになった。

```cpp
    //  example/core_lang_spec20/comparison_operator_ut.cpp 35

    class Integer {
    public:
        Integer(int x) noexcept : x_{x} {}

        friend bool operator==(Integer const& lhs, Integer const& rhs) noexcept;

    private:
        int x_;
    };

    bool operator==(Integer const& lhs, Integer const& rhs) noexcept = default;  // 自動生成
```

### 15.6.4 比較演算子 <a id="SS_15_6_4"></a>
比較演算子とは、[==演算子](--)の他に、!=、 <=、>、>= <、>を指す。
C++20から導入された[<=>演算子](core_lang_spec.md#SS_15_6_4_1)の定義により、すべてが定義される。

#### 15.6.4.1 <=>演算子 <a id="SS_15_6_4_1"></a>
「[std::tuppleを使用した比較演算子の実装方法](stdlib_and_concepts.md#SS_16_11_2)」
で示した定型のコードはコンパイラが自動生成するのがC++規格のセオリーである。
このためC++20から導入されたのが<=>演算子`<=>`である。

```cpp
    //  example/core_lang_spec20/comparison_operator_ut.cpp 61

    struct Point {
        int x;
        int y;

        auto operator<=>(Point const& other) const noexcept = default;  // 三方比較演算子 (C++20)
        // 通常autoとするが、実際の戻り型はstd::strong_ordering
    };
```
```cpp
    //  example/core_lang_spec20/comparison_operator_ut.cpp 74

    auto p1 = Point{1, 2};
    auto p2 = Point{1, 2};
    auto p3 = Point{2, 3};

    ASSERT_EQ(p1, p2);  // p1 == p2
    ASSERT_NE(p1, p3);  // p1 != p3
    ASSERT_TRUE(p1 < p3);
    ASSERT_FALSE(p1 > p3);

    auto cmp_1_2 = p1 <=> p2;
    auto cmp_1_3 = p1 <=> p3;
    auto cmp_3_1 = p3 <=> p1;
    static_assert(std::is_same_v<std::strong_ordering, decltype(cmp_1_2)>);

    ASSERT_EQ(std::strong_ordering::equal, cmp_1_2);    // 等しい
    ASSERT_EQ(std::strong_ordering::less, cmp_1_3);     // <=>の左オペランドが小さい
    ASSERT_EQ(std::strong_ordering::greater, cmp_3_1);  // <=>の左オペランドが大きい

    // std::strong_orderingの値
    // ASSERT_EQ(static_cast<int32_t>(cmp_1_2), 0); キャストできないのでコンパイルエラー
    ASSERT_TRUE(cmp_1_2 == 0);
    ASSERT_TRUE(cmp_1_3 < 0);  // cmp_1_3は実質的には-1
    ASSERT_TRUE(cmp_3_1 > 0);  // cmp_3_1は実質的には1

```

定型の比較演算子では不十分である場合、<=>演算子を実装する必要が出てくる。
そのような場合に備えて、上記の自動生成コードの内容を敢えて実装して、以下に示す。

```cpp
    //  example/core_lang_spec20/comparison_operator_ut.cpp 105

    struct Point {
        int x;
        int y;

        std::strong_ordering operator<=>(Point const& other) const noexcept
        {
            return std::tie(x, y) <=> std::tie(other.x, other.y);
        }

        bool operator==(Point const& other) const noexcept { return std::tie(x, y) == std::tie(other.x, other.y); }
    };
```

#### 15.6.4.2 三方比較演算子 <a id="SS_15_6_4_2"></a>
三方比較演算子とは[<=>演算子](core_lang_spec.md#SS_15_6_4_1)を指す。

#### 15.6.4.3 spaceship operator <a id="SS_15_6_4_3"></a>
spaceship operatorとは[<=>演算子](core_lang_spec.md#SS_15_6_4_1)を指す。
この名前は`<=>`が宇宙船に見えることに由来としている。


### 15.6.5 リスト初期化 <a id="SS_15_6_5"></a>
リスト初期化とは、C++11で導入された`{}`を使ったオブジェクトの初期化構文を指す。
以下にコード例を示す。

```cpp
    //  example/core_lang_spec/uniform_initialization_ut.cpp 12

    struct X {
        X(int) {}
    };

    X x0(0);   // 通常従来のコンストラクタ呼び出し
    X x1 = 0;  // 暗黙の型変換を使用した従来のコンストラクタ呼び出し

    X x2{0};     // リスト初期化
    X x3 = {0};  // 暗黙の型変換を使用したリスト初期化

    struct Y {
        Y(int, double, std::string) {}
    };

    auto lamda = [](int, double, std::string) -> Y {
        return {1, 3.14, "hello"};  // 暗黙の型変換を使用したリスト初期化でのYの生成
    };
```

変数による一様初期化が縮小型変換を起こす場合や、
リテラルによる一様初期化がその値を変更する場合、コンパイルエラーとなるため、
この機能を積極的に使用することで、縮小型変換による初期化のバグを未然に防ぐことができる。

```cpp
    //  example/core_lang_spec/uniform_initialization_ut.cpp 34

    int i{0};  // リスト初期化

    bool b0 = 7;  // 縮小型変換のため、b0の値はtrue(通常は1)となる
    ASSERT_EQ(b0, 1);

    // bool b1{7};  // 縮小型変換のため、コンパイルエラー
    // bool b2{i};  // 縮小型変換のため、コンパイルエラー

    uint8_t u8_0 = 256;  // 縮小型変換のためu8_0は0となる
    ASSERT_EQ(u8_0, 0);

    // uint8_t u8_1{256};  // 縮小型変換のため、コンパイルエラー
    // uint8_t u8_2{i};    // 縮小型変換のため、コンパイルエラー

    uint8_t array0[3]{1, 2, 255};  // リスト初期化
    // uint8_t array1[3] = {1, 2, 256};  // 縮小型変換のため、コンパイルエラー
    // uint8_t array2[3]{1, 2, 256};     // 縮小型変換のため、コンパイルエラー
    // uint8_t array2[3]{1, 2, i};       // 縮小型変換のため、コンパイルエラー

    int i0 = 1.0;  // 縮小型変換のため、i0の値は1
    ASSERT_EQ(i0, 1);

    // int i1{1.0};  // 縮小型変換のため、コンパイルエラー

    double d{1};  // 縮小型変換は起こらないのでコンパイル可能
    // int i2{d};  // 縮小型変換のため、コンパイルエラー
```

### 15.6.6 一様初期化 <a id="SS_15_6_6"></a>
一様初期化(Uniform Initialization)は 、
[リスト初期化](core_lang_spec.md#SS_15_6_5)による初期化方法がC++における初期化を統一的に扱えるように設計された概念を指さす。

### 15.6.7 非静的なメンバ変数の初期化 <a id="SS_15_6_7"></a>
非静的なメンバ変数の初期化には下記の3つの方法がある。

* [NSDMI](core_lang_spec.md#SS_15_6_7_1)
* [初期化子リストでの初期化](core_lang_spec.md#SS_15_6_7_2)
* [コンストラクタ内での非静的なメンバ変数の初期値の代入](core_lang_spec.md#SS_15_6_7_3)

同一変数に対して、
「[NSDMI](core_lang_spec.md#SS_15_6_7_1)」と「[初期化子リストでの初期化](core_lang_spec.md#SS_15_6_7_2)」
が行われた場合、その変数に対するNSDMIは行われない。


#### 15.6.7.1 NSDMI <a id="SS_15_6_7_1"></a>
NSDMIとは、non-static data member initializerの略語であり、
下記のような非静的なメンバ変数の初期化子を指す。

```cpp
    //  example/core_lang_spec/nsdmi.cpp 11

    class A {
    public:
        A() : a_{1}  // NSDMIではなく、非静的なメンバ初期化子による初期化
        {
        }

    private:
        int32_t     a_;
        int32_t     b_ = 0;        // NSDMI
        std::string str_{"init"};  // NSDMI
    };
```

#### 15.6.7.2 初期化子リストでの初期化 <a id="SS_15_6_7_2"></a>
「非静的メンバ変数をコンストラクタの本体よりも前に初期化する」言語機能である。
メンバ変数は宣言された順序で初期化されるため、
初期化子リストでの順序は、実際の初期化の順序とは関係がない。

この機能を使うことで、メンバ変数の初期化処理が簡素に記述できる。
constメンバ変数は、初期化子リストでの初期化か[NSDMI](core_lang_spec.md#SS_15_6_7_1)でしか初期化できない。

```cpp
    //  example/core_lang_spec/nsdmi.cpp 27

    class A {
    public:
        A(int a, int b) : v_{a, b, 3}, a_{a}  // 非静的なメンバ初期化子による初期化
        //                 ^^^^^^^^^^^^^ メンバ変数の初期化は
        //                                  - 宣言順に行われる。
        //                                  - 初期化リストの順番と、初期化の順番には関係がない。
        {
        }

    private:
        int              a_;
        std::vector<int> v_;
    };
```

#### 15.6.7.3 コンストラクタ内での非静的なメンバ変数の初期値の代入 <a id="SS_15_6_7_3"></a>
この方法は単なる代入でありメンバ変数の初期化ではない。

[NSDMI](core_lang_spec.md#SS_15_6_7_1)、
[初期化子リストでの初期化](core_lang_spec.md#SS_15_6_7_2)で初期化できない変数を未初期化でない状態にするための唯一の方法である。

```cpp
    //  example/core_lang_spec/nsdmi.cpp 45

    class A {
    public:
        A(int a, int b)
        {
            a_ = b;                     // 非静的なメンバのコンストラクタでの代入
            v_ = std::vector{a, b, 3};  // 非静的なメンバのコンストラクタでの代入
        }

    private:
        int              a_;
        std::vector<int> v_;
    };
```

### 15.6.8 オブジェクトのライフタイム <a id="SS_15_6_8"></a>
オブジェクトは、以下のような種類のライフタイムを持つ。

* 静的に生成されたオブジェクトのライフタイム
* thread_localに生成されたオブジェクトのライフタイム
* newで生成されたオブジェクトのライフタイム
* スタック上に生成されたオブジェクトのライフタイム
* prvalue(「[rvalue](core_lang_spec.md#SS_15_7_1_2)」参照)のライフタイム

なお、リファレンスの初期化をrvalueで行った場合、
そのrvalueはリファレンスがスコープを抜けるまで存続し続ける。

rvalueをバインドするリファレンスが存在しない状態で、
そのrvalueがメンバ変数へのリファレンスを返す関数を呼び出し、
そのリファレンスをバインドするリファレンス変数を初期化した場合、
リファレンスが指すオブジェクトはすでにライフタイムを終了している。
このような状態のリファレンスを[danglingリファレンス](programming_convention.md#SS_2_13_2)と呼ぶ。
同様に、このような状態のポインタを[danglingポインタ](programming_convention.md#SS_2_13_3)と呼ぶ。

### 15.6.9 プレースメントnew <a id="SS_15_6_9"></a>
プレースメントnewは、既に確保済みの生ストレージ上で、
オブジェクトを生成するための `new(raw_storage) T(args...)`のような構文である。
通常のnew演算子が「メモリ確保＋初期化」を同時に行うのに対し、プレースメントnewは「初期化のみ」を担当する。
これにより、メモリ確保の責務を呼び出し側に委ねることができ、
アロケーションコストの削減やメモリプールとの統合が可能となる。
また、リアルタイム処理や組込みソフトウェアなど、ヒープからの動的割り当てを避けたい場面でも有用である。

```cpp
    //  example/core_lang_spec/placement_new_ut.cpp 10

    class X {
    public:
        explicit X(int v) : str_{std::to_string(v)} {}
        std::string const& get_str() const noexcept { return str_; }

        ~X() {}

    private:
        std::string str_;
    };
```

上記クラスをプレースメントnewを使用して生成するコード例を以下に示す。

```cpp
    //  example/core_lang_spec/placement_new_ut.cpp 26

    alignas(X) uint8_t memory_[sizeof(X)];
    // alignas(X)はXのアライメント要件(通常4や8バイト境界)に合わせる
    // これがないと、memory_が不適切な境界(例:奇数アドレス)に配置され、
    // 一部のCPUアーキテクチャでクラッシュやパフォーマンス低下を引き起こす

    X* x = new (memory_) X{42};  // X型オブジェクトをmemory_上に生成

    ASSERT_EQ("42", x->get_str());  // 正しく生成されたかどうかの確認

    // ...
    // ... ここでエクセプションが発生して、
    // ... 以下のコードが実行できないとデストラクタが呼ばれないためメモリリークする可能性がある

    x->~X();  // プレースメントしたオブジェクトの解放にはdeleteを使ってはならないため、
              // このように直接デストラクタを呼び出す必要がある
```

このコードからわかる通り、プレースメントnewで生成したオブジェクトは手動でデストラクタを呼び出す必要があるため、
例外が発生した場合にリソースリークのリスクがある。
下記のようにstd::unique_ptrにカスタムデリータを指定することで、この問題を解決できる。

```cpp
    //  example/core_lang_spec/placement_new_ut.cpp 48

    alignas(X) uint8_t memory_[sizeof(X)];

    auto deleter = [](X* p) {  // カスタムデリータの定義
        if (p) {
            p->~X();  // デストラクタのみ呼び出し
        }
    };

    std::unique_ptr<X, decltype(deleter)> x{new (memory_) X{42}, deleter};

    ASSERT_EQ("42", x->get_str());
    // xがスコープアウトするタイミングでカスタムデリータdeleterが呼ばれるため、~X()の呼び出し漏れが回避できる
```

### 15.6.10 new (std::nothrow) <a id="SS_15_6_10"></a>
`new (std::nothrow)`は、メモリ確保失敗時に例外を投げずnullptrを返すnewの形式である。
通常のnewはメモリ確保に失敗するとstd::bad_alloc例外を投げるが、
`new (std::nothrow)`はstd::nothrow_t型の引数を取ることで、失敗時にnullptrを返す動作に変更される。
この形式は例外を使わない環境(組み込みシステムなど)や、明示的なnullチェックによるエラー処理が望ましい場合に使用される。
解放方法は通常のnewと同じで、単一オブジェクトの場合はdelete、配列の場合はdelete[]を使用する。

## 15.7 値カテゴリとリファレンス <a id="SS_15_7"></a>
ここでは、expression(式)の値カテゴリや、それに付随した機能についての解説を行う。

### 15.7.1 expression <a id="SS_15_7_1"></a>

[expression](https://ja.cppreference.com/w/cpp/language/expressions)(式)とは、
「演算子とそのオペランドの並び」である(オペランドのみの記述も式である)。
演算子とは以下のようなものである。

* 四則演算、代入(a = b、a += b ...)、インクリメント、比較、論理式
* 明示的キャストや型変換
* メンバアクセス(a.b、a->b、a[x]、 \*a、&a ...)
* 関数呼び出し演算子(f(...))、sizeof、decltype等


expressionは、

* [lvalue](core_lang_spec.md#SS_15_7_1_1)
* [rvalue](core_lang_spec.md#SS_15_7_1_2)
* [xvalue](core_lang_spec.md#SS_15_7_1_3)
* [glvalue](core_lang_spec.md#SS_15_7_1_5)
* [prvalue](core_lang_spec.md#SS_15_7_1_4)

に分類される。
<!-- pu:essential/plant_uml/rvalue.pu--><p><img src="data:image/png;base64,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" /></p>


expressionは、[lvalue](core_lang_spec.md#SS_15_7_1_1)か[rvalue](core_lang_spec.md#SS_15_7_1_2)である。


#### 15.7.1.1 lvalue <a id="SS_15_7_1_1"></a>
lvalueとは、

* 名前を持つオブジェクト(識別子で参照可能)や関数を指す式
* 代入式の左辺になり得る式であるため、左辺値と呼ばれることがある。
* constなlvalueは代入式の左辺にはなり得ないが、lvalueである。
* [rvalue](core_lang_spec.md#SS_15_7_1_2)でない[expression](core_lang_spec.md#SS_15_7_1)がlvalueである。

`T const&`は代入式の左辺になりは得ないがlvalueである。[rvalueリファレンス](core_lang_spec.md#SS_15_8_2)もlvalueである。

#### 15.7.1.2 rvalue <a id="SS_15_7_1_2"></a>
rvalueとは、

* テンポラリな値を表す式(代入式の右辺値として使われることが多い)
* [xvalue](core_lang_spec.md#SS_15_7_1_3)か[prvalue](core_lang_spec.md#SS_15_7_1_4)である。
* [lvalue](core_lang_spec.md#SS_15_7_1_1)でない[expression](core_lang_spec.md#SS_15_7_1)がrvalueである。

[rvalueリファレンス](core_lang_spec.md#SS_15_8_2)(`T&&`型の変数)はlvalueである。
一方、その初期化に使われる式(例えばstd::move(x))は[xvalue](core_lang_spec.md#SS_15_7_1_3)である。


#### 15.7.1.3 xvalue <a id="SS_15_7_1_3"></a>
xvalueとは以下のようなものである。

* 戻り値の型がT&&(Tは任意の型)である関数の呼び出し式(std::move(x))
* オブジェクトへのT&&へのキャスト式(static_cast<char&&>(x))
* aを配列のxvalueとした場合のa[N]や、cをクラス型のrvalueとした場合のc.m(mはaの非staticメンバ)等

#### 15.7.1.4 prvalue <a id="SS_15_7_1_4"></a>
prvalueとは、オブジェクトやビットフィールドを初期化する、
もしくはオペランドの値を計算する式であり、以下のようなものである。

* 文字列リテラルを除くリテラル
* 戻り値の型が非リファレンスである関数呼び出し式、
  または前置++と前置--を除くオーバーロードされた演算子式(`path.string()`、`str1 + str2`、`it++` ...)
* 組み込み型インスタンスaの`a++`、`a--`(`++a`や`--a`はlvalue)
* 組み込み型インスタンスa、bに対する
  `a + b`、 `a % b`、 `a & b`、 `a && b`、 `a || b`、 `!a`、 `a < b`、 `a == b`等
* prvalue(もしくはrvalue)は、
    * アドレス演算子(&)のオペランドになれない。
    * 非constな[lvalueリファレンス](core_lang_spec.md#SS_15_8_1)ではバインドできないが、
      constな[lvalueリファレンス](core_lang_spec.md#SS_15_8_1)や[rvalueリファレンス](core_lang_spec.md#SS_15_8_2)でバインドできる。
  

つまり、prvalueとはいわゆるテンポラリオブジェクトのことである(下記の`std::string{}`で作られるようなオブジェクト)。
多くの場合、prvalueはテンポラリオブジェクトを生成するが、
C++17以降は[RVO(Return Value Optimization)](core_lang_spec.md#SS_15_15_1)により、
テンポラリオブジェクトを生成せず、直接、初期化に使われる場合もある。  
また、正確にはprvalueと呼ぶべき場面でも単にrvalueと呼ばれることがある。
このドキュメントでも、そうなっていることもある。

```cpp
    //  example/core_lang_spec/rvalue_lvalue_ut.cpp 10
    // str0を初期化するためにstd::string{}により生成されるオブジェクトはprvalue、 str0はlvalue
    //   ↓lvalue
    auto str0 = std::string{};  // この式の左辺はテンポラリオブジェクト(つまりprvalue)

    /*
    auto* str0_ptr = &std::string{};  // prvalueのアドレスの取得はできない
    ↑は、メッセージは error: taking address of rvalue でコンパイルエラー */

    /*
    std::string& str1_ref = std::string{};  // prvalueを非constなlvalueリファレンスではバインドできない
    ↑は、コンパイルエラーで、エラーメッセージは error: taking address of rvalue */

    std::string const& str2_ref = std::string{};  // prvalueはconstなlvalueリファレンスでバインドできる
    // ↓のようにすればアドレスを取得できるが、このようなことはすべきではない。
    std::string const* str2_ptr = &str2_ref;  // str_ptrはprvalueのアドレスを指しているが、、、

    auto&& str3_ref = std::string{};  // prvalueはprvalueリファレンスでバインドできる
    // ↓のようにすればアドレスを取得できるが、このようなことはすべきではない。
    std::string* str3_ptr = &str3_ref;  // str_ptrはprvalueのアドレスを指しているが、、、
```

#### 15.7.1.5 glvalue <a id="SS_15_7_1_5"></a>
glvalueは、

* [lvalue](core_lang_spec.md#SS_15_7_1_1)か[xvalue](core_lang_spec.md#SS_15_7_1_3)である。
* "generalized lvalue"の略称

オブジェクトや関数を参照する式を総称してglvalueと呼ぶ。
これにより、式が「場所を指す」か「一時的な値を表す」かを大きく分類できる。


### 15.7.2 decltypeとexpression <a id="SS_15_7_2"></a>
エッセンシャルタイプがTであるlvalue、xvalue、prvalueに対して
(例えば、std::string const&のエッセンシャルタイプはstd::stringである)、
decltypeの算出結果は下表のようになる。

|decltype           |算出された型|
|:------------------|:-----------|
|decltype(lvalue)   |T           |
|decltype((lvalue)) |T&          |
|decltype(xvalue)   |T&&         |
|decltype((xvalue)) |T&&         |
|decltype(prvalue)  |T           |
|decltype((prvalue))|T           |

この表の結果を使用した下記の関数型マクロ群により式を分類できる。
定義から明らかな通り、これらは
[テンプレートメタプログラミング](https://ja.wikipedia.org/wiki/%E3%83%86%E3%83%B3%E3%83%97%E3%83%AC%E3%83%BC%E3%83%88%E3%83%A1%E3%82%BF%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%9F%E3%83%B3%E3%82%B0)
に有効に活用できる。

```cpp
    //  example/core_lang_spec/decltype_expression_ut.cpp 7

    #define IS_LVALUE(EXPR_) std::is_lvalue_reference_v<decltype((EXPR_))>
    #define IS_XVALUE(EXPR_) std::is_rvalue_reference_v<decltype((EXPR_))>
    #define IS_PRVALUE(EXPR_) !std::is_reference_v<decltype((EXPR_))>
    #define IS_RVALUE(EXPR_) (IS_PRVALUE(EXPR_) || IS_XVALUE(EXPR_))

    auto str = std::string{};

    static_assert(IS_LVALUE(str), "EXPR_ must be lvalue");
    static_assert(!IS_RVALUE(str), "EXPR_ must NOT be rvalue");

    static_assert(IS_XVALUE(std::move(str)), "EXPR_ must be xvalue");
    static_assert(!IS_PRVALUE(std::move(str)), "EXPR_ must NOT be prvalue");

    static_assert(IS_PRVALUE(std::string{}), "EXPR_ must be prvalue");
    static_assert(IS_RVALUE(std::string{}), "EXPR_ must be rvalue");
    static_assert(!IS_LVALUE(std::string{}), "EXPR_ must NOT be lvalue");
```

## 15.8 リファレンス <a id="SS_15_8"></a>

リファレンス(参照)とは、以下のいずれか、もしくはすべてを指すが、
単にリファレンスと呼ぶ場合、lvalueリファレンスを指すことが多い。

* [lvalueリファレンス](core_lang_spec.md#SS_15_8_1)
* [rvalueリファレンス](core_lang_spec.md#SS_15_8_2)
* [forwardingリファレンス](core_lang_spec.md#SS_15_8_3)


これらの概念と関わり強い、[リファレンスcollapsing](core_lang_spec.md#SS_15_8_6)についても併せて解説を行う。

### 15.8.1 lvalueリファレンス <a id="SS_15_8_1"></a>
lvalueリファレンスとは、

* C++98(もしくは03)から導入されたシンタックスであり、任意の型Tに対して`T&`という形式で宣言される。
* 既存のオブジェクトに対する別名(エイリアス)であり、宣言時に必ず初期化が必要で、
  一度初期化後は別のオブジェクトを参照することはできない。
* [rvalueリファレンス](core_lang_spec.md#SS_15_8_2)導入前のC++では、すべてのリファレンスはlvalueリファレンスであったため、
  lvalueリファレンスを単にリファレンスと呼んでいた。
* オブジェクトaのエイリアスとして、
   リファレンスa_refが宣言されることを「a_refはaをバインドする」という。
* 以下のコード例で示すように、
    * 非const lvalueリファレンスは[rvalue](core_lang_spec.md#SS_15_7_1_2)をバインドできないが、
    * const lvalueリファレンスは[rvalue](core_lang_spec.md#SS_15_7_1_2)をバインドできる。

```cpp
    //  example/core_lang_spec/rvalue_lvalue_ut.cpp 40

    int  a     = 0;
    int& a_ref = a;  // a_refはaのリファレンス
                     // a_refはaをバインドする

    ASSERT_EQ(&a, &a_ref);  // リファレンスは別名に過ぎないため、このテストが成立

    int b = 1;
    a_ref = b;  // 一見、a_refの再初期化に見えるが、実際は値の代入になるため、以下のテストが成立
    ASSERT_EQ(a, b);  // リファレンスは別名に過ぎないため、このテストが成立

    /*
    int& t_ref = int{99};  標準では、非const lvalueリファレンスはrvalueをバインドできないのだが、
                           MS VC++には、これがコンパイルできるような標準違反の拡張を行っている。
                           これを防ぐには、/Zc:referenceBindingオプションの指定が必要である。*/

    int const& t_ref = int{99};  // 上記とは異なり、const lvalueリファレンスはrvalueをバインドできる
    ASSERT_EQ(t_ref, 99);
```

このようなリファレンスのバインドの可否はオーバーロードにも影響を与える。


```cpp
    //  example/core_lang_spec/rvalue_lvalue_ut.cpp 63

    int f(int& )        { return 1; }   // f-1
    int f(int const & ) { return 2; }   // f-2
```

```cpp
    //  example/core_lang_spec/rvalue_lvalue_ut.cpp 72

    int       a = 0;
    int const b = 0;

    ASSERT_EQ(1, f(a));  // f(a)は、f-2も呼び出せるが、デフォルトでは、f-1が呼ばれる
    ASSERT_EQ(2, f(static_cast<int const&>(a)));  // aをconstにキャストして、強制的にf-2の呼び出し
    ASSERT_EQ(2, f(b));                           // constオブジェクトのバインド
    ASSERT_EQ(2, f(int{}));                       // rvalueのバインド
```

### 15.8.2 rvalueリファレンス <a id="SS_15_8_2"></a>
rvalueリファレンスは、

* C++11で導入されたシンタックスであり、任意の型Tに対して、`T&&`で宣言される。
* 「テンポラリオブジェクト([rvalue](core_lang_spec.md#SS_15_7_1_2))」をバインドできるリファレンス。
* C++11の[moveセマンティクス](class_design.md#SS_8_3_3)と[perfect forwarding](core_lang_spec.md#SS_15_8_5)を実現するために導入された。
* **注意1** 型が`T&&`である変数の値カテゴリは[lvalue](core_lang_spec.md#SS_15_7_1_1)である。
* **注意2** 型が`T&&`である変数は、`T&`でバインドできる。

```cpp
    //  example/core_lang_spec/rvalue_lvalue_ut.cpp 90

    int        a      = 0;
    int const& a_ref0 = a;        // const lvalueリファレンスはlvalueをバインドできる
    int const& a_ref1 = int{99};  // const lvalueリファレンスはrvalueもバインドできる
    int&& a_ref2 = int{99};       // rvalueリファレンスはテンポラリオブジェクトをバインドできる
    int& a_ref3 = a_ref2;         // rvalueリファレンス型の変数は、lvalueリファレンスでバインドできる
    /*
    int&& a_ref4 = a_ref2;       以下のメッセージでコンパイルエラー
                                 cannot bind rvalue reference of type ‘int&&’ to lvalue of type ‘int’ 
                                 rvalueリファレンス型の変数(lvalue)は、rvalueリファレンスでバインドできない */
```

このようなリファレンスのバインドの可否はオーバーロードにも影響を与える。


```cpp
    //  example/core_lang_spec/rvalue_lvalue_ut.cpp 121

    int f(int&)       { return 1; } // f-1
    int f(int const&) { return 2; } // f-2
    int f(int&&)      { return 3; } // f-3
```

```cpp
    //  example/core_lang_spec/rvalue_lvalue_ut.cpp 132

    int       a = 0;
    int const b = 0;

    ASSERT_EQ(1, f(a));                           // f-1の呼び出し
    ASSERT_EQ(2, f(b));                           // f-2の呼び出し、constなlvalueリファレンスのバインド
    ASSERT_EQ(3, f(int{}));                       // f-3の呼び出し(f-3が無ければ、f-2を呼ばれる)
    ASSERT_EQ(2, f(static_cast<int const&>(a)));  // aをconstリファレンスにキャストして、強制的にf-2の呼び出し
    ASSERT_EQ(3, f(static_cast<int&&>(a)));       // aをrvalueリファレンスにキャストして、強制的にf-3の呼び出し
    ASSERT_EQ(3, f(std::move(a)));                // f-3の呼び出し

    int&& ref_ref = int{};

    ASSERT_EQ(1, f(ref_ref));                     // f-3ではなくf-1を呼び出す。従って間違いなくこのテストはパスする
```

上記コードの最後の部分の抜粋である以下のコードについては、少々解説が必要だろう。

```cpp
    //  example/core_lang_spec/rvalue_lvalue_ut.cpp 144

    int&& ref_ref = int{};

    ASSERT_EQ(1, f(ref_ref));                     // f-3ではなくf-1を呼び出す。従って間違いなくこのテストはパスする
```

ref_refの型は`int &&`であるが、ref_refの値カテゴリは[rvalue](core_lang_spec.md#SS_15_7_1_2)ではなく、[lvalue](core_lang_spec.md#SS_15_7_1_1)である。
そのため、`f(ref_ref)`はlvalueリファレンスを引数とするf-1が選択される。

rvalueリファレンス型の仮引数（`T&&`）を持つ関数は、ムーブコンストラクタやムーブ代入演算子など頻繁に使用される。
しかし、関数内では仮引数は名前を持つため、常にlvalueとして扱われる。
この動作を理解することは、
[moveセマンティクス](class_design.md#SS_8_3_3)や[perfect forwarding](core_lang_spec.md#SS_15_8_5)を正しく実装/使用するために極めて重要である。

```cpp
    //  example/core_lang_spec/rvalue_lvalue_ut.cpp 153

    int g(int&& a) { return f(a); }            // g-1    仮引数aはlvalue -> f-1が呼ばれる
    int g(int& a) { return f(std::move(a)); }  // g-2    std::moveでrvalueに変換 -> f-3が呼ばれる
```
```cpp
    //  example/core_lang_spec/rvalue_lvalue_ut.cpp 161

    ASSERT_EQ(1, g(int{}));  // int{}はrvalue -> g-1が呼ばれ、内部でf-1が呼ばれる

    int a{};
    ASSERT_EQ(3, g(a));  // aはlvalue -> g-2が呼ばれ、内部でf-3が呼ばれる
```
---

C++11でrvalueの概念の整理やrvalueリファレンス、
std::move()の導入が行われた目的はプログラム実行速度の向上である。
以下のパターンの代入式の処理がどのように違うのかを見ることでrvalueやstd::moveの効果について説明する。

* [lvalueからの代入](core_lang_spec.md#SS_15_8_2_1)
* [rvalueからの代入](core_lang_spec.md#SS_15_8_2_2)
* [std::move(lvalue)からの代入](core_lang_spec.md#SS_15_8_2_3)



#### 15.8.2.1 lvalueからの代入 <a id="SS_15_8_2_1"></a>
下記コードにより「[lvalue](core_lang_spec.md#SS_15_7_1_1)からの代入」を説明する。

```.cpp
    //  example/core_lang_spec/rvalue_move_ut.cpp 10

    auto str0 = std::string{};        // 行１   str0はlvalue
    auto str1 = std::string{"hehe"};  // 行２   str1もlvalue
    str0      = str1;                 // 行３   lvalueからの代入
```

* 行１、２  
  str0、str1がそれぞれ初期化される
  ("hehe"を保持するバッファが生成され、それをstr1オブジェクトが所有する)。

* 行３  
  str1が所有している文字列バッファと同じ内容を持つ新しいバッファが確保され、
  その内容がコピーされstr0がそれを所有する。従って、"hehe"を保持するバッファが2つできる。この代入をcopy代入と呼ぶ。

<!-- pu:essential/plant_uml/rvalue_from_lvalue.pu--><p><img src="data:image/png;base64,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" /></p>


#### 15.8.2.2 rvalueからの代入 <a id="SS_15_8_2_2"></a>
下記コードにより「[rvalue](core_lang_spec.md#SS_15_7_1_2)からの代入」を説明する。

```.cpp
    //  example/core_lang_spec/rvalue_move_ut.cpp 23

    auto str0 = std::string{};        // 行１   str0はlvalue
    str0      = std::string{"hehe"};  // 行２   rvalueからの代入
                                      // 行３   行２で生成されたテンポラリオブジェクト(rvalue)は解放
```

* 行１  
  str0が「std::string()により作られたテンポラリオブジェクト」により初期化される。

* 行２の右辺  
 「"hehe"を保持するをstd::stringテンポラリオブジェクトが生成される。

* 行２の左辺  
  この例の場合、std::stringがmoveコンストラクタ／move代入演算子を提供しているため、
  下記図のようなバッファの所有が移し替えられるだけである(この代入をmove代入と呼ぶ)。

* 行３  
  テンポラリオブジェクトが解体されるが、heheバッファはstr0の所有になったためdeleteする必要がなく、
  実際には何もしない。move代入によって、文字列バッファの生成と破棄の回数がそれぞれ1回少なくなったため、
  実行速度は向上する(通常、new/deleteの処理コストは高い)。

<!-- pu:essential/plant_uml/rvalue_from_rvalue.pu--><p><img src="data:image/png;base64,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9BIAXiAm7UZMmsKdMtXTSwB4gZi0GzFpCnfKVE8vAeAFYtJuxKQp3ClTPb0EgBdMjMmpU6e++eab+qhv5ObmPvXUUy+//LJ+wgvEpCncKVM9vQSAF3wYk5988snu3bv10TDyPi9evFgfPT21X1wuu2fPHn00FkuXLm3Tps3jjz/eunXrTz/9VD+ddMSkKdwpUz29BIAXfBiTmZmZtafg2cRk7Rc/myuLUCjUsmXLZcuWSf/CCy+866679IqkIyZN4U6Z6uklALzgh5jctGnT8uXL33vvPemvWrVK3qURI0ZIXB0+fFjVfPnll88///xTTz1VXFx8+mEWfuWvarq4dPbv379jx44FCxZ865XV5OwHH3zw9ttvr1y5Mi8v79ixY+rURx999MQTT8j7M23atP79+1dWVsrgQw89JDFZUVEh/fvvv1+2lareK8SkKdwpUz29BIAXPI/JSZMmBaqlpaU98MADXbt2dQ6FpJdT889//rNnz57OYLNmzQKnYtIZUZfSDrUry0jkxaWTk5MjBcOGDXMOwwNYDnv37q1e0q9fv+PHj8v4008/nZGRocYnT57sjF955ZXXXXed89otW7bIqVo+wZscAWLSEO6UqZ5eAsALAa9jskmTJhMnTjxy5MiSJUucL+YFIjaLN954Y6tWrd566y0pk0xSBU5KqTLtMPLKTo0WhO3bt3/99ded7WDk2aZNmz733HPl5eWyoZTDl156Sca7d+8+dOjQUCjkbE+lwKmXS91zzz1OX96inHrmmWfU1TwRICYN4U6Z6uklALwQniueGDRoUOfOnZ988smqqipnRMsqIQVTp051+seOHYssqFHklb+KuLgcjhs3rpaz9957r9OX/aIcOl93lB2tsz39/PPPZVAS1KmpX79+bm6u03fez8cee8w59AoxaQp3ylRPLwHgBc9jsrS09NZbb23UqNGAAQOcr+pFpmBmZuaDDz6oDiMLahR55a8iXiuHixYtCj/UztZ4eP3117dr127evHnDhg0755xzPvjgA6dAtrz333+/05ddrNQ/9dRT6uWeICZN4U6Z6uklALzgeUw6n+3ctWuXvCdr1679KiKcxMUXX3z11Vc7/bfeeiuyoEaRV/4q4uJndijvTN++fdu0adOtWzfZraqCSy65ZMyYMU6/sLBQ6v/2t7+ps54gJk3hTpnq6SUAvOBtTG7Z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" /></p>

#### 15.8.2.3 std::move(lvalue)からの代入 <a id="SS_15_8_2_3"></a>
下記コードにより「std::move(lvalue)からの代入」を説明する。

```.cpp
    //  example/core_lang_spec/rvalue_move_ut.cpp 36

    auto str0 = std::string{};        // 行１   str0はlvalue
    auto str1 = std::string{"hehe"};  // 行２   str1もlvalue
    str0      = std::move(str1);      // 行３   str1への代入以外のアクセスは未規定である。
```

* 行１  
  「[lvalueからの代入](core_lang_spec.md#SS_15_8_2_1)」の行１と同じである。

* 行２  
  「[lvalueからの代入](core_lang_spec.md#SS_15_8_2_1)」の行２と同じである。

* 行３  
  std::moveは単にrvalueリファレンスへのキャストを行うだけであり、ランタイム時の処理コストは発生しない。
  この例の場合、std::stringがmoveコンストラクタ／move代入演算子を提供しているため、
  下記図のようなバッファの所有が移し替えられるだけである(この代入もmove代入と呼ぶ)。
  この動作は「[rvalueからの代入](core_lang_spec.md#SS_15_8_2_2)の行２の左辺」と同じであり、同様に速度が向上するが、その副作用として、
  str1への代入以外のアクセスは[未規定動作](core_lang_spec.md#SS_15_14_4)であるため、避けるべきである
  (多くの実装では、str1.size() == 0となることが多いがこの動作は約束されない)。

<!-- pu:essential/plant_uml/rvalue_from_move.pu--><p><img src="data:image/png;base64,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BUQZkZPVYkROKORP9bWvfU0y4/nnn5f9BRdc8P7772/cuFH28mZFCm6++WYJj/Lycsmea6+9VmLm4MGDcv3Pf/6z1HjvbObPn5+XlycF06ZNGz58+J49e3bs2NGvX78rrrhC+3JAZBE5WY3ICYf8qe6//37ZNDU1ee9U1H7lypWyHzBgwIwZM7xi792MF0XHjh3r27fv+PHjZf/Nb37zhhtukM2gQYMmTpxY2uz73/9+bm7ukSNHvvxSQKQROVmNyAmH/KkkHk6xz8/PLykp8S7W19fL9UcffdR7+N///d+dO3f+29/+JhdffPFFudKpU6fYyeSkXjEQcUROVosROaGItRQzyfuLLrrohz/8oXfR+wu3bdu2eQ/37NmTk5MzYsSIr371q8ePH5crw4cPX716tfesvFXav3+/twdA5GQ1IiccLcZM8v73v/+97G+88cYFCxb06NHj8ssv99LFc9VVV8mz8pT38A9/+EPHjh1vv/32RYsWSWWvXr0+/vhjVQxEGZGT1YiccLQYM9r+/vvvl/cxXbt2/fGPf6y9cXniiSfOOeec5F+elo+64IILOnTocOmll27evDmpFog0IierETkAXELkZDUiB4BLiJysRuQAcAmRk9WIHAAuIXKyGpEDwCVETlYjcgC4hMjJakQOAJcQOVmNyAHgEiInqxE5AFxC5GS1wsLCmFvy8/OJHCCyiJxsl0gk4vF4ZWVleXl5WVnZOvvJKeQsciI5l5xOPzAAdxE52a6+vr6mpkbeEFRUVMh36k32k1PIWeREci45nX5gAO4icrJdQ0NDbW1tdXW1fI+Wdwbb7SenkLPIieRccjr9wADcReRku8bGRnkrIN+d5T1BPB6vsp+cQs4iJ5Jzyen0AwNwF5GT7ZqamuT7srwbkG/QiUSi1n5yCjmLnEjOJafTDwzAXUQOACAkRA4AICREDgAgJEQOACAkRA4AICREDgAgJEQOACAkRA4AICREDgAgJEQOACAkRA4AICREDgAgJEQOACAkRA4AICREDgAgJEQOACAkRA4AICREDgAgJEQOACAkRA4AICREDgAgJEQOACAkRA4AICREDgAgJEQOACAkRA4AICQtRA4AABlF5AAAQkLkAABC8v8BuqotKaadYYEAAAAASUVORK5CYII=" /></p>


### 15.8.3 forwardingリファレンス <a id="SS_15_8_3"></a>
関数テンプレートの型パラメータTに対して`T&&`として宣言された仮引数、
または型推論を伴うauto&&として宣言された変数を、forwardingリファレンスと呼ぶ
(この概念はC++14から存在し、慣用的にユニバーサルリファレンスと呼ばれていたが、
C++17から正式にforwardingリファレンスと命名された)。
forwardingリファレンスは一見rvalueリファレンスのように見えるが、
下記に示す通り、lvalueにもrvalueにもバインドできる
([リファレンスcollapsing](core_lang_spec.md#SS_15_8_6)により、このようなバインドが可能になる)。

```cpp
    //  example/core_lang_spec/universal_ref_ut.cpp 9

    template <typename T>
    int f(T&& t) noexcept                       // tはforwardingリファレンス     以降f-0とする
    {
        return 0;
    }

    template <typename T>
    int f(std::vector<T>&& t) noexcept          // tはrvalueリファレンス    以降f-1とする
    {
        return 1;
    }

    template <typename T>
    int f(std::vector<T> const& t) noexcept     // tはrvalueリファレンス    以降f-2とする
    {
        return 2;
    }
```
```cpp
    //  example/core_lang_spec/universal_ref_ut.cpp 36

    auto       vec  = std::vector<std::string>{"lvalue"};   // vecはlvalue
    auto const cvec = std::vector<std::string>{"clvalue"};  // cvecはconstなlvalue

    ASSERT_EQ(0, f(vec));                                 // 引数はlvalue
    ASSERT_EQ(0, f(cvec));                                // 引数はconstなlvalue
    ASSERT_EQ(1, f(std::vector<std::string>{"rvalue"}));  // 引数はrvalue   f-2ではなく、f-1が呼ばれる
```

下記のコードは[ジェネリックラムダ](core_lang_spec.md#SS_15_11_6)の引数をforwardingリファレンスにした例である。

```cpp
    //  example/core_lang_spec/universal_ref_ut.cpp 50

    // sはforwardingリファレンス
    auto value_type = [](auto&& s) noexcept {
        if (std::is_same_v<std::string&, decltype(s)>) {
            return 0;
        }
        if (std::is_same_v<std::string const&, decltype(s)>) {
            return 1;
        }
        if (std::is_same_v<std::string&&, decltype(s)>) {
            return 2;
        }
        return 3;
    };

    auto       str  = std::string{"lvalue"};
    auto const cstr = std::string{"const lvalue"};

    ASSERT_EQ(0, value_type(str));
    ASSERT_EQ(1, value_type(cstr));
    ASSERT_EQ(2, value_type(std::string{"rvalue"}));
```

通常、forwardingリファレンスはstd::forwardと組み合わせて使用される。


### 15.8.4 ユニバーサルリファレンス <a id="SS_15_8_4"></a>
ユニバーサルリファレンスとは、「[forwardingリファレンス](core_lang_spec.md#SS_15_8_3)」の通称、もしくは旧称である。

### 15.8.5 perfect forwarding <a id="SS_15_8_5"></a>
perfect forwarding(完全転送)とは、引数の[rvalue](core_lang_spec.md#SS_15_7_1_2)性や[lvalue](core_lang_spec.md#SS_15_7_1_1)性を損失することなく、
その引数を別の関数に転送する技術のことを指す。
通常は、[forwardingリファレンス](core_lang_spec.md#SS_15_8_3)である関数の仮引数をstd::forwardを用いて、他の関数に渡すことで実現される。

この概念は、標準ライブラリのコンテナの`example*()`系のメンバ関数で使用されているため、
`example*()`の仕様を正確に理解するためには、この概念を正確に理解する必要がある。

perfect forwardingの使用例を以下に示す。

```cpp
    //  example/core_lang_spec/perfect_forwarding_ut.cpp 7

    class Widget {
    public:
        explicit Widget(std::string const& name) : name_{name}, init_by_lvale_{true} {}  // lvalueによるコンストラクタ
        explicit Widget(std::string&& name) : name_{std::move(name)}, init_by_lvale_{false} {}  // rvalueによるコンストラクタ
        std::string const& GetName() const { return name_; }

        // Widget(std::string const& name)で初期化されていばtrueを返す
        bool init_by_lvale() const noexcept { return init_by_lvale_; }

    private:
        std::string name_;  // コンストラクタの引数をcopy/move構築
        bool const  init_by_lvale_;
    };

    template <typename T>
    Widget make_Widget(T&& str)
    {                                         // strはforwardingリファレンス
        return Widget(std::forward<T>(str));  // perfect forwarding
    }
```
```cpp
    //  example/core_lang_spec/perfect_forwarding_ut.cpp 35

    std::string       str{"lvalue ref"};
    std::string const cstr{"lvalue const ref"};

    Widget w0 = make_Widget(str);               // make_Widget -> Widget(std::string const&)
    ASSERT_EQ(w0.GetName(), str);
    ASSERT_TRUE(w0.init_by_lvale());            // w0はlvalueにより初期化された

    Widget w1 = make_Widget(cstr);              // make_Widget -> Widget(std::string const&)
    ASSERT_EQ(w1.GetName(), cstr);
    ASSERT_TRUE(w1.init_by_lvale());            // w1はrvalueにより初期化された

    Widget w2 = make_Widget(std::string{"rvalue ref"});  // make_Widget -> Widget(std::string &&)
    ASSERT_EQ(w2.GetName(), "rvalue ref");
    ASSERT_FALSE(w2.init_by_lvale());           // w2はrvalueにより初期化された

    Widget w3 = make_Widget(std::move(str));    // make_Widget -> Widget(std::string &&)
    ASSERT_EQ(w3.GetName(), "lvalue ref");      // strはムーブされたのでアクセス不可
    ASSERT_FALSE(w3.init_by_lvale());           // w2はrvalueにより初期化された

    Widget w4 = make_Widget("literal");         // make_Widget -> Widget(std::string &&)
    ASSERT_EQ(w4.GetName(), "literal");         
    ASSERT_FALSE(w4.init_by_lvale());           // "literal" -> const char(&)[8] -> string&&に型推測/型変換される
                                                // w4はrvalueにより初期化された
```

### 15.8.6 リファレンスcollapsing <a id="SS_15_8_6"></a>
Tを任意の型とし、TRを下記のように宣言した場合、

```cpp
    using TR = T&;
```

下記のようなコードは、C++03ではコンパイルエラーとなったが、
C++11からはエラーとならず、TRRはT&となる。

```cpp
    using TRR = TR&;
```

2つの&を1つに折り畳む、このような機能をリファレンスcollapsingと呼ぶ。

下記はTをintとした場合のリファレンスcollapsingの動きを示している。

```cpp
    //  example/core_lang_spec/ref_collapsing_ut.cpp 7

    int i;

    using IR  = int&;
    using IRR = IR&;  // IRRはint& &となり、int&に変換される

    IR  ir  = i;
    IRR irr = ir;

    static_assert(std::is_same_v<int&, decltype(ir)>);   // lvalueリファレンス
    static_assert(std::is_same_v<int&, decltype(irr)>);  // lvalueリファレンス
```

リファレンスcollapsingは、型エイリアス、型であるテンプレートパラメータ、decltypeに対して行われる。
詳細な変換則は、下記のようになる。

```
    T& &   -> T&
    T& &&  -> T&
    T&& &  -> T&
    T&& && -> T&&
```

下記のようなクラステンプレートを定義した場合、

```cpp
    //  example/core_lang_spec/ref_collapsing_ut.cpp 26

    template <typename T>
    struct Ref {
        T&  t;
        T&& u;
    };
```

下記のコードにより、テンプレートパラメータに対するこの変換則を確かめることができる。

```cpp
    //  example/core_lang_spec/ref_collapsing_ut.cpp 38

    static_assert(std::is_same_v<int&, decltype(Ref<int>::t)>);    // lvalueリファレンス
    static_assert(std::is_same_v<int&&, decltype(Ref<int>::u)>);   // rvalueリファレンス

    static_assert(std::is_same_v<int&, decltype(Ref<int&>::t)>);   // lvalueリファレンス
    static_assert(std::is_same_v<int&, decltype(Ref<int&>::u)>);   // lvalueリファレンス

    static_assert(std::is_same_v<int&, decltype(Ref<int&&>::t)>);  // lvalueリファレンス
    static_assert(std::is_same_v<int&&, decltype(Ref<int&&>::u)>); // rvalueリファレンス
```

この機能がないC++03では、

```cpp
    //  example/core_lang_spec/ref_collapsing_ut.cpp 52

    template <typename T>
    struct AddRef {
        using type = T&;
    };
```

ようなクラステンプレートに下記コードのようにリファレンス型を渡すとコンパイルエラーとなる。

```cpp
    //  example/core_lang_spec/ref_collapsing_ut.cpp 69

    static_assert(std::is_same_v<int&, AddRef<int&>::type>);
```

この問題を回避するためには下記のようなテンプレートの特殊化が必要になる。

```cpp
    //  example/core_lang_spec/ref_collapsing_ut.cpp 59

    template <typename T>
    struct AddRef<T&> {
        using type = T&;
    };
```

上記したようなクラステンプレートでのメンバエイリアスの宣言は、
[テンプレートメタプログラミング](https://ja.wikipedia.org/wiki/%E3%83%86%E3%83%B3%E3%83%97%E3%83%AC%E3%83%BC%E3%83%88%E3%83%A1%E3%82%BF%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%9F%E3%83%B3%E3%82%B0)
で頻繁に使用されるため、
このようなテンプレートの特殊化を不要にするリファレンスcollapsingは、
有用な機能拡張であると言える。

### 15.8.7 リファレンス修飾 <a id="SS_15_8_7"></a>
[rvalue修飾](core_lang_spec.md#SS_15_8_7_1)と[lvalue修飾](core_lang_spec.md#SS_15_8_7_2)とを併せて、リファレンス修飾と呼ぶ。

#### 15.8.7.1 rvalue修飾 <a id="SS_15_8_7_1"></a>
下記GetString0()のような関数が返すオブジェクトの内部メンバに対する[ハンドル](glossary.md#SS_17_5_8)は、
オブジェクトのライフタイム終了後にもアクセスすることができるため、
そのハンドルを通じて、
ライフタイム終了後のオブジェクトのメンバオブジェクトにもアクセスできてしまう。

ライフタイム終了後のオブジェクトにアクセスすることは未定義動作であり、
特にそのオブジェクトがrvalueであった場合、さらにその危険性は高まる。

こういったコードに対処するためのシンタックスが、lvalue修飾、rvalue修飾である。

下記GetString1()、GetString3()、GetString4()のようにメンバ関数をlvalue修飾やrvalue修飾することで、
rvalueの内部ハンドルを返さないようにすることが可能となり、上記の危険性を緩和することができる。

```cpp
    //  example/core_lang_spec/ref_qualifiers_ut.cpp 8

    class C {
    public:
        explicit C(char const* str) : str_{str} {}

        // lvalue修飾なし、rvalue修飾なし
        std::string& GetString0() noexcept { return str_; }

        // lvalue修飾
        std::string const& GetString1() const& noexcept { return str_; }

        // rvalue修飾
        // *thisがrvalueの場合でのGetString1()の呼び出しは、この関数を呼び出すため、
        // class内部のハンドルを返してはならない。
        // また、それによりstd::stringを生成するため、noexcept指定してはならない。
        std::string GetString1() const&& { return str_; }

        // lvalue修飾だが、const関数はrvalueからでも呼び出せる。
        // rvalueに対しての呼び出しを禁止したい場合には、GetString4のようにする。
        std::string const& GetString2() const& noexcept { return str_; }

        // lvalue修飾
        // 非constなのでrvalueからは呼び出せない。
        std::string const& GetString3() & noexcept { return str_; }

        // lvalue修飾
        std::string const& GetString4() const& noexcept { return str_; }

        // rvalue修飾
        // rvalueからこの関数を呼び出されるとrvalueオブジェクトの内部ハンドルを返してしまい、
        // 危険なので=deleteすべき。
        std::string const& GetString4() const&& = delete;

    private:
        std::string str_;
    };
```
```cpp
    //  example/core_lang_spec/ref_qualifiers_ut.cpp 49

    auto        c    = C{"c0"};
    auto const& s0_0 = c.GetString0();        // OK cが解放されるまでs0_0は有効
    auto        s0_1 = C{"c1"}.GetString0();  // NG 危険なコード
    // s0_1が指すオブジェクトは、次の行で無効になる

    auto const& s1_0 = c.GetString1();        // OK GetString1()&が呼び出される
    auto const& s1_1 = C{"c1"}.GetString1();  // OK GetString1()&&が呼び出される
    // s1_0が指すrvalueはs1_0がスコープアウトするまで有効

    auto const& s2_0 = c.GetString2();        // OK GetString2()&が呼び出される
    auto const& s2_1 = C{"c1"}.GetString2();  // NG const関数はlvalue修飾しても呼び出し可能
    // s2_1が指すオブジェクトは、次の行で無効になる

    auto const& s3_0 = c.GetString3();  // OK GetString3()&が呼び出される
    // auto const& s3_1 = C{"c1"}.GetString3();  // 危険なのでコンパイルさせない

    auto const& s4_0 = c.GetString4();  // OK GetString4()&が呼び出される
    // auto const& s4_1 = C{"c1"}.GetString4();  // 危険なのでコンパイルさせない
```

#### 15.8.7.2 lvalue修飾 <a id="SS_15_8_7_2"></a>
[rvalue修飾](core_lang_spec.md#SS_15_8_7_1)を参照せよ。


## 15.9 構文と制御構造 <a id="SS_15_9"></a>

### 15.9.1 属性構文 <a id="SS_15_9_1"></a>
C++14から導入されたの属性構文は、[[属性名]]の形式で記述され、
特定のコード要素に対する追加情報やコンパイラへの指示を与えるためのものである。

|属性                 |C++Ver|効果                                               |
|---------------------|------|---------------------------------------------------|
|[[noreturn]]         |C++11 |関数が決して返らないことを示す                     |
|[[deprecated]]       |C++14 |関数や変数が非推奨であることを示しめす             |
|[[maybe_unused]]     |C++17 |変数や関数が未使用である警告の抑止                 |
|[[nodiscard]]        |C++17 |戻り値が無視されると警告                           |
|[[fallthrough]]      |C++14 |switch文のfallthroughの警告抑止                    |
|[[no_unique_address]]|C++20 |クラスや構造体のメンバに対して、メモリの最適化促進 |

```cpp
    //  example/core_lang_spec/attr_ut.cpp 10

    // 非推奨の関数
    [[deprecated("この関数は非推奨です。代わりに newFunction を使用してください。")]]  // 
    void oldFunction();  // この関数を呼び出すと警告される
    void newFunction();
```
```cpp
    //  example/core_lang_spec/attr_ut.cpp 20
    void processValues()
    {
        [[maybe_unused]] int unusedValue = 42;  // 使用しない変数でも警告が出ない

        // do something
    }
```
```cpp
    //  example/core_lang_spec/attr_ut.cpp 28

    [[nodiscard]] int computeResult() { return 42; }

    //  example/core_lang_spec/attr_ut.cpp 38

    computeResult();               // 警告が出る：戻り値が無視されている
    int result = computeResult();  // これはOK
```
```cpp
    //  example/core_lang_spec/attr_ut.cpp 54

    switch (value) {
    case 1:
        // do something
        [[fallthrough]];  // 明示的に fallthrough を宣言することができる
    case 2:
        // do something
        break;
    default:
        break;
    }
```

### 15.9.2 範囲for文 <a id="SS_15_9_2"></a>
範囲for文は、

```cpp
    for ( for-range-declaration : for-range-initializer ) statement
```

このような形式で表され、C++17までは下記のような疑似コードに展開される。

```cpp
    {
        auto && __range = for-range-initializer;
        for ( auto __begin = begin-expr, __end = end-expr; __begin != __end; ++__begin ) {
        for-range-declaration = *__begin;
        statement
      }
    }
```

単純な範囲for文の使用例は下記の通りである。

```cpp
    //  example/core_lang_spec/range_for_ut.cpp 14

    auto list = std::list{1, 2, 3};
    auto oss  = std::stringstream{};

    for (auto a : list) {  // 範囲for文
        oss << a;
    }
    ASSERT_EQ(oss.str(), "123");
```

上記のコードは下記のように展開される。

```cpp
    //  example/core_lang_spec/range_for_ut.cpp 26

    auto list = std::list{1, 2, 3};
    auto oss  = std::stringstream{};

    // std::begin(list)、std::end(list)の戻り型が同一
    static_assert(std::is_same_v<decltype(std::begin(list)), decltype(std::end(list))>);

    // 上記の範囲for文は下記のように展開される
    for (auto it = std::begin(list); it != std::end(list); ++it) {
        oss << *it;
    }

    ASSERT_EQ(oss.str(), "123");
```


C++17以前は、上記のコードのコメントにある通り、`__begin`と`__end`が同一の型である前提であった。
C++17以降は、この規制が緩和されたため、以下のように展開されることになった。

```cpp
    {
        auto && __range = for-range-initializer;
        auto __begin = begin-expr;
        auto __end = end-expr;     // C++17までは、__begin と __endは同一である前提
        for ( ; __begin != __end; ++__begin ) {
            for-range-declaration = *__begin;
            statement
        }
    }
```

この規制緩和により、以下のようなコードが範囲for文で記述できるようになった。
下記のコードはこの緩和ルールの応用例である。

```cpp
    //  example/core_lang_spec/range_for_ut.cpp 73

    delimited_string<','> delimited_str{"Hello,World"};
    std::ostringstream    oss;

    // ',' を終了文字として "Hello" だけをループして出力
    for (auto c : delimited_str) {
        oss << c;
    }

    ASSERT_EQ("Hello", oss.str());  // 結果は "Hello" になるはず
```
上記のコードは下記のように展開される。

```cpp
    //  example/core_lang_spec/range_for_ut.cpp 87

    delimited_string<','> delimited_str{"Hello,World"};
    std::ostringstream    oss;

    // ',' を終了文字として"Hello" だけをループして出力
    for (auto it = delimited_str.begin(); it != delimited_str.end(); ++it) {
        oss << *it;
    }

    ASSERT_EQ("Hello", oss.str());  // 結果は "Hello" になるはず
```

### 15.9.3 構造化束縛 <a id="SS_15_9_3"></a>
構造化束縛はC++17 から導入されたもので、std::tuppleやstd::pair、std::arrayなど、
構造体のメンバーを個別の変数に分解して簡潔に扱うことをできるようにするための機能である。

```cpp
    //  example/core_lang_spec/structured_binding_ut.cpp 13

    // tupleでの構造化束縛の例
    std::tuple<int, double, std::string> tobj(1, 2.5, "Hello");

    auto [i, d, s] = tobj;  // 構造化束縛を使用してタプルを分解

    ASSERT_EQ(i, 1);
    ASSERT_DOUBLE_EQ(d, 2.5);
    ASSERT_EQ("Hello", s);
```
```cpp
    //  example/core_lang_spec/structured_binding_ut.cpp 28

    // pairでの構造化束縛の例
    std::pair<int, std::string> pobj(42, "example");

    auto [i, s] = pobj;  // 構造化束縛を使用してペアを分解

    ASSERT_EQ(i, 42);
    ASSERT_EQ("example", s);
```
```cpp
    //  example/core_lang_spec/structured_binding_ut.cpp 42

    struct Person {
        std::string name;
        int         age;
    };

    Person person{"Ichiro", 30};  // 構造体のインスタンス

    auto& [name, age] = person;  // 構造化束縛を使用して構造体のメンバーを分解

    static_assert(std::is_same_v<decltype(name), std::string>);  // これは正しい
    // static_assert(std::is_same_v<decltype(name), std::string&>); これはコンパイルエラー
    // 上記がコンパイルエラーになる理由は以下の通り。
    //
    // 変数宣言は、 autoを記述したあとに角カッコ内に変数名を列挙する。
    // それぞれの変数に対する型や修飾子の指定はできない。
    // autoの部分を const auto&のように、全体に対してCV修飾や参照を付加することはできる。
    // それぞれの変数の型は、各要素をdecltypeしたものとなる。
    //                        ^^^^^^^^^^^^^^ nameの型がstd::stringと評価された理由

    name = "Taro";  // nameはリファレンス
    age  = 56;      // ageはリファレンス
    ASSERT_EQ(person.name, "Taro");
    ASSERT_EQ(person.age, 56);
```
```cpp
    //  example/core_lang_spec/structured_binding_ut.cpp 72

    auto array = std::array<int, 3>{1, 2, 3};

    auto [x, y, z] = array;  // 構造化束縛を使って std::array の要素を分解

    ASSERT_EQ(x, 1);
    ASSERT_EQ(y, 2);
    ASSERT_EQ(z, 3);
```

### 15.9.4 初期化付きif/switch文 <a id="SS_15_9_4"></a>
C++17で、if文とswitc文に初期化を行う構文が導入された。
これにより、変数をそのスコープ内で初期化し、その変数を条件式の評価に使用できる。
初期化された変数は、if文やswitch文のスコープ内でのみ有効であり、他のスコープには影響を与えない。

この構文は、従来のfor文で使用されていた初期化ステートメントを、if/switch文に拡張したものである。
この類似性が理解しやすいように、本節では、 敢えて以下のコード例で同じ関数、同じクラスを使用し、
対比できるようにした。

- [初期化付きfor文(従来のfor文)](core_lang_spec.md#SS_15_9_4_1)
- [初期化付きwhile文(従来のwhile文)](core_lang_spec.md#SS_15_9_4_2)
- [初期化付きif文](core_lang_spec.md#SS_15_9_4_3)
- [初期化付きswitch文](core_lang_spec.md#SS_15_9_4_4)


#### 15.9.4.1 初期化付きfor文(従来のfor文) <a id="SS_15_9_4_1"></a>
下記の疑似コードは従来のfor文の構造を表す。

```cpp
    for (init-statement; condition; post-statement) {
        // ループ処理
    }
```
上記のと同様の実際のfor文のコードを以下に示す。

```cpp
    //  example/core_lang_spec/if_switch_init_ut.cpp 9

    class OperationResult {
    public:
        enum class ErrorCode { NoError, ErrorPattern1, ErrorPattern2, ErrorPattern3 };
        bool      IsError() const noexcept;
        ErrorCode Get() const noexcept;
        operator bool() const noexcept { return !IsError(); } // IsErrorがtrueの時に、オブジェクト自体がfalseと評価される

    private:
        // 何らかの定義
    };

    OperationResult DoOperation();                                 // 何らかの処理
    void            RecoverOperation(OperationResult::ErrorCode);  // リカバリ処理
```
```cpp
    //  example/core_lang_spec/if_switch_init_ut.cpp 35

    for (auto result = DoOperation(); result.IsError(); result = DoOperation()) {
        RecoverOperation(result.Get());  // エラー処理
    }

    // 以下、成功時の処理
    // ...
```

#### 15.9.4.2 初期化付きwhile文(従来のwhile文) <a id="SS_15_9_4_2"></a>
下記の疑似コードこの節で説明しようとしているwhile文の構造を表す(従来からのwhile文)。

```cpp
    while (type-specifier-seq declarator) {
        // 条件がtrueの場合の処理
    }
```

[初期化付きif文](core_lang_spec.md#SS_15_9_4_3)/[初期化付きswitch文](core_lang_spec.md#SS_15_9_4_4)はC++17から導入されたシンタックスであるが、
それと同様のシンタックスはwhileには存在しないが、
以下のコード例のように従来の記法は広く知られているため、念とため紹介する。

```cpp
    //  example/core_lang_spec/if_switch_init_ut.cpp 48

    while (auto result = DoOperation()) {  // resultはboolへの暗黙の型変換が行われる
        // エラーするまで繰り返し処理
        // resultはこの複文の中のみで使用できる
    }
    // resultはスコープアウトする
```

#### 15.9.4.3 初期化付きif文 <a id="SS_15_9_4_3"></a>
下記の疑似コードこの節で説明しようとしているif文の構造を表す。

```cpp
    if (init-statement; condition) {
        // 条件がtrueの場合の処理
    }
```

上記と同様の構造を持つ実際のif文のコードを以下に示す。

```cpp
    //  example/core_lang_spec/if_switch_init_ut.cpp 9

    class OperationResult {
    public:
        enum class ErrorCode { NoError, ErrorPattern1, ErrorPattern2, ErrorPattern3 };
        bool      IsError() const noexcept;
        ErrorCode Get() const noexcept;
        operator bool() const noexcept { return !IsError(); } // IsErrorがtrueの時に、オブジェクト自体がfalseと評価される

    private:
        // 何らかの定義
    };

    OperationResult DoOperation();                                 // 何らかの処理
    void            RecoverOperation(OperationResult::ErrorCode);  // リカバリ処理
```
```cpp
    //  example/core_lang_spec/if_switch_init_ut.cpp 61

    // resultのメンバ関数をif文で使用するパターン
    if (auto result = DoOperation(); !result.IsError()) {
        // 成功処理
    }
    else {
        RecoverOperation(result.Get());  // エラー処理
    }
    // resultはスコープアウトする

    // OperationResult::operator bool()によって、if文オペランドでresultを評価する(std::optionalでも同様に使用できる)
    if (auto result = DoOperation()) {
        // 成功処理
    }
    else {
        RecoverOperation(result.Get());  // エラー処理
    }
```

クラスの独自の[<=>演算子](core_lang_spec.md#SS_15_6_4_1)を定義する場合、下記のように使用することができる。

```cpp
    //  example/core_lang_spec/if_switch_init_ut.cpp 83

    struct DoubleName {
        std::string name0;
        std::string name1;
        friend bool operator==(DoubleName const& lhs, DoubleName const& rhs) noexcept = default;
    };

    inline auto operator<=>(DoubleName const& lhs, DoubleName const& rhs) noexcept
    {
        // name0 を比較し、等しくなければその比較結果を返す
        if (auto cmp = lhs.name0 <=> rhs.name0; cmp != 0) {
            return cmp;
        }

        return lhs.name1 <=> rhs.name1;  // name0が等しければ name1を比較
    }
```

#### 15.9.4.4 初期化付きswitch文 <a id="SS_15_9_4_4"></a>
下記の疑似コードはこの節で説明しようとしているswitch文の構造を表す。

```cpp
    switch (init-statement; condition) {
        case value1:
            // 条件が value1 の場合の処理
            break;
        case value2:
            // 条件が value2 の場合の処理
            break;
        // その他のケース
    }

```
上記と同様の構造を持つ実際のswitch文のコードを以下に示す。

```cpp
    //  example/core_lang_spec/if_switch_init_ut.cpp 9

    class OperationResult {
    public:
        enum class ErrorCode { NoError, ErrorPattern1, ErrorPattern2, ErrorPattern3 };
        bool      IsError() const noexcept;
        ErrorCode Get() const noexcept;
        operator bool() const noexcept { return !IsError(); } // IsErrorがtrueの時に、オブジェクト自体がfalseと評価される

    private:
        // 何らかの定義
    };

    OperationResult DoOperation();                                 // 何らかの処理
    void            RecoverOperation(OperationResult::ErrorCode);  // リカバリ処理
```
```cpp
    //  example/core_lang_spec/if_switch_init_ut.cpp 114

    switch (auto result = DoOperation(); result.Get()) {
    case OperationResult::ErrorCode::ErrorPattern1:
        RecoverOperation(result.Get());  // エラー処理
        break;
        // エラー処理のいくつかのパターン
    case OperationResult::ErrorCode::NoError:
        // 成功処理
    default:
        assert(false);  // ここには来ないはず
    }
    // resultはスコープアウトする
```

## 15.10 言語拡張機能 <a id="SS_15_10"></a>
### 15.10.1 コルーチン <a id="SS_15_10_1"></a>
コルーチンはC++20から導入された機能であり、以下の新しいキーワードによりサポートされる。

* [co_await](core_lang_spec.md#SS_15_10_1_1)
* [co_return](core_lang_spec.md#SS_15_10_1_2)
* [co_yield](core_lang_spec.md#SS_15_10_1_3)

#### 15.10.1.1 co_await <a id="SS_15_10_1_1"></a>
co_awaitはコルーチンの非同期操作の一時停止と再開に使用される。
co_waitとco_returnを使用したコードを以下に示す。

```cpp
    //  example/core_lang_spec20/co_await_ut.cpp 12

    class Task {  // コルーチンが返す型
    public:
        /// @struct promise_type
        /// @brief コルーチンのライフサイクルを管理する構造体
        struct promise_type {
            /// @brief コルーチンから Task 型のオブジェクトを返す関数
            /// @return Taskオブジェクト
            Task get_return_object() { return Task{std::coroutine_handle<promise_type>::from_promise(*this)}; }

            /// @brief コルーチンの最初のサスペンドポイント
            /// @return 常にサスペンドするオブジェクトを返す
            std::suspend_always initial_suspend() { return {}; }

            /// @brief コルーチンの最後のサスペンドポイント
            /// @return 常にサスペンドするオブジェクトを返す
            std::suspend_always final_suspend() noexcept { return {}; }

            /// @brief コルーチン内で例外が発生した場合に呼び出される
            /// @details コルーチン内で未処理の例外が発生した場合に、プロセスを終了する
            void unhandled_exception() { std::exit(1); }

            /// @brief コルーチンが終了した際に呼び出される
            /// @details co_return で値が返されない場合に呼び出されるが、何も行わない
            void return_void() {}
        };

        /// @brief Task のコンストラクタ
        /// @param h コルーチンハンドル
        Task(std::coroutine_handle<promise_type> h) : coro{h} {}

        /// @brief コルーチンの呼び出し回数に基づいた文字列を返す
        /// @return 呼び出し回数に応じた "call X" という文字列
        std::string get_value() { return "call " + std::to_string(called); }

        /// @brief コルーチンを再開する
        /// @details コルーチンが終了していなければ再開し、呼び出し回数をカウントする
        /// @return コルーチンが完了していなければ true、完了していれば false
        bool resume()
        {
            ++called;                 // コルーチンを呼び出した回数をカウント
            if (!coro.done()) {       // コルーチンが完了していなければ
                coro.resume();        // 再開
                return !coro.done();  // 再開後も完了していなければ true を返す
            }
            return false;  // すでに完了している場合は false を返す
        }

        /// @brief Task のデストラクタ
        /// @details コルーチンハンドルが有効であれば破棄する
        ~Task()
        {
            if (coro) coro.destroy();
        }

    private:
        std::coroutine_handle<promise_type> coro;        ///< コルーチンハンドル
        uint32_t                            called = 0;  ///< コルーチンが再開された回数
    };

    /// @brief コルーチンを生成する関数
    /// @return Taskオブジェクト
    Task gen_coroutine()
    {
        co_await std::suspend_always{};  // 最初のサスペンドポイント
        co_await std::suspend_always{};  // 2回目のサスペンドポイント
        co_return;                       // コルーチン終了
    }
```
以下単体テストコードによりに上記コルーチンの動作を示す。

```cpp
    //  example/core_lang_spec20/co_await_ut.cpp 85

    Task    task  = gen_coroutine();  // gen_coroutine から Task オブジェクトを生成
    int32_t calls = 0;

    /// @test コルーチンを resume() で再開し、完了するまでループする
    while (task.resume()) {  // コルーチンが完了していない間、再開
        switch (calls) {
        case 0:
            /// @test コルーチンが1回目の再開後、"call 1" が返されることを確認
            ASSERT_EQ("call 1", task.get_value());
            break;
        case 1:
            /// @test コルーチンが2回目の再開後、"call 2" が返されることを確認
            ASSERT_EQ("call 2", task.get_value());
            break;
        case 2:
            /// @test コルーチンが3回目の再開後、"call 3" が返されることを確認
            ASSERT_EQ("call 3", task.get_value());
            break;
        }
        ++calls;
    }

    /// @test コルーチンが 2 回 resume された後に終了していることを確認
    ASSERT_EQ(2, calls);
```

上記のコルーチンと同じ機能を持つクラスのco_await/co_returnを使わない実装を以下に示す。

```cpp
    //  example/core_lang_spec20/co_await_ut.cpp 115

    /// @enum CoroutineState
    /// @brief ManualCoroutine の状態を表す enum 型
    enum class CoroutineState {
        Start,             ///< コルーチンが開始された状態
        FirstSuspension,   ///< コルーチンが最初にサスペンドされた状態
        SecondSuspension,  ///< コルーチンが2回目にサスペンドされた状態
        Finished           ///< コルーチンが完了した状態
    };

    /// @brief コルーチンの状態を保持し、進行を管理するためのクラス
    class ManualCoroutine {
    public:
        /// @brief コルーチンの代わりに状態を進行させる関数
        /// @details コルーチンの状態に基づいて進行し、コルーチンのように振る舞う
        /// @return コルーチンが継続可能なら true、終了していれば false を返す
        bool resume()
        {
            ++called;  // コルーチンの再開回数をカウント
            switch (state) {
            case CoroutineState::Start:
                state = CoroutineState::FirstSuspension;
                return true;  // 継続可能

            case CoroutineState::FirstSuspension:
                state = CoroutineState::SecondSuspension;
                return true;  // 継続可能

            case CoroutineState::SecondSuspension:
                state = CoroutineState::Finished;
                return false;  // 終了

            case CoroutineState::Finished:
                return false;  // 既に終了している
            }
            assert(false);  // 不正な状態（理論的には到達しないはず）
            return false;
        }

        /// @brief 呼び出し回数に基づいた文字列を返す
        /// @return "call X" という形式の文字列（X は呼び出し回数）
        std::string get_value() { return "call " + std::to_string(called); }

    private:
        uint32_t       called = 0;                      ///< コルーチンが再開された回数
        CoroutineState state  = CoroutineState::Start;  ///< 現在のコルーチンの状態
    };
```

このクラスは当然ながら、前記のコルーチンの単体テストコードとほぼ同じになる。

```cpp
    //  example/core_lang_spec20/co_await_ut.cpp 167

    auto    manual_coroutine = ManualCoroutine{};
    int32_t calls            = 0;

    while (manual_coroutine.resume()) {  // コルーチンを再開する
        switch (calls) {
        case 0:
            /// @test 1回目の再開後に "call 1" が返されることを確認
            ASSERT_EQ("call 1", manual_coroutine.get_value());
            break;
        case 1:
            /// @test 2回目の再開後に "call 2" が返されることを確認
            ASSERT_EQ("call 2", manual_coroutine.get_value());
            break;
        case 2:
            /// @test 3回目の再開後に "call 3" が返されることを確認
            ASSERT_EQ("call 3", manual_coroutine.get_value());
            break;
        }
        ++calls;  ///< コルーチンの再開回数をインクリメント
    }

    /// @test コルーチンが2回 resume された後に終了していることを確認
    ASSERT_EQ(2, calls);
```

C++20から導入されたco_await、co_return、TaskとC++17以前の機能のみを使用したコードの対比によって、
コルーチンのサポート機能により実装が容易になることが理解できるだろう。

#### 15.10.1.2 co_return <a id="SS_15_10_1_2"></a>
co_returnはコルーチンの終了時に値を返すために使用される。
co_returnは通常[co_await](core_lang_spec.md#SS_15_10_1_1)と同時に使われることが多い。

#### 15.10.1.3 co_yield <a id="SS_15_10_1_3"></a>
co_yieldはコルーチンから値を返しつつ、
次の再開ポイントまで処理を中断する。これはジェネレーターの実装に便利である。

```cpp
    //  example/core_lang_spec20/co_yield_ut.cpp 12

    template <typename T>
    class Generator {
    public:
        Generator(Generator&& other) noexcept : coro{std::move(other.coro)} { other.coro = nullptr; }

        Generator& operator=(Generator&& other) noexcept
        {
            if (this != &other) {
                coro       = other.coro;
                other.coro = nullptr;
            }
            return *this;
        }

        /// @struct promise_type
        /// @brief コルーチンのライフサイクルを管理する構造体
        struct promise_type {
            T current_value;

            /// @brief コルーチンから Generator 型のオブジェクトを返す関数
            /// @return Generatorオブジェクト
            Generator get_return_object() { return Generator{std::coroutine_handle<promise_type>::from_promise(*this)}; }

            /// @brief コルーチンの最初のサスペンドポイント
            /// @return 常にサスペンドするオブジェクトを返す
            std::suspend_always initial_suspend() { return {}; }

            /// @brief コルーチンの最後のサスペンドポイント
            /// @return 常にサスペンドするオブジェクトを返す
            std::suspend_always final_suspend() noexcept { return {}; }

            /// @brief コルーチンで値を生成するためのサスペンドポイント
            /// @param value 生成された値
            /// @return 常にサスペンドするオブジェクトを返す
            std::suspend_always yield_value(T value)
            {
                current_value = value;
                return {};
            }

            /// @brief コルーチン内で例外が発生した場合に呼び出される
            void unhandled_exception() { std::exit(1); }

            /// @brief コルーチンの終了時に呼び出される
            void return_void() {}
        };

        /// @brief コルーチンを再開し、次の値を生成する
        /// @return 次の値が生成された場合は true、終了した場合は false
        bool move_next()
        {
            if (coro && !coro.done()) {
                coro.resume();
                return !coro.done();
            }
            return false;
        }

        /// @brief 現在の値を取得する
        /// @return 現在の値
        T current_value() const { return coro.promise().current_value; }

        /// @brief Generator のコンストラクタ
        /// @param h コルーチンハンドル
        Generator(std::coroutine_handle<promise_type> h) : coro(h) {}

        /// @brief Generator のデストラクタ
        /// @details コルーチンハンドルが有効であれば破棄する
        ~Generator()
        {
            if (coro) coro.destroy();
        }

    private:
        std::coroutine_handle<promise_type> coro;
    };

    /// @brief 偶数のみをフィルタリングする
    /// @param input フィルタ対象の Generator
    /// @return フィルタ後の Generator
    Generator<int> filter_even(Generator<int> input)
    {
        while (input.move_next()) {
            if (input.current_value() % 2 == 0) {
                co_yield input.current_value();
            }
        }
    }

    /// @brief 値を2倍に変換する
    /// @param input 変換対象の Generator
    /// @return 変換後の Generator
    Generator<int> double_values(Generator<int> input)
    {
        while (input.move_next()) {
            co_yield input.current_value() * 2;
        }
    }

    /// @brief 数値の範囲を生成する
    /// @param start 開始値
    /// @param end 終了値
    /// @return 範囲内の数値を生成する Generator
    Generator<int> generate_numbers(int start, int end)
    {
        for (int i = start; i <= end; ++i) {
            co_yield i;
        }
    }
```
このテストを以下に示す。

```cpp
    //  example/core_lang_spec20/co_yield_ut.cpp 127

    // 数値を生成し、それをパイプライン処理に通す
    auto numbers         = generate_numbers(1, 10);
    auto even_numbers    = filter_even(std::move(numbers));
    auto doubled_numbers = double_values(std::move(even_numbers));

    // 結果を検証するために期待される値の配列を準備
    std::vector<int> expected_values = {4, 8, 12, 16, 20};

    // 生成された値を順に取得し、期待される値と比較
    size_t index = 0;
    while (doubled_numbers.move_next()) {
        ASSERT_LT(index, expected_values.size());  // インデックスが範囲内か確認
        EXPECT_EQ(doubled_numbers.current_value(), expected_values[index]);
        ++index;
    }

    // 最終的にすべての期待される値が生成されたことを確認
    EXPECT_EQ(index, expected_values.size());
```

[co_await](core_lang_spec.md#SS_15_10_1_1)、co_returnの例でみたように、
co_yieldを使用したコルーチンと同じ機能を持つクラスのco_yieldを使わない実装を以下に示す。

```cpp
    //  example/core_lang_spec20/co_yield_ut.cpp 152

    /// @brief コルーチンを使わずにデータを逐次的に提供するジェネレータークラス
    template <typename T>
    class Generator {
    public:
        /// @brief コンストラクタ
        /// @param data 生成対象のデータ
        Generator(std::vector<T>&& data) : data_(std::move(data)), current_index_(0) {}

        /// @brief 次の値があるかを確認し、次の値に進む
        /// @return 次の値が存在する場合は true、存在しない場合は false
        bool move_next()
        {
            if (current_index_ < data_.size()) {
                ++current_index_;
                return true;
            }
            return false;
        }

        /// @brief 現在の値を取得する
        /// @return 現在の値
        T current_value() const
        {
            if (current_index_ > 0 && current_index_ <= data_.size()) {
                return data_[current_index_ - 1];
            }
            throw std::out_of_range("Invalid current value access");
        }

    private:
        std::vector<T> data_;           ///< データを保持
        size_t         current_index_;  ///< 現在のインデックス
    };

    /// @brief 偶数のみをフィルタリングする
    /// @param input フィルタ対象の Generator
    /// @return フィルタ後の Generator
    Generator<int> filter_even(Generator<int> const& input)
    {
        std::vector<int> filtered;
        auto             gen = input;

        while (gen.move_next()) {
            if (gen.current_value() % 2 == 0) {
                filtered.push_back(gen.current_value());
            }
        }
        return Generator<int>(std::move(filtered));
    }

    /// @brief 値を2倍に変換する
    /// @param input 変換対象の Generator
    /// @return 変換後の Generator
    Generator<int> double_values(Generator<int> const& input)
    {
        std::vector<int> doubled;
        auto             gen = input;

        while (gen.move_next()) {
            doubled.push_back(gen.current_value() * 2);
        }
        return Generator<int>(std::move(doubled));
    }

    /// @brief 数値の範囲を生成する
    /// @param start 開始値
    /// @param end 終了値
    /// @return 範囲内の数値を生成する Generator
    Generator<int> generate_numbers(int start, int end)
    {
        std::vector<int> numbers;
        for (int i = start; i <= end; ++i) {
            numbers.push_back(i);
        }
        return Generator<int>(std::move(numbers));
    }
```

このクラスは当然ながら、前記のコルーチンの単体テストコードとほぼ同じになる。

```cpp
    //  example/core_lang_spec20/co_yield_ut.cpp 234

    // 数値を生成し、それをパイプライン処理に通す
    auto numbers         = generate_numbers(1, 10);
    auto even_numbers    = filter_even(std::move(numbers));
    auto doubled_numbers = double_values(std::move(even_numbers));

    // 結果を検証するために期待される値の配列を準備
    std::vector<int> expected_values = {4, 8, 12, 16, 20};

    // 生成された値を順に取得し、期待される値と比較
    size_t index = 0;
    while (doubled_numbers.move_next()) {
        ASSERT_LT(index, expected_values.size());  // インデックスが範囲内か確認
        EXPECT_EQ(doubled_numbers.current_value(), expected_values[index]);
        ++index;
    }

    // 最終的にすべての期待される値が生成されたことを確認
    EXPECT_EQ(index, expected_values.size());
```

C++20から導入されたco_await、co_return、TaskとC++17以前の機能のみを使用したコードの対比によって、
コルーチンのサポート機能により実装が容易になることが理解できるだろう。

### 15.10.2 モジュール <a id="SS_15_10_2"></a>
モジュールはC++20から導入された機能であり、以下の新しいキーワードによりサポートされる。

* module: モジュールを宣言する。独立した構造を持ち、名前の衝突を防ぐ。
* export: モジュール外部に公開する関数やクラスを指定する。公開しない要素はモジュール内に限定される。
* import: 他のモジュールをインポートして利用できる。従来の#includeと異なり、依存関係を最適化し、ビルド時間を短縮する。

以下にこれらのキーワードのコード例を示す。

まずは、同時に使われることが多い`module`と`export`の使用例を示す。

```cpp
    //  example/module_cmake/type_traits.cppm 1

    export module type_traits;  // モジュール宣言

    namespace type_traits {  // 通常の名前空間。モジュール名と同じにして良い
    namespace Inner_ {       // 内部実装であるためexportしない

    // T == void
    template <typename T>
    constexpr auto is_void_sfinae_f_detector(void const* v, T const* t) noexcept
        -> decltype(t = v, bool{})  // T != voidの場合、t = vはill-formed
                                    // T == voidの場合、well-formedでbool型生成
    {
        return true;
    }

    // T != void
    template <typename T>
    constexpr auto is_void_sfinae_f_detector(void const*, T const*) noexcept
        -> decltype(sizeof(T), bool{})  // T != voidの場合、well-formedでbool型生成
                                        // T == voidの場合、sizeof(T)はill-formed
    {
        return false;
    }
    }  // namespace Inner_

    export
    {  // 纏めてexport
        template <typename T>
        constexpr bool is_void() noexcept
        {
            return Inner_::is_void_sfinae_f_detector(nullptr, static_cast<T*>(nullptr));
        }
        template <typename T>
        bool is_void_v = is_void<T>();
    }
    }  // namespace type_traits
```

最後に`import`の使用例を示す。

```cpp
    //  example/module_cmake/main.cpp 1

    import math;        // モジュールのインポート
    import type_traits; // モジュールのインポート

    #include <iostream>  // これまで同様のインクルード。stdのモジュール化はC++23から

    void f(int a, int b)
    {
        std::cout << "Add: " << math::add(a, b) << std::endl;
        std::cout << "Multiply: " << math::multiply(a, b) << std::endl;

        std::cout << std::boolalpha << type_traits::is_void<void>() << std::endl;
        std::cout << std::boolalpha << type_traits::is_void_v<decltype(a)> << std::endl;
    }
```

これらにより、モジュールは依存関係の管理、名前空間の分離、ビルド時間の短縮を実現し、
大規模プロジェクトでの保守性向上に貢献する。
が、一方ではC++のモジュールに対応してるビルドツールを使用することが望ましい。

### 15.10.3 ラムダ式 <a id="SS_15_10_3"></a>
ラムダ式に関する言葉の定義と例を示す。

* ラムダ式とは、その場で関数オブジェクトを定義する式。
* クロージャ(オブジェクト)とは、ラムダ式から生成された関数オブジェクト。
* クロージャ型とは、クロージャオブジェクトの型。
* キャプチャとは、ラムダ式外部の変数をラムダ式内にコピーかリファレンスとして定義する機能。
* ラムダ式からキャプチャできるのは、ラムダ式から可視である自動変数と仮引数(thisを含む)。
* [constexprラムダ](core_lang_spec.md#SS_15_5_9)とはクロージャ型の[constexprインスタンス](core_lang_spec.md#SS_15_5_6)。
* [ジェネリックラムダ](core_lang_spec.md#SS_15_11_6)とは、C++11のラムダ式を拡張して、
  パラメータにautoを使用(型推測)できるようにした機能。

```cpp
    //  example/core_lang_spec/lambda.cpp 10

    auto a = 0;

    // closureがクロージャ。それを初期化する式がラムダ式
    // [a = a]がキャプチャ
    // [a = a]内の右辺aは上記で定義されたa
    // [a = a]内の左辺aは右辺aで初期化された変数。ラムダ式内で使用されるaは左辺a。
    auto closure = [a = a](int32_t b) noexcept { return a + b; };

    auto ret = closure(3);  // クロージャの実行

    // g_closureはジェネリックラムダ
    auto g_closure = [](auto t0, auto t1) { return t0 + t1; };

    auto i = g_closure(1, 2);                                // t0、t1はint
    auto s = g_closure(std::string{"1"}, std::string{"2"});  // t0、t1はstd::string
```

#### 15.10.3.1 クロージャ <a id="SS_15_10_3_1"></a>
「[ラムダ式](core_lang_spec.md#SS_15_10_3)」を参照せよ。

#### 15.10.3.2 クロージャ型 <a id="SS_15_10_3_2"></a>
「[ラムダ式](core_lang_spec.md#SS_15_10_3)」を参照せよ。

#### 15.10.3.3 一時的ラムダ <a id="SS_15_10_3_3"></a>
一時的ラムダ(transient lambda)とは下記のような使い方をするラムダ式指す慣用用語である。

複雑な初期化を必要とするconstオブジェクトの生成をするような場合に有用なテクニックである。

```cpp
    //  example/core_lang_spec/transient_lambda_ut.cpp 9

    std::vector<int> vec{1, 2, 3};

    // ラムダ式を即時実行するために () を追加
    auto const vec_act = [&vec = vec]() {
        using arg_type = std::remove_reference_t<decltype(vec)>;
        arg_type temp;
        for (auto val : vec) {
            temp.push_back(val * 2);
        }
        return temp;  // 変更後のベクターを返す
    }();

    std::vector<int> const vec_exp{2, 4, 6};

    ASSERT_EQ(vec_act, vec_exp);
```

#### 15.10.3.4 transient lambda <a id="SS_15_10_3_4"></a>
「[一時的ラムダ](core_lang_spec.md#SS_15_10_3_3)」を参照せよ。


### 15.10.4 指示付き初期化 <a id="SS_15_10_4"></a>
指示付き初期化(designated initialization)とは、C++20から導入されたシンタックスであり、
構造体やクラスのメンバを明示的に指定して初期化できるようにする機能である。
この構文により、コードの可読性と安全性が向上し、初期化漏れや順序の誤りを防ぐことができる。

まずは、この機能を有効に使えるクラス例を以下に示す。

```cpp
    //  example/core_lang_spec20/designated_init_ut.cpp 11

    struct Point {
        int  x;
        int  y;
        bool operator==(Point const& rhs) const noexcept = default;
    };

    class Circl {
    public:
        Circl(Point center, uint32_t radius = 1U) : center_{center}, radius_{radius} {}

        std::string to_string()
        {
            std::ostringstream oss;

            oss << "center x:" << center_.x << " y:" << center_.y << " radius:" << radius_;
            return oss.str();
        }

        bool operator==(Circl const& rhs) const noexcept = default;

    private:
        Point const center_;
        uint32_t    radius_;
    };
```
```cpp
    //  example/core_lang_spec20/designated_init_ut.cpp 41

    struct Point p0 {
        10, 20
    };
    struct Point p1 {
        .x = 10, .y = 20
    };  // x、yを明示できるため、可読性向上が見込める

    ASSERT_EQ(p0, p1);

    Circl circl_0{p1};  // 中心: 10, 20     半径:1 の円
    ASSERT_EQ("center x:10 y:20 radius:1", circl_0.to_string());

    Circl circl_1{{10, 20}};  // circl_2に比べると可読性に劣る
    ASSERT_EQ(circl_0, circl_1);
    ASSERT_EQ("center x:10 y:20 radius:1", circl_1.to_string());

    Circl circl_2{{.x = 10, .y = 20}};  // x、yを明示できるため、可読性向上が見込める
    ASSERT_EQ(circl_0, circl_2);
    ASSERT_EQ("center x:10 y:20 radius:1", circl_2.to_string());
```

下記に示すように、[Polymorphic Memory Resource(pmr)](stdlib_and_concepts.md#SS_16_7)のpool_resourceの初期化には、
この機能を使うと可読性の改善が期待できる。

```cpp
    //  example/core_lang_spec20/designated_init_ut.cpp 68

    std::pmr::unsynchronized_pool_resource pool_resource(
        std::pmr::pool_options{
            .max_blocks_per_chunk        = 10,   // チャンクあたりの最大ブロック数
            .largest_required_pool_block = 1024  // 最大ブロックサイズ
        },
        std::pmr::new_delete_resource()  // フォールバックリソース
    );

    std::pmr::vector<int> vec{&pool_resource};  // pmrを使用するベクタの定義
```

指示付き初期化を使わない以下のコード例と上記を比べれば可読性の改善に議論の余地はないだろう。

```cpp
    //  example/core_lang_spec20/designated_init_ut.cpp 83

    // 指示付き初期化を使わずにstd::pmr::unsynchronized_pool_resourceの初期化
    std::pmr::unsynchronized_pool_resource pool_resource(
        std::pmr::pool_options{
            10,   // チャンクあたりの最大ブロック数
            1024  // 最大ブロックサイズ
        },
        std::pmr::new_delete_resource()  // フォールバックリソース
    );

    std::pmr::vector<int> vec{&pool_resource};  // pmrを使用するベクタの定義
```

## 15.11 テンプレートと型推論 <a id="SS_15_11"></a>
### 15.11.1 SFINAE <a id="SS_15_11_1"></a>
[SFINAE](https://cpprefjp.github.io/lang/cpp11/sfinae_expressions.html)
(Substitution Failure Is Not An Errorの略称、スフィネェと読む)とは、
「テンプレートのパラメータ置き換えに失敗した([ill-formed](core_lang_spec.md#SS_15_14_1)になった)際に、
即時にコンパイルエラーとはせず、置き換えに失敗したテンプレートを
[name lookup](core_lang_spec.md#SS_15_12_2)の候補から除外する」
という言語機能である。

### 15.11.2 メタ関数 <a id="SS_15_11_2"></a>
メタ関数とは、型を引数として型または値を返すテンプレートのことを指す。
通常の関数が実行時に値を返すのに対し、メタ関数はコンパイル時に型情報を生成または変換する。
主要なメタ関数は標準ライブラリの[type_traits](stdlib_and_concepts.md#SS_16_2)で定義されている。

### 15.11.3 コンセプト <a id="SS_15_11_3"></a>
C++17までのテンプレートには以下のような問題があった。

* [SFINAE](core_lang_spec.md#SS_15_11_1)による制約が複雑  
  テンプレートの制約を行うために、
  std::enable_ifやの仕組みを使う必要があり、コードが非常に複雑で難読になりがちだった。
* エラーメッセージが不明瞭  
  テンプレートのパラメータが不適切な型だった場合に、
  コンパイルエラーのメッセージが非常にわかりにくく、問題の原因を特定するのが困難だった。
* テンプレートの適用範囲が不明確  
  テンプレートの使用可能な型の範囲がドキュメントやコメントでしか表現されず、
  明確な制約がコードに反映されていなかったため、コードの意図が伝わりづらい。
* 部分特殊化やオーバーロードによる冗長性  
  特定の型に対するテンプレートの処理を制限するために、
  部分特殊化やテンプレートオーバーロードを行うことが多く、コードが冗長になりがちだった。

C++20から導入された「コンセプト(concepts)」は、
テンプレートパラメータを制約する機能である。
この機能を使用することで、以下のようなプログラミングでのメリットが得られる。

* テンプレートの制約を明確に定義できる  
  コンセプトを使うことで、テンプレートパラメータが満たすべき条件を宣言的に記述できるため、
  コードの意図が明確にできる。
* コンパイルエラーがわかりやすくなる  
  コンセプトを使用すると、テンプレートの適用範囲外の型に対して、
  より具体的でわかりやすいエラーメッセージが表示される。
* コードの可読性が向上する  
  コンセプトを利用することで、
  テンプレート関数やクラスのインターフェースが明確になり、可読性が向上する。

```cpp
    //  example/core_lang_spec/concept_ut.cpp 12

    // SFINAEを使用したc++17スタイル
    template <typename T, typename = typename std::enable_if<std::is_arithmetic<T>::value>::type>
    T add(T a, T b)
    {
        return a + b;
    }

    //  example/core_lang_spec/concept_ut.cpp 24

    ASSERT_EQ(add(10, 20), 30);     // int型
    ASSERT_EQ(add(1.5, 2.5), 4.0);  // double型

    auto str1 = std::string{"Hello, "};
    auto str2 = std::string{"World!"};
    // add(str1, str2);  // これを試すとコンパイルエラー
    // concept_ut.cpp:10:3: note: candidate: ‘template<class T, class> T
    // {anonymous}::old_style::add(T, T)’
    //    10 | T add(T a, T b) {
    //       |   ^~~
    // concept_ut.cpp:10:3: note:   template argument deduction/substitution failed:
    // concept_ut.cpp:9:22: error: no type named ‘type’ in ‘struct std::enable_if<false, void>’
    //     9 | template<typename T, typename = typename
    //     std::enable_if<std::is_arithmetic<T>::value>::type>
    //       |                      ^~~~~~~~
    // エラーメッセージがわかりずらい
```

```cpp
    //  example/core_lang_spec/concept_ut.cpp 49

    // コンセプトを使用したC++20スタイル
    template <typename T>
    concept Arithmetic = std::is_arithmetic_v<T>;

    template <Arithmetic T>
    T add(T a, T b)
    {
        return a + b;
    }

    //  example/core_lang_spec/concept_ut.cpp 64

    ASSERT_EQ(add(10, 20), 30);     // int型
    ASSERT_EQ(add(1.5, 2.5), 4.0);  // double型

    auto str1 = std::string{"Hello, "};
    auto str2 = std::string{"World!"};
    // add(str1, str2);  // これを試すとコンパイルエラー
    // concept_ut.cpp:36:27: note: the expression ‘is_arithmetic_v<T> [with T =
    // std::basic_string<char, std
    // ::char_traits<char>, std::allocator<char> >]’ evaluated to ‘false’
    //    36 | concept Arithmetic = std::is_arithmetic_v<T>;
    //       |                      ~~~~~^~~~~~~~~~~~~~~~~~
    // ↑  エラーメッセージがわかりよい。テンプレートTがコンセプトfalseとなる
```

以下はテンプレートパラメータの制約にstatic_assertを使用した例である。

```cpp
    //  example/core_lang_spec/concept_ut.cpp 85

    // 制約のためにstatic_assertを使用したC++17スタイル
    template <typename FLOAT_0, typename FLOAT_1>
    bool is_equal(FLOAT_0 lhs, FLOAT_1 rhs) noexcept
    {
        static_assert(std::is_floating_point_v<FLOAT_0>, "FLOAT_0 shoud be float or double.");
        static_assert(std::is_same_v<FLOAT_0, FLOAT_1>, "FLOAT_0 and FLOAT_1 shoud be a same type.");

        return std::abs(lhs - rhs) <= std::numeric_limits<FLOAT_0>::epsilon();
    }
```

以上の関数テンプレートをコンセプトを使用して改善した例である。

```cpp
    //  example/core_lang_spec/concept_ut.cpp 113

    // 標準コンセプト std::floating_point と std::same_as を使用
    template <std::floating_point FLOAT_0, std::same_as<FLOAT_0> FLOAT_1>
    bool is_equal(FLOAT_0 lhs, FLOAT_1 rhs) noexcept
    {
        return std::abs(lhs - rhs) <= std::numeric_limits<FLOAT_0>::epsilon();
    }
```

フレキシブルに制約を記述するためにrequiresを使用したコード例を下記する。

```cpp
    //  example/core_lang_spec/concept_ut.cpp 138

    #if __cplusplus >= 202002L  // c++20

    // requiresを使った関数テンプレートの制約
    template <typename FLOAT_0, typename FLOAT_1>
    requires std::floating_point<FLOAT_0> && std::same_as<FLOAT_0, FLOAT_1>
    bool is_equal(FLOAT_0 lhs, FLOAT_1 rhs) noexcept
    {
        return std::abs(lhs - rhs) <= std::numeric_limits<FLOAT_0>::epsilon();
    }

    #else  // c++17
    template <typename FLOAT_0, typename FLOAT_1>
    bool is_equal(FLOAT_0 lhs, FLOAT_1 rhs) noexcept
    {
        static_assert(std::is_same_v<FLOAT_0, FLOAT_1>);
        return std::abs(lhs - rhs) <= std::numeric_limits<FLOAT_0>::epsilon();
    }
    #endif

```

### 15.11.4 パラメータパック <a id="SS_15_11_4"></a>
パラメータパック(parameter pack)は、可変長テンプレート引数を表現するためにC++11で導入されたシンタックスである。
テンプレートの定義時に、任意個数のテンプレート引数または関数引数をまとめて受け取ることができる。

パラメータパックのシンタックスは以下のようなものである。

* `typename... Args` - テンプレートパラメータパック
* `Args... args` - 関数パラメータパック
* `args...` - パック展開（pack expansion）
* `sizeof...(args)` - パック内の要素数を取得

パラメータパックを使用した関数テンプレートは以下のように定義する。

```cpp
    //  example/core_lang_spec/template_ut.cpp 70

    void print(std::ostream& os) { os << std::endl; }

    template <typename HEAD, typename... TAIL>
    int print(std::ostream& os, HEAD head, TAIL... tail)
    {
        os << head;
        print(os, tail...);  // 残りの引数を再帰的に処理

        return 1 + sizeof...(tail);  // headの1個 + tailの個数 = 全パラメータ数
                                     // sizeof...(tail)はパック内の要素数
    }
```

以下の単体テストは上記の関数の使い方を示している。

```cpp
    //  example/core_lang_spec/template_ut.cpp 87

    std::stringstream os;

    auto parameter_pack_count = print(os, 1, "-", "c_str-", std::string{"std::string"});

    ASSERT_EQ("1-c_str-std::string\n", os.str());
    ASSERT_EQ(4, parameter_pack_count);
```


### 15.11.5 畳み込み式 <a id="SS_15_11_5"></a>
畳み式(fold expression)とは、C++17から導入された新機能であり、
可変引数テンプレートのパラメータパックに対して二項演算を累積的に行うためのものである。

畳み込み式のシンタックスの使用は下記のようなものである。

```
( pack op ... )          // (1) 単項右畳み込み
( ... op pack )          // (2) 単項左畳み込み
( pack op ... op init )  // (3) 二項右畳み込み
( init op ... op pack )  // (4) 二項左畳み込み
```

1. 単項右畳み込み

```cpp
    //  example/core_lang_spec/flold_expression_ut.cpp 9

    namespace cpp14_style {  // c++14までのスタイル
    template <typename T>
    constexpr bool all_true(T arg)
    {
        return arg;
    }
    template <typename T, typename... Args>
    constexpr bool all_true(T arg, Args... args)
    {
        return arg && all_true(args...);
    }
    }  // namespace cpp14_style

    namespace cpp17_style {  // 畳み込み式を使用したスタイル
    template <typename... Ts>
    constexpr bool all_true(Ts... args)
    {
        return (args && ...);  // 単項右畳み込み
    }
    }  // namespace cpp17_style

    static_assert(cpp14_style::all_true(true, true, true));
    static_assert(cpp17_style::all_true(true, true, true));
```

2. 単項左畳み込み

```cpp
    //  example/core_lang_spec/flold_expression_ut.cpp 36
    namespace cpp14_style {  // c++14までのスタイル
    template <typename T>
    constexpr bool any_true(T arg)
    {
        return arg;
    }
    template <typename T, typename... Args>
    constexpr bool any_true(T arg, Args... args)
    {
        return arg || any_true(args...);
    }
    }  // namespace cpp14_style

    namespace cpp17_style {  // 畳み込み式を使用したスタイル
    template <typename... Ts>
    constexpr bool any_true(Ts... args)
    {
        return (... || args);  // 単項左畳み込み
    }
    }  // namespace cpp17_style
    static_assert(cpp14_style::any_true(false, false, true));
    static_assert(cpp17_style::any_true(false, false, true));
```

3. 二項右畳み込み

```cpp
    //  example/core_lang_spec/flold_expression_ut.cpp 61

    namespace cpp14_style {  // c++14までのスタイル
    template <typename T>
    constexpr int sum(T arg)
    {
        return arg;
    }
    template <typename T, typename... Args>
    constexpr int sum(T arg, Args... args)
    {
        return arg + sum(args...);
    }

    }  // namespace cpp14_style

    namespace cpp17_style {  // 畳み込み式を使用したスタイル
    template <typename... Ts>
    constexpr int sum(Ts... args)
    {
        return (args + ... + 0);  // 二項右畳み込み (初期値: 0)
    }
    }  // namespace cpp17_style

    static_assert(cpp14_style::sum(1, 2, 3));
    static_assert(cpp17_style::sum(1, 2, 3));
```

4. 二項左畳み込み

```cpp
    //  example/core_lang_spec/flold_expression_ut.cpp 89

    namespace cpp14_style {  // c++14までのスタイル
    template <typename T>
    constexpr int product(T arg)
    {
        return arg;
    }
    template <typename T, typename... Args>
    constexpr int product(T arg, Args... args)
    {
        return arg * product(args...);
    }
    }  // namespace cpp14_style

    namespace cpp17_style {  // 畳み込み式を使用したスタイル
    template <typename... Ts>
    constexpr int product(Ts... args)
    {
        return (1 * ... * args);  // 二項左畳み込み (初期値: 1)
    }
    }  // namespace cpp17_style

    static_assert(cpp14_style::product(2, 3, 4));
    static_assert(cpp17_style::product(2, 3, 4));
```

上記したような単純な例では、畳み込み式の効果はわかりづらいため、
もっと複雑なで読解が困難な再帰構造を持ったコードを以下に示す。

```cpp
    //  example/core_lang_spec/flold_expression_ut.cpp 117
    template <typename T, typename U, typename... Us>
    struct is_same_some_of {
        static constexpr bool value{std::is_same_v<T, U> ? true : is_same_some_of<T, Us...>::value};
    };

    template <typename T, typename U>
    struct is_same_some_of<T, U> {
        static constexpr bool value{std::is_same_v<T, U>};
    };
```
```cpp
    //  example/core_lang_spec/flold_expression_ut.cpp 128

    static_assert(is_same_some_of<int, int, double, char>::value);
    static_assert(!is_same_some_of<int, double, char>::value);
    static_assert(is_same_some_of<std::string, std::string, int>::value);
```

畳み込み式を使うことで、この問題をある程度緩和したコードを下記する。

```cpp
    //  example/core_lang_spec/flold_expression_ut.cpp 140
    template <typename T, typename U, typename... Us>
    struct is_same_some_of {
        static constexpr bool value = (std::is_same_v<T, U> || ... || std::is_same_v<T, Us>);
    };
```
```cpp
    //  example/core_lang_spec/flold_expression_ut.cpp 146

    static_assert(is_same_some_of<int, int, double, char>::value);
    static_assert(!is_same_some_of<int, double, char>::value);
    static_assert(is_same_some_of<std::string, std::string, int>::value);
```

### 15.11.6 ジェネリックラムダ <a id="SS_15_11_6"></a>
ジェネリックラムダとは、C++11のラムダ式のパラメータの型にautoを指定できるようにした機能で、
C++14で導入された。

この機能により関数の中で関数テンプレートと同等のものが定義できるようになった。

ジェネリックラムダで定義されたクロージャは、通常のラムダと同様にオブジェクトであるため、
下記のように使用することもできる便利な記法である。

```cpp
    //  example/core_lang_spec/generic_lambda_ut.cpp 4

    template <typename PUTTO>
    void f(PUTTO&& p)
    {
        p(1);
        p(2.71);
        p("str");
    }

    TEST(Template, generic_lambda)
    {
        std::ostringstream oss;

        f([&oss](auto const& elem) { oss << elem << std::endl; });

        ASSERT_EQ("1\n2.71\nstr\n", oss.str());
    }
```

なお、上記のジェネリックラムダは下記クラスのインスタンスの動きと同じである。

```cpp
    //  example/core_lang_spec/generic_lambda_ut.cpp 23

    class Closure {
    public:
        Closure(std::ostream& os) : os_(os) {}

        template <typename T>
        void operator()(T&& t)
        {
            os_ << t << std::endl;
        }

    private:
        std::ostream& os_;
    };

    TEST(Template, generic_lambda_like)
    {
        std::ostringstream oss;

        Closure closure(oss);
        f(closure);

        ASSERT_EQ("1\n2.71\nstr\n", oss.str());
    }
```

### 15.11.7 クラステンプレートのテンプレート引数の型推論 <a id="SS_15_11_7"></a>
C++17から、
「コンストラクタに渡される値によって、クラステンプレートのテンプレート引数を推論する」
機能が導入された。

この機能がないC++14までは以下のように記述する必要があった。

```cpp
    //  example/core_lang_spec/template_ut.cpp 14

    auto a = std::vector<int>{1, 2, 3};

    static_assert(std::is_same_v<decltype(a), std::vector<int>>);
```

これに対して、この機能により、以下のようにシンプルに記述できるようになった。

```cpp
    //  example/core_lang_spec/template_ut.cpp 25

    auto a = std::vector{1, 2, 3};

    static_assert(std::is_same_v<decltype(a), std::vector<int>>);  // テンプレート引数がintと推論
```

### 15.11.8 CTAD(Class Template Argument Deduction) <a id="SS_15_11_8"></a>
CTAD（Class Template Argument Deduction、クラステンプレート実引数推論）は、C++17で導入された機能である。
この機能により、クラステンプレートのインスタンス化時にテンプレート引数を明示的に指定せず、
コンストラクタの引数から自動的に型を推論できるようになる。

```cpp
    //  example/core_lang_spec/template_ut.cpp 104

    // C++17以前
    std::vector<int> v1{1, 2, 3};

    // C++17以降（CTADにより型引数を省略可能）
    std::vector v2{1, 2, 3};                                       // std::vector<int> と推論される
    static_assert(std::is_same_v<decltype(v2)::value_type, int>);  // v2のvalue_typeはintであることの確認

    std::vector v3{1.0, 2.0};                                         // std::vector<double> と推論される
    static_assert(std::is_same_v<decltype(v3)::value_type, double>);  // v3のvalue_typeはintであることの確認
```

クラステンプレートの型推論が不十分な場合、[テンプレートの型推論ガイド](core_lang_spec.md#SS_15_11_9)を追加することにより、
型推論を強化することができる。


### 15.11.9 テンプレートの型推論ガイド <a id="SS_15_11_9"></a>
[CTAD(Class Template Argument Deduction)](core_lang_spec.md#SS_15_11_8)による型推論をカスタマイズするために、型推論ガイドを定義できる。
特にコンストラクタがテンプレートである場合など、暗黙の型推論では不十分な場合に有用である。

```cpp
    //  example/core_lang_spec/deduction_guide_ut.cpp 8

    template <typename T>  // Tが整数型の場合、暗黙の型変換を許可
    struct S {
        // T が整数型でない場合に有効なコンストラクタ
        template <typename U = T, std::enable_if_t<!std::is_integral_v<U>>* = nullptr>
        explicit S(U x) : value{x}
        {
        }

        // T が整数型の場合に有効な非explicitコンストラクタ
        template <typename U = T, std::enable_if_t<std::is_integral_v<U>>* = nullptr>
        S(U x) : value{x}
        {
        }

        T value;
    };

```

上記のクラステンプレートは、型推論ガイドがない場合、コンストラクタがテンプレートであるため、
[CTAD(Class Template Argument Deduction)](core_lang_spec.md#SS_15_11_8)による型推論ができない。
そのため、以下のように明示的にテンプレート引数を指定する必要がある。

```cpp
    //  example/core_lang_spec/deduction_guide_ut.cpp 31

    // 型推論ガイドがないため、下記はコンパイルできない
    // S s1{42};   // エラー: テンプレート引数を推論できない
    // S s2{1.0};  // エラー: テンプレート引数を推論できない

    // 上記の問題を回避するためには型推論ガイドを定義するか、テンプレート引数を指定しなければならない
    S<int>    s1{42};   // 明示的にテンプレート引数を指定
    S<double> s2{1.0};  // 明示的にテンプレート引数を指定
```

以上に示したクラステンプレートに以下の型推論ガイドを追加することにより、
テンプレート引数を型推論できるようになる。

```cpp
    //  example/core_lang_spec/deduction_guide_ut.cpp 44

    template <typename T>
    S(T) -> S<T>;
```
```cpp
    //  example/core_lang_spec/deduction_guide_ut.cpp 52

    S s1{42};   // 推論ガイドの効果
    S s2{1.0};  // 推論ガイドの効果
    S s3 = 42;  // OK: S<int>のコンストラクタが非explicitのため、暗黙の変換が可能
    // S    s4 = 1.0;  // S<double>のコンストラクタがexplicitであるため、暗黙の変換不可
```

多くの場合、コンパイラは暗黙の型推論ガイドを生成するため、明示的に型推論ガイドを書く必要はない。
明示的な型推論ガイドが必要なのは、 上記の例のようにコンストラクタがテンプレートである場合や、
特殊な推論ルールが必要な場合である。

### 15.11.10 変数テンプレート <a id="SS_15_11_10"></a>
変数テンプレートとは、下記のコード示したような機能である。

```cpp
    //  example/core_lang_spec/template_ut.cpp 33

    template <typename T>
    struct is_void {
        static constexpr bool value = false;
    };

    template <>
    struct is_void<void> {
        static constexpr bool value = true;
    };

    static_assert(is_void<void>::value);
    static_assert(!is_void<int>::value);
    // 以上はC++14以前のスタイル

    // 以下はC++17から導入された
    template <typename T>
    constexpr bool is_void_v = is_void<T>::value;

    static_assert(is_void_v<void>);
    static_assert(!is_void_v<int>);
```

なお、変数テンプレートはconstexprと定義されるが、
「定数テンプレート」ではなく変数テンプレートである。


### 15.11.11 エイリアステンプレート <a id="SS_15_11_11"></a>
エイリアステンプレート(alias templates)とはC++11から導入され、
下記のコード例で示したようにテンプレートによって型の別名を定義する機能である。

```cpp
    //  example/core_lang_spec/template_ut.cpp 57

    using IntVector = std::vector<int>;  // std::vector<int> のエイリアスを定義

    template <typename T>  //エイリアステンプレートを定義
    using Vec = std::vector<T>;

    static_assert(std::is_same_v<IntVector, Vec<int>>);  // Vec<int> == std::vector<int>
```

### 15.11.12 constexpr if文 <a id="SS_15_11_12"></a>
C++17で導入された[constexpr if文](https://cpprefjp.github.io/lang/cpp17/if_constexpr.html)とは、
文を条件付きコンパイルすることができるようにするための制御構文である。

まずは、この構文を使用しない例を示す。

```cpp
    //  example/core_lang_spec/constexpr_if_ut.cpp 9

    // 配列のサイズ
    template <typename T>
    auto Length(T const&) -> std::enable_if_t<std::is_array_v<T>, size_t>
    {
        return std::extent_v<T>;
    }

    // コンテナのサイズ
    template <typename T>
    auto Length(T const& t) -> decltype(t.size())
    {
        return t.size();
    }

    // その他のサイズ
    size_t Length(...) { return 0; }
```
```cpp
    //  example/core_lang_spec/constexpr_if_ut.cpp 31

    uint32_t a[5];
    auto     v = std::vector{0, 1, 2};
    struct SizeTest {
    } t;

    ASSERT_EQ(5, Length(a));
    ASSERT_EQ(3, Length(v));
    ASSERT_EQ(0, Length(t));

    // C++17で、Lengthと同様の機能の関数テンプレートがSTLに追加された
    ASSERT_EQ(std::size(a), Length(a));
    ASSERT_EQ(std::size(v), Length(v));
```

このような場合、[SFINAE](core_lang_spec.md#SS_15_11_1)によるオーバーロードが必須であったが、
この文を使用することで、下記のようにオーバーロードを使用せずに記述できるため、
条件分岐の可読性の向上が見込める。

```cpp
    //  example/core_lang_spec/constexpr_if_ut.cpp 52

    struct helper {
        template <typename T>
        auto operator()(T const& t) -> decltype(t.size());
    };

    template <typename T>
    size_t Length(T const& t)
    {
        if constexpr (std::is_array_v<T>) {                  // Tが配列の場合、
                                                             // そうでない場合、他の条件のブロックはコンパイル対象外
            return std::extent_v<T>;
        }
        else if constexpr (std::is_invocable_v<helper, T>) { // T::size()が呼び出せる場合、
                                                             // そうでない場合、他の条件のブロックはコンパイル対象外
            return t.size();
        }
        else {                                               // Tが配列でなく且つ、T::size()が呼び出せない場合、
                                                             // 他の条件のブロックはコンパイル対象外
            return 0;
        }
    }
```

この構文は[パラメータパック](core_lang_spec.md#SS_15_11_4)の展開においても有用な場合がある。

```cpp
    //  example/core_lang_spec/constexpr_if_ut.cpp 95

    // テンプレートパラメータで与えられた型のsizeofの値が最も大きな値を返す。
    template <typename HEAD>
    constexpr size_t MaxSizeof()
    {
        return sizeof(HEAD);
    }

    template <typename HEAD, typename T, typename... TAILS>
    constexpr size_t MaxSizeof()
    {
        return std::max(sizeof(HEAD), MaxSizeof<T, TAILS...>());
    }
```
```cpp
    //  example/core_lang_spec/constexpr_if_ut.cpp 113

    static_assert(4 == (MaxSizeof<int8_t, int16_t, int32_t>()));
    static_assert(4 == (MaxSizeof<int32_t, int16_t, int8_t>()));
    static_assert(sizeof(std::string) == MaxSizeof<int32_t, int16_t, int8_t, std::string>());
```

C++14までの構文を使用する場合、
上記のようなオーバーロードとリカーシブコールの組み合わせが必要であったが、
constexpr ifを使用することで、やや単純に記述できる。

```cpp
    //  example/core_lang_spec/constexpr_if_ut.cpp 125

    // テンプレートパラメータで与えられた型のsizeofの値が最も大きな値を返す。
    template <typename HEAD, typename... TAILS>
    constexpr size_t MaxSizeof()
    {
        if constexpr (sizeof...(TAILS) == 0) {  // TAILSが存在しない場合
            return sizeof(HEAD);
        }
        else {
            return std::max(sizeof(HEAD), MaxSizeof<TAILS...>());
        }
    }
```

### 15.11.13 autoパラメータによる関数テンプレートの簡易定義 <a id="SS_15_11_13"></a>
この機能は、C++20から導入された。
下記のコードで示すように簡易的に関数テンプレートを定義するための機能である。

```cpp
    //  example/core_lang_spec20/abbreviated_func_template_ut.cpp 11

    auto add(auto lhs, auto rhs)  // c++20で導入された記法
    {
        return lhs + rhs;
    }
```
```cpp
    //  example/core_lang_spec20/abbreviated_func_template_ut.cpp 21

    ASSERT_EQ(add(1, 2), 3);

    ASSERT_DOUBLE_EQ(add(1.5, 2.5), 4.0);

    using namespace std::literals::string_literals;

    ASSERT_EQ(add("hello"s, "world"s), "helloworld"s);
```

### 15.11.14 auto <a id="SS_15_11_14"></a>
autoは、C++11で導入された型推論キーワードである。変数宣言時に明示的な型指定を省略し、
初期化式からコンパイラが型を自動的に推定する。 これにより、複雑な型やテンプレート使用時の記述が簡潔になり、
可読性と保守性が向上する。
コード例については、[decltype](core_lang_spec.md#SS_15_11_15)を参照せよ。

### 15.11.15 decltype <a id="SS_15_11_15"></a>
decltypeはオペランドに[expression](core_lang_spec.md#SS_15_7_1)を取り、その型を算出する機能である。
下記のコードにあるようなautoの機能との微妙な差に気を付ける必要がある。

```cpp
    //  example/core_lang_spec/decltype_ut.cpp 13

    int32_t  x{3};
    int32_t& r{x};

    auto        a = r;  // aの型はint32_t
    decltype(r) b = r;  // bの型はint32_t&

    // std::is_sameはオペランドの型が同じか否かを返すメタ関数
    static_assert(std::is_same_v<decltype(a), int>);
    static_assert(std::is_same_v<decltype(b), int&>);
```

decltypeは、テンプレートプログラミングに多用されるが、
クロージャ型(「[ラムダ式](core_lang_spec.md#SS_15_10_3)」参照)
のような記述不可能な型をオブジェクトから算出できるため、
下記例のような場合にも有用である。

```cpp
    //  example/core_lang_spec/decltype_ut.cpp 28

    //  本来ならばA::dataは、
    //      * A::Aでメモリ割り当て
    //      * A::~Aでメモリ解放
    //  すべきだが、何らかの理由でそれが出来ないとする
    struct A {
        size_t   len;
        uint8_t* data;
    };

    void do_something(size_t len)
    {
        auto deallocate = [](A* p) {
            delete[](p->data);
            delete p;
        };

        auto a_ptr = std::unique_ptr<A, decltype(deallocate)>{new A, deallocate};

        a_ptr->len  = len;
        a_ptr->data = new uint8_t[10];

        // ...
        // do something for a_ptr
        // ...

        // a_ptrによるメモリの自動解放
    }
```

### 15.11.16 decltype(auto) <a id="SS_15_11_16"></a>
decltype(auto)はC++14から導入されたdecltypeの類似機能である。

auto、decltype、decltype(auto)では、以下に示す通りリファレンスの扱いが異なることに注意する必要がある。

```cpp
    //  example/core_lang_spec/decltype_ut.cpp 63

    int32_t  x{3};
    int32_t& r{x};

    auto           a = r;  // aの型はint32_t
    decltype(r)    b = r;  // bの型はint32_t&
    decltype(auto) c = r;  // cの型はint32_t&   C++14からサポート
                           // decltype(auto)は、decltypeに右辺の式を与えるための構文

    // std::is_sameはオペランドの型が同じか否かを返すメタ関数
    static_assert(std::is_same_v<decltype(a), int>);
    static_assert(std::is_same_v<decltype(b), int&>);
    static_assert(std::is_same_v<decltype(c), int&>);
```

### 15.11.17 戻り値型を後置する関数宣言 <a id="SS_15_11_17"></a>
関数の戻り値型後置構文(trailing-return-type構文)は戻り値型をプレースホルダ(auto)にして、
実際の型を->で示して型推論させるシンタックスを指す。実際には関数テンプレートで使用されることが多い。
コード例を以下に示す。

```cpp
    //  example/core_lang_spec/decltype_ut.cpp 82

    template <typename T, typename U>
    auto add(T a, U b) -> decltype(a + b)
    {
        return a + b;
    }

    static_assert(std::is_same_v<decltype(add(1, 2)), int>);         // addの戻り値型はintに型推論
    static_assert(std::is_same_v<decltype(add(1u, 2u)), uint32_t>);  // addの戻り値型はintに型推論
    static_assert(std::is_same_v<decltype(add(std::string{"str"}, "2")),
                                 std::string>);  // addの戻り値型はstd::stringに型推論
```

この構文をC++11から導入された理由は以下のコードを見れば明らかだろう。

```cpp
    //  example/core_lang_spec/decltype_ut.cpp 97

    template <typename T, typename U>  // 戻り値型を後置する関数宣言
    decltype(std::declval<T>() + std::declval<T>()) add(T a, U b)
    {
        return a + b;
    }

    static_assert(std::is_same_v<decltype(add(1, 2)), int>);         // addの戻り値型はintに型推論
    static_assert(std::is_same_v<decltype(add(1u, 2u)), uint32_t>);  // addの戻り値型はintに型推論
    static_assert(std::is_same_v<decltype(add(std::string{"str"}, "2")),
                                 std::string>);  // addの戻り値型はstd::stringに型推論
```

### 15.11.18 関数の戻り値型auto <a id="SS_15_11_18"></a>
C++14から導入された機能で、関数の戻り値の型をautoキーワードで宣言することで、
コンパイラがreturn文から自動的に型を推論してくれる機能である。
これにより、複雑な型の戻り値を持つ関数でも、より簡潔に記述できるようになる
(「[autoパラメータによる関数テンプレートの簡易定義](core_lang_spec.md#SS_15_11_13)」を参照)。

```cpp
    //  example/core_lang_spec/decltype_ut.cpp 114

    // 戻り値型autoが使えないと下記のような宣言が必要
    // std::vector<std::string> split(std::string_view str, char delimiter)
    auto split(std::string_view str, char delimiter)
    {
        std::vector<std::string> result;
        std::string              token;

        for (char ch : str) {
            if (ch == delimiter) {
                if (!token.empty()) {
                    result.emplace_back(std::move(token));
                }
            }
            else {
                token += ch;
            }
        }

        if (!token.empty()) {
            result.emplace_back(std::move(token));
        }

        return result;
    }
```
```cpp
    //  example/core_lang_spec/decltype_ut.cpp 144

    auto result = split("hello,world", ',');

    ASSERT_EQ(result.size(), 2);
    ASSERT_EQ(result[0], "hello");
    ASSERT_EQ(result[1], "world");
```

### 15.11.19 後置戻り値型auto <a id="SS_15_11_19"></a>
C++14から導入された[関数の戻り値型auto](core_lang_spec.md#SS_15_11_18)と似た、
関数の戻り値の型を関数本体の後に-> autoと書くことでができる機能である。
autoプレースホルダーとし、そのプレースホルダーを修飾することで、戻り値型の推論を補助できる。

```cpp
    //  example/core_lang_spec/decltype_ut.cpp 154

    int16_t gvalue = 1;

    auto getValue(int16_t a) -> auto& { return gvalue += a; }
```
```cpp
    //  example/core_lang_spec/decltype_ut.cpp 163

    auto           ret1 = getValue(10);
    decltype(auto) ret2 = getValue(0);

    ASSERT_EQ(ret1, 11);
    ASSERT_EQ(ret2, 11);

    ASSERT_EQ(gvalue, 11);
    ret1 += 1;
    ASSERT_EQ(gvalue, 11);

    ret2 += 1;
    ASSERT_EQ(gvalue, 12);
```

## 15.12 name lookupと継承構造 <a id="SS_15_12"></a>
ここではname lookupとそれに影響を与える名前空間について解説する。

### 15.12.1 ルックアップ <a id="SS_15_12_1"></a>
このドキュメントでのルックアップとは[name lookup](core_lang_spec.md#SS_15_12_2)を指す。

### 15.12.2 name lookup <a id="SS_15_12_2"></a>
[name lookup](https://en.cppreference.com/w/cpp/language/lookup)
とはソースコードで名前が検出された時に、その名前をその宣言と関連付けることである。
以下、name lookupの例を上げる。

下記のようなコードがあった場合、

```cpp
    //  example/core_lang_spec/name_lookup_ut.cpp 5

    namespace NS_LU {
    int f() noexcept { return 0; }
    }  // namespace NS_LU
```

以下のコードでの関数呼び出しf()のname lookupは、


```cpp
    //  example/core_lang_spec/name_lookup_ut.cpp 29

    NS_LU::f();
```

1. NS_LUをその前方で宣言された名前空間と関連付けする
2. f()呼び出しをその前方の名前空間NS_LUで宣言された関数fと関連付ける

という手順で行われる。

下記のようなコードがあった場合、

```cpp
    //  example/core_lang_spec/name_lookup_ut.cpp 11

    namespace NS_LU {
    bool g(int i) noexcept { return i < 0; }

    char g(std::string_view str) noexcept { return str[0]; }

    template <typename T, size_t N>
    size_t g(T const (&)[N]) noexcept
    {
        return N;
    }
```

以下のコードでの関数呼び出しg()のname lookupは、


```cpp
    //  example/core_lang_spec/name_lookup_ut.cpp 37
    int a[3]{1, 2, 3};
    NS_LU::g(a);
```

1. NS_LUをその前方で宣言された名前空間と関連付けする
2. 名前空間NS_LU内で宣言された複数のgを見つける
3. g()呼び出しを、
   すでに見つけたgの中からベストマッチしたg(T const (&)[N])と関連付ける

という手順で行われる。

下記のようなコードがあった場合、

```cpp
    //  example/core_lang_spec/name_lookup_ut.cpp 44

    // グローバル名前空間
    std::string ToString(int i) { return std::to_string(i) + " in Global"; }

    namespace NS_LU {
    struct X {
        int i;
    };

    std::string ToString(X const& x) { return std::to_string(x.i) + " in NS_LU"; }
    }  // namespace NS_LU

    namespace NS2 {
    std::string ToString(NS_LU::X const& x) { return std::to_string(x.i) + " in NS2"; }
    }  // namespace NS2
```

以下のコードでの関数呼び出しToString()のname lookupは、

```cpp
    //  example/core_lang_spec/name_lookup_ut.cpp 65

    auto x = NS_LU::X{1};

    ASSERT_EQ("1 in NS_LU", ToString(x));
```

1. ToString()呼び出しの引数xの型Xが名前空間NS_LUで定義されているため、
   ToStringを探索する名前空間にNS_LUを組み入れる(「[関連名前空間](core_lang_spec.md#SS_15_12_6)」参照)
2. ToString()呼び出しより前方で宣言されたグローバル名前空間とNS_LUの中から、
   複数のToStringの定義を見つける
3. ToString()呼び出しを、
   すでに見つけたToStringの中からベストマッチしたNS_LU::ToStringと関連付ける

という手順で行われる。


### 15.12.3 two phase name lookup <a id="SS_15_12_3"></a>
[two phase name lookup](https://en.cppreference.com/w/cpp/language/two-phase_lookup)
とはテンプレートをインスタンス化するときに使用される、下記のような2段階でのname lookupである。

1. テンプレート定義内でname lookupを行う(通常のname lookupと同じ)。
   この時、テンプレートパラメータに依存した名前
   ([dependent_name](https://en.cppreference.com/w/cpp/language/dependent_name))は
   name lookupの対象外となる(name lookupの対象が確定しないため)。
2. 1の後、テンプレートパラメータを展開した関数内で、
   [関連名前空間](core_lang_spec.md#SS_15_12_6)の宣言も含めたname lookupを行う。

以下の議論では、

* 上記1のname lookupを1st name lookup
* 上記2のname lookupを2nd name lookup

と呼ぶことにする。

下記のようなコードがあった場合、

```cpp
    //  example/core_lang_spec/two_phase_name_lookup_ut.cpp 5

    namespace NS_TPLU {
    struct X {
        int i;
    };
    }  // namespace NS_TPLU

    // グローバル名前空間
    inline std::string ToType(NS_TPLU::X const&) { return "X in global"; }
    inline std::string ToType(int const&) { return "int in global"; }

    // 再びNS_TPLU
    namespace NS_TPLU {

    std::string Header(long) { return "type:"; }  //  下記にもオーバーロードあり

    template <typename T>
    std::string ToType(T const&)  //  下記にもオーバーロードあり
    {
        return "unknown";
    }

    template <typename T>
    std::string TypeName(T const& t)  // オーバーロードなし
    {
        return Header(int{}) + ToType(t);
    }

    std::string Header(int) { return "TYPE:"; }  // 上記にもオーバーロードあり

    std::string ToType(X const&) { return "X"; }      // 上記にもオーバーロードあり
    std::string ToType(int const&) { return "int"; }  // 上記にもオーバーロードあり
    }  // namespace NS_TPLU
```

以下のコードでのTypeNameのインスタンス化に伴うname lookupは、

```cpp
    //  example/core_lang_spec/two_phase_name_lookup_ut.cpp 44

    auto x = NS_TPLU::X{1};

    ASSERT_EQ("type:X", TypeName(x));
```

1. TypeName()呼び出しの引数xの型Xが名前空間NS_TPLUで宣言されているため、
   NS_TPLUをTypeNameを探索する[関連名前空間](core_lang_spec.md#SS_15_12_6)にする。
2. TypeName()呼び出しより前方で宣言されたグローバル名前空間とNS_TPLUの中からTypeNameを見つける。
3. TypeNameは関数テンプレートであるためtwo phase lookupが以下のように行われる。
    1. TypeName内でのHeader(int{})の呼び出しは、1st name lookupにより、
       Header(long)の宣言と関連付けられる。
       Header(int)はHeader(long)よりもマッチ率が高い、
       TypeNameの定義より後方で宣言されているため、name lookupの対象外となる。
    2. TypeName内でのToType(t)の呼び出しに対しては、2nd name lookupが行われる。
       このためTypeName定義より前方で宣言されたグローバル名前空間と、
       tの型がNS_TPLU::Xであるため[関連名前空間](core_lang_spec.md#SS_15_12_6)となったNS_TPLUがname lookupの対象となるが、
       グローバル名前空間内のToTypeは、
       NS_TPLU内でTypeNameより前に宣言されたtemplate<> ToTypeによって[name-hiding](core_lang_spec.md#SS_15_12_9)が起こり、
       TypeNameからは非可視となるためname lookupの対象から外れる。
       このため、ToType(t)の呼び出しは、NS_TPLU::ToType(X const&)の宣言と関連付けられる。

という手順で行われる。

上と同じ定義、宣言がある場合の以下のコードでのTypeNameのインスタンス化に伴うname lookupは、

```cpp
    //  example/core_lang_spec/two_phase_name_lookup_ut.cpp 50

    ASSERT_EQ("type:unknown", NS_TPLU::TypeName(int{}));
```

1. NS_TPLUを名前空間と関連付けする
   (引数の型がintなのでNS_TPLUは[関連名前空間](core_lang_spec.md#SS_15_12_6)とならず、NS_TPLUを明示する必要がある)。
2. TypeName()呼び出しより前方で宣言されたNS_TPLUの中からTypeNameを見つける。
3. TypeNameは関数テンプレートであるためtwo phase lookupが以下のように行われる。
    1. TypeName内でのHeader(int{})の呼び出しは、1st name lookupにより、
       前例と同じ理由で、Header(long)の宣言と関連付けられる。
    2. TypeName内でのToType(t)の呼び出しに対しては、2nd name lookupが行われる。
       tの型がintであるためNS_TPLUは[関連名前空間](core_lang_spec.md#SS_15_12_6)とならず、通常のname lookupと同様に
       ToType(t)の呼び出し前方のグローバル名前空間とNS_TPLUがname lookupの対象になるが、
       グローバル名前空間内のToTypeは、
       NS_TPLU内でTypeNameより前に宣言されたtemplate<> ToTypeによって[name-hiding](core_lang_spec.md#SS_15_12_9)が起こり、
       TypeNameからは非可視となるためname lookupの対象から外れる。
       また、ToType(int const&)は、TypeNameの定義より後方で宣言されているため、
       name lookupの対象外となり、
       その結果、ToType(t)の呼び出しは、NS_TPLU内のtemplate<> ToTypeの宣言と関連付けられる。

という手順で行われる。

以上の理由から、先に示した例でのToTypeの戻り値は"X"となり、
後に示した例でのToTypeの戻り値は"unknown"となる。
これはtwo phase lookupの結果であり、
two phase lookupが実装されていないコンパイラ(こういったコンパイラは存在する)では、
結果が異なるため注意が必要である
(本ドキュメントではこのような問題をできる限り避けるために、
サンプルコードを[g++](glossary.md#SS_17_6_1)と[clang++](glossary.md#SS_17_6_2)でコンパイルしている)。

以下に、two phase lookupにまつわるさらに驚くべきコード例を紹介する。
上と同じ定義、宣言がある場合の以下のコードの動作を考える。

```cpp
    //  example/core_lang_spec/two_phase_name_lookup_ut.cpp 54

    ASSERT_EQ("type:long", NS_TPLU::TypeName(long{}));
```

NS_TPLU::TypeName(int{})のintをlongにしただけなので、この単体テストはパスしないが、
この単体テストコードの後(実際にはこのファイルのコンパイル単位の中のNS_TPLU内で、
且つtemplate<> ToTypeの宣言の後方であればどこでもよい)
に以下のコードを追加するとパスしてしまう。

```cpp
    //  example/core_lang_spec/two_phase_name_lookup_ut.cpp 61

    namespace NS_TPLU {
    template <>
    std::string ToType<long>(long const&)
    {
        return "long";
    }
    }  // namespace NS_TPLU
```

この理由は、関数テンプレート内での2nd name lookupで選択された名前が関数テンプレートであった場合、
その特殊化の検索範囲はコンパイル単位内になることがあるからである
([template_specialization](https://en.cppreference.com/w/cpp/language/template_specialization)
によるとこの動作は未定義のようだが、
[g++](glossary.md#SS_17_6_1)/[clang++](glossary.md#SS_17_6_2)両方ともこのコードを警告なしでコンパイルする)。

TypeName(long{})内でのtwo phase name lookupは、TypeName(int{})とほぼ同様に進み、
template<> ToTypeの宣言を探し出すが、
さらに前述したようにこのコンパイル単位のNS_TPLU内からその特殊化も探し出す。
その結果、ToType(t)の呼び出しは、NS_TPLU内のtemplate<> ToType\<long>の定義と関連付けられる。

以上の議論からわかる通り、関数テンプレートとその特殊化の組み合わせは、
そのインスタンス化箇所(この場合単体テストコード内)の後方から、
name lookupでバインドされる関数を変更することができるため、
極めて分かりづらいコードを生み出す。ここから、

* 関数テンプレートとその特殊化はソースコード上なるべく近い位置で宣言するべきである
* STL関数テンプレートの特殊化は行うべきではない

という教訓が得られる。

なお、関数とその関数オーバーロードのname lookupの対象は、呼び出し箇所前方の宣言のみであるため、
関数テンプレートToType(T const& t)の代わりに、関数ToType(...)を使うことで、
上記問題は回避可能である。

次に示す例は、一見2nd name lookupで関連付けされるように見える関数ToType(NS_TPLU2::Y const&)が、
実際には関連付けされないコードである。

```cpp
    //  example/core_lang_spec/two_phase_name_lookup_ut.cpp 71

    namespace NS_TPLU2 {
    struct Y {
        int i;
    };
    }  // namespace NS_TPLU2
```
```cpp
    //  example/core_lang_spec/two_phase_name_lookup_ut.cpp 79

    // global名前空間
    template <typename T>
    std::string ToType(T const&)
    {
        return "unknown";
    }

    template <typename T>
    std::string TypeName(T const& t)
    {
        return "type:" + ToType(t);
    }

    std::string ToType(NS_TPLU2::Y const&) { return "Y"; }
```

これは先に示したNS_TPLU::Xの例と極めて似ている。本質的な違いは、
TypeNameやToTypeがグローバル名前空間で宣言されていることのみである。
だが、下記の単体テストで示す通り、
TypeName内でのname lookupで関数オーバーライドToType(NS_TPLU2::Y const&)が選択されないのである。

```cpp
    //  example/core_lang_spec/two_phase_name_lookup_ut.cpp 100

    auto y = NS_TPLU2::Y{1};

    // ASSERT_EQ("type:Y", TypeName(y));
    ASSERT_EQ("type:unknown", TypeName(y));  // ToType(NS_TPLU2::Y const&)は使われない
```

ここまでの現象を正確に理解するには、
「two phase lookupの対象となる宣言」を下記のように、より厳密に認識する必要がある。

* TypeNameの中で行われる1st name lookupの対象となる宣言は下記の積集合である。
    * TypeNameと同じ名前空間内かグローバル名前空間内の宣言
    * TypeName定義位置より前方の宣言

* TypeNameの中で行われる2nd name lookupの対象となる宣言は下記の和集合である。
    * 1st name lookupで使われた宣言
    * TypeName呼び出しより前方にある[関連名前空間](core_lang_spec.md#SS_15_12_6)内の宣言

この認識に基づくNS_TPLU2::Yに対するグローバルなTypeName内でのtwo phase name lookupは、

1. TypeName内に1st name lookupの対象がないため何もしない。
2. TypeName内の2nd name lookupに使用される[関連名前空間](core_lang_spec.md#SS_15_12_6)NS_TPLU2は、
   ToType(NS_TPLU2::Y const&)の宣言を含まないため、この宣言は2nd name lookupの対象とならない。
   その結果、ToType(t)の呼び出しは関数テンプレートToType(T const&)と関連付けられる。

という手順で行われる。

以上が、TypeNameからToType(NS_TPLU2::Y const&)が使われない理由である。

ここまでで示したようにtwo phase name lookupは理解しがたく、
理解したとしてもその使いこなしはさらに難しい。

次のコードは、この難解さに翻弄されるのが現場のプログラマのみではないことを示す。

```cpp
    //  example/core_lang_spec/two_phase_name_lookup_ut.cpp 71

    namespace NS_TPLU2 {
    struct Y {
        int i;
    };
    }  // namespace NS_TPLU2
```
```cpp
    //  example/core_lang_spec/two_phase_name_lookup_ut.cpp 110

    // global名前空間
    template <typename T>
    int operator+(T const&, int i)
    {
        return i;
    }

    template <typename T>
    int TypeNum(T const& t)
    {
        return t + 0;
    }

    int operator+(NS_TPLU2::Y const& y, int i) { return y.i + i; }
```

上記の宣言、定義があった場合、operator+の単体テストは以下のようになる。

```cpp
    //  example/core_lang_spec/two_phase_name_lookup_ut.cpp 132

    auto y = NS_TPLU2::Y{1};

    ASSERT_EQ(1, y + 0);  // 2つ目のoperator+が選択される
```

このテストは当然パスするが、次はどうだろう？

```cpp
    //  example/core_lang_spec/two_phase_name_lookup_ut.cpp 142

    auto y = NS_TPLU2::Y{1};

    ASSERT_EQ(1, TypeNum(y));  // g++ではoperator+(NS_TPLU2::Y const&, int i)がname lookupされる
```

これまでのtwo phase name lookupの説明では、
operator+(NS_TPLU2::Y const& y, int i)はTypeNum内でのname lookupの対象にはならないため、
このテストはエラーとならなければならないが、[g++](glossary.md#SS_17_6_1)ではパスしてしまう。
2nd name lookupのロジックにバグがあるようである。

有難いことに、[clang++](glossary.md#SS_17_6_2)では仕様通りこのテストはエラーとなり、
当然ながら以下のテストはパスする(つまり、g++ではエラーする)。

```cpp
    //  example/core_lang_spec/two_phase_name_lookup_ut.cpp 151

    auto y = NS_TPLU2::Y{1};

    ASSERT_EQ(0, TypeNum(y));  // clang++ではoperator+(T const&, int i)がname lookupされる
```

なお、TypeNum内のコードである

```cpp
    return t + 0;
```

を下記のように変更することで

```cpp
    return operator+(t, 0);
```

g++のname lookupはclang++と同じように動作するため、
記法に違和感があるものの、この方法はg++のバグのワークアランドとして使用できる。

また、operator+(NS_TPLU2::Y const& y, int i)をNS_TPLU2で宣言することで、
g++ではパスしたテストをclang++でもパスさせられるようになる(これは正しい動作)。
これにより、型とその2項演算子オーバーロードは同じ名前空間で宣言するべきである、
という教訓が得られる。

以上で見てきたようにtwo phase name lookupは、現場プログラマのみではなく、
コンパイラを開発するプログラマをも混乱させるほど難解ではあるが、
STLを含むテンプレートメタプログラミングを支える重要な機能であるため、
C++プログラマには、最低でもこれを理解し、出来れば使いこなせるようになってほしい。


### 15.12.4 実引数依存探索 <a id="SS_15_12_4"></a>
実引数依存探索とは、argument-dependent lookupの和訳語であり、
通常はその略語である[ADL](core_lang_spec.md#SS_15_12_5)と呼ばれる。

### 15.12.5 ADL <a id="SS_15_12_5"></a>
ADLとは、関数の実引数の型が宣言されている名前空間(これを[関連名前空間](core_lang_spec.md#SS_15_12_6)と呼ぶ)内の宣言が、
その関数の[name lookup](core_lang_spec.md#SS_15_12_2)の対象になることである。

下記のようなコードがあった場合、

```cpp
    //  example/core_lang_spec/name_lookup_adl_ut.cpp 5
    namespace NS_ADL {
    struct A {
        int i;
    };

    std::string ToString(A const& a) { return std::string{"A:"} + std::to_string(a.i); }
    }  // namespace NS_ADL
```

以下のコードでのToStringの呼び出しに対するのname lookupは、

```cpp
    //  example/core_lang_spec/name_lookup_adl_ut.cpp 18

    auto a = NS_ADL::A{0};

    ASSERT_EQ("A:0", ToString(a));  // ADLの効果により、ToStringはNS_ADLを指定しなくても見つかる
```

* ToStringの呼び出しより前方で行われているグローバル名前空間内の宣言
* ToStringの呼び出しより前方で行われているNS_ADL内の宣言

の両方を対象として行われる。
NS_ADL内の宣言がToStringの呼び出しに対するのname lookupの対象になる理由は、
ToStringの呼び出しに使われている実引数aの型AがNS_ADLで宣言されているからである。
すでに述べたようにこれをADLと呼び、この場合のNS_ADLを[関連名前空間](core_lang_spec.md#SS_15_12_6)と呼ぶ。

ADLは思わぬname lookupによるバグを誘発することもあるが、
下記コードを見れば明らかなように、また、
多くのプログラマはそれと気づかずに使っていることからもわかる通り、
コードをより自然に、より簡潔に記述するための重要な機能となっている。

```cpp
    //  example/core_lang_spec/name_lookup_adl_ut.cpp 28

    // 下記operator <<は、std::operator<<(ostream&, string const&)であり、
    // namespace stdで定義されている。

    // ADLがあるため、operator <<は名前空間修飾無しで呼び出せる。
    std::cout << std::string{__func__};

    // ADLが無いと下記のような呼び出しになる。
    std::operator<<(std::cout, std::string{__func__});
```

### 15.12.6 関連名前空間 <a id="SS_15_12_6"></a>
関連名前空間(associated namespace)とは、
[ADL](core_lang_spec.md#SS_15_12_5)(実引数依存探索)によってname lookupの対象になった宣言を含む名前空間のことである。


### 15.12.7 修飾付き関数呼び出し <a id="SS_15_12_7"></a>
修飾付き関数呼び出し(Qualified Call)は、
C++で関数やメンバ関数を明示的にスコープやクラス名で修飾して呼び出す方法である。
名前の曖昧性を回避し、特定の関数やクラスメンバを明確に選択する際に利用される。
これにより、意図しない[name lookup](core_lang_spec.md#SS_15_12_2)を回避することができるため、可読性と安全性が向上する。
一方で、[ADL](core_lang_spec.md#SS_15_12_5)が働かなくなるため、フレキシブルな[name lookup](core_lang_spec.md#SS_15_12_2)ができなくなる。

```cpp
    //  example/core_lang_spec/etc_ut.cpp 40

    extern void func();  // グローバル名前空間での宣言

    struct Base {
        void func() const noexcept {}
    };

    A::func();  // 名前空間名による修飾

    struct Derived : Base {
        // void        func() { func(); /* funcの無限リカーシブコール */ }
        void        func() { Base::func(); /* クラス名での修飾 */ }
        void        func(int) { ::func(); /* グローバル修飾 */ }
        void        func(Base) { this->func(); /* thisによる修飾 */ }
        static void func(std::string) {}
    };

    Base b;
    b.func();        // 通常の関数呼び出し
    b.Base::func();  // クラス名での修飾による関数呼び出し

    Derived d;
    Derived::func("str");  // クラス名での修飾による関数呼び出し
    d.func("str");         // 通常の関数呼び出し
```

### 15.12.8 hidden-friend関数 <a id="SS_15_12_8"></a>
hidden-friend関数(隠れたフレンド関数、あるいは単にhidden-friend)とは、

* クラスの内部で定義された、
* 名前空間スコープでの通常の[name lookup](core_lang_spec.md#SS_15_12_2)できず、[ADL](core_lang_spec.md#SS_15_12_5)のみでname lookupできる

friend関数のことを指す。このような性質から、non-namespace-visible friend関数と呼ばれることもある。

これにより、意図的に外部からのアクセスを制限し、
必要な場合にのみ利用されることを保証する設計が可能となる。

hidden-friend関数(隠れたフレンド関数)の目的は、

* カプセル化の強化：
  クラスの内部実装を外部から隠しつつ、特定の操作だけを許可する。
* 名前空間汚染の防止：
  関数が名前空間スコープに現れないため、他の名前と衝突しにくい。
* 最適化：
  コンパイラによる最適化を妨げることなく、特定の機能を提供する。

```cpp
    //  example/core_lang_spec/hidden_friend_ut.cpp 7

    namespace NS {
    class Person {
    public:
        Person(std::string name, uint32_t age) : name_{std::move(name)}, age_{age} {}

        // hidden-friend関数
        friend std::ostream& operator<<(std::ostream& os, Person const& person)
        {
            os << "Name:" << person.name_ << ", Age:" << person.age_;
            return os;
        }

    private:
        std::string const name_;
        uint32_t const    age_;
    };
    }  // namespace NS
```
```cpp
    //  example/core_lang_spec/hidden_friend_ut.cpp 31

    NS::Person         alice("Alice", 30);
    std::ostringstream oss;

    oss << alice;  // フレンド関数を呼び出す(ADLによって見つかる)
    ASSERT_EQ("Name:Alice, Age:30", oss.str());

    // 以下はエラー（operator<<がNS名前空間スコープで見えない）
    // NS::Person::operator<<(oss, alice);
    // 上記は以下のようなコンパイルエラーになる
    //  error: ‘operator<<’ is not a member of ‘NS::Person’
```


### 15.12.9 name-hiding <a id="SS_15_12_9"></a>
name-hidingとは
「前方の識別子が、その後方に同一の名前をもつ識別子があるために、
[name lookup](core_lang_spec.md#SS_15_12_2)の対象外になる」現象一般を指す通称である
([namespace](https://en.cppreference.com/w/cpp/language/namespace)参照)。

まずは、クラスとその派生クラスでのname-hidingの例を示す。

```cpp
    //  example/core_lang_spec/name_hiding.cpp 4

    struct Base {
        void f() {}
    };

    struct Derived : Base {
        // void f(int) { f(); }     // f()では、Baseのf()をname lookupできないため、
        void f(int) { Base::f(); }  // Base::でf()を修飾した
    };
```

上記の関数fは一見オーバーロードに見えるが、そうではない。下記のコードで示したように、
Base::f()には、修飾しない形式でのDerivedクラス経由のアクセスはできない。

```cpp
    //  example/core_lang_spec/name_hiding.cpp 18

    {
        auto d = Derived{};
    #if 0 
        d.f(); // コンパイルできない
    #else
        d.Base::f();  // Base::での修飾が必要
    #endif
    }
```

これは前述したように、
Base::fがその後方にあるDerived::f(int)によりname-hidingされたために起こる現象である
(name lookupによる探索には識別子が使われるため、シグネチャの違いはname-hidingに影響しない)。

下記のように[using宣言](core_lang_spec.md#SS_15_12_14)を使用することで、
修飾しない形式でのDerivedクラス経由のBase::f()へのアクセスが可能となる。

```cpp
    //  example/core_lang_spec/name_hiding.cpp 34

    struct Derived : Base {
        using Base::f;        // using宣言によりDerivedにBase::fを導入
        void f(int) { f(); }  // using Base::fの効果でfの名前修飾が不要になった
    };
```
```cpp
    //  example/core_lang_spec/name_hiding.cpp 45

    auto d = Derived{};
    d.f();  // using宣言によりコンパイルできる
```

下記コードは、名前空間でも似たような現象が起こることを示している。

```cpp
    //  example/core_lang_spec/name_hiding.cpp 54

    // global名前空間
    void f() {}

    namespace NS_A {
    void f(int) {}

    void g()
    {
    #if 0
        f();  // NS_A::fによりname-hidingされたため、コンパイルできない
    #endif
    }
    }  // namespace NS_A
```

この問題に対しては、下記のようにf(int)の定義位置を後方に移動することで回避できる。

```cpp
    //  example/core_lang_spec/name_hiding.cpp 70

    namespace NS_A_fixed_0 {
    void g()
    {
        // グローバルなfの呼び出し
        f();  // NS_A::fは後方に移動されたためコンパイルできる
    }

    void f(int) {}
    }  // namespace NS_A_fixed_0
```

また、先述のクラスでの方法と同様にusing宣言を使い、下記のようにすることもできる。

```cpp
    //  example/core_lang_spec/name_hiding.cpp 82

    namespace NS_A_fixed_1 {
    void f(int) {}

    void g()
    {
        using ::f;

        // グローバルなfの呼び出し
        f();  // using宣言によりコンパイルできる
    }
    }  // namespace NS_A_fixed_1
```

当然ながら、下記のようにf()の呼び出しを::で修飾することもできる。

```cpp
    //  example/core_lang_spec/name_hiding.cpp 96

    namespace NS_A_fixed_2 {
    void f(int) {}

    void g()
    {
        // グローバルなfの呼び出し
        ::f();  // ::で修飾すればコンパイルできる
    }
    }  // namespace NS_A_fixed_2
```

修飾の副作用として「[two phase name lookup](core_lang_spec.md#SS_15_12_3)」の例で示したような
[ADL](core_lang_spec.md#SS_15_12_5)を利用した高度な静的ディスパッチが使用できなくなるが、
通常のソフトウェア開発では、ADLが必要な場面は限られているため、
デフォルトでは名前空間を使用して修飾を行うことにするのが、
無用の混乱をさけるための安全な記法であると言えるだろう。

次に、そういった混乱を引き起こすであろうコードを示す。

```cpp
    //  example/core_lang_spec/name_hiding.cpp 108

    namespace NS_B {
    struct S_in_B {};

    void f(S_in_B) {}
    void f(int) {}

    namespace NS_B_Inner {
    void g()
    {
        f(int{});  // コンパイルでき、NS_B::f(int)が呼ばれる
    }

    void f() {}

    void h()
    {
        // f(int{});     // コンパイルできない
        NS_B::f(int{});  // 名前空間で修飾することでコンパイルできる

        f(S_in_B{});  // ADLによりコンパイルできる
    }
    }  // namespace NS_B_Inner
    }  // namespace NS_B
```

NS_B_Inner::g()内のf(int)の呼び出しはコンパイルできるが、
name-hidingが原因で、NS_B_Inner::h()内のf(int)の呼び出しはコンパイルできず、
名前空間で修飾することが必要になる。
一方で、ADLの効果で名前空間での修飾をしていないf(S_in_B)の呼び出しはコンパイルできる。

全チームメンバがこういったname lookupを正しく扱えると確信できないのであれば、
前述の通り、デフォルトでは名前空間を使用して修飾を行うのが良いだろう。

### 15.12.10 ダイヤモンド継承 <a id="SS_15_12_10"></a>
ダイヤモンド継承(Diamond Inheritance)とは、以下のような構造のクラス継承を指す。

* 基底クラス(Base)が一つ存在し、その基底クラスから二つのクラス(Derived_0、Derived_1)が派生する。
* Derived_0とDerived_1からさらに一つのクラス(DerivedDerived)が派生する。
  したがって、DerivedDerivedはBaseの孫クラスとなる。

この継承は、多重継承の一形態であり、クラス図で表すと下記のようになるため、
ダイヤモンド継承と呼ばれる。

<!-- pu:essential/plant_uml/diamond_inheritance.pu--><p><img src="data:image/png;base64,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" /></p>

ダイヤモンド継承は、
[仮想継承](core_lang_spec.md#SS_15_12_11)(virtual inheritance)を使ったものと、使わないものに分類できる。

[仮想継承](core_lang_spec.md#SS_15_12_11)を使わないダイヤモンド継承のコードを以下に示す。

```cpp
    //  example/core_lang_spec/diamond_inheritance_ut.cpp 6

    class Base {
    public:
        int32_t get() const noexcept { return x_; }
        void    set(int32_t x) noexcept { x_ = x; }

    private:
        int32_t x_ = 0;
    };

    class Derived_0 : public Base {};

    class Derived_1 : public Base {};

    class DerivedDerived : public Derived_0, public Derived_1 {};
```
```cpp
    //  example/core_lang_spec/diamond_inheritance_ut.cpp 26

    auto dd = DerivedDerived{};

    Base& b0 = static_cast<Derived_0&>(dd);  // Derived_0::Baseのリファレンス
    Base& b1 = static_cast<Derived_1&>(dd);  // Derived_1::Baseのリファレンス

    ASSERT_NE(&b0, &b1);  // ddの中には、Baseインスタンスが2つできる
```

これからわかるように、DerivedDerivedインスタンスの中に2つのBaseインスタンスが存在する。
この状態をオブジェクト図で表すと下記のようになる。

<!-- pu:essential/plant_uml/diamond_inheritance_obj.pu--><p><img src="data:image/png;base64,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" /></p>

下記コードは、それが原因で名前解決が曖昧になりコンパイルできない。

```cpp
    //  example/core_lang_spec/diamond_inheritance_ut.cpp 36

    Base& b = dd;  // Derived_0::Base or Derived_1::Base ?

    dd.get();  // Derived_0::get or  Derived_1::get ?

    // 下記のようなエラーが発生する
    //  diamond_inheritance_ut.cpp:37:15: error: ‘Base’ is an ambiguous base of ‘DerivedDerived’
    //     37 |     Base& b = dd;  // Derived_0::Base or Derived_1::Base ?
    //        |               ^~
    //  diamond_inheritance_ut.cpp:39:8: error: request for member ‘get’ is ambiguous
    //     39 |     dd.get();  // Derived_0::get or  Derived_1::get ?
    //        |        ^~~
```

この問題に対処するには、クラス名による修飾が必要になるが、
Baseインスタンスが2つ存在するため、下記に示すようなわかりづらいバグの温床となる。

```cpp
    //  example/core_lang_spec/diamond_inheritance_ut.cpp 53

    ASSERT_EQ(0, dd.Derived_0::get());  // クラス名による名前修飾
    ASSERT_EQ(0, dd.Derived_1::get());

    dd.Derived_0::set(1);
    ASSERT_EQ(1, dd.Derived_0::get());  // Derived_0::Base::x_は1に変更
    ASSERT_EQ(0, dd.Derived_1::get());  // Derived_1::Base::x_は0のまま

    dd.Derived_1::set(2);
    ASSERT_EQ(1, dd.Derived_0::get());  // Derived_0::Base::x_は1のまま
    ASSERT_EQ(2, dd.Derived_1::get());  // Derived_1::Base::x_は2に変更
```

次に示すのは、[仮想継承](core_lang_spec.md#SS_15_12_11)を使用したダイヤモンド継承の例である。

```cpp
    //  example/core_lang_spec/diamond_inheritance_ut.cpp 70

    class Base {
    public:
        int32_t get() const noexcept { return x_; }
        void    set(int32_t x) noexcept { x_ = x; }

    private:
        int32_t x_ = 0;
    };

    class Derived_0 : public virtual Base {};  // 仮想継承

    class Derived_1 : public virtual Base {};  // 仮想継承

    class DerivedDerived : public Derived_0, public Derived_1 {};
```
```cpp
    //  example/core_lang_spec/diamond_inheritance_ut.cpp 90

    auto dd = DerivedDerived{};

    Base& b0 = static_cast<Derived_0&>(dd);  // Derived_0::Baseのリファレンス
    Base& b1 = static_cast<Derived_1&>(dd);  // Derived_1::Baseのリファレンス

    ASSERT_EQ(&b0, &b1);  // ddの中には、Baseインスタンスが1つできる
```

仮想継承の効果で、DerivedDerivedインスタンスの中に存在するBaseインスタンスは1つになるため、
上で示した仮想継承を使わないダイヤモンド継承での問題は解消される
(が、[仮想継承](core_lang_spec.md#SS_15_12_11)による別の問題が発生する)。

```cpp
    //  example/core_lang_spec/diamond_inheritance_ut.cpp 99

    Base& b = dd;  // Baseインスタンスは1つであるため、コンパイルできる

    dd.get();  // Baseインスタンスは1つであるため、コンパイルできる

    dd.Derived_0::set(1);               // クラス名による修飾
    ASSERT_EQ(1, dd.Derived_1::get());  // Derived_1::BaseとDerived_1::Baseは同一であるため

    dd.set(2);
    ASSERT_EQ(2, dd.get());
```

この状態をオブジェクト図で表すと下記のようになる。

<!-- pu:essential/plant_uml/diamond_inheritance_virtual_obj.pu--><p><img src="data:image/png;base64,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" /></p>

### 15.12.11 仮想継承 <a id="SS_15_12_11"></a>
下記に示した継承方法を仮想継承、仮想継承の基底クラスを仮想基底クラスと呼ぶ。

```cpp
    //  example/core_lang_spec/virtual_inheritance_ut.cpp 9

    class Base {
    public:
        explicit Base(int32_t x = 0) noexcept : x_{x} {}
        int32_t get() const noexcept { return x_; }

    private:
        int32_t x_;
    };

    class DerivedVirtual : public virtual Base {  // 仮想継承
    public:
        explicit DerivedVirtual(int32_t x) noexcept : Base{x} {}
    };
```

仮想継承は、[ダイヤモンド継承](core_lang_spec.md#SS_15_12_10)の基底クラスのインスタンスを、
その継承ヒエラルキーの中で1つのみにするための言語機能である。

仮想継承の独特の動作を示すため、
上記コードに加え、仮想継承クラス、通常の継承クラス、
それぞれを通常の継承したクラスを下記のように定義する。

```cpp
    //  example/core_lang_spec/virtual_inheritance_ut.cpp 25

    class DerivedDerivedVirtual : public DerivedVirtual {  // 仮想継承を通常の継承
    public:
        // 注: DerivedDerivedVirtualのコンストラクタは、Baseのデフォルトコンストラクタを呼び出す
        explicit DerivedDerivedVirtual(int32_t x) noexcept : DerivedVirtual{x} {}
    };

    class DerivedNormal : public Base {  // 通常の継承
    public:
        explicit DerivedNormal(int32_t x) noexcept : Base{x} {}
    };

    class DerivedDerivedNormal : public DerivedNormal {  // 通常継承を通常の継承
    public:
        explicit DerivedDerivedNormal(int32_t x) noexcept : DerivedNormal{x} {}
    };
```

この場合、継承ヒエラルキーに仮想継承を含むクラスと、含まないクラスでは、
以下に示したような違いが発生する。

```cpp
    //  example/core_lang_spec/virtual_inheritance_ut.cpp 46

    auto dv = DerivedVirtual{1};  // 仮想継承クラス
    auto dn = DerivedNormal{1};   // 通常の継承クラス

    ASSERT_EQ(1, dv.get());  // これは非仮想継承と同じ動作
    ASSERT_EQ(1, dn.get());

    auto ddv = DerivedDerivedVirtual{1};  // 仮想継承クラスを継承したクラス Base::Base()が呼ばれる
    auto ddn = DerivedDerivedNormal{1};   // 通常継承クラスを継承したクラス Base::Base(1)が呼ばれる

    ASSERT_EQ(0, ddv.get());  // ddvのBaseインスタンスはのデフォルトコンストラクタで初期化されている
    ASSERT_EQ(1, ddn.get());
```

この動作は、下記の仕様に起因している
(引数なしで呼び出せる基底クラスのコンストラクタがない場合はコンパイルエラー)。

__「仮想継承クラスを継承したクラスが、仮想継承クラスの基底クラスのコンストラクタを明示的に呼び出さない場合、
引数なしで呼び出せる基底クラスのコンストラクタが呼ばれる」__  

以下では、これを「仮想継承のコンストラクタ呼び出し」仕様と呼ぶことにする。

仮想継承クラスが、基底クラスのコンストラクタを呼び出したとしても、この仕様が優先されるため、
上記コードのような動作となる。

これを通常の継承クラスと同様な動作にするには、下記のようにしなければならない。

```cpp
    //  example/core_lang_spec/virtual_inheritance_ut.cpp 62

    class DerivedDerivedVirtualFixed : public DerivedVirtual {  // DerivedDerivedNormalと同じように動作
    public:
        explicit DerivedDerivedVirtualFixed(int32_t x) noexcept : Base{x}, DerivedVirtual{x} {}
        //                     基底クラスのコンストラクタ呼び出し ^^^^^^^
    };
```
```cpp
    //  example/core_lang_spec/virtual_inheritance_ut.cpp 73

    DerivedDerivedVirtual      ddv{1};   // 仮想継承クラスを継承したクラス
    DerivedDerivedVirtualFixed ddvf{1};  // 上記クラスのコンストラクタを修正したクラス
    DerivedDerivedNormal       ddn{1};   // 通常の継承クラスを継承したクラス

    ASSERT_EQ(0, ddv.get());  // 仮想継承独特の動作
    ASSERT_EQ(1, ddvf.get());
    ASSERT_EQ(1, ddn.get());
```
「仮想継承のコンストラクタ呼び出し」仕様は、
[ダイヤモンド継承](core_lang_spec.md#SS_15_12_10)での基底クラスのコンストラクタ呼び出しを一度にするために存在する。

もし、この機能がなければ、下記のコードでの基底クラスのコンストラクタ呼び出しは2度になるため、
デバッグ困難なバグが発生してしまうことは容易に想像できるだろう。

```cpp
    //  example/core_lang_spec/virtual_inheritance_ut.cpp 88

    int32_t base_called;

    class Base {
    public:
        explicit Base(int32_t x = 0) noexcept : x_{x} { ++base_called; }
        int32_t get() const noexcept { return x_; }

    private:
        int32_t x_;
    };

    class Derived_0 : public virtual Base {  // 仮想継承
    public:
        explicit Derived_0(int32_t x) noexcept : Base{x} { assert(base_called == 1); }
    };

    class Derived_1 : public virtual Base {  // 仮想継承
    public:
        explicit Derived_1(int32_t x) noexcept : Base{x} { assert(base_called == 1); }
    };

    class DerivedDerived : public Derived_0, public Derived_1 {
    public:
        DerivedDerived(int32_t x0, int32_t x1) noexcept : Derived_0{x0}, Derived_1{x1} {}
        // 「仮想継承のコンストラクタ呼び出し」仕様がなければ、このコンストラクタは、
        //    Base::Base -> Derived_0::Derived_0 ->
        //      Base::Base -> Derived_0::Derived_0 ->
        //        DerivedDerived::DerivedDerived
        //  という呼び出しになるため、Base::Baseが2度呼び出されてしまう。
    };
```
```cpp
    //  example/core_lang_spec/virtual_inheritance_ut.cpp 124

    ASSERT_EQ(0, base_called);

    auto dd = DerivedDerived{2, 3};  // Base::Baseが最初に呼ばれないとassertion failする

    ASSERT_EQ(1, base_called);  // 「仮想継承のコンストラクタ呼び出し」仕様のため
    ASSERT_EQ(0, dd.get());     // Baseのデフォルトコンストラクタは、x_を0にする
```

基底クラスのコンストラクタ呼び出しは、下記のコードのようにした場合でも、
単体テストが示すように、一番最初に行われる。

```cpp
    //  example/core_lang_spec/virtual_inheritance_ut.cpp 139

    class DerivedDerived : public Derived_0, public Derived_1 {
    public:
        DerivedDerived(int32_t x0, int32_t x1) noexcept : Derived_0{x0}, Derived_1{x1}, Base{1} {}
    };
```
```cpp
    //  example/core_lang_spec/virtual_inheritance_ut.cpp 151

    ASSERT_EQ(0, base_called);

    auto dd = DerivedDerived{2, 3};  // Base::Baseが最初に呼ばれないとassertion failする

    ASSERT_EQ(1, base_called);  // 「仮想継承のコンストラクタ呼び出し」仕様のため
    ASSERT_EQ(1, dd.get());     // Base{1}呼び出しの効果
```

このため、基底クラスのコンストラクタ呼び出しは下記のような順番で行うべきである。

```cpp
    //  example/core_lang_spec/virtual_inheritance_ut.cpp 164

    class DerivedDerived : public Derived_0, public Derived_1 {
    public:
        DerivedDerived(int32_t x0, int32_t x1) noexcept : Base{1}, Derived_0{x0}, Derived_1{x1} {}
    };
```

### 15.12.12 仮想基底 <a id="SS_15_12_12"></a>
仮想基底(クラス)とは、[仮想継承](core_lang_spec.md#SS_15_12_11)の基底クラス指す。

### 15.12.13 ドミナンス <a id="SS_15_12_13"></a>
[ドミナンス(Dominance、支配性)](https://en.wikipedia.org/wiki/Dominance_(C%2B%2B))とは、
「探索対称の名前が継承の中にも存在するような場合の[name lookup](core_lang_spec.md#SS_15_12_2)の仕様の一部」
を指す慣用句である。

以下に

* [ダイヤモンド継承を含まない場合](core_lang_spec.md#SS_15_12_13_1)
* [ダイヤモンド継承かつそれが仮想継承でない場合](core_lang_spec.md#SS_15_12_13_2)
* [ダイヤモンド継承かつそれが仮想継承である場合](core_lang_spec.md#SS_15_12_13_3)

のドミナンスについてのコードを例示する。

この例で示したように、[ダイヤモンド継承](core_lang_spec.md#SS_15_12_10)を通常の継承で行うか、
[仮想継承](core_lang_spec.md#SS_15_12_11)で行うかでは結果が全く異なるため、注意が必要である。

#### 15.12.13.1 ダイヤモンド継承を含まない場合 <a id="SS_15_12_13_1"></a>

```cpp
    //  example/core_lang_spec/dominance_ut.cpp 9

    int32_t f(double) noexcept { return 0; }

    struct Base {
        int32_t f(int32_t) const noexcept { return 1; }
        int32_t f(double) const noexcept { return 2; }
    };

    struct Derived : Base {
        int32_t f(int32_t) const noexcept { return 3; }  // Base::fを隠蔽する(name-hiding)
    };

    struct DerivedDerived : Derived {
        int32_t g() const noexcept { return f(2.14); }
    };
```
```cpp
    //  example/core_lang_spec/dominance_ut.cpp 29

    Base b;

    ASSERT_EQ(2, b.f(2.14));  // オーバーロード解決により、B::f(double)が呼ばれる

    DerivedDerived dd;

    // Derivedのドミナンスにより、B::fは、DerivedDerived::gでのfのname lookupの対象にならず、
    // DerivedDerived::gはDerived::fを呼び出す。
    ASSERT_EQ(3, dd.g());
```

この[name lookup](core_lang_spec.md#SS_15_12_2)については、[name-hiding](core_lang_spec.md#SS_15_12_9)で説明した通りである。

#### 15.12.13.2 ダイヤモンド継承かつそれが仮想継承でない場合 <a id="SS_15_12_13_2"></a>

```cpp
    //  example/core_lang_spec/dominance_ut.cpp 45

    struct Base {
        int32_t f(int32_t) const noexcept { return 1; }
        int32_t f(double) const noexcept { return 2; }
    };

    struct Derived_0 : Base {
        int32_t f(int32_t) const noexcept { return 3; }  // Base::fを隠蔽する(name-hiding)
    };

    struct Derived_1 : Base {};

    struct DerivedDerived : Derived_0, Derived_1 {
        int32_t g() const noexcept { return f(2.14); }  // Derived_0::f or Derived_1::f ?
    };

    // dominance_ut.cpp:58:41: error: reference to ‘f’ is ambiguous
    //    58 |     int32_t g() const noexcept { return f(2.14); }  // Derived_0::f or Derived_1::f ?
    //       |                                         ^
```

上記コードはコードブロック内のコメントのようなメッセージが原因でコンパイルできない。

Derived_0のドミナンスにより、DerivedDerived::gはDerived_0::fを呼び出すように見えるが、
もう一つの継承元であるDerived_1が導入したDerived_1::f(実際には、Derived_1::Base::f)があるため、
Derived_1によるドミナンスも働き、その結果として、呼び出しが曖昧(ambiguous)になることで、
このような結果となる。

#### 15.12.13.3 ダイヤモンド継承かつそれが仮想継承である場合 <a id="SS_15_12_13_3"></a>

```cpp
    //  example/core_lang_spec/dominance_ut.cpp 71

    struct Base {
        int32_t f(int32_t) const noexcept { return 1; }
        int32_t f(double) const noexcept { return 2; }
    };

    struct Derived_0 : virtual Base {
        int32_t f(int32_t) const noexcept { return 3; }  // Base::fを隠蔽する(name-hiding)
    };

    struct Derived_1 : virtual Base {};

    struct DerivedDerived : Derived_0, Derived_1 {
        int32_t g() const noexcept { return f(2.14); }
    };
```
```cpp
    //  example/core_lang_spec/dominance_ut.cpp 92

    DerivedDerived dd;

    // Derived_0のドミナンスと仮想継承の効果により、
    // B::fは、DerivedDerived::gでのfのname lookupの対象にならず、
    // DerivedDerived::gはDerived_0::fを呼び出す。
    ASSERT_EQ(3, dd.g());
```

これまでと同様にDerived_0のドミナンスによりBase::fは[name-hiding](core_lang_spec.md#SS_15_12_9)されることになる。
この時、Derived_0、Derived_1がBaseから[仮想継承](core_lang_spec.md#SS_15_12_11)した効果により、
この継承ヒエラルキーの中でBaseは１つのみ存在することになるため、
Derived_1により導入されたBase::fも併せて[name-hiding](core_lang_spec.md#SS_15_12_9)される。
結果として、曖昧性は排除され、コンパイルエラーにはならず、このような結果となる。

### 15.12.14 using宣言 <a id="SS_15_12_14"></a>
using宣言とは、"using XXX::func"のような記述である。
この記述が行われたスコープでは、この記述後の行から名前空間XXXでの修飾をすることなく、
funcが使用できる。

```cpp
    //  example/core_lang_spec/namespace_ut.cpp 6
    namespace XXX {
    void func() noexcept {}
    void gunc() noexcept {}
    }  // namespace XXX
```
```cpp
    //  example/core_lang_spec/namespace_ut.cpp 12

    // global namespace
    void using_declaration() noexcept
    {
        using XXX::func;  // using宣言

        func();       // XXX::不要
        XXX::gunc();  // XXX::必要
    }

```

### 15.12.15 usingディレクティブ <a id="SS_15_12_15"></a>
usingディレクティブとは、"using namespace XXX"のような記述である。
この記述が行われたスコープでは、下記例のように、この記述後から名前空間XXXでの修飾をすることなく、
XXXの識別子が使用できる。

```cpp
    //  example/core_lang_spec/namespace_ut.cpp 6
    namespace XXX {
    void func() noexcept {}
    void gunc() noexcept {}
    }  // namespace XXX
```
```cpp
    //  example/core_lang_spec/namespace_ut.cpp 24

    // global namespace
    void using_directive() noexcept
    {
        using namespace XXX;  // usingディレクティブ

        func();  // XXX::不要
        gunc();  // XXX::不要
    }
```

より多くの識別子が名前空間の修飾無しで使えるようになる点において、
[using宣言](core_lang_spec.md#SS_15_12_14)よりも危険であり、また、
下記のように[name-hiding](core_lang_spec.md#SS_15_12_9)された識別子の導入には効果がない。

```cpp
    //  example/core_lang_spec/namespace_ut.cpp 6
    namespace XXX {
    void func() noexcept {}
    void gunc() noexcept {}
    }  // namespace XXX
```
```cpp
    //  example/core_lang_spec/namespace_ut.cpp 35

    namespace XXX_Inner {
    void func(int) noexcept {}
    void using_declaration() noexcept
    {
    #if 0
        using namespace XXX;  // name-hidingのため効果がない
    #else
        using XXX::func;  // using宣言
    #endif

        func();  // XXX::不要
    }
```

従って、usingディレクティブの使用は避けるべきである。


## 15.13 エクセプション <a id="SS_15_13"></a>
エクセプションは、プログラムの通常の制御フローを中断し、エラー条件や異常な状態を伝達するための機構である。
C++では、[try-catch](core_lang_spec.md#SS_15_13_1)構文や[エクセプションのthrow](core_lang_spec.md#SS_15_13_3)文使用してエクセプション処理を実現する。

### 15.13.1 try-catch <a id="SS_15_13_1"></a>
try-catch構文は、エクセプション処理の基本的な枠組みを提供する構文である。
tryブロック内でエクセプションが発生する可能性のあるコードを記述し、
それに続くcatchブロックでエクセプションの種類ごとに処理を定義する。

```cpp
    //  example/core_lang_spec/exception_ut.cpp 15

    try {  // tryブロック

        auto a = A(num);  // エクセプションが発生する可能性のあるコード
        // 何らかの処理
        // ...
    }
    catch (std::logic_error const& e) {
        // エクセプション処理
        // ...
    }
    catch (std::runtime_error const& e) {
        /*
        throw e;  ここでリカバリ処理ができない場合、再throwすることで外部にエラーを伝えることができるが、
                  以下の記法の方が好ましい */
        throw;  // ここではエクセプション処理が完了できない場合、再throw
    }
```

tryブロック内でエクセプションが投げられると、制御はtryブロックを即座に抜け、マッチする最初のcatchブロックに移る。
エクセプションがcatchされると、その後の処理が続行される。どのcatchブロックにもマッチしない場合、
エクセプションはさらに外側のtry-catchブロック、または呼び出し元に伝播する。

エクセプションのtry-catchは[関数tryブロック](core_lang_spec.md#SS_15_13_2)によっても実装できる。

一般にエクセプションオブジェクトのcatchには上記ののコード例のように`T const&`を使用することが好ましい。
これにより、エクセプションオブジェクトの[スライシング](class_design.md#SS_8_3_4_3)を避けることができる。

### 15.13.2 関数tryブロック <a id="SS_15_13_2"></a>
関数tryブロックとはtry-catchを本体とした下記のような関数のブロックを指す。

```cpp
    //  example/core_lang_spec/exception_ut.cpp 40

    void function_try_block(int num)
    try {  // 関数tryブロック

        auto a = A(num);  // エクセプションが発生する可能性のあるコード
        // 何らかの処理
        // ...
    }
    catch (std::length_error const& e) {  // 関数tryブロックのエクセプションハンドラ
        // エクセプション処理
        // ...
    }
    catch (std::logic_error const&) {  // 関数tryブロックのエクセプションハンドラ
        throw;                         // ここではエクセプション処理が完了できない場合、再throw
    }
```

### 15.13.3 エクセプションのthrow <a id="SS_15_13_3"></a>
throwキーワードを使用して、任意の型のオブジェクトをエクセプションとして投げる(throw)ことができるが、
throwのオペランドには、慣習的に[std::exception](stdlib_and_concepts.md#SS_16_3_1)の派生クラスのインスタンスを用いることが多い。

```cpp
    //  example/core_lang_spec/exception_ut.cpp 61

    int divide(int a, int b)
    {
        if (b == 0) {
            throw std::invalid_argument("b must be not ZERO");  // 0除算によるエクセプション
        }
        return a / b;
    }
```
```cpp
    //  example/core_lang_spec/exception_ut.cpp 77

    try {  // tryブロック

        auto solution = divide(a, b);
        // 何らかの処理
        // ...
    }
    catch (std::exception const& e) {
        // エクセプション処理
        // ...
    }
```

### 15.13.4 エクセプションの再throw <a id="SS_15_13_4"></a>
catchブロック内でエクセプション処理を完了できない場合、エクセプションを上位の呼び出し元に伝播させる必要がある。
このような場合、オペランドなしのthrow;文を用いることで、catchしたエクセプションオブジェクトをそのまま再送出できる。
これを再throw（rethrow）と呼ぶ。

```cpp
    //  example/core_lang_spec/exception_ut.cpp 15

    try {  // tryブロック

        auto a = A(num);  // エクセプションが発生する可能性のあるコード
        // 何らかの処理
        // ...
    }
    catch (std::logic_error const& e) {
        // エクセプション処理
        // ...
    }
    catch (std::runtime_error const& e) {
        /*
        throw e;  ここでリカバリ処理ができない場合、再throwすることで外部にエラーを伝えることができるが、
                  以下の記法の方が好ましい */
        throw;  // ここではエクセプション処理が完了できない場合、再throw
    }
```

再throwには`throw;`と`throw e;`の2つの記法があるが、上記のように`throw;`を使用すべきである。
`throw e;`では、元のエクセプションオブジェクトが[スライシング](class_design.md#SS_8_3_4_3)される可能性があるためである。
`throw;`は元のエクセプションオブジェクトをそのまま保持して再送出する。

### 15.13.5 catch-all <a id="SS_15_13_5"></a>
すべての型のエクセプションを一括して捕捉したい場合、省略記号（...）を用いたcatch-all構文を使用する。
この構文は、どのcatchブロックにもマッチしなかったエクセプションを捕捉する。

```cpp
    //  example/core_lang_spec/exception_ut.cpp 92

    try {  // tryブロック

        auto solution = divide(a, b);
        // 何らかの処理
        // ...
    }
    catch (std::exception const& e) {
        // エクセプション処理
        // ...
    }
    catch (...) {  // すべてのエクセプションをcatch（catch-all）
        // エクセプション処理
        // ...
    }
```

### 15.13.6 noexcept <a id="SS_15_13_6"></a>
C++11で導入されたnoexceptキーワードには、以下の2つの意味がある。

* C++03までのthrowキーワードによるエクセプション仕様の代替。
  関数がどのエクセプションを送出する可能性があるかを列挙するのではなく、
  エクセプションを送出する可能性があるかないかのみを指定する。

* sizeofと同じような形式で使用されるのような演算子としてのnoexceptは、
  noexcept(expression)の形式使用され、
  expressionがエクセプションを送出しないと宣言されている場合(noexceptと宣言された関数の呼び出し)、
  noexcept(expression)は静的にtrueとなる。

以下に上記のコード例を示す。

```cpp
    //  example/core_lang_spec/exception_ut.cpp 113

    std::string f_noexcept() noexcept  // エクセプションを発生させない
    {
        return "No exceptions here!";
    }

    std::string f_except() noexcept(false)  // エクセプションを発生させる
    {
        throw std::runtime_error{"always throw"};

        return "No exceptions here!";
    }

    // noexcept or noexcept(false)と宣言しない限りnoexceptでない
    std::string f_except2()  // エクセプションを発生させる
    {
        throw std::runtime_error{"always throw"};

        return "No exceptions here!";
    }
```
```cpp
    //  example/core_lang_spec/exception_ut.cpp 139

    static_assert(noexcept(f_noexcept()));  // エクセプションを発生させる可能性の確認
    static_assert(!noexcept(f_except()));   // エクセプションを発生させない可能性の確認
    static_assert(!noexcept(f_except2()));  // エクセプションを発生させない可能性の確認

    ASSERT_EQ(f_noexcept(), "No exceptions here!");  // 動作確認
    ASSERT_THROW(f_except(), std::runtime_error);    // エクセプションの発生確認
    ASSERT_THROW(f_except2(), std::runtime_error);   // エクセプションの発生確認
```

演算子としてのnoexceptはテンプレートで頻繁に使用されるため、以下にそのような例を示す。

```cpp
    //  example/core_lang_spec/exception_ut.cpp 152

    class PossiblyThrow {  // オブジェクト生成でエクセプションの発生可能性あり
    public:
        PossiblyThrow() {}
    };

    // テンプレート型Tがnoexceptで生成可能なら、関数もnoexceptにする
    template <typename T>
    void t_f(T const&) noexcept(std::is_nothrow_constructible_v<T>)
    {
        // Tを生成して、何らかの処理を行う
    }
```
```cpp
    //  example/core_lang_spec/exception_ut.cpp 169

    auto i = int{};
    auto p = PossiblyThrow{};

    static_assert(!std::is_nothrow_constructible_v<PossiblyThrow>);
    static_assert(std::is_nothrow_constructible_v<decltype(i)>);
    static_assert(noexcept(t_f(i)));
    static_assert(!noexcept(t_f(p)));
```

### 15.13.7 エクセプション安全性の保証 <a id="SS_15_13_7"></a>
関数のエクセプション発生時の安全性の保証には以下の3つのレベルが規定されている。

* [no-fail保証](core_lang_spec.md#SS_15_13_7_1)
* [強い安全性の保証](core_lang_spec.md#SS_15_13_7_2)
* [基本的な安全性の保証](core_lang_spec.md#SS_15_13_7_3)

#### 15.13.7.1 no-fail保証 <a id="SS_15_13_7_1"></a>
「no-fail保証」を満たす関数はエクセプションをthrowしない。
no-failを保証する関数は、
[noexcept](core_lang_spec.md#SS_15_13_6)を使用してエクセプションを発生させないことを明示できる。

標準テンプレートクラスのパラメータとして使用するクラスのメンバ関数には、
正確にnoexceptの宣言をしないと、
テンプレートクラスのメンバ関数によってはパフォーマンスを起こしてしまう可能性がある。

#### 15.13.7.2 強い安全性の保証 <a id="SS_15_13_7_2"></a>
「強い保証」を満たす関数は、この関数がエクセプションによりスコープから外れた場合でも、
この関数が呼ばれなかった状態と同じ(プログラムカウンタ以外の状態は同じ)であることを保証する。
従って、この関数呼び出しは成功したか、完全な無効だったかのどちらかになる。

#### 15.13.7.3 基本的な安全性の保証 <a id="SS_15_13_7_3"></a>
「基本的な安全性の保証」を満たす関数は、この関数がエクセプションによりスコープから外れた場合でも、
メモリ等のリソースリークは起こさず、
オブジェクトは(変更されたかもしれないが)引き続き使えることを保証する。


### 15.13.8 exception-unfriendly <a id="SS_15_13_8"></a>
以下のような関数  

* 初期化に関連する関数やコンストラクタ
    * 静的または thread_local な変数を初期化する関数やコンストラクタ
* 特殊メンバ関数
    * すべてのデストラクタ
    * すべてのエクセプションオブジェクトのコピーコンストラクタ
    * すべてのムーブコンストラクタ
    * すべてのムーブ代入演算子
* 特定の名前を持つ関数
    * "swap" という名前のすべての関数
* C言語との互換性を持つ関数
    * Cとのリンケージを持つすべての関数

の呼び出しでエクセプションがthrowされると、[未定義動作](core_lang_spec.md#SS_15_14_3)や[未規定動作](core_lang_spec.md#SS_15_14_4)が発生するため、
exception-unfriendly(エクセプションに不向き)であるとされる。
従って上記の関数は暗黙的または明示的に`noexcept`であることが求められる。


## 15.14 言語仕様の定義要素 <a id="SS_15_14"></a>
### 15.14.1 ill-formed <a id="SS_15_14_1"></a>
[標準規格と処理系](https://cpprefjp.github.io/implementation-compliance.html)に詳しい解説があるが、

* [well-formed](core_lang_spec.md#SS_15_14_2)(適格)とはプログラムが全ての構文規則・診断対象の意味規則・
  単一定義規則を満たすことである。
* ill-formed(不適格)とはプログラムが適格でないことである。

プログラムがwell-formedになった場合、そのプログラムはコンパイルできる。
プログラムがill-formedになった場合、通常はコンパイルエラーになるが、
対象がテンプレートの場合、事情は少々異なり、[SFINAE](core_lang_spec.md#SS_15_11_1)によりコンパイルできることもある。

### 15.14.2 well-formed <a id="SS_15_14_2"></a>
「[ill-formed](core_lang_spec.md#SS_15_14_1)」を参照せよ。

### 15.14.3 未定義動作 <a id="SS_15_14_3"></a>
未定義動作(Undefined Behavior)とは、
C++標準が特定の操作や状況に対して一切の制約を設けないケースである。
未定義動作が発生すると、プログラムの実行結果が予測できなくなり、
何が起こるかはコンパイラや環境によって異なる。
未定義動作を含むコードは、クラッシュやセキュリティの問題を引き起こす可能性がある。

```cpp
    //  example/core_lang_spec/undefined_ut.cpp 14

    int a = 42;
    int b = 0;
    int c = a / b;  // 未定義動作 - ゼロ除算

    int arr[]{1, 2, 3};
    int x = arr[index];  // 未定義動作 - index>2の場合、配列範囲外アクセス

```

### 15.14.4 未規定動作 <a id="SS_15_14_4"></a>
未規定動作(Unspecified Behavior)とは、C++標準がある操作の動作を完全には決めておらず、
複数の許容可能な選択肢がある場合でのコードの動作を指す。
未規定動作は、実装ごとに異なる可能性があり、標準は少なくとも「何らかの合理的な結果」を保証する。
つまり、動作が特定の範囲で予測可能だが、正確な挙動が処理系の実装に依存することになる。

```cpp
    //  example/core_lang_spec/undefined_ut.cpp 35

    enum class MyEnum : int { Value1 = 1, Value2 = 256 };
    int value = static_cast<int8_t>(MyEnum::Value2);  // 未規定 - 256はint8_tとして表現できない

    auto a      = int{5};
    auto lambda = [](auto a0, auto a1) { return a0 / a1; };
    auto result = lambda(a++, a++);  // 未規定 - 引数評価の順序が決まっていない
```

### 15.14.5 未定義動作と未規定動作 <a id="SS_15_14_5"></a>
| 種類            |定義                                                               | 例                               | 結果                           |
|-----------------|-------------------------------------------------------------------|----------------------------------|--------------------------------|
|[未定義動作](core_lang_spec.md#SS_15_14_3)|C++標準が全く保証しない動作                                        | ゼロ除算、配列範囲外アクセス     | 予測不能(クラッシュなど)       |
|[未規定動作](core_lang_spec.md#SS_15_14_4)|C++標準が動作を定めていないが、いくつかの選択肢が許容されている動作| `int8_t` に収まらない値のキャスト| 実装依存(異なるが合理的な動作) |


### 15.14.6 被修飾型 <a id="SS_15_14_6"></a>
被修飾型(unqualified type)とは、変数の宣言において付加される修飾子(const、
volatile など)やポインタやリファレンスなどの間接指定子を除いた素の型を指す。

修飾子(const、volatile)に注視しい場合、cv-被修飾型(cv-unqualified type)という場合もある。

例えば: 

|定義         |被修飾型|
|-------------|:------:|
|const A& a   |A       |
|volatile B& b|B       |
|const T* C   |C       |
|const D d    |D       |

見た目が類似する[修飾付き関数呼び出し](core_lang_spec.md#SS_15_12_7)とは無関係である。

### 15.14.7 実引数/仮引数 <a id="SS_15_14_7"></a>
引数(もしくは実引数、argument)、仮引数(parameter)とは下記のように定義される。

```cpp
    //  example/core_lang_spec/argument.cpp 2

    int f0(int a, int& b) noexcept  // a, bは仮引数
    {
        // ...
    }

    void f1() noexcept
    {
        // ...

        f0(x, y);  // x, yは実引数
    }
```

### 15.14.8 単純代入 <a id="SS_15_14_8"></a>
代入は下記のように分類される。

* 単純代入(=)
* 複合代入(+=，++ 等)


### 15.14.9 one-definition rule <a id="SS_15_14_9"></a>
「[ODR](core_lang_spec.md#SS_15_14_10)」を参照せよ。

### 15.14.10 ODR <a id="SS_15_14_10"></a>
ODRとは、One Definition Ruleの略語であり、下記のようなことを定めている。

* どの翻訳単位でも、テンプレート、型、関数、またはオブジェクトは、複数の定義を持つことができない。
* プログラム全体で、オブジェクトまたは非インライン関数は複数の定義を持つことはできない。
* 型、テンプレート、外部インライン関数等、いくつかのものは複数の翻訳単位で定義することができる。

より詳しい内容がが知りたい場合は、
[https://en.cppreference.com/w/cpp/language/definition](https://en.cppreference.com/w/cpp/language/definition)
が参考になる。

### 15.14.11 型特性キーワード <a id="SS_15_14_11"></a>
アライメントとは、
データが効率的にアクセスされるために特定のメモリアドレス境界に配置される規則である。
C++03までの規約では、アライメントのコントロールは実装依存した#pragmaなどで行っていた。

[alignas](core_lang_spec.md#SS_15_14_11_2)、
[alignof](core_lang_spec.md#SS_15_14_11_1)によりコンパイラの標準的な方法でアライメントのコントロールできるようになった。

#### 15.14.11.1 alignof <a id="SS_15_14_11_1"></a>
C++11で導入されたキーワードで、型のアライメント要求を取得するために使用する。

```cpp
    //  example/core_lang_spec/aliging_ut.cpp 12

    struct alignas(16) AlignedStruct {  // メモリ上で16バイト境界にアライメントされる
        char   a;
        double x;
        double y;
    };

    AlignedStruct a;

    uintptr_t address = reinterpret_cast<uintptr_t>(&a);  // aのアドレスを取得

    ASSERT_EQ(address % 16, 0);             // アドレスが16の倍数であることを確認
    ASSERT_EQ(alignof(AlignedStruct), 16);  // アライメントが正しいか確認
```

#### 15.14.11.2 alignas <a id="SS_15_14_11_2"></a>
C++11で導入されたキーワードで、メモリのアライメントを指定するために使用する。

```cpp
    //  example/core_lang_spec/aliging_ut.cpp 27

    ASSERT_EQ(alignof(long double), 16);  // アライメントが正しいか確認
    ASSERT_EQ(alignof(long long), 8);     // アライメントが正しいか確認
    ASSERT_EQ(alignof(void*), 8);         // アライメントが正しいか確認
    ASSERT_EQ(alignof(int), 4);           // アライメントが正しいか確認
```

#### 15.14.11.3 addressof <a id="SS_15_14_11_3"></a>
addressofは、オブジェクトの「実際の」
アドレスを取得するために使用されるC++標準ライブラリのユーティリティ関数である。
通常、オブジェクトのアドレスを取得するには&演算子を使うが、
operator& がオーバーロードされている場合には、
&演算子ではオブジェクトのメモリ上の実際のアドレスを取得できない場合があり得る。
そのような場合にstd::addressofすることにより、
オーバーロードを無視して元のアドレスを確実に取得できる。

```cpp
    //  example/core_lang_spec/aliging_ut.cpp 38

    class X {
    public:
        explicit X(int v) : v_{v} {}

        X* operator&()
        {                    // `operator&` をオーバーロードしてアドレス取得の挙動を変更
            return nullptr;  // 意図的に nullptr を返す
        }
        operator int() const noexcept { return v_; }

    private:
        int v_;
    };
```
```cpp
    //  example/core_lang_spec/aliging_ut.cpp 54

    X obj{42};

    X* p0 = &obj;  // &演算子で取得するアドレス(オーバーロードされているためnullptr が返る)
    ASSERT_EQ(p0, nullptr);

    // std::addressofとほぼ同じ実装であるラムダ
    auto addressof = [](auto& arg) noexcept {
        return reinterpret_cast<std::remove_reference_t<decltype(arg)>*>(
            &const_cast<char&>(reinterpret_cast<const volatile char&>(arg)));
    };

    // ラムダaddressofを使用して強引にobjのアドレスを取得
    X* p1 = addressof(obj);
    ASSERT_NE(p1, nullptr);

    int* i_ptr = reinterpret_cast<int*>(p1);  // 処理系依存だが、通常の32/64bit環境なら通る
    ASSERT_EQ(42, *i_ptr);

    X* p2 = std::addressof(obj);
    ASSERT_EQ(p1, p2);
```

### 15.14.12 演算子のオペランドの評価順位 <a id="SS_15_14_12"></a>

C++17で、演算子のオペランドに対する評価順序が明確に規定された。
それに対し、C++14までは、演算子のオペランド部分式の評価順序は[未規定動作](core_lang_spec.md#SS_15_14_4)であった。
以下の表で示す演算子に関しては、オペランドaがオペランドbよりも先に評価される。

| 演算子               |説明                                                                   |
|:---------------------|:----------------------------------------------------------------------|
| a.b                  |メンバアクセス演算子                                                   |
| a->b                 |ポインタメンバアクセス演算子                                           |
| a->\*b               |メンバポインタアクセス演算子                                           |
| a(b1,  b2, b3)       |関数呼び出し、引数リストの評価順序は規定外)                            |
| b @= a               |代入演算子 = や複合代入演算子。@は+,-,/,&,\|など                       |
| a[b]                 |配列アクセス                                                           |
| a << b               |ビットシフト左演算子                                                   |
| a >> b               |ビットシフト右演算子                                                   |

C++11以前では、以下のコードの評価順序は未規定であったが、上記の通り定義された。

```cpp
    //  example/core_lang_spec/etc_ut.cpp 74

    int i = 0;
    int y = (i = 1) * x + (i = 2);

    a(b1, b2, b3);  // b1, b2, b3の評価順序は規定外
```

関数呼び出しにおける引数の式の評価順序は、上記の例a(b1, b2, b3)での評価順序は、
不定順で序列化される。これは、b1, b2, b3 が特定の順序で評価される保証はなく、
例えば b3, b2, b1 の順に評価されたり、
b2, b3, b1 で評価される可能性があることを意味する。
一方で一度評価が開始された場合、部分式間でインターリーブ（交差実行されることはない。
つまり、b1 の評価が完全に終わる前に b2 や b3 の評価が開始されることはない。

条件演算子式`condition ? expr1 : expr2`については、
最初の部分であるconditionがまず評価される。
conditionの評価結果に基づき、expr1または expr2 のどちらかが選択され、選択された側だけが評価される。  

```cpp
    //  example/core_lang_spec/etc_ut.cpp 83

    int a      = 1;
    int b      = 2;
    int result = (a < b) ? func1() : func2();
```

なお、単項演算子のオペランドは1つであるため、優先順位の定義は不要である。

## 15.15 その他 <a id="SS_15_15"></a>
### 15.15.1 RVO(Return Value Optimization) <a id="SS_15_15_1"></a>
関数の戻り値がオブジェクトである場合、
戻り値オブジェクトは、その関数の呼び出し元のオブジェクトにcopyされた後、すぐに破棄される。
この「オブジェクトをcopyして、その後すぐにそのオブジェクトを破棄する」動作は、
「関数の戻り値オブジェクトをそのままその関数の呼び出し元で使用する」ことで効率的になる。
RVOとはこのような最適化を指す。

なお、このような最適化は、
[C++17から規格化](https://cpprefjp.github.io/lang/cpp17/guaranteed_copy_elision.html)された。


### 15.15.2 トライグラフ <a id="SS_15_15_2"></a>
トライグラフとは、2つの疑問符とその後に続く1文字によって表される、下記の文字列である。

```
    ??=  ??/  ??'  ??(  ??)  ??!  ??<  ??>  ??-
```
---

[インデックス](seminer_intro.md#SS_1_2)/[章の先頭](core_lang_spec.md#SS_15)/[次の章](stdlib_and_concepts.md#SS_16)

---


<a id="SS_15_999"></a>

