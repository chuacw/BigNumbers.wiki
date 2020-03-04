<div id="horizon">

<header>

<div id="header">

<div id="plazamayor" title="Plaza Mayor, Madrid, Spain">

Rudy's <span>Delphi</span> Corner

</div>

</div>

</header>

<nav>

<div id="nav">

*   [Home](../index.html)
*   [Articles](../articles/index.html)
*   [Downloads](../downloads.html)
    *   [Free code](../programs/index.html)
    *   [All downloads](../downloads.html)
*   [Links](../links.html)
    *   [General](../links.html)
    *   [Blogs](../blogs.html)
*   [About](../personal.html)
    *   [Rudy](../personal.html)
    *   [Delphi](../delphi.html)
    *   [TeamB](../teamb.html)
    *   [Project JEDI](../jedi.html)
*   [Credits](../credits.html)

</div>

</nav>

<article>

<div id="main">

<div id="maintext">

<div id="maintextcontents">

<div id="sidebar">

#### Related

*   [BigDecimals](bigdecimals.html)
*   [Decimals](decimals.html)
*   [Floating point numbers](../articles/articles-floats.html)

#### Structure

*   [BigInteger](#bigint)
*   [Initialization](#init)
    *   [Constructors](#ctors)
    *   [Numeric base](#base)
    *   [Parsing](#parse)
*   [Output](#output)
*   [Arithmetic operators](#arith)
*   [Bitwise operators](#bitwise)
*   [Relational operators](#relational)
*   [Conversion operators](#conversion)
*   [Mathematics](#math)
*   [Bit fiddling](#bits)
*   [Properties](#properties)
*   [Defines](#defines)
*   [Internals](#internals)
*   [Speed](#speed)
*   [Visualizer](#visualizer)
*   [FreePascal](#fpc)
*   [Conclusion](#conclusion)

#### See also

*   [Home](../index.html)
*   [Articles](../articles/index.html)
*   [Free code](../programs/index.html)
*   [Downloads](../downloads.html)

#### Links

*   [My Delphi links](../links.html)
*   [My blog links](../blogs.html)
*   [My blog](http://rvelthuis.blogspot.de/)

</div>

# BigIntegers for Delphi

**An up-to-date version of this and other files can be found in my [_DelphiBigNumbers_ project on GitHub](https://github.com/rvelthuis/DelphiBigNumbers).**

## BigIntegers

> <cite>The trouble with integers is that we have examined only the very small ones. Maybe all the exciting stuff happens at really big numbers, ones we can’t even begin to think about in any very definite way. Our brains have evolved to get us out of the rain, find where the berries are, and keep us from getting killed. Our brains did not evolve to help us grasp really large numbers or to look at things in a hundred thousand dimensions.</cite> — Ronald Graham

On many occasions, I missed a <var>BigInteger</var> type in Delphi. I wanted to have a type with which you could do simple things like:

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span><span class="k">var</span>
  <span class="n">A</span><span class="o">,</span> <span class="n">B</span><span class="o">,</span> <span class="n">C</span><span class="o">,</span> <span class="n">D</span><span class="o">:</span> <span class="n">BigInteger</span><span class="o">;</span>
<span class="k">begin</span>
  <span class="n">A</span> <span class="o">:=</span> <span class="mi">3141592653589793238462643383279</span><span class="o">;</span>
  <span class="n">B</span> <span class="o">:=</span> <span class="mi">1414213562373095</span> <span class="k">shl</span> <span class="mi">10</span><span class="o">;</span>
  <span class="n">C</span> <span class="o">:=</span> <span class="mi">2718281828459045235360287471352</span><span class="o">;</span>
  <span class="n">D</span> <span class="o">:=</span> <span class="n">A</span> <span class="o">+</span> <span class="n">B</span> <span class="o">*</span> <span class="n">C</span><span class="o">;</span>
  <span class="nb">Writeln</span><span class="p">(</span><span class="n">D</span><span class="o">.</span><span class="n">ToString</span><span class="p">)</span><span class="o">;</span>
</pre>

</div>

Many programming languages, for instance _Java, C#, D, Python, Lisp, Perl, PHP, Ruby, Smalltalk, Visual Basic, Scala, Haskell, Kotlin, Dart, Julia, Nim,_ and even _Windows PowerShell_ and _JavaScript_ etc. have an [arbitrary precision integer](https://en.wikipedia.org/wiki/Arbitrary-precision_arithmetic) type. But in Delphi, there is no proper <var>BigInteger</var> type that

*   is easy to use,
*   can handle very long integers,
*   is optimized for speed _and_ precision,
*   can handle different numeric bases (binary, hex, decimal, etc.) and
*   can do more than basic arithmetic.

I have been thinking of using the [GNU multi-precision library](https://gmplib.org/), but that has one big problem: it is GPL-licensed, which makes it unsuitable for my needs. So I decided to write my own, using assembler where appropriate, but also thus that pure Pascal routines would be optimal too. It works well and, as far as I know, faultless.

I initially modelled it after the .NET <var>System.Numerics.BigInteger</var> type, but took up influences from other languages with built-in <var>BigIntegers</var>, like _Common Lisp_, _Python_ and _Java_. And yet I think I managed to make it as “Delphi-like” as possible. It is described below.

<div class="notabene">

In the course of writing this, I had to implement a few other things, which can be useful on their own too. For the most up-to-date version, download from [GitHub](https://github.com/rvelthuis/BigNumbers).

Take a look at my [<var>BigDecimal</var> implementation](bigdecimals.html) too. It uses <var>BigIntegers</var> for most of the hard work. It can also be found on _GitHub_.

</div>

Note that I wrote this all on my own. I did not use any code from other implementations, but I did implement algorithms described in papers from, for instance, _Burnikel and Ziegler_, _Karatsuba_, etc.

### Caution

<div class="warning">

**If you are using _Andreas Hausladen’s IDE Fixpack_, which also installs the newest 64 bit _CompilerSpeedPack_, the _Win64 assembler_ might not work properly. The generated 64 bit code may be completely unusable. If you have problems compiling and running the test program with a Win64 target, try to uninstall the _CompilerSpeedPack64_.**

Uninstalling can be done by removing the _CompilerSpeedPack64.dll_ entry from the _HKEY_CURRENT_USER\Software\Embarcadero\BDS\20.0\Experts_ key in the registry (use regedit.exe).

Alternatively, you can compile code for the Win64 target with a _PUREPASCAL_ define by adding following code in _Velthuis.BigIntegers.pas_:

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span><span class="cm">{ $DEFINE PUREPASCAL}</span>

<span class="cm">{$IF not defined(PUREPASCAL) and defined(WIN64)}</span>
<span class="cm">{$DEFINE PUREPASCAL}</span>
<span class="cm">{$IFEND}</span>
</pre>

</div>

Without this speedpack, the assemblers all work fine and there is no problem.

</div>

## The BigInteger type

Unlike the integral types in Delphi, the <var>BigInteger</var> type uses a _[sign-magnitude](https://en.wikipedia.org/wiki/Signed_number_representations#Signed_magnitude_representation)_ format, i.e. the _magnitude_ (or _absolute value_) is always unsigned, and the sign is an extra bit. A Delphi <var>Integer</var> -1000 is stored as 32-bit value of <var>$FFFFFC18</var>, which is called _[two’s complement](https://en.wikipedia.org/wiki/Two's_complement)_. A <var>BigInteger</var> −1000 is stored as an **always positive** magnitude (or absolute value) of 1000 (or hex <var>$000003E8</var>) and a sign bit. This has some implications for bitwise operations, but more about that later.

The magnitude is stored as a dynamic array of <var>UInt32</var>. I, and as it turned out, also others, call such a single large digit a “limb” (a term you will see being used later on too). This is because in his book series _“The Art of Computer Programming” (a.k.a. TAOCP)_, Donald Knuth, who describes a few base case algorithms for multiple precision math in _TAOCP Volume 2_, calls them so. I also like another term I have seen lately, “bigit” (biginteger digit).

<var>BigInteger</var> is a record type. This allows it to be used as a value type, like normal integers, i.e. there is no need to worry about the lifetime, and it also allows the use of operators like <var>*</var>, <var>div</var>, <var>mod</var>, <var>+</var>, <var>-</var>, <var>and</var>, <var>or</var>, <var>xor</var> (and some others), as well as a big number of methods.

The main thing about a <var>BigInteger</var> is that there is a very low chance (virtually nil) that it will overflow, since it will simply grow if more bits are needed. It can hold enormously huge integer values, theoretically — given enough memory is present — in the order of approximately 2<sup>4,000,000,000</sup> or 10<sup>1,290,000,000</sup>, in other words, an integer consisting of more than _1 billion digits_. The total number of particles in the known universe is estimated as 10<sup>80</sup> or even 10<sup>85</sup>, so a <var>BigInteger</var> can theoretically hold a vast multitude of that number.

### Initialization

Unfortunately, there is no way to define a large integer literal like:

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span><span class="n">B</span> <span class="o">:=</span> <span class="mi">3141592653589793238462643383279</span><span class="o">;</span>
</pre>

</div>

But yet, there are several ways to get values into a BigInteger. You can use constructors, like

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span><span class="n">A</span> <span class="o">:=</span> <span class="n">BigInteger</span><span class="o">.</span><span class="n">Create</span><span class="p">(</span><span class="mi">17</span><span class="p">)</span><span class="o">;</span>
</pre>

</div>

or (implicit or explicit) conversion operators like

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span><span class="n">B</span> <span class="o">:=</span> <span class="s">'3141592653589793238462643383279'</span><span class="o">;</span> <span class="c1">// string</span>
<span class="n">C</span> <span class="o">:=</span> <span class="o">-</span><span class="mi">17</span><span class="o">;</span>                               <span class="c1">// integral type</span>
<span class="n">E</span> <span class="o">:=</span> <span class="n">BigInteger</span><span class="p">(</span><span class="mf">6e30</span><span class="p">)</span><span class="o">;</span>                  <span class="c1">// floating point type</span>
</pre>

</div>

or functions and expressions like

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span><span class="n">D</span> <span class="o">:=</span> <span class="mi">6</span> <span class="o">*</span> <span class="n">BigInteger</span><span class="o">.</span><span class="n">Pow</span><span class="p">(</span><span class="mi">10</span><span class="o">,</span> <span class="mi">30</span><span class="p">)</span><span class="o">;</span>        <span class="c1">// 6 * 10^30 exactly, unlike the floating point</span>
                                        <span class="c1">// value 6e30 which is only an approximation.</span>
</pre>

</div>

#### Constructors

Although <var>BigInteger</var> is a record type and record constructors are no real constructors, and the syntax used can deceive you into thinking a **new** instance is allocated somewhere, I think records should have them, for initialization. But note that it doesn’t matter if you do:

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span><span class="n">A</span> <span class="o">:=</span> <span class="n">BigInteger</span><span class="o">.</span><span class="n">Create</span><span class="p">(</span><span class="mi">17</span><span class="p">)</span><span class="o">;</span>
</pre>

</div>

Or just:

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span><span class="n">A</span><span class="o">.</span><span class="n">Create</span><span class="p">(</span><span class="mi">17</span><span class="p">)</span><span class="o">;</span>
</pre>

</div>

Both will do exactly the same and initialize A with the value 17.

The constructors defined are:

<table>

<tbody>

<tr>

<td class="fifty source">**constructor** Create(**const** Limbs: **array of** TLimb; Negative: Boolean); **overload**;</td>

<td>Sets up a `BigInteger` using the `Limbs` array as the (unsigned) magnitude and `Negative` as the sign</td>

</tr>

<tr>

<td class="source">**constructor** Create(**const** Data: TMagnitude; Negative: Boolean); **overload**;</td>

<td>Sets up a `BigInteger` using the `Magnitude` array as the (unsigned) magnitude and `Negative` as the sign</td>

</tr>

<tr>

<td class="source">**constructor** Create(**const** Int: `BigInteger`); **overload**;</td>

<td>Sets up a `BigInteger` with the value of the given `BigInteger`</td>

</tr>

<tr>

<td class="source">**constructor** Create(**const** Int: Int32); **overload**;</td>

<td>Sets up a `BigInteger` with the value of the given signed integer</td>

</tr>

<tr>

<td class="source">**constructor** Create(**const** Int: UInt32); **overload**;</td>

<td>Sets up a `BigInteger` with the value of the given unsigned integer</td>

</tr>

<tr>

<td class="source">**constructor** Create(**const** Int: Int64); **overload**;</td>

<td>Sets up a `BigInteger` with the value of the given 64-bit signed integer</td>

</tr>

<tr>

<td class="source">**constructor** Create(**const** Int: UInt64); **overload**;</td>

<td>Sets up a `BigInteger` with the value of the given 64-bit unsigned integer</td>

</tr>

<tr>

<td class="source">**constructor** Create(**const** ADouble: Double); **overload**;</td>

<td>Sets up a `BigInteger` with the value of the given `Double`. How this is done depends on the setting of the property `BigInteger.RoundingMode` (see below)</td>

</tr>

<tr>

<td class="source">**constructor** Create( **const** Bytes: **array of** Byte); **overload**;</td>

<td>Sets up a `BigInteger` using the bytes in `Bytes` as a two’s complement value. The opposite of the function `ToByteArray`.</td>

</tr>

<tr>

<td class="source">**constructor** Create(NumBits: Integer; **const** Random: IRandom); **overload**;</td>

<td>Sets up a `BigInteger` with a random value, with a size of NumBits bits and a value determined by the given `IRandom` interface (see below)</td>

</tr>

<tr>

<td class="source">**constructor** Create(NumBits: Integer; Random: TRandom32Proc); **overload**;</td>

<td>Sets up a `BigInteger` with a random value, with a size of NumBits bits and a value determined by the given TRandom32Proc function (see below)</td>

</tr>

</tbody>

</table>

##### Byte array parameter

The bytes in the byte array are considered to be in [little-endian](https://en.wikipedia.org/wiki/Endianness) [two’s complement](https://en.wikipedia.org/wiki/Two's_complement) format. That means that if the top bit of the most significant byte is set, then the value in the bytes is interpreted as negative. Say you want to pass a value of 129\. Then your array must contain two bytes: <var>$81, $00</var>, because a single <var>$81</var> is interpreted as -127\. Likewise, if you want to pass -129, you must pass <var>$7F, $FF</var>, because <var>$7F</var> is interpreted as +127.

Note that this is like in _C#_, which also accepts a byte array in _little-endian_ order, but unlike in _Java_, which requires a _big-endian_ byte array.

##### RoundingMode

The global RoundingMode property governs how a <var>Double</var> is converted to a <var>BigInteger</var>. It can have the following values.

<table>

<tbody>

<tr>

<td style="width: 15%;">`rmTruncate`</td>

<td>Any fraction of the `Double` is discarded. This rounds toward 0 and is the default.</td>

</tr>

<tr>

<td>`rmSchool`</td>

<td>How I learned to round in school: any absolute fraction >= 0.5 rounds “up” (away from 0). So 1.5 rounds to 2 and -1.5 rounds to -2\. But 1.49999 rounds to 1.</td>

</tr>

<tr>

<td>`rmRound`</td>

<td>Rounds the same way as the `System.Round` function. Any (absolute) fraction > 0.5 (this excludes 0.5 itself) is rounded away from 0\. So 1.5 rounds to 1, but 1.50001 rounds to 2.</td>

</tr>

</tbody>

</table>

Note that, due to the fact that [floating point values can only have a limited precision](../articles/articles-floats.html), the results may not always be what you expect. A double value like <var>6e30</var> will not result in a <var>BigInteger</var> with an exact value of <var>6000000000000000000000000000000</var> (a 6 with 30 zeroes), because the Double is not precise enough to hold such an exact value. The result is actually <var>5999999999999999556357795610624</var>, which is the conversion of the closest a <var>Double</var> can get to <var>6e30</var>. If you want exact values, do not use floating point values as input. Use strings or functions like <var>BigInteger.Pow</var> instead (see below). To obtain exactly <var>6e30</var>, you can use <var>6 * BigInteger.Pow(10, 30)</var>.

##### IRandom and TRandom32Proc

###### IRandom

I was not sure how to generate a random <var>BigInteger</var>. Other languages seem to use separate <var>Random</var> classes for this. I wanted to avoid any manual memory management for random numbers, so I declared an interface (called, you guessed it, <var>IRandom</var>) with a few suitable methods and two implementations, the first being <var>TRandom</var>, using the simple algorithm Knuth proposes and which Java seems to use (using an 48 bit seed) and the second, <var>TDelphiRandom</var>, which uses the built-in <var>System.Random</var> functions to generate random values. Both classes can be found in unit <var>RandomNumbers.pas</var>, included in the download. If you want to create your own, inherit from <var>TRandom</var> and override the virtual parameterless function <var>Next()</var>.

###### TRandom32Proc

RAD Studio 10.3 Rio introduced a different concept. It lets you define your own custom pseudo-random number generators, using procedural types:

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span><span class="k">type</span>
  <span class="n">TRandom32Proc</span> <span class="o">=</span> <span class="k">function</span><span class="o">:</span> <span class="nf">UInt32</span><span class="o">;</span>
  <span class="n">TRandomizeProc</span> <span class="o">=</span> <span class="k">procedure</span><span class="p">(</span><span class="n">NewSeed</span><span class="o">:</span> <span class="n">UInt64</span><span class="p">)</span><span class="o">;</span>
</pre>

</div>

<var>Random</var>, respectively <var>Randomize</var> call these functions. You can supply your own implementations without having to change any code that calls these runtime functions.

If these types are not defined in <var>System.pas</var>, the unit defines them. The type is used by the <var>Create(NumBits, Random)</var> constructor to generate a random <var>BigInteger</var> of the desired bit size.

#### Implicit conversions and class functions

To get a value into a <var>BigInteger</var>, you don’t have to use constructors. There are implicit operators that allow you to assign several integer types directly, for instance:

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span><span class="k">var</span>
  <span class="n">A</span><span class="o">,</span> <span class="n">B</span><span class="o">,</span> <span class="n">C</span><span class="o">:</span> <span class="n">BigInteger</span><span class="o">;</span>
<span class="k">begin</span>
  <span class="n">A</span> <span class="o">:=</span> <span class="o">-</span><span class="mi">1</span><span class="o">;</span>
  <span class="n">B</span> <span class="o">:=</span> <span class="mi">200</span><span class="o">*</span><span class="mi">1000</span><span class="o">*</span><span class="mi">1000</span><span class="o">;</span>           <span class="c1">// My usual way to write a literal like 200,000,000</span>
  <span class="n">C</span> <span class="o">:=</span> <span class="o">-</span><span class="mh">$8000000</span><span class="o">;</span>
  <span class="n">D</span> <span class="o">:=</span> <span class="n">BigInteger</span><span class="p">(</span><span class="nb">Pi</span> <span class="o">*</span> <span class="mf">1e20</span><span class="p">)</span><span class="o">;</span>
</pre>

</div>

Another way is to use functions like <var>Pow()</var>, e.g.

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span><span class="k">var</span>
  <span class="n">A</span><span class="o">:</span> <span class="n">BigInteger</span><span class="o">;</span>
<span class="k">begin</span>
  <span class="n">A</span> <span class="o">:=</span> <span class="n">BigInteger</span><span class="o">.</span><span class="n">Pow</span><span class="p">(</span><span class="mi">10</span><span class="o">,</span> <span class="mi">85</span><span class="p">)</span><span class="o">;</span> <span class="c1">// 10^85</span>
</pre>

</div>

The most convenient way, however, to get a well defined big number into a <var>BigInteger</var> is to use its string parsing capabilities, which also allow you to assign a string, like so:

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span><span class="k">var</span>
  <span class="n">A</span><span class="o">,</span> <span class="n">B</span><span class="o">:</span> <span class="n">BigInteger</span><span class="o">;</span>
<span class="k">begin</span>
  <span class="n">A</span> <span class="o">:=</span> <span class="s">'671998030559713968361666935769'</span><span class="o">;</span>
  <span class="n">B</span> <span class="o">:=</span> <span class="s">'-$2940C583C5C79C8A70261FEE080A73B5B23556A5CF802BAB81DB08546F3623D5'</span><span class="o">;</span>
</pre>

</div>

#### Numeric base

Beside parsing simple decimal numbers like the ones in the code snippet above, the parser can do a bit more. But I will first have to explain the numeric base. This is the base used for text input as well as text output of a <var>BigInteger</var>. I guess everyone knows decimal (base 10) numbers like 1000 or -17\. But in Delphi, we know hexadecimal numbers (base 16) too, like $7F00\. Some languages, like _C_ or _Java_, also know octal (base 8), in the form 017 which is the same as 1*8 + 7, or decimal 15\. The BigIntegers unit knows a bit more. It can have any default base from 2 to 36 (where base 36 has the “digits” 0..9 and A..Z, where A=10 and Z=35). You can set or query the default base by accessing the <var>BigInteger.Base</var> class property. That it is a class property means that it is the same for all BigIntegers.

The default numeric base affects input and output. So if you do:

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span><span class="k">var</span>
  <span class="n">A</span><span class="o">,</span> <span class="n">B</span><span class="o">:</span> <span class="n">BigInteger</span><span class="o">;</span>
<span class="k">begin</span>
  <span class="n">BigInteger</span><span class="o">.</span><span class="n">Base</span> <span class="o">:=</span> <span class="mi">16</span><span class="o">;</span>
  <span class="n">A</span> <span class="o">:=</span> <span class="s">'100'</span><span class="o">;</span>
  <span class="n">BigInteger</span><span class="o">.</span><span class="n">Base</span> <span class="o">:=</span> <span class="mi">10</span><span class="o">;</span>
  <span class="nb">Writeln</span><span class="p">(</span><span class="s">'A in decimal is: '</span><span class="o">,</span> <span class="n">A</span><span class="o">.</span><span class="n">ToString</span><span class="p">)</span><span class="o">;</span>
</pre>

</div>

The output is:

<div class="highlight">

<pre class="language-text" data-lang="text"><span></span>A in decimal is: 256
</pre>

</div>

<var>BigInteger</var> knows a few shortcut methods for the most usual base values, so instead of writing

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span><span class="n">BigInteger</span><span class="o">.</span><span class="n">Base</span> <span class="o">:=</span> <span class="mi">16</span><span class="o">;</span>
</pre>

</div>

you can write

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span><span class="n">BigInteger</span><span class="o">.</span><span class="n">Hex</span><span class="o">;</span>
</pre>

</div>

The convenience methods are:

<table>

<tbody>

<tr>

<th>Name</th>

<th style="width: 10%;">Base value</th>

<th></th>

</tr>

<tr>

<td>`Binary`</td>

<td style="text-align:right;">2</td>

<td>Binary, e.g. `'01011010'`</td>

</tr>

<tr>

<td>`Octal`</td>

<td style="text-align:right;">8</td>

<td>Octal, e.g. `'377'`</td>

</tr>

<tr>

<td>`Decimal`</td>

<td style="text-align:right;">10</td>

<td>Decimal</td>

</tr>

<tr>

<td>`Hexadecimal`</td>

<td style="text-align:right;">16</td>

<td>Hexadecimal, e.g. `'12BEEF34'`</td>

</tr>

<tr>

<td>`Hex`</td>

<td style="text-align:right;">16</td>

<td>Short for `Hexadecimal`</td>

</tr>

</tbody>

</table>

#### Parsing

The methods <var>Parse</var>, <var>TryParse</var> and the implicit conversion operator (which allows you to assign a string to a <var>BigInteger</var>) allow for a few tricks to make it easy to enter numbers.

<table>

<tbody>

<tr>

<td class="fifty source">**class function** TryParse(**const** S: **string**; Base: TNumberBase; **out** Res: BigInteger): Boolean; **overload**; **static**;</td>

<td>Tries to parse the specified string into a valid `BigInteger` value in the specified numeric base. Returns `False` if this failed.</td>

</tr>

<tr>

<td class="source">**class function** TryParse(**const** S: **string**; **out** Res: BigInteger): Boolean; **overload**; **static**;</td>

<td>Tries to parse the specified string into a valid `BigInteger` value in the default `BigInteger` numeric base. Returns `False` if this failed.</td>

</tr>

<tr>

<td class="source">**class function** Parse(**const** S: **string**): BigInteger; **static**;</td>

<td>Parses the specified string into a `BigInteger`, using the default numeric base. Raises an exception if this is not possible.</td>

</tr>

<tr>

<td class="source">**class operator** Implicit( **const** Value: **string**): BigInteger;</td>

<td>Implicitly (i.e. without a cast) converts the specified string to a `BigInteger`. The `BigInteger` is the result of a call to `Parse(Value)`.</td>

</tr>

</tbody>

</table>

There are a few things to know about the strings that can be valid BigIntegers:

*   To make it easier to increase the legibility of large numbers, _any_ <var>‘_’</var> or <var>’ ‘</var>, _anywhere_ in the numeric string, will completely be ignored, so <var>’1_000_000_000’</var>, <var>‘1 000 000 000’</var> and <var>‘1000000000’</var> are exactly equivalent.
*   The string to be parsed is considered case insensitive, so <var>‘$ABC’</var> and <var>‘$abc’</var> represent exactly the same value.
*   The number can be prefixed with a sign, either <var>‘+’</var> or <var>‘-’</var> with the usual meaning, i.e. a prefix of <var>‘-’</var> will result in a negative number, the prefix <var>‘+’</var> in a positive one. If a sign prefix is omitted, <var>‘+’</var> is assumed.

Usually, the string that is parsed is assumed to be in the base that is set with <var>BigInteger.Base</var>. But there are a few overrides that disregard the default base and give the number a specified base. Like in Delphi, this is done with a prefix:

<table>

<tbody>

<tr>

<th>Prefix</th>

<th>Base</th>

<th></th>

</tr>

<tr>

<td>`<td</td>

<td style="text-align:right;">16</td>

<td>Hex, like in Delphi, e.g. `'-$8000'` for decimal `-32768`</td>

</tr>

<tr>

<td>`0x`</td>

<td style="text-align:right;">16</td>

<td>Hex, like in C and C++, e.g. `'-0x8000'` for decimal `-32768`</td>

</tr>

<tr>

<td>`0d`</td>

<td style="text-align:right;">10</td>

<td>Decimal, e.g. `'0d1234'` for decimal `1234`</td>

</tr>

<tr>

<td>`0b`</td>

<td style="text-align:right;"><span class="nuemric">2</span></td>

<td>Binary, e.g. `'-0b11001010'` for decimal `-202`</td>

</tr>

<tr>

<td>`0o`</td>

<td style="text-align:right;">8</td>

<td>Octal, e.g. `'0o377'` for decimal `255`</td>

</tr>

<tr>

<td>`0k`</td>

<td style="text-align:right;">8</td>

<td>(Better readable) alternative form for octal, e.g. `'0k377'` for decimal `255`</td>

</tr>

<tr>

<td>`%nnR`</td>

<td style="text-align:right;">nn</td>

<td>_nn_ stands for one or two decimal digits and gives the base (or _[radix](https://en.wikipedia.org/wiki/Radix)_) to be used. So `'-%36rRudyVelthuis'` is a valid `BigInteger` number in base 36</td>

</tr>

</tbody>

</table>

I made sure that simple numbers starting with a <var>‘0’</var> are not automatically regarded as octal, like they are in C. Any of the valid prefixes starting with <var>‘0’</var> has an alphabetic second character.

An example:

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span><span class="k">procedure</span> <span class="nf">Test</span><span class="o">;</span>
<span class="k">var</span>
  <span class="n">A</span><span class="o">:</span> <span class="n">BigInteger</span><span class="o">;</span>
<span class="k">begin</span>
  <span class="n">BigInteger</span><span class="o">.</span><span class="n">Decimal</span><span class="o">;</span>
  <span class="n">A</span> <span class="o">:=</span> <span class="s">'-%36r Rudy Velthuis'</span><span class="o">;</span> <span class="c1">// Yes, that's my name</span>
  <span class="nb">Writeln</span><span class="p">(</span><span class="n">A</span><span class="o">.</span><span class="n">ToString</span><span class="p">)</span><span class="o">;</span>
  <span class="n">BigInteger</span><span class="o">.</span><span class="n">Base</span> <span class="o">:=</span> <span class="mi">36</span><span class="o">;</span>
  <span class="nb">Writeln</span><span class="p">(</span><span class="n">A</span><span class="o">.</span><span class="n">ToString</span><span class="p">)</span><span class="o">;</span>
  <span class="n">BigInteger</span><span class="o">.</span><span class="n">Base</span> <span class="o">:=</span> <span class="mi">35</span><span class="o">;</span>
  <span class="nb">Writeln</span><span class="p">(</span><span class="n">A</span><span class="o">.</span><span class="n">ToString</span><span class="p">)</span><span class="o">;</span>
<span class="k">end</span><span class="o">;</span>
</pre>

</div>

The output is:

<div class="highlight">

<pre class="language-text" data-lang="text"><span></span>-3664889415200015812
-RUDYVELTHUIS
-12XJI7QCQ4S0C
</pre>

</div>

Note that the three lines above represent the _exact same_ number, but each output in a different base.

Examples of valid <var>BigInteger</var> strings:

<table>

<tbody>

<tr>

<th class="fifty">String</th>

<th>Decimal value</th>

</tr>

<tr>

<td style="text-align:right;">_`'0'`_</td>

<td style="text-align:right;">0</td>

</tr>

<tr>

<td style="text-align:right;">_`'1'`_</td>

<td style="text-align:right;">1</td>

</tr>

<tr>

<td style="text-align:right;">_`'01'`_</td>

<td style="text-align:right;">1</td>

</tr>

<tr>

<td style="text-align:right;">_`'0x123'`_</td>

<td style="text-align:right;">291</td>

</tr>

<tr>

<td style="text-align:right;">_`'$0123'`_</td>

<td style="text-align:right;">291</td>

</tr>

<tr>

<td style="text-align:right;">_`'-$17'`_</td>

<td style="text-align:right;">−23</td>

</tr>

<tr>

<td style="text-align:right;">_`'12340'`_</td>

<td style="text-align:right;">12340</td>

</tr>

<tr>

<td style="text-align:right;">_`'%10r12345678901234567890'`_</td>

<td style="text-align:right;">12345678901234567890</td>

</tr>

<tr>

<td style="text-align:right;">_`'0d12345678901234567890'`_</td>

<td style="text-align:right;">12345678901234567890</td>

</tr>

<tr>

<td style="text-align:right;">_`'$12345678901234567890'`_</td>

<td style="text-align:right;">85968058271978839505040</td>

</tr>

<tr>

<td style="text-align:right;">_`'%16R12345678901234567890'`_</td>

<td style="text-align:right;">85968058271978839505040</td>

</tr>

<tr>

<td style="text-align:right;">_`'0x12345678901234567890'`_</td>

<td style="text-align:right;">85968058271978839505040</td>

</tr>

<tr>

<td style="text-align:right;">_`'-17234'`_</td>

<td style="text-align:right;">−17234</td>

</tr>

<tr>

<td style="text-align:right;">_`'+17234'`_</td>

<td style="text-align:right;">17234</td>

</tr>

<tr>

<td style="text-align:right;">_`'0O7771234567'`_</td>

<td style="text-align:right;">1071987063</td>

</tr>

<tr>

<td style="text-align:right;">_`'0k7771234567'`_</td>

<td style="text-align:right;">1071987063</td>

</tr>

<tr>

<td style="text-align:right;">_`'%8R7771234567'`_</td>

<td style="text-align:right;">1071987063</td>

</tr>

<tr>

<td style="text-align:right;">_`'-0b000100100011010001010110011110001001101010111100'`_</td>

<td style="text-align:right;">−20015998343868</td>

</tr>

<tr>

<td style="text-align:right;">_`'0b0001_0010_0011_0100_0101_0110_0111_1000_1001_0000'`_</td>

<td style="text-align:right;">78187493520</td>

</tr>

<tr>

<td style="text-align:right;">_`'$7fffffff9876543289abcdef01234567'`_</td>

<td style="text-align:right;">170141183428425841568023956577411351911</td>

</tr>

<tr>

<td style="text-align:right;">_`'$7fffffff_98765432_89abcdef_01234567'`_</td>

<td style="text-align:right;">170141183428425841568023956577411351911</td>

</tr>

<tr>

<td style="text-align:right;">_`'%16R 7FFFFFFF 98765432 89ABCDEF 01234567'`_</td>

<td style="text-align:right;">170141183428425841568023956577411351911</td>

</tr>

<tr>

<td style="text-align:right;">_`'$1234567898765432FFFFFF80'`_</td>

<td style="text-align:right;">5634002667517048507802320768</td>

</tr>

<tr>

<td style="text-align:right;">_`'%36rRudyVelthuis'`_</td>

<td style="text-align:right;">3664889415200015812</td>

</tr>

<tr>

<td style="text-align:right;">_`'%35rRudyVelthuis'`_</td>

<td style="text-align:right;">2690686858144915658</td>

</tr>

<tr>

<td style="text-align:right;">_`'$DEADBEEF'`_</td>

<td style="text-align:right;">3735928559</td>

</tr>

<tr>

<td style="text-align:right;">_`'%16r_DEADB_EE_F'`_</td>

<td style="text-align:right;">3735928559</td>

</tr>

<tr>

<td style="text-align:right;">_`'$ De ad Be ef'`_</td>

<td style="text-align:right;">3735928559</td>

</tr>

<tr>

<td style="text-align:right;">_`'%26rDead_Beef'`_</td>

<td style="text-align:right;">108863310779</td>

</tr>

<tr>

<td style="text-align:right;">_`'%36rDeadBeef'`_</td>

<td style="text-align:right;">1049836114599</td>

</tr>

<tr>

<td style="text-align:right;">_`'-$cc '`_</td>

<td style="text-align:right;">−204</td>

</tr>

<tr>

<td style="text-align:right;">_`'+0X0'`_</td>

<td style="text-align:right;">0</td>

</tr>

<tr>

<td style="text-align:right;">_`'-0X00000000000000d'`_</td>

<td style="text-align:right;">−13</td>

</tr>

<tr>

<td style="text-align:right;">_`'%36rABCDEFGHIJKLMNOPQRSTUVWXYZ'`_</td>

<td style="text-align:right;">8337503854730415241050377135811259267835</td>

</tr>

<tr>

<td style="text-align:right;">_`'-%36Rabcdefghijklmnopqrstuvwxyz'`_</td>

<td style="text-align:right;">−8337503854730415241050377135811259267835</td>

</tr>

</tbody>

</table>

Seeing `'RUDYVELTHUIS'` as a valid big integer still needs some getting used to. <g>

### Output

There are two simple output routines.

<table>

<tbody>

<tr>

<td class="fifty source">**function** ToString: **string**; **overload**;</td>

<td>Returns a string representation of the `BigInteger` in the current default numeric base</td>

</tr>

<tr>

<td class="source">**function** ToString(Base: Byte): **string**; **overload**;</td>

<td>Returns a string representation of the `BigInteger` in the given numeric base</td>

</tr>

</tbody>

</table>

The second version, <var>ToString(Base)</var> accepts only <var>Base</var> values in the range 2..36.

I also implemented a few convenience methods for this:

<table>

<tbody>

<tr>

<td class="fifty source">**function** ToBinaryString;</td>

<td>Shortcut for `ToString(2)`</td>

</tr>

<tr>

<td class="source">**function** ToOctalString;</td>

<td>Shortcut for `ToString(8)`</td>

</tr>

<tr>

<td class="source">**function** ToDecimalString;</td>

<td>Shortcut for `ToString(10)`</td>

</tr>

<tr>

<td class="source">**function** ToHexString;</td>

<td>Shortcut for `ToString(16)`</td>

</tr>

</tbody>

</table>

##### UPDATE (7 Feb 2016)

The classic <var>ToString(Base)</var> method (which is still available as <var>ToStringClassic</var>) simply did a <var>DivMod</var> by 10, turned the remainder into a digit and then repeated this with the quotient until the value of the <var>BigInteger</var> was 0\. That worked fine, but when I wanted to turn the currently largest known prime, 2<sup>74,207,281</sup> − 1, into a string, I thought my computer had hung up. Well, the result is a 22 million digit string, and (what is now) <var>ToStringClassic</var> simply repeatedly divided that huge number by 10, leaving a still huge quotient, with one digit less each time. This was, of course, even with _Burnikel & Ziegler’s_ division algorithm, dead slow.

To improve things, I came up with a [divide-and-conquer](https://en.wikipedia.org/wiki/Divide_and_conquer_algorithms) algorithm which divides the huge number by a power of ten that more or less splits it in half, and then recursively calls itself for the remainder and the quotient, so on each recursion, only half of the number has to be converted. Very small values are then converted using an optimized version of <var>ToStringClassic</var>. This cut the time for <var>ToString(10)</var> to form a 22,338,618 digit string down to approx. 150 seconds.

I really came up with this algorithm myself, although it turned out I was not the first. <var>:-(</var>

For what it’s worth, I also modified <var>ToString(Base)</var> for bases 2, 4 and 16 to take advantage of the fact that these only have to shift limb-wise, in a simple nested loop, to get the digits. The same huge number was converted using <var>ToString(16)</var> in – _hold on, hold on…_ 133ms, in other words, more than 1,000 times as fast as <var>ToString(10)</var>. This shows that base conversions can be quite slow, and that it makes sense to treat different bases differently.

I intend to do something similar for the parser, but note that this is not a priority, at the moment.

### Arithmetic operators and functions

The following functions and operators are defined for arithmetic with BigIntegers:

<table>

<tbody>

<tr>

<td class="fifty source">**class operator** Add( **const** Left, Right: BigInteger): BigInteger;</td>

<td>Adds two BigIntegers, operator `+`</td>

</tr>

<tr>

<td class="source">**class function** Add( **const** Left, Right: BigInteger): BigInteger; **static**;</td>

<td>Adds two BigIntegers</td>

</tr>

<tr>

<td class="source">**class operator** Subtract( **const** Left, Right: BigInteger): BigInteger;</td>

<td>Subtracts two BigIntegers, operator `-`</td>

</tr>

<tr>

<td class="source">**class function** Subtract( **const** Left, Right: BigInteger): BigInteger; **overload**; **static**;</td>

<td>Subtracts two BigIntegers</td>

</tr>

<tr>

<td class="source">**class operator** Multiply( **const** Left, Right: BigInteger): BigInteger; **overload**; **static**;</td>

<td>Multiplies two BigIntegers, operator `*`</td>

</tr>

<tr>

<td class="source">**class function** Multiply( **const** Left, Right: BigInteger): BigInteger; **overload**; **static**;</td>

<td>Multiplies two BigIntegers.</td>

</tr>

<tr>

<td class="source">**class function** MultiplyBaseCase( **const** Left, Right: BigInteger): BigInteger; **overload**; **static**;</td>

<td>Multiplies two BigIntegers using base case or “schoolbook” multiplication. This may be called internally by `Multiply` and `MultiplyKaratsuba`.</td>

</tr>

<tr>

<td class="source">**class function** MultiplyKaratsuba( **const** Left, Right: BigInteger): BigInteger; **overload**; **static**;</td>

<td>Multiplies two BigIntegers using the _Karatsuba_ algorithm. This may be called internally by `Multiply` and `MultiplyToomCook3`.</td>

</tr>

<tr>

<td class="source">**class function** MultiplyToomCook3( **const** Left, Right: BigInteger): BigInteger; **overload**; **static**;</td>

<td>Multiplies two BigIntegers using the _Toom-Cook 3-way_ algorithm. This may be called internally by `Multiply`.</td>

</tr>

<tr>

<td class="source">**class operator** Multiply( **const** Left: BigInteger; Right: Word): BigInteger;</td>

<td>Multiplies a `BigInteger` with a `Word`, operator `*`</td>

</tr>

<tr>

<td class="source">**class operator** Multiply( Left: Word; **const** Right: BigInteger): BigInteger;</td>

<td>Multiplies a `Word` with a `BigInteger`, operator `*`</td>

</tr>

<tr>

<td class="source">**class operator** IntDivide( **const** Left, Right: BigInteger): BigInteger;</td>

<td>Divides two `BigIntegers`, operator `div`</td>

</tr>

<tr>

<td class="source">**class function** Divide( **const** Left, Right: BigInteger): BigInteger; **static**;</td>

<td>Divides two `BigIntegers`.</td>

</tr>

<tr>

<td class="source">**class operator** Modulus( **const** Left, Right: BigInteger): BigInteger;</td>

<td>Returns the remainder after the division of the given `BigIntegers`, operator `mod`</td>

</tr>

<tr>

<td class="source">**class function** Remainder( **const** Left, Right: BigInteger): BigInteger; **static**;</td>

<td>Returns the remainder after the divison of two `BigIntegers`</td>

</tr>

<tr>

<td class="source">**class procedure** DivMod( **const** Dividend, Divisor: BigInteger; var Quotient, Remainder: BigInteger); **static**;</td>

<td>Returns quotient and remainder after the integer division of `Dividend` by `Divisor`. They are the result of the same internal operation. Is called internally by `Divide` and `Modulus`.</td>

</tr>

<tr>

<td class="source">**class function** DivModBaseCase( **const** Left, Right: BigInteger): BigInteger; **static**;</td>

<td>Divides two `BigIntegers` using simple “schoolbook” division. My be called internally by `DivMod`.</td>

</tr>

<tr>

<td class="source">**class function** DivModBurnikelZiegler( **const** Left, Right: BigInteger): BigInteger; **static**;</td>

<td>Divides two `BigIntegers` using the _Burnikel-Ziegler_ algorithm. May be called internally by `DivMod`.</td>

</tr>

<tr>

<td class="source">**class operator** Negative( **const** Int: BigInteger): BigInteger;</td>

<td>Returns the negation of a `BigInteger`, unary operator `-`</td>

</tr>

</tbody>

</table>

### Bitwise operators

The following bitwise operators are defined for <var>BigIntegers</var>. Note that these have two’s complement semantics, so before any bitwise operations are performed, the internal format is converted to _two’s complement_. Aftwerward, the result is converted to _sign-magnitude_ again.

<table>

<tbody>

<tr>

<td class="source fifty">**class operator** BitwiseAnd( **const** Left, Right: BigInteger): BigInteger;</td>

<td>Returns the result of the bitwise `AND` operation.  
Operator `and`.</td>

</tr>

<tr>

<td class="source">**class operator** BitwiseOr( **const** Left, Right: BigInteger): BigInteger;</td>

<td>Returns the result of the bitwise `OR` operation.  
Operator `or`.</td>

</tr>

<tr>

<td class="source">**class operator** BitwiseXor( **const** Left, Right: BigInteger): BigInteger;</td>

<td>Returns the result of the bitwise `XOR` operation.  
Operator `xor`.</td>

</tr>

<tr>

<td class="source">**class operator** LogicalNot( **const** Int: BigInteger): BigInteger;</td>

<td>Returns the result of the bitwise `NOT` operation.  
Operator `not`.</td>

</tr>

<tr>

<td colspan="2">The following shift operators perform, unlike usual in Delphi, _arithmetic_ shifts. This means that the sign bit is preserved, so negative numbers remain negative.</td>

</tr>

<tr>

<td class="source">**class operator** LeftShift( **const** Value: BigInteger; Shift: Integer): BigInteger;</td>

<td>Shifts the specified `BigInteger` value the specified number of bits to the left (away from 0). The size of the `BigInteger` is adjusted accordingly.  
Operator `shl`.</td>

</tr>

<tr>

<td class="source">**class operator** RightShift( **const** Value: BigInteger; Shift: Integer): BigInteger;</td>

<td>Shifts the specified `BigInteger` value the specified number of bits to the right (toward 0). The size of the `BigInteger` is adjusted accordingly. The sign is preserved, so `-128 shr 8` does not end up as 0, but as -1 instead.  
Operator `shr`.</td>

</tr>

</tbody>

</table>

### Relational operators and function

The following relational operators and functiond are defined for BigIntegers.

<table>

<tbody>

<tr>

<td class="fifty source">**class operator** Equal( **const** Left, Right: BigInteger): Boolean;</td>

<td>operator `=`</td>

</tr>

<tr>

<td class="source">**class operator** NotEqual( **const** Left, Right: BigInteger): Boolean;</td>

<td>operator `<>`</td>

</tr>

<tr>

<td class="source">**class operator** GreaterThan( **const** Left, Right: BigInteger): Boolean;</td>

<td>operator `>`</td>

</tr>

<tr>

<td class="source">**class operator** GreaterThanOrEqual( **const** Left, Right: BigInteger): Boolean;</td>

<td>operator `>=`</td>

</tr>

<tr>

<td class="source">**class operator** LessThan( **const** Left, Right: BigInteger): Boolean;</td>

<td>operator `<`</td>

</tr>

<tr>

<td class="source">**class operator** LessThanOrEqual( **const** Left, Right: BigInteger): Boolean;</td>

<td>operator `<=`</td>

</tr>

<tr>

<td class="source">**class function** Compare( **const** Left, Right: BigInteger): Integer; **static**;</td>

<td>Returns -1 if `Left < Right`; 1 if `Left > Right`; 0 if `Left = Right`</td>

</tr>

</tbody>

</table>

### Conversion operators and functions

The following conversion functions perform a conversion to built-in Delphi types. If the value of the <var>BigInteger</var> is too large, an <var>EConvertError</var> is raised.

<table>

<tbody>

<tr>

<td class="fifty source">**function** AsDouble: Double;</td>

<td>Converts the `BigInteger` to a Double if that is possible. Raises an exception if not.</td>

</tr>

<tr>

<td class="source">**function** AsInteger: Integer;</td>

<td>Converts the `BigInteger` to an Integer if that is possible. Raises an exception if not.</td>

</tr>

<tr>

<td class="source">**function** AsCardinal: Cardinal;</td>

<td>Converts the `BigInteger` to a Cardinal if that is possible. Raises an exception if not.</td>

</tr>

<tr>

<td class="source">**function** AsInt64: Int64;</td>

<td>Converts the `BigInteger` to an Int64 if that is possible. Raises an exception if not.</td>

</tr>

<tr>

<td class="source">**function** AsUInt64: UInt64;</td>

<td>Converts the `BigInteger` to a UInt64 if that is possible. Raises an exception if not.</td>

</tr>

</tbody>

</table>

The following implicit conversion operators (the conversions generally do not require a cast) perform a conversion from built-in Delphi types to a <var>BigInteger</var>.

<table>

<tbody>

<tr>

<td class="fifty source">**class operator** Implicit( **const** Int: Integer): BigInteger;</td>

<td>Implicitly converts the specified Integer to a `BigInteger`.</td>

</tr>

<tr>

<td class="source">**class operator** Implicit( **const** Int: Cardinal): BigInteger;</td>

<td>Implicitly converts the specified Cardinal to a `BigInteger`.</td>

</tr>

<tr>

<td class="source">**class operator** Implicit( **const** Int: Int64): BigInteger;</td>

<td>Implicitly converts the specified Int64 to a `BigInteger`.</td>

</tr>

<tr>

<td class="source">**class operator** Implicit( **const** Int: UInt64): BigInteger;</td>

<td>Implicitly converts the specified UInt64 to a `BigInteger`.</td>

</tr>

</tbody>

</table>

The following explicit conversion operators, (conversions requiring a cast) from <var>BigInteger</var> to built-in Delphi types do not raise exceptions, but truncate or sign extend the values to make them fit, just like Delphi does.

<table>

<tbody>

<tr>

<td class="fifty source">**class operator** Explicit( **const** Int: BigInteger): Integer;</td>

<td>Explicitly converts the specified `BigInteger` to an `Integer`.</td>

</tr>

<tr>

<td class="source">**class operator** Explicit( **const** Int: BigInteger): Cardinal;</td>

<td>Explicitly converts the specified `BigInteger` to a `Cardinal`.</td>

</tr>

<tr>

<td class="source">**class operator** Explicit( **const** Int: BigInteger): Int64;</td>

<td>Explicitly converts the specified `BigInteger` to an `Int64`.</td>

</tr>

<tr>

<td class="source">**class operator** Explicit( **const** Int: BigInteger): UInt64;</td>

<td>Explicitly converts the specified `BigInteger` to an `UInt64`.</td>

</tr>

<tr>

<td class="source">**class operator** Explicit( **const** Int: BigInteger): Double;</td>

<td>Explicitly converts the specified `BigInteger` to a `Double`.</td>

</tr>

<tr>

<td class="source">**class operator** Explicit( **const** ADouble: Double): BigInteger;</td>

<td>Explicitly converts the specified `Double` to a `BigInteger`, using the constructor for that. More about that can be found under [constructors](#ctors), above.</td>

</tr>

</tbody>

</table>

#### Conversion to bytes

The individual bytes in the array returned by the following method appear in little-endian order.

<table>

<tbody>

<tr>

<td class="fifty source">**function** ToByteArray: TArray<Byte>;</td>

<td>Converts a `BigInteger` value to a byte array. The array is in _little-endian_ order, i.e. the least significant byte comes first.</td>

</tr>

</tbody>

</table>

Negative values are written to the array using two’s complement representation in the most compact form possible. For example, -1 is represented as a single byte whose value is $FF instead of as an array with multiple elements, such as $FF, $FF or $FF, $FF, $FF, $FF.

Because two’s complement representation always interprets the highest-order bit of the last byte in the array (the byte at position <var>High(Array))</var> as the sign bit, the method returns a byte array with an extra element whose value is zero to disambiguate positive values that could otherwise be interpreted as having their sign bits set. For example, the value 120 or $78 is represented as a single-byte array: $78\. However, 129, or $81, is represented as a two-byte array: $81, $00\. Something similar applies to negative values: -179 (or -$B3) must be represented as $4D, $FF.

You can, inversely, convert such a byte array to a <var>BigInteger</var> again, using the already mentioned:

<table>

<tbody>

<tr>

<td class="fifty source">**constructor** Create( **const** Bytes: **array of** Byte); **overload**;</td>

<td>Sets up a `BigInteger` using the bytes in `Bytes` as a two’s complement value. The opposite of the function `ToByteArray`.</td>

</tr>

</tbody>

</table>

### Mathematical methods

The following mathematical methods are implemented:

<table>

<tbody>

<tr>

<td class="fifty source">**class function** Abs( **const** Int: BigInteger): BigInteger; **overload**; **static**;</td>

<td>Returns the absolute value of a `BigInteger`</td>

</tr>

<tr>

<td class="source">**function** Abs: BigInteger; **overload**;</td>

<td>Returns the absolute value of the current `BigInteger`</td>

</tr>

<tr>

<td class="source">**class function** GreatestCommonDivisor( **const** Left, Right: BigInteger): BigInteger; **static**;</td>

<td>Returns the (positive) greatest common divisor of the specified `BigInteger` values.</td>

</tr>

<tr>

<td class="source">**class function** Ln( **const** Int: BigInteger): Double; **overload**; **static**;</td>

<td>Returns the natural logarithm of the value in Int.</td>

</tr>

<tr>

<td class="source">**function** Ln: Double; **overload**;</td>

<td>Returns the natural logarithm of the current value.</td>

</tr>

<tr>

<td class="source">**class function** Log( **const** Int: BigInteger; Base: Double): Double; **overload**; **static**;</td>

<td>Returns the logarithm to the specified base of the value in Int.</td>

</tr>

<tr>

<td class="source">**function** Log(Base: Double): Double; **overload**;</td>

<td>Returns the logarithm to the specified base of the current value.</td>

</tr>

<tr>

<td class="source">**class function** Log2( **const** Int: BigInteger): Double; **overload**; **static**;</td>

<td>Returns the logarithm to base 2 of the value in Int.</td>

</tr>

<tr>

<td class="source">**function** Log2: Double; **overload**;</td>

<td>Returns the logarithm to base 2 of the current value.</td>

</tr>

<tr>

<td class="source">**class function** Log10( **const** Int: BigInteger): Double; **overload**; **static**;</td>

<td>Returns the logarithm to base 10 of the value in Int.</td>

</tr>

<tr>

<td class="source">**function** Log10( **const** Int: BigInteger): Double; **overload**;</td>

<td>Returns the logarithm to base 10 of the current value.</td>

</tr>

<tr>

<td class="source">**class function** Max( **const** Left, Right: BigInteger): BigInteger; **static**;</td>

<td>Returns the greater of two specified values.</td>

</tr>

<tr>

<td class="source">**class function** Min( **const** Left, Right: BigInteger): BigInteger; **static**;</td>

<td>Returns the lesser of two specified values.</td>

</tr>

<tr>

<td class="source">**class function** ModPow( **const** Value: BigInteger; Exponent: Integer; **const** Modulus: BigInteger): BigInteger; **static**;</td>

<td>Returns the specified modulus value of the specified value raised to the specified power.</td>

</tr>

<tr>

<td class="source">**class function** Pow( **const** Value: BigInteger; Exponent: Integer): BigInteger; **static**;</td>

<td>Returns the specified value raised to the specified power.</td>

</tr>

<tr>

<td class="source" rowspan="2">**class function** ModInverse( **const** Value, Modulus: BigInteger): BigInteger; **static**;</td>

<td>Returns the modular inverse of Value mod Modulus.</td>

</tr>

<tr>

<td class="except">Returns an `EInvalidArgument` exception if there is no modular inverse.</td>

</tr>

<tr>

<td class="source">**class function** NthRoot(**const** Radicand: BigInteger; Nth: Integer): BigInteger; **static**;</td>

<td>Returns the [nth root](https://en.wikipedia.org/wiki/Nth_root) of the radicand. This means that, for instance, with `Nth = 3`, it returns the cube root. With `Nth = 2`, it returns the same as `Sqrt`.</td>

</tr>

<tr>

<td class="source">**class procedure** NthRootRemainder( **const** Radicand: BigInteger; Nth: Integer; **var** Root, Remainder: BigInteger); **static**;</td>

<td>Puts the nth root of the radicand in `Root` and the remainder in `Remainder`.</td>

</tr>

<tr>

<td class="source">**class function** Sqrt( **const** Radicand: BigInteger): BigInteger; **static**;</td>

<td>Returns the square root of the radicand.</td>

</tr>

<tr>

<td class="source">**class procedure** SqrtRemainder( **const** Radicand: BigInteger; **var** Root, Remainder: BigInteger); **static**;</td>

<td>Puts the square root of the radicand in `Root` and the remainder in `Remainder`.</td>

</tr>

<tr>

<td class="source">**class function** Sqr( **const** Value: BigInteger): BigInteger; **static**;</td>

<td>Returns the square of the given `BigInteger`, i.e. `Value` * `Value`.</td>

</tr>

</tbody>

</table>

### Bit fiddling

The following methods to do bit fiddling are implemented. They follow two’s complement semantics, so a value of, say, <var>-$1234000</var> is regarded as <var>$EDCC0000</var> and bits are accessed accordingly. You can access bits past the current size of the <var>BigInteger</var>. The <var>BigInteger</var> is expanded if that is necessary to contain the new value.

For what it’s worth: for _negative_ values, these methods can be slow (because of the need to turn the internal sign-magnitude format into two’s complement) and thus are not fit for the implementation of bit sets and the like.

<table>

<tbody>

<tr>

<td class="fifty source">**function** TestBit(Index: Integer): Boolean;</td>

<td>Returns `True` if the bit at the given position is set.</td>

</tr>

<tr>

<td class="source">**function** SetBit(Index: Integer): BigInteger;</td>

<td>Returns a new `BigInteger` with the given bit set.</td>

</tr>

<tr>

<td class="source">**function** ClearBit(Index: Integer): BigInteger;</td>

<td>Returns a new `BigInteger` with the given bit cleared.</td>

</tr>

<tr>

<td class="source">**function** FlipBit(Index: Integer): BigInteger;</td>

<td>Returns a new `BigInteger` with the given bit flipped.</td>

</tr>

</tbody>

</table>

<div class="notabene">

Note that the above does not mean that the size of a <var>BigInteger</var> is always expanded if you access a bit past its size. Say, you have a <var>BigInteger</var> like this:

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span><span class="k">var</span>
  <span class="n">Q1</span><span class="o">,</span> <span class="n">Q2</span><span class="o">:</span> <span class="n">BigInteger</span><span class="o">;</span>
<span class="k">begin</span>
  <span class="n">Q1</span> <span class="o">:=</span> <span class="s">'-$12'</span><span class="o">;</span>
</pre>

</div>

The two’s complement value of that is <var>$FFFFFFEE</var>, or <var>$FFFFFFFFFFFFFFEE</var> or even more <var>$F</var>‘s in front, because the value is negative. In other words, in two’s complement, any bit beyond the most significant bit of a negative value is regarded as being set (and likewise, any bit beyond the most significant bit of a positive value or 0 is regarded as being clear). So doing:

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span>  <span class="n">Q2</span> <span class="o">:=</span> <span class="n">Q1</span><span class="o">.</span><span class="n">SetBit</span><span class="p">(</span><span class="mi">100000</span><span class="p">)</span><span class="o">;</span>
</pre>

</div>

does not return a different value, because, in two’s complement, bit 100000 is regarded as being set anyway. The result is still <var>-$12</var>, so in this case, <var>SetBit</var> simply returns <var>Self</var>.

Note that <var>FlipBit</var> will always return a different value.

</div>

The following functions also provide information about the bits of a <var>BigInteger</var>:

<table>

<tbody>

<tr>

<td class="fifty source">**function** BitLength: Integer;</td>

<td>Returns the bit length, the minimum number of bits needed to represent the value, excluding the sign bit. At the same time, this is the index of the highest set bit.</td>

</tr>

<tr>

<td class="source">**function** BitCount: Integer;</td>

<td>Returns the number of set bits (cardinality) in the value.</td>

</tr>

<tr>

<td class="source">**function** LowestSetBit: Integer;</td>

<td>Returns the bit index of the lowest bit that is set, which is, at the same time, the number of trailing zero bits.</td>

</tr>

</tbody>

</table>

## Properties

The following properties are defined by a <var>BigInteger</var>. Apart from the last one, <var>Base</var>, they are all instance properties describing the <var>BigInteger</var>.

<table>

<tbody>

<tr>

<td class="fifty source">**property** Size: Integer **read**;</td>

<td>The number of limbs used for the magnitude.</td>

</tr>

<tr>

<td class="source">**property** Allocated: Integer **read**;</td>

<td>The number of limbs actually allocated. If the `RESETSIZE` conditional is defined, the internal `Compact` procedure will occasionally shrink an allocated array that is too large. That can affect performance, so by default, allocations are never shrunk. Of course, if a `BigInteger` goes out of scope, the allocated array will be released completely.</td>

</tr>

<tr>

<td class="source">**property** Negative: Boolean **read**;</td>

<td class="source">`True` if the `BigInteger` is negative.</td>

</tr>

<tr>

<td class="source">**property** Sign: Integer **read** **write**;</td>

<td>Either `$80000000` if the `BigInteger` is negative, or `$00000000` if it is not negative.</td>

</tr>

<tr>

<td class="source">**property** Magnitude: TMagnitude **read**;</td>

<td>The array of unsigned 32-bit integers containing the magnitude of the `BigInteger`.</td>

</tr>

<tr>

<td class="source">**class property** Base: TNumberBase **read** **write**;</td>

<td>The default numeric base to be used for input and output.</td>

</tr>

</tbody>

</table>

## Conditional defines

The following conditional defines can be used. Note that some are off by default. This is reflected in the source file, e.g. the conditional <var>PUREPASCAL</var> is easily turned off by turning

<pre><span class="cp">{$DEFINE PUREPASCAL}</span>
</pre>

into a mere comment:

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span><span class="cm">{ $DEFINE PUREPASCAL}</span>
</pre>

</div>

<table>

<tbody>

<tr>

<td>`PUREPASCAL`</td>

<td>If this conditional is set, no assembler is used.</td>

</tr>

<tr>

<td>`BIGINTEGERIMMUTABLE`</td>

<td>If this conditional is set, <var>BigIntegers</var> are being treated as immutable. <var>Inc()</var> and <var>Dec()</var> are not defined, and `RESETSIZE` has no effect.</td>

</tr>

<tr>

<td>`RESETSIZE`</td>

<td>If this conditional is set, the <var>Compact</var> internal routine shrinks the internal buffer if the required size of the <var>BigInteger</var> gets smaller than half of the allocated size. This can reduce memory usage, bit is can also make code a little slower. By default, this is off, and buffers are never shrunk. Note that if <var>BigIntegers</var> are immutable, this has no effect.</td>

</tr>

<tr>

<td>`EXPERIMENTAL`</td>

<td>This conditional is can be used to shield off working code to do experiments. See text box below.</td>

</tr>

</tbody>

</table>

<div class="notabene">

During development, I use the <var>Experimental</var> conditional to shield off existing and working (but perhaps too slow) code from experimental code, by doing something like this:

<pre>  <span class="cp">{$IFDEF Experimental}</span>
    <span class="c1">// ... the new, experimental code</span>
  <span class="cp">{$ELSE !Experimental}</span>
    <span class="c1">// ... the working original code</span>
  <span class="cp">{$ENDIF !Experimental}</span>
</pre>

With this setup, it is easy to switch between working, original code and new code, e.g. to debug the values the new code should produce (i.e. the values the original working code already produces), just by turning Experimental off or on.

</div>

## Internal format

The internal format of a <var>BigInteger</var> is quite simple. It consists of two **private** data members (fields). They should only be manipulated indirectly, using the various methods and operators defined for the <var>BigInteger</var>. Of course you can access them using a trick, but it is not recommended.

<table>

<tbody>

<tr>

<th>Field</th>

<th>Type</th>

<th>Function</th>

<th></th>

</tr>

<tr>

<td>`FData`</td>

<td>`TArray<TLimb>`</td>

<td>Magnitude</td>

<td>The magnitude of the `BigInteger`</td>

</tr>

<tr>

<td>`FSize`</td>

<td>`Integer`</td>

<td>Size and sign bit</td>

<td>The lower 31 bits contain the number of limbs the magnitude has, the top bit contains the sign bit (if the bit is set, the `BigInteger` is negative)</td>

</tr>

</tbody>

</table>

Note that <var>FSize</var> is not two’s complement either. The lower bits are unsigned, and the sign bit has no relation to them. So negating a <var>BigInteger</var> is as simple as flipping the top bit of <var>FSize</var>.

In the above, the term “limb” is used a few times. A <var>TLimb</var> is one of the elements of the array that forms the magnitude of the <var>BigInteger</var>. It is declared as:

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span><span class="k">type</span>
  <span class="n">PLimb</span> <span class="o">=</span> <span class="o">^</span><span class="n">TLimb</span><span class="o">;</span>
  <span class="n">TLimb</span> <span class="o">=</span> <span class="k">type</span> <span class="n">UInt32</span><span class="o">;</span>
</pre>

</div>

Even in 64-bit Windows, I decided to use the same 32-bit limbs. This makes some 64-bit code a lot easier, and probably not slower.

## Speed

For Windows, most of the time critical routines are implemented in 32-bit or 64-bit built-in assembler. For other platforms, or if the <var>PUREPASCAL</var> conditional is defined, they are completely implemented in plain Object Pascal. I optimized the routines as much as I could, sometimes with the help of the good people on [StackOverflow.com](http://www.stackoverflow.com) (see sources).

#### Optimizations

Many of the routines use unrolled loops and other small-scale optimizations, not only in assembler, but also in <var>PUREPASCAL</var>. Most of the 64 bit assembler processes 64 bit (i.e. 2 limbs) at once. If this made sense, 64 bit variables were used. Just read the source code and see for yourself.

After a lot of reading and testing I was able to implement higher level, [divide-and-conquer](https://en.wikipedia.org/wiki/Divide_and_conquer_algorithms) algorithms for faster operations (see, for example, [this pdf](https://www.cs.berkeley.edu/~vazirani/algorithms/chap2.pdf) and [this website](http://www.geeksforgeeks.org/divide-and-conquer-set-1-find-closest-pair-of-points/) as well). As the Wikipedia article says: A divide and conquer algorithm works by recursively breaking down a problem into two or more sub-problems of the same (or related) type (divide), until these become simple enough to be solved directly (conquer).

##### Karatsuba and Toom-Cook 3-way

For faster multiplication, recursive algorithms described by [Anatolii Alexeevitch Karatsuba](https://en.wikipedia.org/wiki/Karatsuba_algorithm) and by [Andrei Toom and Stephen Cook](https://en.wikipedia.org/wiki/Toom%E2%80%93Cook_multiplication) (the 3-way algorithm) were implemented.

These are much more complicated than simple base case multiplication, but also asymptotically faster. However, due to the overhead in these functions, they are only faster if the sizes of the <var>BigIntegers</var> are above certain thresholds. That is why multiplication only uses _Karatsuba_ when both sizes are above <var>BigInteger.KaratsubaThreshold</var> and it uses _Toom-Cook 3-way_ when the size of one of both operands is above <var>BigInteger.ToomCook3Threshold</var>. These thresholds differ for 32-bit and 64-bit, as well as for <var>PUREPASCAL</var> or assembler-based code.

Usually, the <var>Multiply()</var> function will decide which algorithm is used, but I also made functions <var>MultiplyBaseCase</var> (normal “schoolbook” multiplication), <var>MultiplyKaratsuba</var> and <var>MultiplyToomCook3</var> public, if you have a special reason to use one of these. Note that <var>MultiplyToomCook</var> falls back to Karatsuba, and <var>MultiplyKaratsuba</var> falls back to base case if the operands do not meet the threshold criteria.

Because of the recursion, both algorithms are **much** faster than normal “schoolbook” multiplication. I measure a speed increase of almost 10 for <var>BigIntegers</var> with more than 6,400 limbs (a limb is the basic building block of <var>BigInteger</var>, a 32 bit unsigned integer), i.e. more than 61,000 decimal digits.

There are faster, even more complicated algorithms, e.g. the <acronym title="Fast Fourier Transform">FFT</acronym>-based _[Schönhage-Strassen algorithm](https://en.wikipedia.org/wiki/Sch%C3%B6nhage%E2%80%93Strassen_algorithm)_ for very large <var>BigIntegers</var>. I did not implement any of those yet.

##### Burnikel-Ziegler

For faster division (and modulus), I implemented the divide-and-conquer algorithm described by [Christoph Burnikel and Joachim Ziegler](http://cr.yp.to/bib/1998/burnikel.ps). The speed of this is more or less limited by the speed of multiplication. It mainly consists of two routines, <var>DivTwoDigitsByOne</var> and <var>DivThreeHalvesByTwo</var>, which call each other recursively until sizes get below a certain threshold. Then normal base case (“Knuth”) division is used. The paper linked to explains the algorithm quite nicely, without much ado. It is quite a bit faster than normal “Knuth” division, especially for very large values.

There are faster algorithms, e.g. the _[Barrett algorithm](https://en.wikipedia.org/wiki/Barrett_reduction#Barrett_algorithm)_ or _[Montgomery reduction](http://alicebob.cryptoland.net/understanding-the-montgomery-reduction-algorithm/)_ for extremely large <var>BigIntegers</var>, but I did not implement any of those yet.

<div class="notabene">

It took me a while to wrap my head around stuff like Karatsuba (OK, that one was easy), Toom-Cook, Burnikel-Ziegler, Miller-Rabin, Newton-Raphson, Schönhage-Strassen, Barrett, Montgomery, etc. I have done **a lot** of reading, and while doing that, I learned a lot of other things as well.

</div>

#### Allocation

As described above, if the <var>RESETSIZE</var> conditional is defined, the internal <var>Compact</var> procedure will shrink the size of the allocated array if <var>Size</var> becomes less than half the allocated size (<var>Length</var>) of the <var>FData</var> array. Such a reallocation can negatively affect performance, so by default, the conditional is not defined, and <var>FData</var> is never shrunk. But this does **not** mean that eventually, you will get an enormous amount of memory leaks. <var>FData</var> is a normal dynamic array, so if the last reference to it is lost, it will be freed entirely.

#### Copy-on-write (COW)

The methods and operators of <var>BigInteger</var> follow the COW principle. This means that if you just assign one <var>BigInteger</var> to another, only a shallow copy is made. The <var>FData</var> pointer is copied and its reference count is updated, but the entire contents of the <var>FData</var> are not copied. Because of this, several <var>BigIntegers</var> with the same value can share one <var>FData</var> array. Only if one of these <var>BigIntegers</var> is about to be modified, a new copy of the data for that <var>BigInteger</var> is made, while the others can still reference the original <var>FData</var>.

An example:

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span><span class="k">var</span>
  <span class="n">A</span><span class="o">,</span> <span class="n">B</span><span class="o">,</span> <span class="n">C</span><span class="o">,</span> <span class="n">D</span><span class="o">:</span> <span class="n">BigInteger</span><span class="o">;</span>
<span class="k">begin</span>
  <span class="n">A</span> <span class="o">:=</span> <span class="mi">17</span><span class="o">;</span>      <span class="c1">// A gets new FData array with contents 17</span>
  <span class="n">B</span> <span class="o">:=</span> <span class="n">A</span><span class="o">;</span>       <span class="c1">// B.FData points to same array as A.FData</span>
  <span class="n">C</span> <span class="o">:=</span> <span class="n">B</span><span class="o">;</span>       <span class="c1">// C.FData points to same array as B.FData and A.FData</span>
  <span class="n">B</span> <span class="o">:=</span> <span class="n">A</span> <span class="o">+</span> <span class="mi">1</span><span class="o">;</span>	<span class="c1">// B gets new array, but A and C still reference array with value 17.</span>
  <span class="o">...</span>
</pre>

</div>

Note that, despite of the above, most of the time, <var>BigIntegers</var> should and can be treated as _immutable_, i.e. most methods or operators operating on <var>BigIntegers</var> return a new one, instead of changing the value of one of the operands. Even a function like <var>SetBit</var> does not modify the <var>BigInteger</var> on which it is called. It returns a new one with the given bit set. Only some self-referential instance methods modify the value of <var>Self</var> and <var>Inc</var> and <var>Dec</var> modify the value of the operand.

#### Partial-flags stall problems

This is a problem that caused me some headaches before I could solve it. I noticed that on some CPUs, against all expectations, the <var>PUREPASCAL</var> routines were _faster_ than the assembler routines. This turned out to be due to a partial-flags stall.

In assembler, on some “older” CPUs, certain loop code combining the opcodes <var>INC</var> and/or <var>DEC</var> with <var>ADC</var> and/or <var>SBB</var> or other instructions reading the carry flag, can cause a considerate slowdown (up to 3 times as slow), because of a so called partial-flags stall, which happens when instructions like <var>INC</var> or <var>DEC</var> write only some of the flags, while other instructions (e.g. <var>ADC</var> and <var>SBB</var>) read other flags.

I coded routines (using <var>LEA</var> and <var>JECXZ/JRCXZ</var> instead of <var>INC/DEC/JNE</var>) that avoid that problem, but on CPUs that do not have the problem, these modified routines are a bit slower than the “plain” routines. So now, at startup, the unit determines, with a few timing loops, which of the routines it should use: the plain ones or the modified ones. So, on CPUs that are not affected, plain code using <var>INC/DEC/JNE</var> is used. That is faster than the modified procedures. But on older, affected CPUs, modified code using <var>LEA/JECXZ</var> is used. On these CPUs, the modified code is **much** faster than the plain code. At the moment, only code for addition and subtration is different. The problem does not occur in other routines, probably because in these routines another instruction (e.g. <var>ADD</var> or <var>CMP</var>) will set the full flags register before it is read.

But every now and then, due to unexpected events happening that mess up the timing, the decision taken by the unit can be wrong, or you may have other reasons to choose one implementation over the other. For that, you can use:

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span><span class="n">BigInteger</span><span class="o">.</span><span class="n">AvoidPartialFlagsStall</span><span class="p">(</span><span class="k">True</span><span class="p">)</span><span class="o">;</span> <span class="c1">// True to make BigInteger use modified routines,</span>
                                         <span class="c1">// False to make it use plain ones.</span>
                                         <span class="c1">// Omit routine to keep the setting the unit</span>
                                         <span class="c1">// measured.</span>
</pre>

</div>

Whether plain or modified routines are used can be queried from the property:

<table>

<tbody>

<tr>

<td class="fifty source">**property** StallAvoided: Boolean;</td>

<td>Returns `True` if modified routines are used, or `False` for plain routines.</td>

</tr>

</tbody>

</table>

If you know a better way to determine the affected CPUs than the simple timing loops I am using, please [send me a note](mailto:Rudy%20Velthuis%20%3Carticles@rvelthuis.de%3E?subject=Partial%20flags%20stall%20avoidance).

#### Bitwise operators and negative values

As I explained already, bitwise operators like <var>and</var>, <var>or</var> and <var>xor</var> use two’s complement semantics. This means that before the operations on the values are performed, they are converted from the usual sign-magnitude to two’s complement. For positive values, that means that nothing has to be done, but negative values must be negated completely. I found ways to get around that, partially. People on [StackOverflow](http://stackoverflow.com/questions/32297820/bitwise-operations-on-sign-magnitude-big-integers) helped me, as well as the many bitwise tricks mentioned in [Hacker’s Delight](http://www.hackersdelight.org/basics2.pdf).

## Visualizer

All the time when working, to find the numeric value of a <var>BigInteger</var>, let’s call it <var>X</var>, in the debugger, I had to either add a watch entry with <var>X.ToString</var>, or I had to run a little piece of code. So I decided to write a _debugger visualizer_ for it. Here you can see it in action:

![](../images/bigintegervisualizer.png)

Here value <var>A</var>, which was initialized with the string above it, is displayed in the tooltip.

The visualizer package currently comes in source format, which you only have to install in the IDE (click _Install_ in the context menu in the _Project Manager_). Make sure that the <var>BigNumbers.dpk</var> package was built first and that the visualizer package references its <var>.dcp</var> file. I intend to write an installer for this, but please don’t hurry me, as this is not something I have done before.

Currently, the code on [GitHub](https://github.com/rvelthuis/BigNumbers/tree/master/Visualizers) contains three projects.

*   _BigNumbers.dproj_ is a package with _Velthuis.BigInteger_, _Velthuis.BigDecimal_ and some other units, which is required by (and must be installed before) the second package:
*   _BigNumVisualizers.dproj_ is a package expert, which can be loaded into the IDE and then installed (e.g. from the context menu of the IDE’s Project Manager).
*   _BigNumberVisualizers.dproj_ is a DLL expert, which must be installed using the registry.

## FreePascal

In <var>{$mode delphi}</var>, it is possible to compile the units. _FreePascal_ doesn’t seem to use segmented unit names (yet), so you’ll have to rename some of the used units and qualifiers like <var>System.Math</var> or <var>System.SysUtils</var> to simply <var>Math</var> or <var>SysUtils</var>. At first, you’ll have to <var>{$DEFINE PUREPASCAL}</var>, because making the assembler work satisfactorily could be quite a job. It seems to work alright, if you set <var>{$asmmode intel}</var>, but it is a little finicky. Stuff like <var>LEA EAX,[EDX + EDI*CLimbSize]</var> seems to cause problems, but <var>[EDX + CLimbSize*EDI]</var> works. That is a bit of a problem for me, because I most of the time use the former variety. But I guess that, with enough time on your hands, you can make it work.

Some of the tricky routines, e.g. <var>ToString</var>, which uses <var>RecursiveToString</var>, which in its turn needs an exact alignment of bytes to get a usable string, don’t work, but in the meantime — until you solved the problem — you can e.g. use (or wrap or rename) <var>.ToStringClassic(10)</var> instead. I guess the tricky routines just need some work and some debugging to make them work under _FreePascal_. I only tried a quick and dirty test, did not do any extensive tests, but it is obviously possible to make it work. Just don’t give up immediately.

Types like <var>TArray<bla></bla></var> don’t seem to work. And there is no way you can define an <var>array of BigInteger</var> _before_ <var>BigInteger</var> is defined, so you will have to define a type <var>BigIntegerArray = array of BigInteger</var> _inside_ the <var>BigInteger</var> record, as a nested type. You will meet other, similar problems. Another was the fact that there is no <var>DivMod()</var> function for <var>UInt64</var> types, so you will have to either use the one for <var>Longint</var> or use <var>div</var> and <var>mod</var> separately. It could be that the change I made there is one of the causes for the failure of <var>RecursiveToString</var>. This needs some investigation.

There will be other, simple problems and it is well possible that there are a few not-so-simple problems. But it looks as if <var>BigIntegers</var> can be used in _FreePascal_.

Good luck!

## Conclusion

I hope this code is useful to you. If you use some of it, please credit me. If you modify or improve the unit, please send me the modifications at [this e-mail address](mailto:mailto:Rudy%20Velthuis%20%3Carticles@rvelthuis.de%3E?subject=BigIntegers).

I may improve or enhance the unit myself, and I will try to post changes here. But this is not a promise. Please don’t request features.

_Rudy Velthuis_

<div class="disclaimer">

### Standard Disclaimer for External Links

These links are being provided as a convenience and for informational purposes only; they do not constitute an endorsement or an approval of any of the products, services or opinions of the corporation or organization or individual. I bear no responsibility for the accuracy, legality or content of the external site or for that of subsequent links. Contact the external site for answers to questions regarding its content.

#### Disclaimer and Copyright

The coding examples presented here are for illustration purposes only. The author takes no responsibility for end-user use. All content herein is copyrighted by Rudy Velthuis, and may not be reproduced in any form without the author's permission. Source code written by Rudy Velthuis presented as download is subject to the license in the files.

</div>

</div>

<footer>

<div id="footer">

<div id="validators">[![Valid HTML 5!](../images/valid-html5.png)](http://validator.w3.org/check?uri=referer) [ ![Valid CSS!](../images/valid-css.png)](http://jigsaw.w3.org/css-validator/)   <script>//<![CDATA[ w3counter(25496); //]]></script> 

<noscript>

[![W3Counter](https://www.w3counter.com/tracker.php?id=25496)](http://www.w3counter.com)

</noscript>

</div>

</div>

</footer>

</div>

<div id="copyright">

![TeamB logo](../images/teamb-logo.png "TeamB logo")

[![Embarcadero MVP for Delphi](../images/MVP_logo_Delphi_100x100_V3.jpg "MVP")](http://www.embarcadero.com/products/rad-studio)

<span id="copy-p" class="nowrap">Copyright © 2014</span> <span class="nowrap">by Rudy Velthuis</span>

<span id="date-p" class="nowrap"></span>

</div>

</div>

</article>

</div>

[<span></span>Back to top](#top)
