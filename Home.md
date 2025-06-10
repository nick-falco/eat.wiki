# 💻 Command Line Usage

## What is a Command Line Application?
A command line application is a program you run by typing commands in a text-based interface called a "terminal" or "command prompt." Instead of clicking buttons with your mouse, you type instructions and press Enter. Think of it like having a conversation with your computer using text commands.

## How to Open the Terminal
### On Windows:
1. Press Windows key + R
2. Type cmd and press Enter
3. A black window will open - this is your command prompt
### On Mac:
1. Press Command + Space to open Spotlight
2. Type terminal and press Enter
3. A window will open - this is your terminal
### On Linux:
1. Press Ctrl + Alt + T or search for "Terminal" in your applications

## How to Run EAT Commands
Once you have the terminal open:
1. Type the command exactly as shown in the examples below
2. Press Enter to run the command
3. Wait for results - EAT will show you the mathematical output. Type new commands on the next line that appears.

<h4>Example usage</h4>

To run EAT with default settings, simply type `eat` on the command line and press Enter:

```
eat
xz*zx*zy**xy*zyzz***y**xzy*y**zxz*x*zyz**y*zy*y*xzy*y*xzx**y*yxx**xzzxzx***z***zy*zzy*zx*yyx*yyz*zz
**********************zxzzz**x**y*yyx**zy****yzxz**xzzxz*z**zxzy*xyyx*z*****zxxzyyxxz*zx*z***xz*y*y
zzz***yz***yz*xy*****************yzy*yzzy*zyy*****yxx**xzzzz*y***x******zzy*x*z*x*yy*y**xy*xy*z*zxx
xzzy*zzzy*zyy*y*zzy*z*****************xxxx**xz***zxzyx*x*z*z****yzx*xy*zx**xxxyz*zyz*********yyxzxz
yx****yyyxz*xyxxyz**zz*x*yz****xzyyyyzyxy**zy**y*x**xz********yyxx*y*yxxz*xxxyzy*yxyy*yy***yxyzz*x*
*xxz*x**y*y****yzzx*xxz*z*zz****************************************
```

To view a the help text displaying all options, run `eat -h` or `eat --help`.

```
eat --help
```

<h4>Examples</h4>

<b>1.)</b> Find a term using the Deep Drilling Algorithm (DDA) with

3 element primal groupoid:

| * | 0 | 1 | 2 |
|---|---|---|---|
| 0 | 1 | 1 | 2 |
| 1 | 0 | 2 | 0 |
| 2 | 0 | 2 | 1 |

and custom target array:


[[0], [2], [2], [2], [0], [2], [1], [2], [2], [2], [0], [2], [1], [2], [0],
[2], [1], [0], [2], [2], [0], [2], [2], [0], [0], [0], [1]]


run:
```
eat -a DDA --groupoid 1 1 2 0 2 0 0 2 1 --target 0 2 2 2 0 2 1 2 2 2 0 2 1 2 0 2 1 0 2 2 0 2 2 0 0 0 1
```

<b>2.)</b> Run DDA using the same groupoid as in example 1, but with a random target:

```
eat -a DDA --groupoid 1 1 2 0 2 0 0 2 1 --target-random
```

inlcude a summary print out:

```
eat -a DDA --groupoid 1 1 2 0 2 0 0 2 1 --target-random --print-summary
```

include a verbose table print out :

```
eat -a DDA --groupoid 1 1 2 0 2 0 0 2 1 --target-random --verbose
```

<b>3.)</b> Run DDA using the same groupoid as in example 1, but with a ternary descriminator target:

```
eat -a DDA --groupoid 1 1 2 0 2 0 0 2 1 -tdt
```

<b>5.)</b> Run DDA using the same groupoid as in example 1, but with a random target and
using the Gamblers Ruin Algorithm construct random male terms:

```
eat -a DDA --groupoid 1 1 2 0 2 0 0 2 1 --target-random --male-term-generation-method random
```

<b>6.)</b> Run DDA using the same groupoid as in example 1, but with a random target and
using a randomly selection of the 12 one and two variable terms `["x", "y", "z", "xx*", "xy*",
"xz*", "yx*", "yy*", "yz*", "zx*", "zy*", "zz*"]` to construct male terms:

```
eat -a DDA --groupoid 1 1 2 0 2 0 0 2 1 --target-random --male-term-generation-method random-12-terms
```

<b>7.)</b> Run DDA using the same groupoid as in example 1, but specify custom term variables:

```
eat -a DDA --groupoid 1 1 2 0 2 0 0 2 1 --target-random --term-variables a b c d
```

<b>8.)</b> Find a term using the DDA with

4 element primal groupoid:

| * | 0 | 1 | 2 | 3 |   
|---|---|---|---|---|
| 0 | 1 | 3 | 1 | 2 |
| 1 | 1 | 2 | 2 | 3 |
| 2 | 2 | 0 | 0 | 3 |
| 3 | 2 | 2 | 1 | 2 |

and a ternary descriminator target operation:

[[0], [1], [2], [3], [0], [0], [0], [0], [0], [0], [0], [0], [0], [0], [0], [0], [1], [1], [1], [1], [0], [1], [2], [3], [1], [1], [1],
 [1], [1], [1], [1], [1], [2], [2], [2], [2], [2], [2], [2], [2], [0], [1], [2], [3], [2], [2], [2], [2], [3], [3], [3], [3], [3], [3],
 [3], [3], [3], [3], [3], [3], [0], [1], [2], [3]]

run:
```
eat -a DDA --groupoid 1 3 1 2 1 2 2 3 2 0 0 3 2 2 1 2 -tdt
```

<b>9.)</b> Find a term using the Sample Beam Algorithm (SBA) with

3 element primal groupoid:

| * | 0 | 1 | 2 |
|---|---|---|---|
| 0 | 2 | 1 | 2 |
| 1 | 1 | 0 | 0 |
| 2 | 0 | 0 | 1 |

and a ternary discriminator target operation:

run:
```
eat -a SBA --groupoid 2 1 2 1 0 0 0 0 1 -tdt
```

<b>10.)</b> Find a term using the Female Beam Algorithm (FBA) with

4 element primal groupoid:

| * | 0 | 1 | 2 | 3 |   
|---|---|---|---|---|
| 0 | 1 | 3 | 1 | 2 |
| 1 | 1 | 2 | 2 | 3 |
| 2 | 2 | 0 | 0 | 3 |
| 3 | 2 | 2 | 1 | 2 |

and a ternary descriminator target operation and verbose output:

[[0], [1], [2], [3], [0], [0], [0], [0], [0], [0], [0], [0], [0], [0], [0], [0], [1], [1], [1], [1], [0], [1], [2], [3], [1], [1], [1],
 [1], [1], [1], [1], [1], [2], [2], [2], [2], [2], [2], [2], [2], [0], [1], [2], [3], [2], [2], [2], [2], [3], [3], [3], [3], [3], [3],
 [3], [3], [3], [3], [3], [3], [0], [1], [2], [3]]

run:
```
eat -a FBA --groupoid 1 3 1 2 1 2 2 3 2 0 0 3 2 2 1 2 -tdt -v
```

<b>11.)</b> Find a term using the Male Female Beam Algorithm (MFBA) with

4 element primal groupoid:

| * | 0 | 1 | 2 | 3 |   
|---|---|---|---|---|
| 0 | 1 | 3 | 1 | 2 |
| 1 | 1 | 2 | 2 | 3 |
| 2 | 2 | 0 | 0 | 3 |
| 3 | 2 | 2 | 1 | 2 |

and a ternary descriminator target operation and print a summary output:

[[0], [1], [2], [3], [0], [0], [0], [0], [0], [0], [0], [0], [0], [0], [0], [0], [1], [1], [1], [1], [0], [1], [2], [3], [1], [1], [1],
 [1], [1], [1], [1], [1], [2], [2], [2], [2], [2], [2], [2], [2], [0], [1], [2], [3], [2], [2], [2], [2], [3], [3], [3], [3], [3], [3],
 [3], [3], [3], [3], [3], [3], [0], [1], [2], [3]]

run:
```
eat -a MFBA --groupoid 1 3 1 2 1 2 2 3 2 0 0 3 2 2 1 2 -tdt -ps
```
