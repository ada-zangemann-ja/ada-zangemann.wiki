# Ada and Zangemann Japanese Translation Project Wiki

## 趣旨

本リポジトリは、Free Software Foundation Europeの Matthias Kirshnerさん作(イラストはSandra Brandstätterさん)の絵本である
[Ada and Zangemann](https://fsfe.org/activities/ada-zangemann/)の日本語翻訳プロジェクトにかかわる議論・作業全般を取り扱います。

本趣旨にご賛同いただけ、後述の決めごとに承諾いただける方の参加を歓迎します。

参加希望者は後述の連絡先にメールで連絡(github.comのユーザ名を付記のこと)、あるいは issue を作成してください。

## 原典情報
* Project home
    * https://fsfe.org/activities/ada-zangemann/
* git repository
    * https://git.fsfe.org/FSFE/ada-zangemann
* 各国語版出版物
    * ドイツ語版
        * https://dpunkt.de/produkt/ada-und-zangemann/?ref=10022
    * 英語版
        * https://nostarch.com/ada-zangemann
    * フランス語版
        * https://cfeditions.com/ada/
        * https://ada-lelivre.fr/ (オンライン版)
    * イタリア語版
        * https://streetlib.co/isbn-9791222461823

## 目標

以下の通り、段階を踏んだ目標を設定します。

特に3.の出版については、引き受けてくれる出版社の探索、条件の調整が必要であり、それなりな時間と労力が必要となるものと考えられるため、まずは日本語化の完了とオンラインサイトの開設を当面の目標とします。

1. ドラフトの日本語化
2. オンラインサイトの開設
3. 出版

## 連絡先(代表者)

代表者：Masanori Itoh <masanori.itoh@gmail.com> 

## 決めごと

### 全体的なきめごと

* 成果のライセンス
    * 翻訳文、レビュー結果は、オリジナルのライセンスに従い、[CC-BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) とします。
        * コントリビュータ(翻訳者、査読者ほか)はCC-BY-SA 4.0に同意するものとします。
* 翻訳の原典
    * [英語版](https://git.fsfe.org/FSFE/ada-zangemann/src/branch/main/Ada_Zangemann-en.txt)を翻訳の原典とします
* ...

### 翻訳技術的なきめごと

* 固有名詞の発音【要相談】
    * Ada (人名)
        * 英語発音(エイダ)で表記するかドイツ語発音(アーダ)で表記するか
    * Zangemann (人名)
        * [google translateによる発音](https://translate.google.com/?sl=de&tl=en&text=Zangemann&op=translate)では、英語発音ではゼンガマン、ドイツ語発音はサンゲマンに聞こえます...が、
        * [フランス語版Wikipediaを日本語にgoogle翻訳](https://fr-m-wikipedia-org.translate.goog/wiki/Ada_&_Zangemann?_x_tr_sl=ja&_x_tr_tl=en&_x_tr_hl=ja&_x_tr_pto=wapp&_x_tr_hist=true)すると「ザンゲマン」と表記されるようです

### IT技術的なきめごと
* 翻訳作業に使うgit repository
    * https://github.com/ada-zangemann-ja/ada-zangemann
* 翻訳作業に使うbranchとその運用
    * main
        * 本家からのmirror用。これ以外の目的には使用しない
    * ja/main
        * 翻訳マスタ。変更は必ずPRで行い、N名以上の review approval をもってmergeする。本家へのコントリビューション時にはこのbranchをpush&PRする。
    * ja/chap1-thatsdone 等
        * 翻訳作業用ブランチ。強いきめごとは設けませんが、 上記はPRに含まれる翻訳対象の章と翻訳担当者を明示的にbranch名とした例です。
* commit logやmerge logで使用する言語
    * 英語のみとします
* 文字コード
    * UTF-8 とします
* 改行コード
    * LF (0x0a) とします
* コントリビュータの表示
    * 翻訳
        * commit 時の Author で表示
        * 注: 必ずしも git.fsfe.org にアカウントが存在する必要はない
    * 査読/レビュー【要相談】
        * 案１：Reviewed-on: <PRへのLink>
            * https://git.fsfe.org/FSFE/ada-zangemann/commit/3d1aa575209443d96bc00f1ab610ed9b7e2b5e16 で使われている例
        * 注: 必ずしも git.fsfe.org にアカウントが存在する必要はない
* コントリビューションのライセンス表示
    * 翻訳
        * commit log に Signed-off-by: で表示
        * 上記により CC-BY-SA 4.0 に承諾したとみなすことにします
        * 注: 必ずしも git.fsfe.org にアカウントが存在する必要はない
    * 査読/レビュー【要相談】
        * 「コントリビュータの表示」と同様の議論
        * レビュー結果のライセンスをどう表示することにするか？ Reviewed-by: とかつけることにする？

## コントリビュータ

コントリビューションの意思表示をされた方は、本repositoryのorganizationに追加します。


以下、github account

* @thatsdone (代表者)
* 一覧は https://github.com/orgs/ada-zangemann-ja/people を参照
 

## 進捗状況
* [Ada-and-Zangemann-Japanese-Translation-with-illustration-Initial-Draft.docx](https://github.com/user-attachments/files/19412511/Ada-and-Zangemann-Japanese-Translation-with-illustration-Initial-Draft.docx) (2025/03/24アップロード。この版をベースにテキスト化予定)