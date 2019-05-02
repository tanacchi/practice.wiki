[linetrace_2017.c](https://github.com/tanacchi/practice/blob/master/linetrace/linetrace_2017.c)の解説です。  
実際のソースをちょいちょい書き直してるけどやってることは同じなので気にしないで

9:
```C
const short maxPower = 0x7fff;
```
モータの最大出力を出すときのパラメータ。  
これを設定してまともに線の上を走った覚えがないから使ってない。  
***
11:
```C
enum {Left = 0, Right = 1};
```
`0` と`1`で左右を指定するのが嫌だったので。
***
13:
```C
enum Condition {
  WW = 0x1 << 0,
  WB = 0x1 << 1,
  BW = 0x1 << 2,
  BB = 0x1 << 3
};
```
左右のセンサの白黒の組み合わせ（白白、白黒、黒白、黒黒）  
それぞれ二進数で表すと下のようになる。
```C
WW = 0001
WB = 0010
BW = 0100
BB = 1000
```
訳あってこんな感じにしている。
***
20:
```C
typedef struct {
  Condition condition;
  void (*run)(int);
}　Script;
```
「持続条件」と「実行する関数」をひとまとめにした構造体。  
`run` にはその状態のとき実行する関数のポインタが入る。

***
25:
```C
static inline void run_motor(short left, short right)
{
  Mtr_Run_lv(right, -left, 0, 0, 0, 0);
}
```
お馴染みのモータを回す関数。  
インライン指定しているけど実際はされていないような気がする。  
名前は「`set_motor_params`」のほうが良いと思う。

***
30:
```C
unsigned int get_sensor(unsigned char ch)
{
  unsigned int sum = 0;
  for (int i = 0; i < 4; ++i) sum += ADRead(ch);
  return sum * 0.25;
}
```
センサの値を取得する関数。
ノイズ対策として、４回読み取った平均を使用している。
割り算は遅いので掛け算を使った。

***
37:
```C
unsigned int get_position(const unsigned int* const threshold)
{
  return ((get_sensor(Left) > threshold[Left]) << 1) | (get_sensor(Right) > threshold[Right]);
}
```
二つのセンサの値から、「位置(`position`)」を示すデータを返す。  
＊ `Condition` とは別物なので注意。  
`threshold` は左右それぞれの閾値が格納された配列。  
position は以下のような値をとる。  
```C
position = 0  /* 白白 */
position = 1  /* 白黒 */
position = 2  /* 黒白 */
position = 3  /* 黒黒 */
```
どうしてこうなるのかについては「C言語　ビット演算」で調べよう。  

***
44:
```C
void no_action(int position)
{
  LED(3);
  run_motor(0, 0);
}

void go_straight(int position)
{
  run_motor(maxPower, maxPower);
}

void traceLR(int position)
{
  static const short params[][2] = {
    { maxPower, maxPower},
    { maxPower,        0},
    {        0, maxPower},
    { maxPower, maxPower}
  };
  rum_motor(params[position][Left], params[position][Right]);
}
```
停止する関数、直進する関数、センサ２つでライントレースする関数。  
`traceLR` に関して、  
引数の `position` には、`0`から`3` の数値が格納されており、  
そのまま `params` のインデックスに使用するようになっている。  
すなわち、表っぽく表すと下のようになる。  
```C
  static const short params[][2] = {
  /*    左         右     */
    { maxPower, maxPower},  /* 白白 (position == 0) */
    { maxPower,        0},  /* 白黒 (position == 1) */
    {        0, maxPower},  /* 黒白 (position == 2) */
    { maxPower, maxPower}   /* 黒黒 (position == 3) */
  };
```
```C
rum_motor(params[position][Left], params[position][Right]);
```
のようにすれば適切なパラメータが左右のモータに設定される。  

***
68:
```C
const Script script[] = {
  {0xf, no_motion}
};
```
｛「持続条件」と「実行する関数」の組み合わせ｝の配列。  
例えば、  
1. 両方とも白の間、直進  
2. 黒黒になるまで（黒黒ではない間）、2つのセンサでライントレース  
3. 右が白である間（白白もしくは黒白の間）、直進する。  
4. センサがどんな値でも停止する  
のようにしたければ、  
下のように設定する。  
```C
const Script scripts[] = {
  { WW   , go_straight},  /* WW = 0001 */
  {~BB   , traceLR    },  /* ~BB = ~(1000) = 0111 ( = BW | WB | WW) */
  { WW|BW, go_straight},  /* WW|BW = 0001 | 0100 = 0101 */
  { 0xf  , no_motion  }   /* 0xf = 1111 */
};
```

***

78:
```C
while (sequence < _countof(scripts)) {  // A
  position = get_position(threshold);   // B
  scripts[sequence].run(position);      // C
  if (!(0x1 << position & scripts[sequence].condition)) ++sequence;  // D
}
```
メインループ。  
`sequence` には `scripts` の何番目を見るかを格納している。  

A. `sequence` が `scripts` の要素数よりも小さい間、  
B. `get_position` 関数で現在のセンサの値を取得し  
C. `Script` の `run` に格納されている関数に `position` を与えて実行。  
D. `position(位置情報)` が `condition(持続条件)`を満たさなければ、`sequence` を一つ進める。  

D について、  
まず`0x1 << position` の部分で `0`~`3`の値を  
`WW(0001)`, `WB(0010)`, `BW(0100)`, `BB(1000)`の  
いずれかに変換する。  
次に、それと現在の`condition（持続条件）`の論理和をとる。  

例えば、`condition` が `~BB`(黒黒以外)のとき、  
`position` = 0 (白白)だと  
`0x1 << position` = `0001`  
`~BB`             = `0111`  
よって `0x1 << position & ~BB` = `0001`  
同様に操作すると、  
`position` = 1(白黒) のとき `0x1 << position & ~BB` = `0010` = `2`  
`position` = 2(黒白) のとき `0x1 << position & ~BB` = `0100` = `4`  
`position` = 3(黒黒) のとき `0x1 << position & ~BB` = `0000` = `0`  
となる。  

つまり、  
`0x1 << position & script[sequence].condition` が `0` になったとき、  
持続条件から外れたと判断することができる。  

***
このプログラムは（センサが「白」か「黒」しか判別しない前提で）
「拡張性」を強く意識して書かれたものである。

* 持続条件は白白・白黒・黒白・黒黒の４パターンのみならず
  論理和などを用いることで16パターンに対応することができる。
* 実行する関数は `void func(int)` の形式にさえ則ればよいので
  内部でブザーを鳴らしたり、LEDを点灯させるなどの動作をさせることができる。
* １ステージ追加するのに、最小で１行の記述で済む

なお、灰色に対応させようとすると１から練り直す必要がある。
もちろんやるつもりはない。