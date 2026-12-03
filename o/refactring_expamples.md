<!-- ./md/refactring_expamples.md -->
# 11 リファクタリングの例 <a id="SS_11"></a>
ソースコードに多くの問題があった場合でも、一度に多くの視点からの修正をしてはならない。
ステップバイステップで少しずつ改善させることを心掛けるべきである。

例えば大きすぎる関数を分割するリファクタリングを行う場合は、その分割のみに集中すべきで、
その最中に別の問題を見つけても、その修正を行ってはならない。
まずは、仕掛中のリファクタリングを終了させ、その後(コミットした後)、次の問題点に取り掛かるべきである。

以下では、そういったステップバイステップのリファクタリングを例示する。

___

__この章の構成__

11.1 [オリジナルのソースコード](refactring_expamples.md#SS_11_1)  
11.2 [機能追加によるソースコード品質劣化](refactring_expamples.md#SS_11_2)  
11.3 [小規模なリファクタリング](refactring_expamples.md#SS_11_3)  
11.4 [構造のリファクタリング](refactring_expamples.md#SS_11_4)  
11.5 [単体テストの開発](refactring_expamples.md#SS_11_5)  
11.6 [クラスの導入](refactring_expamples.md#SS_11_6)  
11.7 [単体テストの変更](refactring_expamples.md#SS_11_7)  
11.8 [MVCの導入](refactring_expamples.md#SS_11_8)  
11.9 [単体テストの変更(単体テスト用クラス導入)](refactring_expamples.md#SS_11_9)  
11.10 [DIの導入](refactring_expamples.md#SS_11_10)  
11.11 [全クラスの単体テスト](refactring_expamples.md#SS_11_11)  
11.12 [自動統合テストのための仕様追加](refactring_expamples.md#SS_11_12)  
11.13 [自動統合テストのためのソースコード変更](refactring_expamples.md#SS_11_13)  
11.14 [自動統合テスト用ソースコード変更のための単体テスト](refactring_expamples.md#SS_11_14)  
11.15 [自動統合テストの実装](refactring_expamples.md#SS_11_15)  
  
  

___


[インデックス](seminer_intro.md#SS_1_2)/[章の最後](refactring_expamples.md#SS_11_999)/[次の章](concurrency.md#SS_12)

___


## 11.1 オリジナルのソースコード <a id="SS_11_1"></a>
まずはリファクタリング前のオリジナルのソースコードを示す。

```cpp
    //  example/ref_org/main.cpp 8

    int main(int, char**)
    {
        auto strings = std::vector<std::string>{};

        for (;;) {
            auto buffer = std::string{};

            if (std::getline(std::cin, buffer)) {
                switch (buffer.at(0)) {
                case '+': {
                    auto result = std::string{do_heavy_algorithm(buffer.substr(1))};
                    strings.emplace_back(result);
                    for (auto i = 0U; i < strings.size(); i++) {
                        std::cout << strings[i] << std::endl;
                    }
                    break;
                }
                case '.':
                    // do nothing
                    break;
                case '=':
                    return 0;
                default:
                    return 1;  // error exit
                }
            }
        }

        return 0;
    }
```

上記プログラムは、

1. 標準入力から文字列を受け取り、
2. 文字列をパースし、コマンドと引数文字列に分離し、
3. 引数文字列を、時間のかかるアルゴリズムで別の文字列に変換し、
4. 変換文字列を保存し、
5. 保存した全ての変換文字列をstd::coutに出力する。

ソースコードの品質は高くないので、
すくなくとも機能追加するタイミングではリファクタリングが必要になる。

## 11.2 機能追加によるソースコード品質劣化 <a id="SS_11_2"></a>
時間のかかるアルゴリズムがプログラムをブロックしてしまうので、
下記のように、この処理を(不十分ながら)非同期化した。

```cpp
    //  example/ref_async_org/main.cpp 15

    int main(int, char**)
    {
        auto         strings = std::vector<std::string>{};
        std::thread* thd     = nullptr;

        for (;;) {
            auto buffer = std::string{};

            if (std::getline(std::cin, buffer)) {
                switch (buffer.at(0)) {
                case '+': {
                    if (thd != nullptr) {
                        thd->join();
                        delete thd;
                    }

                    thd = new std::thread{[&strings, input = buffer.substr(1)] {
                        auto result = std::string{do_heavy_algorithm(input)};
                        strings.emplace_back(result);

                        for (auto i = 0U; i < strings.size(); i++) {
                            std::cout << strings[i] << std::endl;
                        }
                    }};
                    break;
                }
                case '.':
                    // ...
                }
            }
        }

        return 0;
    }
```

一般に、同期処理をそのまま非同期に変更するとソースコードは腐敗を始める。
上記ソースコードもその例に漏れず、かなり醜悪になった。

## 11.3 小規模なリファクタリング <a id="SS_11_3"></a>
Null ObjectパターンやRAIIの導入で肥大化したmain関数を改善する小規模なリファクタリングを行う。

```cpp
    //  example/ref_async_r0/main.cpp 13

    int main(int, char**)
    {
        auto strings = std::vector<std::string>{};
        auto thd     = std::make_unique<std::thread>([] {});        // Null Object & RAII
        auto sg      = Nstd::ScopedGuard{[&thd] { thd->join(); }};  // RAII

        for (;;) {
            auto buffer = std::string{};

            if (std::getline(std::cin, buffer)) {
                switch (buffer[0]) {
                case '+': {
                    thd->join();
                    thd = std::make_unique<std::thread>([&strings, input = buffer.substr(1)] {
                        auto result = std::string{do_heavy_algorithm(input)};
                        strings.emplace_back(result);
                        for (auto const& str : strings) {  // 範囲for文
                            std::cout << str << std::endl;
                        }
                    });
                    break;
                }
                case '.':
                    // ...
                }
            }
        }

        return 0;
    }
```

上記例のScopedGuardは、汎用性が高くプロジェクト全体で使用できるため、別のファイルとして、
下記のように宣言、定義する(汎用性が高いクラスや関数をプロジェクト全体で共有することは良い習慣である)。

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

## 11.4 構造のリファクタリング <a id="SS_11_4"></a>
前記レベルでは不十分であるため、ブロックを関数化するリファクタリングを行う。

```cpp
    //  example/ref_async_r1/main.cpp 9

    namespace {
    int main_loop()
    {
        auto strings = std::vector<std::string>{};
        auto thd     = std::thread{[] {}};                         // NullObject & RAII
        auto sg      = Nstd::ScopedGuard{[&thd] { thd.join(); }};  // RAII

        for (;;) {
            auto buffer = std::string{};

            if (std::getline(std::cin, buffer)) {
                if (auto exit_code = dispatch(thd, strings, buffer)) {
                    return *exit_code;
                }
            }
        }

        assert(false);
        return 0;
    }
    }  // namespace

    int main(int, char**) { return main_loop(); }
```

メインループ関数は、main()と同じファイルに残すが、他の関数は下記のように他のファイルで定義する。
これにより、部分的だが単体テストが導入できる。

```cpp
    //  example/ref_async_r1/lib.cpp 6

    namespace {
    void convert_store_async(std::thread& thd, std::vector<std::string>& strings, std::string const& input)
    {
        thd.join();

        thd = std::thread{[&strings, input = input] {
            auto result = std::string{do_heavy_algorithm(input)};
            strings.emplace_back(result);
            for (auto const& str : strings) {
                std::cout << str << std::endl;
            }
        }};
    }
    }  // namespace

    std::optional<int> dispatch(std::thread& thd, std::vector<std::string>& strings, std::string const& command)
    {
        switch (command[0]) {
        case '+':
            convert_store_async(thd, strings, command.substr(1));
            return std::nullopt;
        case '.':
            // do nothing
            return std::nullopt;
        case '=':
            return 0;
        default:
            return 1;
        }
    }
```

## 11.5 単体テストの開発 <a id="SS_11_5"></a>
前述したように、関数やファイルを分割したことにより、
不十分なレベルではあるが単体テストを開発、実行できるようになった。

```cpp
    //  example/ref_async_r1/lib_ut.cpp 10

    TEST(RefAsyncR1, dispatch)
    {
        auto actual = std::vector<std::string>{};

        {
            auto thd = std::thread{[] {}};                   // NullObject & RAII
            auto sg  = ScopedGuard{[&thd] { thd.join(); }};  // RAII

            {
                auto exit_code = dispatch(thd, actual, "+abc");
                ASSERT_FALSE(exit_code);
            }
            {
                auto exit_code = dispatch(thd, actual, "+defg");
                ASSERT_FALSE(exit_code);
            }
            {
                auto exit_code = dispatch(thd, actual, ".");
                ASSERT_FALSE(exit_code);
            }
            {
                auto exit_code = dispatch(thd, actual, "+hijkl");
                ASSERT_FALSE(exit_code);
            }
            {
                auto exit_code = dispatch(thd, actual, "=");
                ASSERT_TRUE(exit_code);
                ASSERT_EQ(0, *exit_code);
            }
            {
                auto exit_code = dispatch(thd, actual, "?");
                ASSERT_TRUE(exit_code);
                ASSERT_NE(0, *exit_code);
            }
        }

        ASSERT_EQ((std::vector<std::string>{"ABC", "DEFG", "HIJKL"}), actual);
    }
```

scoped_guard.hに関しても単体テストを追加するべきである。
このような単純なクラスに対して単体テストを行うことは一見無駄なように思えるかもしれないが、
単体テストカバレッジの管理、
「[割れ窓理論](https://ja.wikipedia.org/wiki/%E5%89%B2%E3%82%8C%E7%AA%93%E7%90%86%E8%AB%96)」
等の観点から重要である。

```cpp
    //  example/ref_async_r1/scoped_guard_ut.cpp 8

    TEST(ScopedGuard, scoped_guard)
    {
        auto a = 0;

        {
            auto sg = ScopedGuard{[&a]() noexcept { a = 99; }};
            ASSERT_NE(99, a);  // ~ScopedGuardは呼ばれていない
        }
        ASSERT_EQ(99, a);  // ~ScopedGuardは呼ばれた
    }
```

## 11.6 クラスの導入 <a id="SS_11_6"></a>
このプログラムは非同期処理が必要であるため、
そういったアプリケーションとの相性が良い[MVC](design_pattern.md#SS_9_5_2)の導入によるリファクタリングを行う
(この程度の規模のソフトウェアにMVCを導入する必要はないが、
その導入を例示するためリファクタリングを行う)。

まずは、コマンドの非同期処理を行うクラス(== ビジネスロジック == Model)を導入する
(例としての分かりやすさを優先するためにクラス名もModelとする)。

```cpp
    //  example/ref_async_r2/main.cpp 6

    namespace {
    int main_loop()
    {
        auto model = Model{};

        for (;;) {
            auto buffer = std::string{};

            if (std::getline(std::cin, buffer)) {
                if (auto exit_code = dispatch(model, buffer)) {
                    return *exit_code;
                }
            }
        }

        assert(false);
        return 0;
    }
    }  // namespace

    int main(int, char**) { return main_loop(); }
```

以下のファイルで、Modelの宣言、定義を行う。

```cpp
    //  example/ref_async_r2/lib.h 8

    class Model {
    public:
        Model() : thd_{[] {}}, strings_{} {}
        ~Model() { thd_.join(); }
        void ConvertStoreAsync(std::string const& input);

    private:
        std::thread              thd_;
        std::vector<std::string> strings_;
    };
```

```cpp
    //  example/ref_async_r2/lib.cpp 6

    void Model::ConvertStoreAsync(std::string const& input)
    {
        thd_.join();

        thd_ = std::thread{[&sv = strings_, input = input] {
            sv.emplace_back(do_heavy_algorithm(input));

            for (auto const& str : sv) {
                std::cout << str << std::endl;
            }
        }};
    }

    std::optional<int> dispatch(Model& model, std::string const& command)
    {
        // ...
    }
```

## 11.7 単体テストの変更 <a id="SS_11_7"></a>
このリファクタリングにより単体テストは以下のようになる
(以下のModelのデザインは不十分であるため、妥当な単体テストはできない)。

```cpp
    //  example/ref_async_r2/lib_ut.cpp 7

    TEST(RefAsyncR2, Model)
    {
        auto model = Model{};  // Modelのデザインが悪いために適切な単体テストは書けない

        model.ConvertStoreAsync("hehe");
    }

    TEST(RefAsyncR2, dispatch)
    {
        auto model = Model{};

        {
            auto exit_code = dispatch(model, "+abc");
            ASSERT_FALSE(exit_code);
        }
        {
            auto exit_code = dispatch(model, "+defg");
            ASSERT_FALSE(exit_code);
        }
        {
            auto exit_code = dispatch(model, ".");
            ASSERT_FALSE(exit_code);
        }
        {
            auto exit_code = dispatch(model, "+hijkl");
            ASSERT_FALSE(exit_code);
        }
        {
            auto exit_code = dispatch(model, "=");
            ASSERT_TRUE(exit_code);
            ASSERT_EQ(0, *exit_code);
        }
        {
            auto exit_code = dispatch(model, "?");
            ASSERT_TRUE(exit_code);
            ASSERT_NE(0, *exit_code);
        }
    }
```

## 11.8 MVCの導入 <a id="SS_11_8"></a>
非同期関数であるModel::ConvertStoreAsync()の完了がクラス外から捕捉できないことを一因として、
上記例のModelへの十分な単体テストができなかった。
この問題を解決し、単体テストのカバレッジを上げるために「[MVC](design_pattern.md#SS_9_5_2)」の構造を導入する。

```cpp
    //  example/ref_async_r3/main.cpp 5

    int main(int, char**)
    {
        auto view  = View{};
        auto model = Model{};
        model.Attach(view);
        auto controller = Controller{model};

        return controller.WatchInput();
    }
```

以下のファイルで、Modelの宣言、定義を行う。

```cpp
    //  example/ref_async_r3/model.h 10

    class Observer {
    public:
        Observer() = default;
        void Update(Model const& model) { update(model); }
        virtual ~Observer() = default;

    private:
        virtual void update(Model const& model) = 0;
    };

    class Model {
    public:
        Model() : thd_{[] {}}, strings_{}, observers_{} {}
        ~Model() { thd_.join(); }
        void                            ConvertStoreAsync(std::string const& input);
        void                            Attach(Observer& observer);
        void                            Detach(Observer& observer);
        std::vector<std::string> const& GetStrings() const { return strings_; }

    private:
        void notify() const;

        std::thread              thd_;
        std::vector<std::string> strings_;
        std::list<Observer*>     observers_;
    };
```

```cpp
    //  example/ref_async_r3/model.cpp 4

    void Model::ConvertStoreAsync(std::string const& input)
    {
        thd_.join();

        thd_ = std::thread{[this, input = input] {
            strings_.emplace_back(do_heavy_algorithm(input));
            notify();
        }};
    }

    void Model::Attach(Observer& observer) { observers_.emplace_back(&observer); }
    void Model::Detach(Observer& detach)
    {
        observers_.remove_if([&detach](Observer* observer) { return &detach == observer; });
    }

    void Model::notify() const
    {
        for (auto* observer : observers_) {
            observer->Update(*this);
        }
    }
```

以下のファイルで、Viewの宣言、定義を行う。

```cpp
    //  example/ref_async_r3/view.h 7

    class View : public Observer {
    private:
        virtual void update(Model const& model) override;
    };
```

```cpp
    //  example/ref_async_r3/view.cpp 3

    void View::update(Model const& model)
    {
        for (auto const& str : model.GetStrings()) {
            std::cout << str << std::endl;
        }
    }
```

以下のファイルで、Controllerの宣言、定義を行う。

```cpp
    //  example/ref_async_r3/controller.h 7

    class Controller {
    public:
        explicit Controller(Model& model) : model_{model} {}

        int WatchInput();

    private:
        std::optional<int> dispatch(std::string const& command);

        Model& model_;
    };
```

```cpp
    //  example/ref_async_r3/controller.cpp 6

    int Controller::WatchInput()
    {
        for (;;) {
            auto buffer = std::string{};

            if (std::getline(std::cin, buffer)) {
                if (auto exit_code = dispatch(buffer)) {
                    return *exit_code;
                }
            }
        }

        assert(false);
        return 0;
    }

    std::optional<int> Controller::dispatch(std::string const& command)
    {
        // ...
    }
```

## 11.9 単体テストの変更(単体テスト用クラス導入) <a id="SS_11_9"></a>
Observerから派生した下記のテスト用クラスViewTestを使うことにより、
ConvertStoreAsync()の完了が捕捉できるようになった。

```cpp
    //  example/h/ref_async_mock.h 10

    class ViewTest : public Observer {
    public:
        void WaitUpdate(uint32_t num) noexcept  // num回、updateが呼び出されるまでブロック
        {
            while (update_counter_ != num) {  // ポーリングは避けるべきだが、単体テストなら問題ない
                org_msec_sleep(100);
            }
        }

        uint32_t GetCount() const noexcept { return update_counter_; }

    private:
        virtual void update(Model const&) noexcept override { ++update_counter_; }

        std::atomic<uint32_t> update_counter_{0};
    };
```

これにより、Modelの単体テストは十分なレベルになったが、
下記の通り、ControllerやViewがstd::coutやstd::cinに依存しているために、
これらの単体テストの開発は困難である。

```cpp
    //  example/ref_async_r3/model_ut.cpp 10

    TEST(RefAsyncR3, Model)
    {
        auto view_test = ViewTest{};

        auto model = Model{};
        model.Attach(view_test);

        auto const input_model = std::vector<std::string>{"abc", "defg", "hijkl"};

        for (auto const& s : input_model) {
            model.ConvertStoreAsync(s);
        }

        view_test.WaitUpdate(input_model.size());

        ASSERT_EQ((std::vector<std::string>{"ABC", "DEFG", "HIJKL"}), model.GetStrings());
    }
```

```cpp
    //  example/ref_async_r3/view_ut.cpp 6

    TEST(RefAsyncR3, View)
    {
        auto view = View{};  // オブジェクト生成程度の単体テストしかできない
    }
```

```cpp
    //  example/ref_async_r3/controller_ut.cpp 8

    TEST(RefAsyncR3, Controller)
    {
        auto model      = Model{};
        auto controller = Controller{model};  // オブジェクト生成程度の単体テストしかできない
    }
```

## 11.10 DIの導入 <a id="SS_11_10"></a>
[DI(dependency injection)](design_pattern.md#SS_9_5_1)を導入することで、
Controller、Viewのstd::coutやstd::cinへの直接の依存を回避する。

下図は、DI導入前後でControllerによる「std::cinからの文字列読み込み」がどのように変更されたかを示す。

<!-- pu:plant_uml/refactoring_with_di.pu--><p><img src="data:image/png;base64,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" /></p>

DIの導入によりmain()は以下のようになる。

```cpp
    //  example/ref_async_r4/main.cpp 5

    int main(int, char**)
    {                                                   //   修正前のソースコード
        auto view  = View{std::cout};                   // > auto view  = View{};
        auto model = Model{};                           //   auto model = Model{};
        model.Attach(view);                             //   model.Attach(view);
        auto controller = Controller{model, std::cin};  // > auto controller = Controller{model};

        return controller.WatchInput();
    }
```

Modelについては、std::cout、std::cinへの依存はないので変更しない。
Viewについては、以下のようにstd::coutへの依存を削除する。

```cpp
    //  example/ref_async_r4/view.h 7

    class View : public Observer {
    public:
        explicit View(std::ostream& os) : Observer{}, os_{os} {}

    private:
        virtual void update(Model const& model) override;

        std::ostream& os_;
    };
```

```cpp
    //  example/ref_async_r4/view.cpp 3

    void View::update(Model const& model)
    {                                                 //   修正前のソースコード
        for (auto const& str : model.GetStrings()) {  //   for (auto const& str : model.GetStrings()) {
            os_ << str << std::endl;                  // >     std::cout << str << std::endl;
        }                                             //   }
    }
```

Controllerについても、以下のようにstd::cinへの依存を削除する。

```cpp
    //  example/ref_async_r4/controller.h 7

    class Controller {
    public:
        explicit Controller(Model& model, std::istream& is) : model_{model}, is_{is} {}

        int WatchInput();

    private:
        std::optional<int> dispatch(std::string const& command);

        Model&        model_;
        std::istream& is_;
    };
```

```cpp
    //  example/ref_async_r4/controller.cpp 6

    int Controller::WatchInput()
    {
        for (;;) {
            auto buffer = std::string{};

            //                                //  修正前のソースコード
            if (std::getline(is_, buffer)) {  //  if (std::getline(std::cin, buffer)) {
                if (auto exit_code = dispatch(buffer)) {
                    return *exit_code;
                }
            }
        }

        assert(false);
        return 0;
    }

    std::optional<int> Controller::dispatch(std::string const& command)
    {
        // ...
    }
```

以上のように、

* Controllerは、インスタンスstd::cinへの依存から、std::istream型への依存へ
* Viewは、インスタンスstd::coutへの依存から、std::ostream型への依存へ

と改善された(一般にグローバルオブジェクトへの依存よりも型への依存の方が柔軟性に勝る)。
なお、std::cin、std::cout、std::istream、std::ostream等の継承関係は以下の通りであるため、
このような変更が可能となった。

<!-- pu:plant_uml/basic_ios.pu--><p><img src="data:image/png;base64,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" /></p>

## 11.11 全クラスの単体テスト <a id="SS_11_11"></a>
これまでの改善によりModel、View、Controllerすべてに妥当な単体テストをすることが可能となった。

```cpp
    //  example/ref_async_r4/model_ut.cpp 11

    TEST(RefAsyncR4, Model)
    {
        auto view_test   = ViewTest{};
        auto ss_view     = std::ostringstream{};
        auto view_normal = View{ss_view};
        auto model       = Model{};

        model.Attach(view_normal);
        model.Attach(view_test);

        auto const input_model = std::vector<std::string>{"abc", "defg", "hijkl"};

        for (auto const& s : input_model) {
            model.ConvertStoreAsync(s);
        }

        view_test.WaitUpdate(input_model.size());

        ASSERT_EQ((std::vector<std::string>{"ABC", "DEFG", "HIJKL"}), model.GetStrings());

        auto ss_expect = std::ostringstream{};  // viewのテスト
        ss_expect << "ABC" << std::endl;
        ss_expect << "ABC" << std::endl << "DEFG" << std::endl;
        ss_expect << "ABC" << std::endl << "DEFG" << std::endl << "HIJKL" << std::endl;

        ASSERT_EQ(ss_expect.str(), ss_view.str());
    }
```

```cpp
    //  example/ref_async_r4/view_ut.cpp 4

    TEST(RefAsyncR4, View)
    {
        // model/controllerの単体テストで代用
    }
```

```cpp
    //  example/ref_async_r4/controller_ut.cpp 11

    TEST(RefAsyncR4, Controller)
    {
        auto view_test   = ViewTest{};
        auto ss_view     = std::ostringstream{};
        auto view_normal = View{ss_view};
        auto model       = Model{};

        model.Attach(view_test);
        model.Attach(view_normal);

        auto ss = std::stringstream{};

        ss << "+abc" << std::endl;
        ss << "+defg" << std::endl;
        ss << "." << std::endl;
        ss << "+hijkl" << std::endl;
        ss << "=" << std::endl;

        auto controller = Controller{model, ss};

        ASSERT_EQ(0, controller.WatchInput());

        auto const exp_model = std::vector<std::string>{"ABC", "DEFG", "HIJKL"};
        view_test.WaitUpdate(exp_model.size());

        ASSERT_EQ(exp_model, model.GetStrings());

        auto ss_expect = std::ostringstream{};
        ss_expect << "ABC" << std::endl;
        ss_expect << "ABC" << std::endl << "DEFG" << std::endl;
        ss_expect << "ABC" << std::endl << "DEFG" << std::endl << "HIJKL" << std::endl;

        ASSERT_EQ(ss_expect.str(), ss_view.str());

        // エラー入力テスト
        ss << "?" << std::endl;
        ASSERT_NE(0, controller.WatchInput());
    }
```

## 11.12 自動統合テストのための仕様追加 <a id="SS_11_12"></a>
リファクタリングの説明に使用したソースコード(「[リファクタリング](process_and_infra.md#SS_10_2_2)」参照)は、

* 複数の小さなファイルに分割され、
* MVC構造を導入され、
* すべてのクラスは十分にコンパクトで、
* すべてのクラスは単体テストを実行できる

ように改善された。
単体テストのラインカバレッジは100％に近く、動作品質という観点からも改善したが、
未だに統合テストは手作業で行わなければならない(現在の仕様では統合テストを自動化することは難しい)。

このプログラムの統合テストの自動化を難しくさせている原因は、
「標準入出力を利用し、ユーザとインタラクティブなやり取りを行う」
からである。この問題を解決するために、
「コマンド引数によりダイナミックに、標準入出力をファイル入出力へ切り替えられる」ように変更を行う
(このようなテスト機能の実現のために、#if/#endif等のプリプロセッサ命令を利用することは誤りである)。

コマンド引数の仕様(このプログラム名はref_async_r5)は下記のとおりである。

```
    ref_async_r5 [OPTIONS]
       -i <input-file>      std::cinの代わりに、<input-file>を使用する。
       -o <output-file>     std::coutの代わりに、<output-file>を使用する。
```

## 11.13 自動統合テストのためのソースコード変更 <a id="SS_11_13"></a>
前述したオプションを備えた実装は、以下のようになる。

```cpp
    //  example/ref_async_r5/main.cpp 10

    namespace {

    void how_to_use(std::string_view program)
    {
        std::cerr << program << " [OPTIONS]" << std::endl;
        std::cerr << "   -i <input-file>" << std::endl;
        std::cerr << "   -o <output-file>" << std::endl;
    }
    }  // namespace

    int main(int argc, char** argv)
    {
        auto ret = getopt(argc, argv);
        if (!ret) {
            how_to_use(argv[0]);
            return __LINE__;
        }

        auto ios = IOStreamSelector{std::move(ret->ifile), std::move(ret->ofile)};

        if (!ios.Open()) {
            how_to_use(argv[0]);
            return __LINE__;
        }
        //                                                      //   修正前のソースコード
        auto view  = View{ios.GetOStream()};                    // > auto view  = View{std::cout};
        auto model = Model{};                                   //   auto model = {};
        model.Attach(view);                                     //   model.Attach(view);
        auto controller = Controller{model, ios.GetIStream()};  // > auto controller
                                                                //       = Controller{model, std::cin};

        return controller.WatchInput();
    }
```
```cpp
    //  example/ref_async_r5/arg.h 5

    struct opt_result {
        std::string ifile;
        std::string ofile;
    };

    std::optional<opt_result> getopt(int argc, char* const* argv);
```
```cpp
    //  example/ref_async_r5/arg.cpp 7

    std::optional<opt_result> getopt(int argc, char* const* argv)
    {
        auto opt   = int{};
        auto ifile = std::string{};
        auto ofile = std::string{};

        // ...
        return opt_result{std::move(ifile), std::move(ofile)};
    }
```

IOStreamSelectorと単体テスト用に導入した「[DI(dependency injection)](design_pattern.md#SS_9_5_1)」構造により、
std::istream、std::ostreamのインスタンスを選択できるようになった。

IOStreamSelectorは以下のようになる。

```cpp
    //  example/ref_async_r5/arg.h 14

    class IOStreamSelector {
    public:
        IOStreamSelector(std::string ifile, std::string ofile)
            : ifile_{std::move(ifile)}, ifs_{}, is_{nullptr}, ofile_{std::move(ofile)}, ofs_{}, os_{nullptr}
        {
        }

        bool          Open();
        std::istream& GetIStream();
        std::ostream& GetOStream();

    private:
        // ...
    };
```
```cpp
    //  example/ref_async_r5/arg.cpp 36

    namespace {
    template <typename FSTREAM, typename IOSTREAM>
    bool select_iostream(std::string const& filename, FSTREAM& fs, IOSTREAM& cin_cout, IOSTREAM*& output)
    {
        output = &cin_cout;

        if (filename.size() != 0) {
            fs.open(filename);
            if (!fs) {
                return false;
            }
            output = &fs;
        }

        return true;
    }
    }  // namespace

    bool IOStreamSelector::Open()
    {
        if (!select_iostream(ifile_, ifs_, std::cin, is_)) {
            return false;
        }

        return select_iostream(ofile_, ofs_, std::cout, os_);
    }

    std::istream& IOStreamSelector::GetIStream()
    {
        assert(is_ != nullptr);

        return *is_;
    }

    std::ostream& IOStreamSelector::GetOStream()
    {
        assert(os_ != nullptr);

        return *os_;
    }
```

## 11.14 自動統合テスト用ソースコード変更のための単体テスト <a id="SS_11_14"></a>
追加機能に対する単体テストを以下に示す。
なお、新規単体テストはファイルの生成、書き込み、読み込みを行うため、

* 単体テストの実行前に、結果に影響を与えるファイルを削除する
* 単体テストの実行後に、単体テストで生成したファイルを削除する

を行う必要がある。

* 前者を行うのがSetUp()
* 後者を行うのがTearDown()

である。

```cpp
    //  example/ref_async_r5/arg_ut.cpp 18

    class Refactorin_5 : public ::testing::Test {  // google testクラス
    protected:
        virtual void SetUp() noexcept override
        {
            remove_file(ofilename);  // ファイルがあると、テストがエラーするので。
            remove_file(ifilename);
        }

        virtual void TearDown() noexcept override
        {
            remove_file(ofilename);  // ローカルリポジトリにゴミを残さない。
            remove_file(ifilename);
        }

        static void remove_file(std::string const& filename) noexcept
        {
            if (std::filesystem::exists(filename)) {
                std::filesystem::remove(filename);
            }
        }
    };

    TEST_F(Refactorin_5, IOStreamSelector)
    {
        {
            auto ios = IOStreamSelector{"", ofilename};

            ASSERT_TRUE(ios.Open());
            ASSERT_TRUE(&std::cin == &ios.GetIStream());
        }
        ASSERT_TRUE(std::filesystem::exists(ofilename));

        {
            {  // テスト用ファイルの作成
                auto ofs = std::ofstream{};

                ofs.open(ifilename);
                ASSERT_TRUE(ofs);

                ofs << "test";
            }
            ASSERT_TRUE(std::filesystem::exists(ifilename));

            auto ios = IOStreamSelector{ifilename, ""};

            ASSERT_TRUE(ios.Open());
            ASSERT_TRUE(&std::cout == &ios.GetOStream());

            auto file_contents = std::string{};

            ios.GetIStream() >> file_contents;
            ASSERT_EQ("test", file_contents);
        }
    }

    TEST_F(Refactorin_5, getopt)
    {
        {
            char        p[]    = "p";
            char* const argv[] = {p};

            auto ret = getopt(array_length(argv), argv);

            ASSERT_TRUE(ret);
            ASSERT_EQ("", ret.value().ifile);
            ASSERT_EQ("", ret.value().ofile);
        }
        // ...
    }
```

## 11.15 自動統合テストの実装 <a id="SS_11_15"></a>
ref_async_r5に追加された機能をスクリプト言語(下記例ではbash)等から利用することで、
下記のような自動統合テスト(非手作業統合テスト)を開発することができる。
入力文字列や入力タイミングのバリエーションを増やすこと等によってこの方法を発展させれば、
堅固な自動統合テストにすることも可能である。

```sh
    //  example/ref_it/it.sh 45

    # $IFILEの作成
    cat << IFILE_END > $IFILE
    +abcdef
    +ddd
    +ffff
    =
    IFILE_END

    # expectの生成
    gen_expect "ABCDEF" "DDD" "FFFF" > $OFILE_EXP

    $TARGET -i $IFILE -o $OFILE_ACT

    declare -r diff_result1=$(diff $OFILE_EXP $OFILE_ACT)

    # $TARGETが正常動作すれば、文字列diff_result1の長さは0
    [[ -n "$diff_result1" ]] && exit $LINENO
```

---

[インデックス](seminer_intro.md#SS_1_2)/[章の先頭](refactring_expamples.md#SS_11)/[次の章](concurrency.md#SS_12)

---



<a id="SS_11_999"></a>

