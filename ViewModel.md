# プロパティ

## 定義

propfullにバリデーション実行を追加した定義を行う。

> using System.ComponentModel.DataAnnotations;

Xamarinのプロファイルによりバリデーションを使用できないケースがある。
WindowsPhoneなどを削除してDataAnnotationsを使えるように調整する。

## 型

通常はstringで定義する。
数値の上限下限バリデーションがある場合は、
カスタムバリデーションを使うよりもintで型宣言する方が簡単になるが、
nullを許容しないため必須の条件が付くので設計とマッチするのか確認が必要となる。

# コマンド

Viewのタップイベントを処理する窓口としてpublicメソッドを用意する。
CanCommitなどEnableをプロパティとして用意しておく。

# イベント

イベントは2種類だけ使用する。Viewはこのイベントだけで表示を変化させる。

## PropertyChanged

各プロパティの状態変化をプロパティ名で通知する。

## CollectionChanged

コレクションの追加変更削除を通知する。

