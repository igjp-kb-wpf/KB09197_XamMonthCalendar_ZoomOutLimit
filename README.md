# XamMonthCalendarのカレンダーの表示単位の切り替わりを制限する方法

XamMonthCalendar で、カレンダーの表示単位 (日、月、年など) の切り替わりを制限するサンプルです。

詳しい解説は、KB 記事「[XamMonthCalendarのカレンダーの表示単位の切り替わりを制限する方法](https://kb.jp.infragistics.com/?p=9197)」を参照してください。

`ExecutingCommand` イベントでコマンド名と現在の表示単位を調べ、月単位の表示から上位の単位へ切り替えるコマンドをキャンセルしています。

## ポイント

- [MainWindow.xaml.cs](KB9197_WpfApp1/MainWindow.xaml.cs): `ExecutingCommand` のハンドラーで、コマンド名が `ZoomOutCalendarMode` かつ `CurrentCalendarMode` が `Months` のときに `e.Cancel` を `true` にしています。
- [MainWindow.xaml](KB9197_WpfApp1/MainWindow.xaml): `XamMonthCalendar` の `ExecutingCommand` にハンドラーを割り当てています。

## 実行方法

Visual Studio でソリューション `KB9197_WpfApp1.sln` を開いて実行してください。
ターゲットフレームワークは net6.0-windows で、NuGet パッケージ `Infragistics.WPF.Editors` 22.1.71 を使います。パッケージの復元には、Infragistics の NuGet フィードが必要です。
作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
