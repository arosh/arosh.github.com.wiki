## Panel

```xml
<Window x:Class="Tutrial.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="MainWindow" Width="550" Height="500" >

    <!--
    WPFにおけるパネルのお勉強
    
    * Canvas
    
    左上からの相対座標で子要素を配置できる。それだけ。
    相対座標は負の値も指定できることに注目。
    
    * Grid
    格子内に子要素を配置できる。
    RowDefinitions（Heightを指定）とColumnDefinitions（Widthを指定）プロパティの要素数で決められる。
    プロパティを"Auto"にすると子要素のサイズで格子の大きさが決まり、
    "*"にすると、残り全てのあまりが均等に割り振られる。
    このとき、"2*"と指定すれば、"*"の2倍ふられることに注目
    すべてのセルの大きさが均一な、UniformGridというのもある。
    
    * DockPanel
    
    子要素がいずれかの端にドッキングしようとする（子要素のDockPanel.Dockで指定）。
    子要素を並べる順番が意外に重要である。
    開いた部分には最後に描写した要素が埋まる仕様なので、LastChildFill="False"を指定せよ。
    
    * StackPanel
    
    子要素を縦または横に順番に並べていく。
    Orientationプロパティで方向を指定する。
    VirtualizingStackPanel.IsVirtualizing="True" を指定すると、
    見えない要素を描画してパフォーマンスを上げようと努力する。
    
    * WrapPanel
    
    左から右に子要素を並べる。
    右端に来たら、折り返して左から並べ直し。
    メニューバーや、アイコンの類を並べるのに向いている。
    専ら縦幅が変更されるので、Gridで使うときはHeight="Auto"を推奨
    
    レイアウトに関連するプロパティ
    
    * Width Height {(Max|Min)(Width|Height)}
    
    説明不要
    
    * (Horizontal|Vertical)Alignment
    
    親要素の(左右|左右)どちら側に揃えるのかを指定。
    デフォルトはどちらも"Stretch"で、親要素いっぱいに広がろうとする。
    設定できる値は、Top、Bottom、Left、Right、Centerなど
    
    * Margin Padding
    HTMLとほぼ一緒。必ず上下左右4つ指定しないとダメなのかな？（="5,0,5,0")
    負の値も指定できる。
    
    * LayoutTransform
    
    拡大縮小や回転などが行える。ググれ。
    
    * ZIndex
    
    要素の深度を指定できる。大きいほうが優先される
    
    * Visibility
    
    Visibleは見える
    Hiddenは見えないけど、スペースは残っている
    Collapsedはスペースすら残らない
    
    -->

    <Grid>
        <!-- グリッドレイアウトの設定 -->
        <!-- メニュー類は、ウィンドウのサイズを変更した際に折りたたまれるWrapPanelを使っているので、高さが勝手に変わる → Auto -->
        <!-- 発言ログはウィンドウを大きくした際にも一番大きくなるように、残り全てを割り当てる -->
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto" />
            <RowDefinition Height="Auto" />
            <RowDefinition Height="30" />
            <RowDefinition Height="*" />
            <RowDefinition Height="100" />
            <RowDefinition Height="30" />
        </Grid.RowDefinitions>

        <!-- WrapPanelのBackgroundとMenuのBackgroundを一緒にすると、多少はキレイに見える -->
        <WrapPanel Grid.Row="0" Background="Yellow">
            <Menu Background="Yellow">
                <MenuItem Header="ファイル" />
                <MenuItem Header="コンタクト" />
                <MenuItem Header="アクション" />
                <MenuItem Header="ツール" />
                <MenuItem Header="ヘルプ" />
            </Menu>
        </WrapPanel>

        <!-- WrapPanelのOrientationもStackPanelと同じように配置方向を決められるが、デフォルト値はHorizontalなので、指定しても特に意味は無い -->
        <WrapPanel Grid.Row="1" Background="Orange" Orientation="Horizontal">
            <!-- 全部設定するのが面倒なので、スタイルを利用 -->
            <WrapPanel.Resources>
                <Style TargetType="Button">
                    <Setter Property="Margin" Value="10" />
                    <Setter Property="Width" Value="100" />
                </Style>
            </WrapPanel.Resources>

            <Button Content="招待" />
            <Button Content="ファイル送信" />
            <Button Content="ウェブカム" />
            <Button Content="オーディオ" />
        </WrapPanel>

        <Label Grid.Row="2" Background="LightBlue">
            Contact Info
        </Label>

        <Border Grid.Row="3" Background="Lime">

            <!-- ListBoxItemは左の辺に張り付き、幅いっぱいに広がる -->
            <!-- どこにDockPanelが？ -->
            <ListBox Margin="20" DockPanel.Dock="Left" HorizontalAlignment="Stretch">
                <ListBoxItem>Conversation1</ListBoxItem>
                <ListBoxItem>Conversation2</ListBoxItem>
            </ListBox>
        </Border>

        <!-- テキストボックスと送信ボタンのためにグリッドを使用 -->
        <Grid Grid.Row="4" Background="Red">

            <!-- 大きさが3:1の割合になるように -->
            <Grid.ColumnDefinitions>
                <ColumnDefinition Width="3*" />
                <ColumnDefinition Width="*" />
            </Grid.ColumnDefinitions>

            <TextBox Grid.Column="0" Margin="20" Foreground="Blue" Background="White" TextWrapping="Wrap"></TextBox>
            <Button Grid.Column="1" Content="送信" Margin="20" />
        </Grid>

        <Label Grid.Row="5" Background="Gray">
            Status Bar
        </Label>
    </Grid>
</Window>
```

## Image

```xml
<Window x:Class="Image.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="MainWindow" Height="400" Width="680">
    
    <!--
    ImageにはStretchプロパティを指定できる
    None: 拡大縮小をいっさいしない
    Fill: 全体を埋める。縦横比が変形
    Uniform: 縦横比が保持できる範囲で拡大縮小する。余ったところには余白ができる
    UniformToFill: 縦横比を保持した状態で、全体を埋める。（すなわち、一部が切り取られる）
    -->
    <Grid>
        <Grid.RowDefinitions>
            <RowDefinition Height="*" />
            <RowDefinition Height="*" />
            <RowDefinition Height="*" />
        </Grid.RowDefinitions>
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="3*" />
            <ColumnDefinition Width="2*" />
        </Grid.ColumnDefinitions>
        <Image Grid.Row="0" Grid.Column="0" Source="Desert Landscape.jpg" Stretch="Uniform" />
        <Image Grid.Row="1" Grid.Column="0">
            <Image.Source>
                <BitmapImage UriSource="Waterfall.jpg" DecodePixelWidth="100" />
            </Image.Source>
            
            <Image.Clip>
                <EllipseGeometry  Center="50,40" RadiusX="40" RadiusY="30"   />
            </Image.Clip>
        </Image>
        <Image Name="Image" Grid.Row="2" Grid.Column="0"  Stretch="Uniform" />

        <StackPanel  Grid.Row="2" Grid.Column="1">
            <StackPanel.Resources>
                <Style TargetType="Label">
                    <Setter Property="HorizontalAlignment" Value="Center" />
                </Style>
            </StackPanel.Resources>
            <Label Name="LabelCamera" />
            <Label Name="LabelDate" />
            <Label Name="LabelIso" />
        </StackPanel>
    </Grid>
</Window>
```

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Data;
using System.Windows.Documents;
using System.Windows.Input;
using System.Windows.Media;
using System.Windows.Media.Imaging;
using System.Windows.Navigation;
using System.Windows.Shapes;
using System.IO;

namespace Image
{
    /// <summary>
    /// MainWindow.xaml の相互作用ロジック
    /// </summary>
    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();

            var stream = new FileStream("C:\\Users\\Public\\Pictures\\Sample Pictures\\Humpback Whale.jpg", FileMode.Open);

            var decoder = new JpegBitmapDecoder(
                stream, BitmapCreateOptions.PreservePixelFormat,
                BitmapCacheOption.Default);

            var bitmapSource = decoder.Frames[0];

            Image.Source = bitmapSource;

            var bmf = BitmapFrame.Create(bitmapSource);
            var metadata = bmf.Metadata as BitmapMetadata;

            LabelCamera.Content = "カメラ: " + metadata.CameraModel;
            LabelDate.Content = "撮影日: " + metadata.DateTaken;
            LabelIso.Content = "ISO: " + "難しい処理";
        }
    }
}
```

## Graphics

```xml
<Window x:Class="Graphics.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="MainWindow" Height="350" Width="525">
    
    <!--
    WPFにおけるグラフィックスのお勉強
    
    Shapeの具象クラス
    
    * Ellipse 楕円
    * Rectangle 短形（長方形）
    * Line 直線
    * Polyline 連続直線
    * Path パス（Geometryと一緒に使う）
    * Polygon 多角形
    
    Shapeはそのまま置ける
    
    Geometryは図形のみ。（色や線の太ささえ書けない）
    Pathの中に（キャンバス的に）Geometry～クラスを置ける
    
    PathGeometryは複雑な図形を書くための？もの。
    PathGeometry.Figure内に、
    * LineSegment
    * PolyLineSegment
    * ArcSegment
    * BezierSegment
    * PolyBezierSegment
    などの直線がかけるデータがある
    -->
    <Canvas>
        <Path Fill="Red" Stroke="Black" StrokeThickness="4">
            <Path.Data>
                <PathGeometry>
                    <PathGeometry.Figures>
                        <PathFigure StartPoint="0,0" IsClosed="True">
                            <PathFigure.Segments>
                                <LineSegment Point="0,300" />
                                <LineSegment Point="400,300" />
                                <LineSegment Point="400,0" />
                            </PathFigure.Segments>
                        </PathFigure>
                    </PathGeometry.Figures>
                </PathGeometry>
            </Path.Data>
        </Path>
    </Canvas>
</Window>
```