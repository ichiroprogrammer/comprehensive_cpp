<!-- ./md/concurrency.md -->
# 12 並行処理 <a id="SS_12"></a>
03以前のC++は、並行処理に関して十分な機能を備えていなかったため、
多くのソフトウェア開発ではOSネイティブなAPIを使用せざるを得なかった。
11以降のC++は、下記するような言語拡張、
STLの大幅な機能追加等により、この問題の軽減に成功している。

* [ラムダ式](core_lang_spec.md#SS_15_10_3)
* std::futre、std::async、std::promiseによる[Future](design_pattern.md#SS_9_2_4)パターンのサポート
* std::unique_lock、std::condition_variableによるイベント通知
* ロック機構のRAIIのサポート(「[RAII(scoped guard)](design_pattern.md#SS_9_1_3)」参照)
* std::atomic等によるアトミック処理の簡易化

本章では、「[自動統合テスト](process_and_infra.md#SS_10_2_4)」で開発したref_async_r5を改善することによって、
これらを用いたC++11での並行プログラミングを例示する。

なお、本来であればこの章は「[デザインパターン](design_pattern.md#SS_9)」に含めるべきだろうが、
サンプルコードの説明の都合上ここに掲載することとした。

___

__この章の構成__

12.1 [ref_async_r5改善プログラムの要件](concurrency.md#SS_12_1)  
&emsp;12.1.1 [Controller](concurrency.md#SS_12_1_1)  
&emsp;12.1.2 [View](concurrency.md#SS_12_1_2)  
&emsp;12.1.3 [Model](concurrency.md#SS_12_1_3)  

12.2 [非同期処理とその管理](concurrency.md#SS_12_2)  
&emsp;12.2.1 [TwoPhaseTaskIF(TwoPhaseTaskPtr)](concurrency.md#SS_12_2_1)  
&emsp;12.2.2 [Dispatcher](concurrency.md#SS_12_2_2)  
&emsp;12.2.3 [TwoPhaseTaskPtrキュー管理機構](concurrency.md#SS_12_2_3)  

12.3 [ref_async_r6の構造](concurrency.md#SS_12_3)  
12.4 [まとめ](concurrency.md#SS_12_4)  
  
  

___


[インデックス](seminer_intro.md#SS_1_2)/[章の最後](concurrency.md#SS_12_999)/[次の章](template_meta_programming.md#SS_13)

___


## 12.1 ref_async_r5改善プログラムの要件 <a id="SS_12_1"></a>
「[自動統合テスト](process_and_infra.md#SS_10_2_4)」で開発したref_async_r5は、
少なくとも以下のような並行処理にまつわる問題を持っている。

1. メインスレッドのメインループがstd::getline()でブロックしてしまうため、
   ネットワーク等の複数種類の同時入力には対応できない。
2. ref_async_r5のModel(ref_async_r5のModelはref_async_r3のModelと同じ)
   は2つ以上のスレッドを同時実行できない。

問題1に関しては、複数種類の同時入力に対応できる構造への改善のみを行う
(本章の目的から逸脱するため、複数種類の入力への実際の対応は行わない)。
問題2に関しては、Modelが開始できるスレッドの上限を持たないような改善を行う。
この変更により、ref_async_r5では起こらなかったViewからの出力が競合する問題が発生するため、
その対処も行う。

以上を踏まえ、ref_async_r5改善プログラムは以下のようなものになる。

* プログラム名をref_async_r6(不適切だが、名前の継承とわかり易さを優先する)。
* ref_async_r6のModelは、同時に実行できるスレッド数の上限を持たない。
* ref_async_r5と同じ統合テスト項目
  (「[自動統合テストのための仕様追加](refactring_expamples.md#SS_11_12)」参考)をパスしなければならない。
    * コマンド処理が終了したときの出力が競合してはならない。
    * ref_async_r5と同様にコマンド処理の順番はファースト・イン・ファースト・アウトとする。
* 複数種類の同時入力に対応できる構造にする(メインスレッドがstd::getline()でブロックしない構造)。

以上の条件を満たすref_async_r6の概念的なシーケンス図を下記する。

<!-- pu:plant_uml/ref_async_r6_seq_concept.pu--><p><img src="data:image/png;base64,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" /></p>

### 12.1.1 Controller <a id="SS_12_1_1"></a>
上記したようにref_async_r6は、メインスレッドでstd::getline()を実行することができないため、
Controllerがその内部スレッドからstd::getline()を呼び出すことで、
コマンド入力に対応することにする。

std::geline()により受信したコマンドのエラーコードは、ref_async_r6のexitコードになるため、
そのエラーコードをController外部から取り出せる必要がある。
その取り出しが簡単に実現できるため、
スレッド生成にはstd::thread()ではなく、std::async()を使用する。

なお、std::async()の戻り値であるstd::future<>のデストラクタは、
管理対象スレッドの終了を待つため、そのスレッドが終了しない場合ハングアップを引き起こす。
これに対処するためには、プログラムが終了手続きに入る前に
(典型的にはexit()を呼び出すか、main()がreturnする前に)スレッドを終了させる必要がある。
このことは、旧来のstd::threadを使用する場合、
スレッドが終了しないことによってthread::join()が永久にリターンしないことと同様である。

以上のような条件から、Controllerは以下のようになる。

```cpp
    //  example/ref_async_r6/controller.h 8

    class Controller {
    public:
        explicit Controller(Model& model, std::istream& is) : model_{model}, is_{is}, future_{} {}

        /// @brief 入力を受け取るスレッドを起動する
        void WatchInput();

        /// @brief 上記スレッドが終わるまで待ち合わせて、スレッドのリターンコードを返す。
        int GetExitCode();

    private:
        std::optional<int> dispatch(std::string const& command);
        int                watch_input();  // WatchInputが開始するスレッドの中身

        Model&           model_;
        std::istream&    is_;
        std::future<int> future_;
    };
```

```cpp
    //  example/ref_async_r6/controller.cpp 7

    void Controller::WatchInput()
    {
        future_ = std::async(std::launch::async, [this] { return watch_input(); });
    }

    /// @brief Controllerのメインループ。std::istreamからコマンド文字列を受け取る。
    /// @return ループ終了の原因がエラーであるならば非0。そうでなければ0。
    ///         この値は、GetExitCode()により取得できる。
    int Controller::watch_input()
    {
        for (;;) {
            auto buffer = std::string{};

            if (std::getline(is_, buffer)) {
                if (auto exit_code = dispatch(buffer)) {
                    return *exit_code;
                }
            }
        }

        assert(false);
        return 0;
    }

    /// @brief 受け取った文字列をパースして、ディスパッチする
    /// @param std::istreamから受け取った文字列
    /// @return プログラムを終了する場合、exitコードを返す
    std::optional<int> Controller::dispatch(std::string const& command)
    {
        switch (command.at(0)) {
        case '+':
            model_.ConvertStoreAsync(command.substr(1));
            return std::nullopt;
        case '.':
            // do nothing
            return std::nullopt;
        case '=':
            Dispatcher::Inst().Stop();  // プログラム終了処理
            return 0;
            // ...
        }
    }

    int Controller::GetExitCode() { return future_.get(); }
```

上記ソースコードで使用しているDispatcherについては「[Dispatcher](concurrency.md#SS_12_2_2)」で解説する。

### 12.1.2 View <a id="SS_12_1_2"></a>
「出力が競合してはならない」という要件は、以下のどちらかの方法で対処できる。

1. std::istreamに対する一連の出力をロック(std::mutex)により排他制御する。
2. std::istreamへの出力を行う一連の処理を特定の単一スレッドで行う(これにより処理が直列になる)。

ref_async_r6程度の単純なソフトウェアであれば上記1がシンプルな解となるが、
GUI APIを使用するような、ある程度複雑なアプリケーションの実装では、
上記2を選択するのが一般的である
(ちなみにWindowsアプリケーションの処理系であるWPFでは、
GUI操作はメインスレッドのみに限定されている)。

ref_async_r6では、上記1を選択し、
「スレッドセーフでない処理(Viewの出力)を特定の単一スレッドで行うことにより、その競合を回避する」
例を示す。

[MVC](design_pattern.md#SS_9_5_2)の構造により、Viewの出力は、Modelの状態変更(メンバー変数の変更)
をトリガーとして(通常はそのコンテキスト上で)行われるため、
Viewの出力が競合するのであれば、その前段のModelのメンバ変数変更も競合する。
Viewの改善では、この両競合を同時に回避することはできないため、
「スレッドセーフでない処理を特定の単一スレッドで行うことにより、その競合を回避する」
機構はView以外の場所で作るべきであると判断できる。
よって、Viewには、ほぼ変更する必要がない。

```cpp
    //  example/ref_async_r6/view.h 7

    class View : public Observer {
    public:
        explicit View(std::ostream& os) noexcept : Observer{}, os_{os} {}

    private:
        virtual void update(Model const& model) override;

        std::ostream& os_;
    };
```

```cpp
    //  example/ref_async_r6/view.cpp 3

    void View::update(Model const& model)
    {
        for (auto const& str : model.GetStrings()) {  //   コメントを除き
            os_ << str << std::endl;                  //   ref_async_r4/view.cppと同じ
        }
    }
```

### 12.1.3 Model <a id="SS_12_1_3"></a>
Modelの要件は、以下のようなものである。

1. Controllerから渡された文字列をModel::ConvertStoreAsync()により非同期に処理する。
2. Model::ConvertStoreAsync()は渡された文字列をdo_heavy_algorithm()によって別の文字列に変換する。
3. 変換された文字列をModel::strings\_に保存し、Model::notify()を呼び出す。
4. Model::notify()は、Observerを経由してView::Update()を呼び出す。

この動作の制約条件として、

1. Modelは、同時実行されるModel::ConvertStoreAsync()の個数の上限値を持たない
   (複数個のスレッドを管理できなければならない)。
2. Model::ConvertStoreAsync()の並行呼び出しにより生成されたそれぞれの文字列は、
   それに対応するModel::ConvertStoreAsync()の呼び出し順序のまま保存されなければならない。
3. ViewからのModelの状態表示は、別の状態表示と競合してはならない。

制約条件1から、Modelは複数個のスレッドを管理する必要がある(他のクラスに委譲しても良い)。
制約条件2、3からModel::ConvertStoreAsync()で起動されたスレッドのコンテキスト上で、
変換された文字列をModel::strings\_に保存することや、View::Update()を呼び出すことはできない
(「[View](concurrency.md#SS_12_1_2)」参照)。こうしなければ競合が発生してしまう。

このような制約を回避するため、スレッド管理を行う以下の2つのクラスを導入する。

* [TwoPhaseTaskIF(TwoPhaseTaskPtr)](concurrency.md#SS_12_2_1)
* [Dispatcher](concurrency.md#SS_12_2_2)

これらは「スレッドセーフでない処理を特定の単一スレッドで行うことにより、その競合を回避する」
機構も内包している。

まずは、この2つのクラスを使用して改善したModelのソースコードを以下に示す。

```cpp
    //  example/ref_async_r6/model.h 10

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
        Model()  = default;
        ~Model() = default;
        void                            ConvertStoreAsync(std::string&& input);
        void                            Attach(Observer& observer);
        void                            Detach(Observer& observer);
        std::vector<std::string> const& GetStrings() const noexcept { return strings_; }

    private:
        void notify() const;

        std::vector<std::string> strings_{};
        std::list<Observer*>     observers_{};
    };
```

```cpp
    //  example/ref_async_r6/model.cpp 5

    void Model::ConvertStoreAsync(std::string&& input)
    {
        TwoPhaseTaskPtr task = MakeTwoPhaseTaskPtr([str = std::move(input)] { return do_heavy_algorithm(str); },
                                                   [this](auto&& str) {
                                                       strings_.emplace_back(std::move(str));
                                                       notify();
                                                   });

        Dispatcher::Inst().Invoke(std::move(task));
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

Model::ConvertStoreAsync()を除いて、ref_async_r5で使用したModelとほぼ同じである。
なお、上記TwoPhaseTaskPtrは、

```cpp
    //  example/ref_async_r6/lib.h 13

    /// @typedef TwoPhaseTaskPtr
    /// @brief std::unique_ptr<TwoPhaseTaskIF>オブジェクトを便利に使うためのエイリアス。
    using TwoPhaseTaskPtr = std::unique_ptr<TwoPhaseTaskIF>;
```

と定義されている。

## 12.2 非同期処理とその管理 <a id="SS_12_2"></a>
Model::ConvertStoreAsync()の処理は、以下の2つから成立している。

1. Model::ConvertStoreAsync()で行う処理を2つのラムダ式にして、
   それらを引数にしてMakeTwoPhaseTaskPtr()を呼び出し、TwoPhaseTaskPtrオブジェクトを生成する。
2. そのTwoPhaseTaskPtrオブジェクトを引数にしてDispatcher::Invoke()を呼び出す。

そのソースコードから推測できるように、Model::ConvertStoreAsync()は、

* その処理の実行をTwoPhaseTaskPtrオブジェクトに委譲する。
* TwoPhaseTaskPtrオブジェクトの管理等をDispatcherに委譲する。

以下にその詳細を説明する。

### 12.2.1 TwoPhaseTaskIF(TwoPhaseTaskPtr) <a id="SS_12_2_1"></a>
ModelからDispatcherへ委譲されるラムダ式を管理するための基底クラスとして、
以下のようなTwoPhaseTaskIFを定義する。

```cpp
    //  example/ref_async_r6/lib.h 20

    /// @brief Dispatcherに代理実行するためのタスクを定義するためのクラスのインターフェース。
    ///        TwoPhaseTask<>のベースクラス。
    class TwoPhaseTaskIF {
    public:
        TwoPhaseTaskIF() = default;

        void DoPreTask() { do_pre_task(); }
        bool IsPreTaskDone() const { return is_pre_task_done_; }
        void PreTaskDone() { is_pre_task_done_ = true; }
        bool DoPostTask() { return do_post_task(); }
        virtual ~TwoPhaseTaskIF() = default;

        // ...

    private:
        bool is_pre_task_done_{false};

        virtual void do_pre_task()  = 0;
        virtual bool do_post_task() = 0;
    };
```

TwoPhaseTaskIFから派生する以下のような具象クラス`TwoPhaseTask<PRE, POST>`を定義する。

```cpp
    //  example/ref_async_r6/lib.h 93

    /// @brief Dispatcherが管理するタスクを管理するTwoPhaseTaskIFの具象クラス
    /// @tparam PRE  非同期に行われる処理を記述したラムダ式の型。重い処理を行う。
    /// @tparam POST PREの実行の結果をModelに保存するラムダ式の型。
    ///               この処理は、スレッドセーフでないため、単一のスレッドで行う。
    ///               ブロックしたり、重い処理を行ってはならない。
    template <typename PRE, typename POST>
    class TwoPhaseTask final : public TwoPhaseTaskIF {
    public:
        using Result = decltype(std::declval<PRE>()());  // PRE()の戻り値型

        // POSTは、bool post(T)のような関数型でなければならない。
        static_assert(std::is_same_v<bool, decltype(std::declval<POST>()(Result()))>);

        TwoPhaseTask(PRE pre_task, POST post_task) : pre_task_{pre_task}, post_task_{post_task}, result_{} {}

        virtual ~TwoPhaseTask() override = default;

    private:
        /// @brief PREを非同期実行し、終了をDispatcherに通知
        virtual void do_pre_task() override
        {
            result_ = std::async(std::launch::async, [this] {
                auto ret = Result{pre_task_()};
                Dispatcher::Inst().Notify(*this);
                return ret;
            });
        }

        /// @brief PREの戻り値を添えてPOSTを同期実行
        virtual bool do_post_task() override { return post_task_(result_.get()); }

        PRE                 pre_task_;
        POST                post_task_;
        std::future<Result> result_;
    };
```

すでに掲載したが、念のため再度TwoPhaseTaskPtrの定義を示す。

```cpp
    //  example/ref_async_r6/lib.h 13

    /// @typedef TwoPhaseTaskPtr
    /// @brief std::unique_ptr<TwoPhaseTaskIF>オブジェクトを便利に使うためのエイリアス。
    using TwoPhaseTaskPtr = std::unique_ptr<TwoPhaseTaskIF>;
```

TwoPhaseTaskPtrオブジェクト(TwoPhaseTaskIFオブジェクトとほぼ等価)
の生成を行うファクトリ関数を以下のように定義する。

```cpp
    //  example/ref_async_r6/lib.h 132

    /// @brief TwoPhaseTaskIFオブジェクトを生成するファクトリ関数
    /// @tparam PRE       TwoPhaseTaskのPRE
    /// @tparam POST_BODY TwoPhaseTaskのPOSTの中身で、戻り値はvoid
    template <typename PRE, typename POST_BODY>
    TwoPhaseTaskPtr MakeTwoPhaseTaskPtr(PRE pre_task, POST_BODY post_body)
    {
        using T        = decltype(std::declval<PRE>()());
        auto post_task = [post_body](T&& pre_result) {
            post_body(std::move(pre_result));
            return true;
        };

        return std::make_unique<TwoPhaseTask<PRE, decltype(post_task)>>(pre_task, post_task);
    }
```

TwoPhaseTask<>は以下のような前提を持つ。

* コンストラクタの第1引数(pre_task)で渡されたラムダ式は、
  ある程度の期間、ブロックしてしまうような時間のかかる処理である可能性がある。
* コンストラクタの第2引数(post_task)で渡されたラムダ式は、短時間で処理できる。

DispatcherやTwoPhaseTaskPtrオブジェクトは以上の前提から、以下のような処理を行う。

* TwoPhaseTaskPtrオブジェクトのDoPreTask()が呼び出されると、
  新しいスレッドを起動し、そのコンテキスト上でpre_taskを実行し、その完了をDispatcherに通知する。
* 通知を受けたDispatcherは、
  メインスレッド上で呼び出されたDispatcher::ExecUntilStop()のコンテキスト上で、
  通知をしたTwoPhaseTaskPtrオブジェクトのDoPostTask()を呼び出す。
* TwoPhaseTaskPtrオブジェクトのDoPostTask()は、
  そのTwoPhaseTaskPtrオブジェクトのDoPreTask()で生成された結果を引数としてpost_taskを実行する
  (この処理はメインスレッドのコンテキスト上で順次処理されるため排他の必要がない)。

### 12.2.2 Dispatcher <a id="SS_12_2_2"></a>
Dispatcherは、「[TwoPhaseTaskIF(TwoPhaseTaskPtr)](concurrency.md#SS_12_2_1)」で説明した動作に加え、
以下のような特徴、前提を持つ。

* Dispatcherは、[Singleton](design_pattern.md#SS_9_3_1)として実装され、
  ref_async_r6のどこからでもそのpublic関数を呼び出すことができる。
* Dispatcher::ExecUntilStop()は、メインスレッド上でイベント待ちループを形成し、
  Dispatcher::Stop()が呼び出されると、そのループを抜ける。
* Dispatcher::Invoke()は、TwoPhaseTaskPtrオブジェクトを自分のキューにプッシュし、
  そのオブジェクトのDoPreTask()を呼び出す。
* Dispatcherは、TwoPhaseTaskPtrオブジェクトからのDoPreTask()完了イベント通知を受け、
  Dispatcher::ExecUntilStop()のコンテキスト上で、
  そのオブジェクトのDoPostTask()を呼び出す。
  この処理は特定の単一スレッド(メインスレッド)で実行される(直列化される)ため、
  スレッドセーフでない処理はここで処理されることを前提としている。

Dispatcherのクラス宣言、定義を下記する。

```cpp
    //  example/ref_async_r6/lib.h 49

    /// @brief InvokeされたTwoPhaseTaskPtrの
    ///         * PreTaskを非同期に呼び出し、終了時自分に通知する。
    ///         * PreTask終了通知をトリガーに、PreTaskの結果を引数にしてPostTaskを
    ///           ExecUntilStop()のコンテキスト上で呼び出す。
    ///        ExecUntilStop()は、Stop()が呼び出されるまでリターンしない。
    class Dispatcher {
    public:
        static Dispatcher& Inst();

        /// @brief TwoPhaseTaskPtrを登録してPreTaskを非同期実行。
        /// @param TwoPhaseTaskPtrオブジェクトのrvalue。
        void Invoke(TwoPhaseTaskPtr&&);

        /// @brief 登録されているTaskの処理が終わったら、ExecUntilStop()がリターンする。
        void Stop();

        /// @brief PreTaskがその終了を通知する
        void Notify(TwoPhaseTaskIF& task);

        /// @brief 終了したPreTaskの対のPostTaskをPreTaskの戻り値を添えて呼び出す。
        void ExecUntilStop();

        // ...

    private:
        Dispatcher() = default;
        TwoPhaseTaskPtr pop_task();
        void            push_task(TwoPhaseTaskPtr&& task, bool stop);

        std::mutex mutex_{};

        std::queue<TwoPhaseTaskPtr> two_phase_tasks_{};
        std::condition_variable     pre_task_done_{};
        bool                        stoped_{false};
    };
```

Dispatcherのメンバ関数定義は、次節に掲載する。

### 12.2.3 TwoPhaseTaskPtrキュー管理機構 <a id="SS_12_2_3"></a>
これまでの説明やソースコードからわかるように、ref_async_r6の並行処理は、
TwoPhaseTaskPtrのキュー管理機構によって実現されている。
TwoPhaseTaskPtrのキュー管理機構は、
下記表に示したDispatcher内部のSTLクラスにより実装されている。
ここでは、その詳細について説明を行う。

|  型                           | インスタンス                  | 役割                         |
|:------------------------------|:------------------------------|:-----------------------------|
| `std::queue<TwoPhaseTaskPtr>` | Dispatcher::two_phase_tasks\_ | TwoPhaseTaskPtrキュー        |
| std::condition_variable       | Dispatcher::pre_task_done\_   | イベント待ち、イベント通知   |
| std::mutex                    | Dispatcher::mutex\_           | TwoPhaseTaskPtrキューの排他  |
| `std::unique_lock<std::mutex>`| 関数ローカル                  | イベント待ち解除時の排他     |
| `std::lock_guard<std::mutex>` | 関数ローカル                  | mutex\_のRAII                |

なお、std::condition_variableを用いたイベント待ちに、

```cpp
    std::condition_variable::wait(lock)
```

を使用する場合、「[Spurious Wakeup](glossary.md#SS_17_5_16)」への対処が必要になるが、

```cpp
    std::condition_variable::wait(lock, 関数オブジェクト)
```

にはその対処が含まれているため、前者を非推奨とし、ここでは後者を使用する。

TwoPhaseTaskPtrキュー管理機構はDispatcher::Invoke()が呼び出されることを起点にして、 
以下のようなプッシュ処理を行う。

1. MakeTwoPhaseTaskPtr()により生成されたTwoPhaseTaskPtrオブジェクトを引数にして、
   Dispatcher::Invoke()が呼び出される。
2. Dispatcher::Invoke()はその仮引数であるTwoPhaseTaskPtrオブジェクトを引数にして、
   Dispatcher::push_task()を呼び出す。
3. Dispatcher::push_task()は、Dispatcher::mutex\_によって排他されたセクションで
   (pop_task()との競合があり得る)、
   TwoPhaseTaskPtrオブジェクトをDispatcher::two_phase_tasks\_へプッシュする
   (その後、そのオブジェクトのDoPreTask()を実行し、非同期処理を開始させる)。

```cpp
    //  example/ref_async_r6/lib.cpp 13

    void Dispatcher::Invoke(TwoPhaseTaskPtr&& task) { push_task(std::move(task), false); }

    void Dispatcher::push_task(TwoPhaseTaskPtr&& task, bool stop)
    {
        auto* st = task.get();
        assert(st != nullptr);
        {
            auto lock = std::lock_guard{mutex_};
            if (stoped_) {
                return;
            }
            stoped_ = stop;
            two_phase_tasks_.push(std::move(task));
        }
        st->DoPreTask();
    }
```

TwoPhaseTaskPtrキュー管理機構は以下のようにしてTwoPhaseTaskPtrオブジェクトのポップ処理を行う。

1. Dispatcher::ExecUntilStop()は、Dispatcher::pop_task()の中で、
   Dispatcher::pre_task_done\_.wait()によりイベント待ちを行う。
2. イベント待ち解除はDispatcher::Notify()中から、
   pre_task_done\_.notify_all()が呼び出されることによって行われる。
3. 「pre_task_done\_.notify_all()が呼び出され」且つ、
   「Dispatcher::two_phase_tasks\_の先頭TwoPhaseTaskPtrオブジェクトの非同期処理が完了」
   していれば、Dispatcher::pop_task()のイベント待ち状態は解除される。
4. Dispatcher::pop_task()のイベント待ち解除時に発生するクリティカルセクションは、
   `std::unique_lock<mutex>`によって保護される(push_task()との競合があり得る)。
5. このクリティカルセクションの中で、
   Dispatcher::two_phase_tasks\_からTwoPhaseTaskPtrオブジェクトがポップされることで、
   そのTwoPhaseTaskPtrオブジェクトはキューの管理対象外となる
   (その後、そのTwoPhaseTaskPtrオブジェクトがスコープアウトした時点で自動deleteされる)。

```cpp
    //  example/ref_async_r6/lib.cpp 43

    void Dispatcher::ExecUntilStop()
    {
        for (;;) {
            auto task = TwoPhaseTaskPtr{pop_task()};

            if (!task->DoPostTask()) {
                assert(two_phase_tasks_.empty());
                stoped_ = false;
                break;
            }
        }
    }

    void Dispatcher::Notify(TwoPhaseTaskIF& task)
    {
        auto lock = std::lock_guard{mutex_};

        task.PreTaskDone();
        pre_task_done_.notify_all();  // pop_taskでのイベント待ち解除
    }

    TwoPhaseTaskPtr Dispatcher::pop_task()
    {
        auto lock = std::unique_lock{mutex_};

        pre_task_done_.wait(lock, [this]() noexcept {  // イベント待ち
            return !two_phase_tasks_.empty() && two_phase_tasks_.front()->IsPreTaskDone();
        });

        // キューからのTwoPhaseTaskPtrオブジェクトのポップ
        auto task = TwoPhaseTaskPtr{std::move(two_phase_tasks_.front())};
        two_phase_tasks_.pop();

        return task;
    }
```

## 12.3 ref_async_r6の構造 <a id="SS_12_3"></a>
ここまでで説明したように主に以下の5つのクラスがref_async_r6を構成する。

* [Controller](concurrency.md#SS_12_1_1)
* [View](concurrency.md#SS_12_1_2)
* [Model](concurrency.md#SS_12_1_3)
* [TwoPhaseTaskIF(TwoPhaseTaskPtr)](concurrency.md#SS_12_2_1)
* [Dispatcher](concurrency.md#SS_12_2_2)

まずは、ref_async_r6のクラス図によりそれらの依存関係を示す。

<!-- pu:plant_uml/ref_async_r6_class.pu--><p><img src="data:image/png;base64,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" /></p>

すでに定義したref_async_r6の動作仕様を改めて下記する。

1. 標準入力から文字列を受け取り、
2. 文字列をパースし、コマンドと引数文字列に分離し、
3. 引数文字列を、時間のかかるアルゴリズムで別の文字列に変換し、
4. 変換文字列を記録し、
5. 記録した全ての変換文字列をstd::coutに出力する。

上記クラスを使い、この動作仕様を実現するシーケンス図を下記する。

<!-- pu:plant_uml/ref_async_r6_seq.pu--><p><img src="data:image/png;base64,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" /></p>

## 12.4 まとめ <a id="SS_12_4"></a>
本章では、C++03から大幅に改善されたC++11以降の機能を使い、並行処理プログラミングについて解説したが、
文脈に沿わなかったことにより、説明を割愛した事項もあるため、以下に改めて注意点をまとめる。

* C++11以降では、以下のような方法で競合回避のための排他制御ができる。
    1. std::atomicにより、基本型の演算をアトミックに行う。
    2. std::mutexにより、クリティカルセクションを保護する。
    3. スレッドセーフでないな処理を特定の単一スレッドで行う。

* 一般に、組み込み型演算の競合回避には排他制御1が、オブジェクト操作等の競合回避には排他制御2が、
  それより複雑な競合回避(GUI API内部での競合回避等)には排他制御3が向いている。

* [注意] volatileはメモリアクセスの最適化を防ぐためのものであり、
  std::atomicは異なるコンテキストからのメモリのアクセス競合を防ぐものである。
  従って、全く用途が異なる。

* 排他制御1を使用し、スピンロックを実装できる(「[固定長メモリプール](dynamic_memory_allocation.md#SS_14_2_1)」参照)。

* 排他制御2を使用する場合、[RAII(scoped guard)](design_pattern.md#SS_9_1_3)を使用する。
    * lock()/unlock()を直接ソースコードに書かない。代わりに`std::lock_guard<std::mutex>`を使用する。

* 排他制御3を使用する場合、アーキテクチャに大きな影響を与えるため、
  それが必要になるのであれば、できるだけ早期に対応する。

* より直感的な記述ができるため、std::thread(とstd::promiseやstd::packaged_task)
  よりstd::asyncを優先して使用する(「[Future](design_pattern.md#SS_9_2_4)」参照)。
    * std::asyncを使用する場合、第1引数にはstd::launch::asyncを指定する。
    * std::thread、std::asyncから起動されるスレッドのエントリー関数オブジェクトは、
      プログラムが終了手続きに入る前にreturnさせる。
      そうしなければ、終了時にプログラムがクラッシュするか、ハングアップする。
    * std::asyncは処理を非同期に行うための機構であり、
      従ってその内部処理が排他制御のロック(std::mutex等)を行わないようにする。

* OSネイティブなAPIよりも、C++STLを優先して使用する。
    * イベント待ちには、std::condition_variableを優先して使用する
      (ビジーループは、よほどの理由がない限り使用しない)。

並行処理はそれ自体が複雑であり、その実装やデバッグは難しい。
一方でハードウェア性能を十分に引き出すソフトウェアの開発には絶大な効果を発揮する方法であるため、
多くのプログラマにとって、避けて通ることはできない、時間を投資するに値する技術である。
そのことを良く心得て、実践に当たってほしい。


---

[インデックス](seminer_intro.md#SS_1_2)/[章の先頭](concurrency.md#SS_12)/[次の章](template_meta_programming.md#SS_13)

---


<a id="SS_12_999"></a>

