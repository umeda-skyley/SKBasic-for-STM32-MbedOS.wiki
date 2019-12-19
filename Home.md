# 起動と終了
SKBasicには「コマンドモード」と「Basicモード」があります。マイコンのぶーと直後はコマンドモードになっており、以下のように入力することでBasicモードへ遷移します。
````
 basic(enter)
 
 SKBasic for STM32/Mbed5 v0.9
 READY
 >
````
Basicモードでexit命令を実行するとSKコマンドモードへ戻ります。
````
 > exit(enter)
 OK
````

# ダイレクトコマンド
## list 
プログラムリストの表示
````
 >list(enter)
 
 110 '  Test of KLBasic functions and operators
 120 '
 1020 dim arr(10)
 1030 failed = 0
 1100 data -5, -4, -3, -2, -1, 0
 1105 data 1, 2, 3, 4, 5
 1110 data 6, 7, 8, 9, 10, 11, 12, -100
 .
 .
 .
````
## list vars
使用中のプログラム変数の表示
```
 >list vars(enter)
 
 List of variables --
 arr()               failed              c                   n
 x
 
 >
```
## list ports 
全組み込み変数の表示
```
 >list ports(enter)
 
 List of ports --
 s01           s02           s03           s04           s05
 s06           s07           s08           s09           s0a
 s0b           s0c           s0d           s0e           s0f
 s10           s11           s12           s13           s14
 s15           s16           s17           s18           s19
 s1a           s1b           s1c           s1d           s1e
 s1f           s20           s21           s22           s23
 s24           s25           s26           s27           s28
 sff           timer         erxorigin     erxdst        erxmsgid
 erxselector   erxrssi       erxlen        eackstatus    eackdst
 eackmsgid
 
 
 >
```
## run
プログラムの実行
## new
プログラムの消去
```
 >new(enter)
 
 This will erase the current program!  Are you sure? y
 
 Program erased.
 >
```
## cont
STOP文で中断されたプログラムを再開します。
## clear [#l29268c1]
変数の内容を消去します。
```
 >list vars(enter)
 
 List of variables --
 arr()               failed              c                   n
 x
 
 >? c(enter)
 2
 
 READY
 >? n(enter)
 10
 
 READY
 >? x(enter)
 5
 
 READY
 >clear(enter)
 
 >list vars(enter)
 
 List of variables --
 arr()               failed              c                   n
 x
 
 >? c(enter)
 0
 
 READY
 >? n(enter)
 0
 
 READY
 >? x(enter)
 0
 
 READY
 >
```
## free
空きメモリの表示
```
 >free(enter)
 
 Program memory: 8191 bytes free
 Variable memory: 2047 bytes free
 Dynamic memory pool (arrays): 1000 bytes free
 
 >
```
# プログラムコマンド
Basicプログラム中で実行可能な命令をプログラムコマンドと呼びます。

## data
プログラム中に数値データを列挙します。
後述のread文で読み込みます。
```
 10 data 1, 2, 3, 4, 5, 6, 7, 8, 9, 10
 20 restore
 30 read first
 40 print "first =";first
 50 read second
 60 print "second =";second
```
## read
data文で列挙したデータを変数に読み込みます。
読み込み前に必ずrestoreする必要があります。

## restore
data文で列挙したデータの読み込み位置を先頭にセットします。~
restore文実行後は必ずdata文の先頭から読み込むのでプログラム中に何回でも再読み込みが可能です。

## label
行番号にラベルを付与します。GOTO文やGOSUB文の参照先に指定出来ます。
```
 100 label "jump_to"
```
## goto
プログラムの実行位置を指定された行番号・またはラベル名に変更します。
```
 10 goto 100
 10 goto "jump_to"
```
## gosub
プログラムの現在の実行位置をスタックに置いた上で実行位置を指定された行番号・またはラベル名に変更します。(サブルーチンコール)
```
 10 gosub 9000
```
## return
サブルーチンから戻ります。
```
 9000 return
```
## if then else
条件分岐をします。

:if 条件式 then 行番号 else 行番号|
:if 条件式 then 命令文|
```
 >list
 
 100 for i=1 to 10
 110   if (i - ((i / 2) * 2)) = 0 then print "num ";i;" is even"
 120 next i
 
 >run
 
 num 2  is even
 num 4  is even
 num 6  is even
 num 8  is even
 num 10  is even
```
## input
コンソールから数値を入力し変数に格納します。
```
 >input a(enter)
 ? 3
 
 
 READY
 >? a(enter)
 3
 
 READY
 >
```
## print
文字列や変数値をコンソールに出力します。セミコロン(;)を使用する事により連結出力が可能です。
```
 print "a = ";a
```
## ?
printの省略形です
```
 ? "a =";a
```
## for next
開始値から終了値まで繰り返します。
next文の変数は省略出来ません。
```
 10 'test1
 20 for i = 1 to 10
 30   sum = sum + i
 40 next i
 50 print "sum = ";sum
```
## stop
実行中のプログラムを中断します。CONTコマンドにより再開します。
## end
プログラムの終了を宣言します。
## rem
プログラム中にコメントを記述します。プログラムの実行に何の影響も与えません。
## '
remの省略形です。
```
 10 'test1
 20 for i = 1 to 10
 30   sum = sum + i
 40 next i
 50 print "sum = ";sum
```
## dim
数値変数の配列を宣言します。
```
 10 dim attr(10)
 20 for i=1 to 10
 30   attr(i)=i
 40 next i
```
## tron
現在実行しているプログラムの行番号を逐一表示します。
## troff
プログラムの行番号表示を停止します。
```
 >list
 
 10 tron
 20 for i = 1 to 10
 30   sum = sum + i
 40 next i
 50 troff
 
 >run
 
 [20] [30] [40] [30] [40] [30] [40] [30] [40] [30] [40] [30] [40] [30] [40] [30] [40] [30] [40] [30] [40] [50]
 
 >
```
## while endwh
条件式が偽になるまで繰り返します。
```
 >list
 
 10 c=0
 20 while c < 10
 30   input c
 40 endwh
 
 >run
 
 ? 1
 
 ? 5
 
 ? 10
 
 
 
 >
```
## strcat
文字列の連結をします

## strind
文字列の指定バイト目の値を設定します。
```
 >a$="abcdefghijklmn"
 
 READY
 >strind(a$, 5)=103
 
 READY
 >? a$
 abcdegghijklmn
 
 READY
 >
```
# onハンドラ
非同期イベントをサブルーチンでハンドリングできます。マイコンの割り込みと同じ要領で非同期処理が行えます。

### on TIM1 gosub XXXX
タイマ割り込みに相当するハンドラです。一定周期で指定したgosubを実行します。

```
1 on TIM1 gosub 9000

10 count = 0
20 timer1 = 2000
30 while 1
40   count = count + 1
50 endwh

9000 '
9010 print "tim1"
9090 return
```
# 関数
## abs()
整数の絶対値を計算します。

## sqrt()
整数の平方根を計算します。
結果は四捨五入された整数で返されます。
```
 >? sqrt(2)
 1
 
 READY
 >? sqrt(4)
 2
 
 READY
 >? sqrt(3)
 2
 
 READY
 >
```
## rnd() 
指定値未満の乱数値を返します。
```
 >? rnd(65535)
 12134
 
 READY
 >? rnd(65535)
 20941
 
 READY
 >? rnd(65535)
 40891
 
 READY
 >
```
## sgn() 
整数の符号を返します。

## tab()
TAB文字を印字します。引数が必ず必要ですが使っていません。
```
 >? tab(1);";"
         ;
 
 READY
 >? tab(2);";"
         ;
 
 READY
 >
```
## strcmp() 
二つの文字列を比べます。

## strind()
文字列の指定バイト目の値を参照します。
```
 >a$="abcdefghijklmn"
 
 READY
 >? strind(a$, 4)
 101
 
 READY
 >? strind(a$, 5)
 102
 
 READY
 >
```
## strlen()
文字列の長さを返します。

## chr$() 
数値の文字を印字します。PRINT文でのみ使用可能です。
```
 >? chr$(105)
 i
 
 READY
 >? chr$(106)
 j
 
 READY
 >
```
## hex()
数値を16進数の8桁で印字します。PRINT文でのみ使用可能です。

## hex2() 
数値を16進数の2桁で印字します。PRINT文でのみ使用可能です。

## hex4() 
数値を16進数の4桁で印字します。PRINT文でのみ使用可能です。
```
 >? hex($12345678)
 12345678
 
 READY
 >? hex2($12345678)
 78
 
 READY
 >? hex4($12345678)
 5678
 
 READY
 >
```
# 組み込み変数
## timer1, timer 2
TIM1ハンドラの発生周期を設定します。
単位：ミリ秒。
値域：0-0x7FFFFFFF。
0を設定すると停止します。

# 定数
## 10進数 
10
## 16進数
$10
## 文字列 
"skbasic"
## 16進データ
$"023456789abcdef"
