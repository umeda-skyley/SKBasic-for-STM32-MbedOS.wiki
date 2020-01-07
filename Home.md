# シリアル通信設定
初期値は
* 38.4kbps
* 8N1
* フロー制御なし
です。

main.cppの
""""
SimpleUART serial(PD_8, PD_9, 38400);
"""
のピン設定を、お使いの環境に合わせて変更してください。

# 起動と終了
SKBasicには「コマンドモード」と「Basicモード」があります。マイコンのブート直後はコマンドモードになっており、以下のように入力することでBasicモードへ遷移します。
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
led1          led2          timer1        timer2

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

## clear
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
data文で列挙したデータの読み込み位置を先頭にセットします。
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

## if then
条件分岐をします。
* if 条件式 then 行番号
* if 条件式 then 命令文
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

## wait
指定した時間だけプログラムの実行を待機します（単位はミリ秒、精度は10ミリ秒）。待機時間中もインタプリタは動作を継続していますのでonハンドラが呼ばれます。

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
マイコンの割り込みと同じ要領で、非同期イベントをサブルーチンでハンドリングできます。

### on TIM1 gosub XXXX
タイマ割り込みに相当するハンドラです。一定周期で指定したgosubを実行します。

2秒周期でサブルーチンを呼び出す例：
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
```
>? strcmp("test", "test")
0

READY
>? strcmp("1", "2")
-1

READY
>
```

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
## led1, led2
ターゲットボードのLED1, LED2を制御します。1の代入で点灯、0で消灯します。
```
10 led1 = 1
20 led2 = 0
30 print led1; led2
```

## timer1, timer 2
TIM1ハンドラの発生周期を設定します。
単位：ミリ秒。
値域：0-0x7FFFFFFF。
0を設定すると停止します。

1秒周期と3秒周期でハンドラを呼び出す例：
```
1 on TIM1 gosub 9000
2 on TIM2 gosub 9100

10 count = 0
20 timer1 = 1000
30 timer2 = 3000
40 while 1
50   count = count + 1
60 endwh

9000 '
9010 print "tim1"
9090 return

9100 '
9110 print "tim2"
9190 return
```
プログラムの本線が無限ループ中でもハンドラは呼び出されます。

## timer
カウントダウンタイマ。設定した値から０までカウントダウンします。（単位：ミリ秒、最小精度：10ミリ秒）。

10秒待機：
```
1000 countdown = 10000
1010 print "start"
1020 while countdown <> 0
1030 endwh
1040 print "end"
```

# 定数
## 10進数 
10
## 16進数
$10
## 文字列 
"skbasic"
## 16進データ
$"023456789abcdef"

# サンプルプログラム
## TIMハンドラを使った並列LEDチカ
```
1 on TIM1 gosub 8000
2 on TIM2 gosub 8100

11 timer1 = 1000
12 timer2 = 3000
13 ledon1 = 0
14 ledon2 = 0
20 while 1
30 endwh

8000 '
8010 print "tim1"
8020 if ledon1 = 0 then led1 = 1
8040 if ledon1 = 1 then led1 = 0
8050 ledon1 = led1
8060 return

8100 '
8110 print "tim2"
8120 if ledon2 = 0 then led2 = 1
8140 if ledon2 = 1 then led2 = 0
8150 ledon2 = led1
8160 return
```
## 基本コマンドを網羅したテストコード
````
 110 '  Test of KLBasic functions and operators
 120 '
 1020 dim arr(10)
 1030 failed = 0
 1100 data -5, -4, -3, -2, -1, 0
 1105 data 1, 2, 3, 4, 5
 1110 data 6, 7, 8, 9, 10, 11, 12, -100
 1120 if 3000 * 2 <> 6000 then print "Fail in multiplication" : gosub "fail"
 1130 if 3000 / 2 <> 1500 then print "Fail in division" : gosub "fail"
 1140 if -3000 * 2 <> -6000 then print "Fail in multiplication (2)" : gosub "fail"
 1150 if -3000 / 2 <> -1500 then print "Fail in division (2)" : gosub "fail"
 1160 if 67 mod 10 <> 7 then print "Fail in MOD" : gosub "fail"
 1170 if -67 mod 10 <> -7 then print "Fail in MOD (2)" : gosub "fail"
 1200 if $40 <> 64 then print "Fail in hex notation" : gosub "fail"
 1210 if ($55 and $ff) <> $55 then print "Fail in AND" : gosub "fail"
 1220 if ($55 and $00) <> $00 then print "Fail in AND (2)" : gosub "fail"
 1230 if ($55 or $ff) <> $ff then print "Fail in OR" : gosub "fail"
 1240 if ($55 or $00) <> $55 then print "Fail in OR (2)" : gosub "fail"
 1250 if ($55 eor $ff) <> $aa then print "Fail in EOR" : gosub "fail"
 1260 if ($55 eor $00) <> $55 then print "Fail in EOR (2)" : gosub "fail"
 1280 if not $55 <> $ffffffaa then print "Fail in NOT" : gosub "fail"
 1300 if -$55 <> $ffffffab then print "Fail in negation" : gosub "fail"
 1400 c = 0 : for n = 1 to 10 : c = c + n : next n
 1410 if c <> 55 then print "Fail in FOR loop; c = "; c : gosub "fail"
 1420 c = 0 : for n = 10 to 1 step -1 : c = c + n : next n
 1430 if c <> 55 then print "Fail in FOR loop, negative STEP" : gosub "fail"
 1440 c = 0 : for n = -1 to -10 step -1 : c = c + n : next n
 1450 if c <> -55 then print "Fail in FOR loop, negative STEP (2)" : gosub "fail"
 1500 c = 0 : n = 1
 1502 while n < 11
 1504   c = c + n : n = n + 1
 1506 endwh
 1510 if c <> 55 then print "Fail in WHILE loop" : gosub "fail"
 1600 print "Using GOSUB to add values in a loop."
 1605 c = 0 : for n = 1 to 10 : gosub "sub"
 1610 next n : print
 1630 if c <> 55 then print "Fail in FOR/GOSUB loop" : gosub "fail"
 1700 print "Restoring data (first time)..." : restore
 1702 print "Reading data and summing values"
 1705 c = 0 : for n = 0 to 10 : read x : c = c + x : next n
 1710 if n <> 11 then print "Fail in FOR/READ loop, index is wrong" : gosub "fail"
 1720 if c <> 0 then print "Fail in FOR/READ loop, sum is wrong" : gosub "fail"
 1800 print "Restoring data (second time)..." : restore
 1802 print "Reading data and summing values"
 1810 c = 0 : for n = 0 to 10 : read x : c = c + x : next n
 1820 if n <> 11 then print "Fail in RESTORE/FOR/READ loop, index is wrong" : gosub "fail"
 1830 if c <> 0 then print "Fail in RESTORE/FOR/READ loop, sum is wrong" : gosub "fail"
 1900 print "Turning on trace"
 1910 tron
 1920 for n = 0 to 3
 1930   c = 0
 1940 next n
 1950 troff
 1960 print : print "Trace is now off"
 2000 print "Testing ON-GOTO"
 2010 print "ON-GOTO not implemented, test skipped"
 2100 c = 1 : gosub "print_hex"
 2110 c = -1 : gosub "print_hex"
 2120 c = $7fffffff : gosub "print_hex"
 2130 c = $7fffffff + 1 : gosub "print_hex"
 2140 c = $12345678 : gosub "print_hex"
 2400 print "Filling array with 0-9"
 2410 for n = 0 to 9 : arr(n) = n : next n
 2420 for n = 0 to 9 : print arr(n); : next n
 2430 print
 2500 print "Input a number"; : input c
 2510 print "You entered "; c
 2520 input "(Using input() with string) Input a number", c
 2530 print "You entered "; c
 2600 print "Program will now stop; enter CONT to continue."
 2610 stop
 2620 print "Program resumes..."
 2700 if abs(1) <> 1 then print "Fail in ABS(1)" : gosub "fail"
 2710 if abs(-1) <> 1 then print "Fail in ABS(-1)" : gosub "fail"
 2720 if abs(-$7fffffff) <> 1 then print "Fail in ABS(-$7fffffff)" : gosub "fail"
 2730 if abs(-555) <> 555 then print "Fail in ABS(-555)" : gosub "fail"
 2800 if sgn(0) <> 0 then print "Fail in SGN(0)" : gosub "fail"
 2810 if sgn(20) <> 1 then print "Fail in SGN(20)" : gosub "fail"
 2820 if sgn(-33) <> -1 then print "Fail in SGN(-33)" : gosub "fail"
 2900 print "Sleep 10 secs start"
 2910 sleep 10
 2930 print "Sleep end"
 8000 '
 8010 ' end of mainline program; put subroutines below here
 8020 '
 8910 print "Test is complete, fail count = "; failed
 8999 end
 9000 '
 9010 ' Common code for counting failures
 9020 label "fail"
 9100 failed = failed + 1
 9110 return
 9200 '
 9210 ' helper subroutine for testing loops
 9220 label "sub"
 9230 c = c + n
 9235 print ".";
 9240 return
 9300 '
 9310 ' print c in various forms of hex
 9320 label "print_hex"
 9350 print "c = ";c; " HEX() = "; hex(c); " HEX4() = "; hex4(c); " HEX2() = "; hex2(c)
 9360 return
````