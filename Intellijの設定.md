# Topics
### [・メモリサイズを増やしたい ](#setting_1)
### [・ファイルのエンコードをUTF-8にしたい ](#setting_2)

# 環境
IntelliJ IDEA 15

# Details
<a name ="setting_1">
### ・メモリサイズを増やしたい

${Intellijのインストールディレクトリ}\bin\idea64.exe.vmoptions

※32bit版の場合はidea.exe.vmoptions
```
-Xms128m
-Xmx750m
-XX:MaxPermSize=350m
-XX:ReservedCodeCacheSize=240m
-XX:+UseConcMarkSweepGC
-XX:SoftRefLRUPolicyMSPerMB=50
-ea
-Dsun.io.useCanonCaches=false
-Djava.net.preferIPv4Stack=true
-XX:+HeapDumpOnOutOfMemoryError
-XX:-OmitStackTraceInFastThrow
```
XmsとXmxを適当なサイズに変更する。

Xms：Java ヒープの初期サイズと最小サイズ
Xmx：Java ヒープの最大サイズ

<a name ="setting_2">
### ・ファイルのエンコードをUTF-8にしたい

1. File -> Settings で設定画面を開く
2. Editor -> File Encodings を選択する
3. 「IDE Encoding」「Project Encoding」を"UTF-8"に変更して「OK：ボタンをクリックする
