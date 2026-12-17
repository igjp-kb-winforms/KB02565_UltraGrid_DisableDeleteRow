# UltraGrid 行の削除を無効化する

UltraGrid で、ユーザーが行を削除できないようにするサンプルです。
`DisplayLayout.Override.AllowDelete` プロパティを `False` にすると、Delete キーなどによる行の削除が無効になります。
このサンプルでは、`InitializeLayout` イベントでこのプロパティを設定しています。

詳しい解説は、KB 記事「[UltraGrid 行の削除を無効化する](https://kb.jp.infragistics.com/?p=2565)」を参照してください。

## ポイント

- [Form1.cs](KB2565_UltraGrid_DisableDeleteRow/Form1.cs): `ultraGrid1_InitializeLayout` で `e.Layout.Override.AllowDelete` に `DefaultableBoolean.False` を設定しています。

## 実行方法

Visual Studio でソリューション `KB2565_UltraGrid_DisableDeleteRow.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.8 です。
Infragistics Windows Forms v19.2 のアセンブリ (`Infragistics4.*.v19.2`) への参照が必要です。サンプルには含まれていないため、該当する版の製品をインストールするか、参照を設定し直してください。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
