<!-- ./md/software_practice.md -->
# ソフトウェアプラクティス <a id="SS_2"></a>

ピーター・ドラッカーは著書『プロフェッショナルの条件』の中で、次のような逸話を紹介している。

> 紀元前440年頃、ギリシャの彫刻家フェイディアスは、アテネのパンテオンの庇に設置される彫刻群を完成させた。
> 彼が提出した請求書に対し、アテネの会計官は「見えない部分まで精緻に仕上げる必要はない」として支払いを拒否した。
> これに対しフェイディアスは、「私の仕事は神々に見られている」と答えたと伝えられている。


この逸話からドラッカーは、「見えない部分まで完璧に作り込む」という姿勢に、
プロフェッショナルとしての高い倫理観と完全性へのこだわりが表れているとし、
真のプロフェッショナリズムのあり方として紹介している。フェイディアスの教訓は、
プロフェッショナルが目先の利益や他者の評価に左右されることなく、
自らが信じる「完全性」を追求し続ける姿勢の重要性を示している。
ドラッカーはこのような生き方を「integrity（誠実さ・高潔さ）」と呼び、プロフェッショナルに求められる数多くの資質の中でも、最も重要なものであると断言している。

プロフェッショナリズムの本質は、単なる知識や技術にとどまらない。見えない部分にも手を抜かず、
全力を尽くす――その深い責任感と献身こそが、真の価値を生み出すのである。

以下に、ソフトウェアエンジニアがこのプロフェッショナルなレベルに到達するために重要だと筆者が考える原則・法則を紹介する。

* プログラマの行動に関する原則・法則
    * [守破離](software_practice.md#SS_2_1)
    * [DRYの原則](software_practice.md#SS_2_2)
    * [KISSの原則](software_practice.md#SS_2_3)
    * [ボーイスカウトの規則](software_practice.md#SS_2_4)
    * [YAGNIの原則](software_practice.md#SS_2_5)
    * [Name and Conquer](software_practice.md#SS_2_6)
    * [ノコギリの刃を研ぐ](software_practice.md#SS_2_7)
    * [推定有罪](software_practice.md#SS_2_8)

* デザイン、プログラミングに関する原則・法則
    * [デメテルの法則](software_practice.md#SS_2_9)
    * [コンウェイの法則](software_practice.md#SS_2_10)
    * [Inside-Outの原則](software_practice.md#SS_2_11)
    * [SOLID](software_practice.md#SS_2_12)


___


[インデックス](comprehensive_intro.md#SS_1_3)/[章の最後](software_practice.md#SS_2_999)/[次の章](architecture.md#SS_3)

___

## 守破離 <a id="SS_2_1"></a>
「守破離」とは、日本の伝統武道、技芸の修行者が歩むべき習熟モデルである。
「守」、「破」、「離」それぞれが以下のような修行者の習熟レベルと、それに基づいた行動規範を表す。

* 「守」- 未熟な修行者であり、まずは、先人の残した「形(型)」を無批判に受け入れ、それを反復すること
* 「破」-「形」に習熟した修行者であり、「形」に自らの工夫を加えながら、より高いレベルを探求すること
* 「離」- 最高レベルに到達した修行者であり、自らが「形」を作り出すこと

ソフトウェアエンジニアリングの世界においても、守破離の成長モデルは極めて有効である。
初学者は、まず確立された原則やパターンを学び、それを忠実に実践することから始める。
やがて経験を積むにつれて、その原則の背景にある本質を理解し、状況に応じた柔軟な適用が可能となる。
そして最終的には、新しい問題に対して独自の解決策を生み出せるレベルに到達する。
このドキュメントが、その成長の一助となることを願っている。

## DRYの原則 <a id="SS_2_2"></a>
DRYとは、"Don't repeat yourself."の略であることから推測できるように、
「ソフトウェア開発での繰り返し作業や成果物の重複を避けよ」という原則である。

### 作業の繰り返し <a id="SS_2_2_1"></a>
ソフトウェア開発におけるプログラマのワークフローは下記のようなものである。

<!-- pu:plant_uml/general_workflow.pu--><p><img src="data:image/png;base64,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" /></p>

ソフトウェア開発において、この流れの繰り返しは避けられないが、
この一連の作業のうち、少なくとも「ソースコードのビルドとデプロイ」と、
「新規ソースコード周辺の回帰テスト」での手作業のほとんどを自動化により回避可能である。

もし、これらにまつわる作業のほとんどが手動で行われていれば、 これらに多くの工数が奪われる。
また、手作業によるミスは避けられず、それによりさらに多くの工数が奪われる。

容易に推測できるように、これらの自動化は絶大な効果を発揮するため、
生産性改善の必須項目となっている(「[自動単体テスト](process_and_infra.md#SS_4_2_1)」、「[自動統合テスト](process_and_infra.md#SS_4_2_4)」参照)。

様々な自動化にスクリプト言語の習得が必要ならば、それを良い学習機会と捉えるべきである。
その投資対効果は間違いなく、ポジティブである。

### 成果物の重複 <a id="SS_2_2_2"></a>
成果物の重複とは、

* コードクローン(ほぼ同じソースコードの断片)
* ソースコードに書いてあることをそのまま自然言語で説明したコメント
* ソースコードを読むことで容易にわかる詳細設計ドキュメント
  （例：メソッドの処理フローをそのまま記述したドキュメント。 ソースコードと同期が取れず、かえって混乱を招く）

等を指す。

成果物の重複の中で最も罪深いものはコードクローンである。コードクローンにより、

* ソースコード修正時にその箇所が多岐にわたるため、デグレードや修正漏れの原因になる。
* コードレビューの時間が延びる。
* ビルドが遅くなる。
* リポジトリが不要に大きくなる。

等の様々な問題が発生する。また、コードクローンは、コードクローンの原因にもなるため、
これらの問題は時とともに加速度的に大きくなる。

言語仕様に精通し、プログラミングイデオムや、[デザインパターン](design_pattern.md#SS_12)を学び、
その知識を利用して定期的にリファクタリングを行うことでコードクローンの発生は軽減、回避可能である。

## KISSの原則 <a id="SS_2_3"></a>
"Keep it simple, stupid!"の頭文字からなる原則であり、意味は読んで字のごとしである。

「フェルマーの最終定理」で有名なフェルマーは友人にあてた手紙の冒頭で、
時間不足のため手紙が長くなることを謝った。
手紙の推敲不足ならば謝罪で十分だろうが、対象が設計ドキュメントや、ソースコードの場合、
謝罪では問題は解決しない。
なぜなら、そのドキュメントやソースコードは次の開発のベースラインとなるからである。

不要な複雑さを持ったそれらは、明日行うかもしれない次の開発を、間違いなく難しくさせる。
この設計上の負債が一定量を上回れば、それ自体が不要な複雑さを増やす原因となり、
問題はさらに複雑になる。

残念ながら、一旦この負のスパイラルに陥ってしまえば、これを止め、逆転させることは極めて困難であり、
スクラッチから作り直すよりも、多くの工数、スキルを要する。

設計ドキュメントや、ソースコードから不要な複雑さを切り捨て、シンプルに保とう。
時間的制約で、すぐにそれに取り掛かれない場合は、成果物にマーキングを行い、
やるべきことを忘れないようにしよう(マーキングキーワードにはTBR(== to be refactored)を推奨)。
時間ができた時には、そのキーワードを検索し、すぐに整理・整頓、リファクタリングに取り掛かろう。
中国のことわざに「双葉のうちに刈らずんば、斧をもちうる」とある。
斧が必要になる前に、必ずその問題を刈り取ろう。

## ボーイスカウトの規則 <a id="SS_2_4"></a>
ボーイスカウトの規則の元々の意味は、
「山に行ったときよりも、山から帰るときの方がきれいになるように行動せよ」
というものである。転じて、
「チェックアウトされたソースコードよりも、
コミットされるソースコードの方がきれいになるようにプログラミングせよ」
という意味のソフトウェア開発における規則となった。

この規則を守るために、まずはリポジトリへのコミット前に変更差分の自己レビューを行い、
以下のような不要なコードが残っていないかチェックしよう。

* printfデバッグの残骸
* 一時的な#if 0/#if 1
* 不要なコメント
* タイポ
* 改行コードの不統一（CRLF/LF混在）
* 行末の不要な空白文字

この規則には、もう一点重要な示唆が含まれている。
グローバル変数の多さや、関数の大きさを指摘された時に、「最初から、汚くて．．．」
というような言い訳をするプログラマは珍しくない。それはおそらく真実であろうが、
それでも、もともと汚かったソースコードをさらに汚してしまったのでは、
問題は大きくなるばかりである。
従って、この規則には「グローバル変数やそれらへのアクセス箇所を増やさない」、
「関数をこれ以上大きくしない」程度の努力は常にするべきである、ということも含まれている。

## YAGNIの原則 <a id="SS_2_5"></a>
YAGNI(You ain't gonna need it)とは、「機能(要件)は実際に必要となるまで実装しない」
という原則である。これは、

* 単なる思い付きや予想により、先回りして実装したコードの多くが不要である。
* その時点で必要でない機能は、それが存在するだけで工数を浪費する。
    * ビルド時間や単体テスト時間が余計にかかる。
    * 必要な機能追加に、余計な負担を与える(コードが不要に複雑になる)。
* 本来やるべきことに集中した方が良い結果が得られる。

といったエクストリームプログラミングのエクスパートたちの主張である。
なお、上記の「単なる思い付きや予想」とは、演繹的推論とは異なる。
演繹的推論により、

* 近い将来その機能が必要になる。
* その機能の実装を必要になるまで先送りするよりも、
  今行った方が良い合理的な理由がある(記憶がホットである等)。

というような場合は、この原則の限りではない。

「[コンウェイの法則](software_practice.md#SS_2_10)」でも述べるように、
「レイヤに水平分割されたパッケージ構造を持つソフトウェア」を、
「各チームや個人がそれぞれのパッケージ開発に責任を持つ組織」が開発を行う場合、
レイヤ毎に開発が進められ、各パッケージの結合は後回しにされる。
そのため、各パッケージの開発者は実際に必要になるかどうか確定しないものを開発することになる。
このスタイルは明らかにYAGNIの原則に違反する。
これが、「各チームや個人がそれぞれのパッケージの開発に責務を持つ組織」
が非効率になってしまう理由の一つである。

## Name and Conquer <a id="SS_2_6"></a>

かつてデカルトは、「困難を分割せよ」といった。
そのままでは複雑すぎて理解不可能な対象物を、分割して理解していく方法は、
現在では「要素還元」や「divide-and-conquer(分割統治)」と呼ばれる。
このdivide-and-conquerは、デカルト以前から、現在に至るまで、そして今後も、
対象物を理解するための極めて有効な手段である。

これと同等に強力な手法がname-and-conquer(命名統治)である。
対象物が適切に命名されてなければ、我々はそれを正確に記憶することが難しい。
正確に記憶できなければ正確に理解できない。
仮に理解できたとしても他者とその理解を共有することは難しい。
一方、それに適切な名前を付けることで、その対象物の理解が始まり、他者との理解の共有が可能となる。
「クラウド・コンピューティング」という命名がその好例である。

以下のような事に気を付け、自分たちが使う概念やソフトウェア構成物に、適切な命名をしよう。

* その名前が持つ意味の揺らぎをプロジェクトから排除する。
* すでにグローバルスタンダードとして存在する名前を別の用途で使わない。
* 自分たちが必要とする概念が、すでにグローバルスタンダードな名前を持つのであれば、
  それをそのまま使用する。
* 新規概念を理解できていないか、それ自体が大きすぎれば、それへの命名は難しい。
  その場合、その概念を分割し、分割された部分に命名する。
* 命名に誤りはつきものである。一旦定めた名前よりも適切なものが見つかった場合、
  その修正を躊躇してはならない。
* XXXコントローラや、XXXマネージャ等の命名は、それらの責務が限定されない場合が多い
  (こういった名前を、「強すぎる名前」と呼ぶ)。もっと限定的な(弱い)名前を付ける。

「[命名規則](naming_practice.md#SS_8)」に詳細をまとめたので参照してほしい。

## ノコギリの刃を研ぐ <a id="SS_2_7"></a>
まずは、「[7つの習慣](https://ja.wikipedia.org/wiki/7%E3%81%A4%E3%81%AE%E7%BF%92%E6%85%A3)」
からの引用を紹介する。

```
    森の中で木を倒そうと、一生懸命ノコギリを挽いている樵(きこり)に出会ったとしよう。
      「何をしているんですか」
    とあなたは訊く。すると
    「見れば分かるだろう」
    と、無愛想な返事が返ってくる。
      「この木を倒そうとしているんだ」
      「すごく疲れているようですが．．．。いつからやっているんですか」
    あなたは大声で尋ねる。
      「かれこれもう五時間だ。くたくたさ。大変な作業だよ」
      「それじゃ、少し休んで、ついでにそのノコギリの刃を研いだらどうですか。
        そうすれば仕事がもっと早く片付くと思いますけど」
    あなたはアドバイスをする。
      「刃を研いでいる暇なんてないさ。切るだけで精一杯だ」
    と強く言い返す。
```

残念ながら、ソフトウェア開発現場でも、この滑稽な状況を頻繁に目にする。
このようになりたくなければ、定期的にノコギリの刃を研ぐことである。
そのヒントを下記する。この他にもたくさんあるはずである。

* タッチタイピングや開発ツールのショートカットを身に着ける。
* すぐれたエディタやIDEを使いこなす。
* printfデバッグのみに頼ることはやめて、すぐれたデバッガ(「[デバッガの使用](debug.md#SS_16_1)」参照)を使う。
* 「[DRYの原則](software_practice.md#SS_2_2)」を実践し、繰り返しの手作業をなくすためのツールを導入、開発する。
* 静的・動的解析ツールを利用し、最小の努力でバグやバグの元になる質の悪いコードを見つけ改善する。
* オープンソースを利用する。
* 新しい言語や、使い慣れた言語の最新機能を学ぶ。
* 効率的なプロセスを理解し、導入する。
* 定期的に書籍やウェブから最新技術情報を入手する。

こういったことに何一つ取り掛からないのであれば、「時間がない」とつぶやきながら、
切れないノコギリを挽き続けることになる。

## 推定有罪 <a id="SS_2_8"></a>
(注：ここでの「推定有罪」はソフトウェア開発における品質管理の原則を表す比喩であり、法律用語としての意味とは異なる。)  
言うまでもなく、**推定無罪**とは「何人も、有罪を宣告されない限り無罪である」という原則であり、
この順守は近代国家であるための必要条件となっている。
これは人権を守るといった観点のみでなく、
「[悪魔の証明](https://ja.wikipedia.org/wiki/%E6%82%AA%E9%AD%94%E3%81%AE%E8%A8%BC%E6%98%8E)」
という言葉で表されるような「多くの場合、無罪の証明は技術的に困難である」
といった観点でも重要な原則である。
我々がそういった原則を順守している国家に属していることは大変結構なことではあるが、
この原則はソフトウェア開発においては当てはまらない。
にもかかわらず、これをソフトウェア開発に持ち込むプログラマがいる。

そういったプログラマの行動パターンは以下のようなものである。

* プログラミングルールを守らない。
* ソフトウェア工学的に良くないことだと知りつつ、下記のようなことを行う
  (おそらく、下記が良くないことであると知らないプログラマはいないだろう)。
    * グローバル変数を作る。
    * 巨大なソフトウェア構成物(ファイル、クラス、関数等)を作る。
    * コピー&ペースト・プログラミングをする(コードクローンを作る)。
    * コンパイラや静的解析ツールの警告を無視する。
* ソースコードのコミットに際して、プログラマが当然すべき以下のような作業をしない。
    * コミット予定のソースコードの自己レビューをする。
    * コミット予定のソースコード周辺の回帰テストをする。
    * コミット後、それを別のリポジトリにチェックアウトする等して、
      コミットに抜け漏れが無いかを確認する。
    * コミット後のデグレード発生に対して、リポジトリ先頭の品質を回復させる。
* 会議等の時間を守らない。
* 自分のスキルの低さを気にしない。

等々挙げればきりがない。
これらの行動は、どの一つをとっても、組織やその組織の成果物を直ちに棄損したと証明することは難しいため、
推定無罪の原則を適用すれば、このプログラマの行動は無罪である。

良識あるプログラマから見れば、明らかに有罪である行動が無罪になる理由は、
その論拠となる原則が間違っているからである。
ソフトウェア開発の現場においては、常に**推定有罪**「無罪を証明しない限り有罪」の原則が正しい。
とは言え、先に書いたようにそれは「悪魔の証明」をすることになり、実践的には不可能である。

故にソフトウェア開発の現場における推定有罪の原則とは、
「無罪であると演繹推論できるものは無罪という前提の元、無罪を証明しない限り有罪である」
というようなものである。

この観点に従って、上記推定無罪プログラマの行動パターンを矯正すると下記のようになるだろう。

* プログラミングルールを守る。
* ソフトウェア工学的に良くないことはしない。
* ソースコードのコミットに際して、最低でも下記のような作業を行う。
    * コミット予定のソースコードの自己レビューをする。
    * コミット予定のソースコード周辺の回帰テストをする。
    * コミット後、それを別のリポジトリにチェックアウトする等して、
      コミットに抜け漏れが無いかを確認する。
    * コミット後のデグレード発生に対して、リポジトリ先頭の品質を回復させる。
* 会議等の時間は守るか、守れない場合は前もって、その旨を開催者に伝える。
* 自分のスキルに気を配り、常に向上に努める。

当たり前のことであるが、意外なほど多くのプログラマが出来ていない。

## デメテルの法則 <a id="SS_2_9"></a>
最小知識の原則(Principle of Least Knowledge)とも呼ばれ、

* オブジェクトは、それ以外の構造やプロパティに対して(他のオブジェクトに対して)持っている知識、
  前提を最小限にすべきである。

という設計上の制約である。

デメテルの法則には主に2つの違反パターンがある。

### デメテルの違反パターン1:型安全性の破壊 <a id="SS_2_9_1"></a>
クラスAから生成されたオブジェクトaが、
クラスBから生成されたオブジェクトbのメンバ関数「void* B::f()」を呼び出し、
戻りのポインタを何らかの型にキャストして使用するソースコードである。
このような記述は、C++の型システムを迂回するため明らかに問題である。

### デメテルの違反パターン2:多重呼び出し（メソッドチェーン） <a id="SS_2_9_2"></a>
オブジェクトaが、オブジェクトbのメンバ関数「C& B::f()」を呼び出すことにより、
クラスCから生成されたオブジェクトcにアクセスし、
そのメンバ関数「C::g()」を呼び出す「a.f().g()」のような多重の呼び出しである。

### この法則の適用の判断基準 <a id="SS_2_9_3"></a>
パターン1(このドキュメントではデメテルの原則違反として分類したが、デメテルの原則違反というよりも、
型安全性の破壊としてのアンチパターンとした方が良いかもしれない)は常に避けるべきである。

パターン2については、オブジェクトcが「ミュータブルである」、
もしくは「仕様が流動的である」場合にのみこの法則を適用するべきである。
クラスCがstd::string constのように状態が不変で 安定した仕様を持つならば、
このような多重呼び出しが問題になることは稀である。

従って、当然、以下のような[Fluent Interface](glossary.md#SS_21_5_12)の使用には問題ない。

```cpp
auto query = QueryBuilder()
    .select("name")
    .from("users")
    .where("age > 20")
    .build();

```

## コンウェイの法則 <a id="SS_2_10"></a>
[コンウェイの法則](https://en.wikipedia.org/wiki/Conway's_law)とは、
「システムを設計する組織は、その構造をそっくりまねた構造の設計を生み出してしまう」
現象を説明するものである。

### 典型的なアンチパターン <a id="SS_2_10_1"></a>

ソフトウェア開発を行う組織は、ドメイン知識に基づいた組織構造
(GUIチーム、ミドルウエアチーム、ドライバチーム等）を持つことが多い。
こういった組織が、コンウェイの法則に陥ってしまうと、

* ソフトウェア全体を、水平にパッケージ分割したアーキテクチャを構築する
* ドメイン組織に基づいたチームは、このパッケージの開発責任を持つ

ことになる。

### 組織間調整の問題 <a id="SS_2_10_2"></a>

パッケージのインターフェースや責務の修正には、組織間での調整会議が必要となる。
この会議には多くの意思決定者が参加するが、各参加者のインセンティブはさまざまであり
（自分のチームの責任範囲を小さくしたいという意図も働く）、
技術的最適解に至ることは稀である。

大規模なソフトウェア開発では、このような修正は不可避であり、
そのたびに会議を招集することになる。参加者全員が理解できる言語は自然言語のみであるため、
パワーポイント資料を作ることになる。この資料作成を担えるのは、通常、優秀なプログラマであるため、
ただでさえ不足しがちな優良なヒューマンリソースをさらに不足させてしまう
（この状態が定常化しパワポ資料ばかりを作っている、
かつて優秀だった元プログラマをパワーポッターと呼ぶ）。

### 要件開発責務の曖昧化 <a id="SS_2_10_3"></a>

このような組織構造は、各チームを担当パッケージの開発に集中させてしまうため、
ソフトウェア全体の開発責務（要件開発責務）の所在が曖昧になる。
これにより、以下のような問題が生じる。

* ソフトウェア全体として統一的に必要な要件（ログ、独自のアサート機能、共通ライブラリ）
  がおざなりにされ、パッケージごとに独自のライブラリが作られるか、
  そのようなものが一切作られないことになる。
* 「[YAGNIの原則](software_practice.md#SS_2_4)」に違反し、要件の実装とは無関係なソースコードが作られる。
* 下位パッケージに依存する上位パッケージは、下位パッケージの進捗に強く影響を受け、
  上位パッケージほど進捗が遅れる。
* 全パッケージが完成するまでソフトウェア全体のテストができないため、
  進捗率を正しく計測できない。

### 結論 <a id="SS_2_10_4"></a>
かくして、このような組織は以下の特徴を持つ。

* 長い会議が多く、意思決定は技術的最適解には程遠い
* かつて優秀だったプログラマは、今ではパワーポッター
* 進捗率が人の意思によって決められ、進捗遅れが頻発する
* 統一感がなく、不要に複雑で、クローンだらけのソースコードが生まれる

これを防ぐためには、「ドメイン知識に基づいた組織構造をそのままソフトウェア開発に持ち込む」
ことをやめなければならない。

## Inside-Outの原則 <a id="SS_2_11"></a>
この原則は、GUIアプリケーションを「[MVC](design_pattern.md#SS_12_5_2)」系のアーキテクチャで開発する場合、
「開発はGUI(View)からではなく、Modelから始めよ」という開発手順への制約である。

（注：「7つの習慣」でも「Inside-Out」という用語が使用されているが、
そこでは「問題を他責にせず、まず自分の管理可能なことに目を向ける」という
異なる文脈で用いられている。）

ViewはModelの画面への表出であり、Viewを表すためにModelがあるわけではない。
まずはModelの関係性を見極めることが、すぐれたGUIアプリケーション開発の要諦である。

多くのプログラマはGUIから作りたがるが、これがModelに悪影響を与え
（もしくは、Viewの中にModelを作りこみ、ViewとModelが癒着した構造を作る）、
容易にデグレードを引き起こす不安定なソフトウェアを作り出す。
このような悪構造は、
「[DRYの原則](software_practice.md#SS_2_2)」で述べた「回帰テストの自動化」もほとんど不可能にする。

Modelから開発を始め、それを外部の「回帰テスト用ソフトウェア」から実行できるようにしよう。
その後、それをViewと組み合わせて実行できるようにすれば、MVCに基づいたアーキテクチャと、
それを自動テストできるソフトウェアを入手できる。

## SOLID <a id="SS_2_12"></a>
[SOLID](https://ja.wikipedia.org/wiki/SOLID)とは下記に示す5つの原則である。

* [単一責任の原則(SRP)](class_design.md#SS_11_1_1)
* [オープン・クローズドの原則(OCP)](class_design.md#SS_11_1_2)
* [リスコフの置換原則(LSP)](class_design.md#SS_11_1_3)
* [インターフェース分離の原則(ISP)](class_design.md#SS_11_1_4)
* [依存関係逆転の原則(DIP)](class_design.md#SS_11_1_5)

この5原則はオブジェクト指向(OOD/OOP)プログラミングにおいて特に重要なものであり、
すべてのプログラマはこれらに従って開発することが求められる。

これらの詳細は後ほど行う。

---

[インデックス](comprehensive_intro.md#SS_1_3)/[章の先頭](software_practice.md#SS_2)/[次の章](architecture.md#SS_3)

---


<a id="SS_2_999"></a>

