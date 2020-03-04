# BigDecimals for Delphi

**An up-to-date version of this and other files can be found in my [_DelphiBigNumbers_ project on GitHub](https://github.com/rvelthuis/DelphiBigNumbers).**

## BigDecimals

> <cite>Ten decimal places of π are sufficient to give the circumference of the earth to a fraction of an inch, and thirty decimal places would give the circumference of the visible universe to a quantity imperceptible to the most powerful microscope.</cite> — Simon Newcomb

Floating point arithmetic can be very useful for non-integer calculations. The fact that they are hardware supported makes them fast, but due to the fact that the currently usual [IEEE-754](https://en.wikipedia.org/wiki/IEEE_754) types Single (_[binary32](https://en.wikipedia.org/wiki/Single-precision_floating-point_format)_) and Double (_[binary64](https://en.wikipedia.org/wiki/Double-precision_floating-point_format)_) are not only limited in size, [they are also limited in precision and range](../articles/articles-floats.html).

Despite the statement in the quote above, sometimes a very high precision is needed. One example are certain financial calculations. The exact calculation of annual rates might require a precision of as much as 2191 digits, [as described on this website](http://speleotrove.com/decimal/decifaq1.html#needed). The exact calculation of certain physical or mathematical constants like π or _e_ might even require a much higher precision.

I already implemented something every Delphi user should have at their disposal, [`BigIntegers`](bigintegers.html), and now I also implemented the logical next step: <var>BigDecimals</var>. They are multi-precision, decimal floating point types. A few years ago, I implemented a Delphi version of the .NET-compatible [<var>Decimal</var>](decimals.html) type. <var>BigDecimal</var> is the big version of that, with an almost unlimited precision and almost unlimited range.

<var>BigDecimal</var> has a range that can vary between -536,870,912 and +536,870,912, so the tiniest value that can be represented is 1 × 10<sup>-536,870,912</sup> and the largest is at least 999999… × 10<sup>+536,870,911</sup>. The precision is around 10<sup>5,000,000,000</sup>.

## Usage

<var>BigDecimals</var> are easy to use. They are value types, so you don’t have to worry about memory management. They can be used like:

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span><span class="k">var</span>
  <span class="n">A</span><span class="o">,</span> <span class="n">B</span><span class="o">,</span> <span class="n">C</span><span class="o">:</span> <span class="n">BigDecimal</span><span class="o">;</span>
<span class="k">begin</span>
  <span class="n">A</span> <span class="o">:=</span> <span class="s">'1.3456e-17'</span><span class="o">;</span>        <span class="c1">// exact</span>
  <span class="n">B</span> <span class="o">:=</span> <span class="mi">123</span><span class="mf">4.197</span><span class="o">;</span>            <span class="c1">// floating point approximation</span>
  <span class="n">C</span> <span class="o">:=</span> <span class="n">A</span> <span class="o">+</span> <span class="n">B</span> <span class="o">*</span> <span class="s">'3.0'</span><span class="o">;</span>
  <span class="nb">Writeln</span><span class="p">(</span><span class="k">string</span><span class="p">(</span><span class="n">C</span><span class="p">))</span><span class="o">;</span>
</pre>

</div>

While you can use a <var>BigDecimal</var> like a simple floating point type, you should note that their real memory consumption can be much higher. A <var>BigDecimal</var> only consists of a pointer and a few integers, so on your stack it won’t take up much memory, but the value it represents is allocated on the heap, and that can be many more bytes, depending on the precision of the number that is represented.

<var>BigDecimals</var> are _immutable_, so any expression or _public_ function that modifies the value returns a _new_ <var>BigDecimal</var>. The original is not modified.

### Initialization

There are several ways to get values into a <var>BigDecimal</var>. You can use constructors, like

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span><span class="n">A</span> <span class="o">:=</span> <span class="n">BigDecimal</span><span class="o">.</span><span class="n">Create</span><span class="p">(</span><span class="mf">1.79e308</span><span class="p">)</span><span class="o">;</span>        <span class="c1">// floating point value</span>
<span class="n">B</span> <span class="o">:=</span> <span class="n">BigDecimal</span><span class="o">.</span><span class="n">Create</span><span class="p">(</span><span class="s">'1.79e308'</span><span class="p">)</span><span class="o">;</span>      <span class="c1">// string (exact)</span>
</pre>

</div>

or (implicit or explicit) conversion operators like

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span><span class="n">B</span> <span class="o">:=</span> <span class="s">'3.141592653589793238462643383279'</span><span class="o">;</span> <span class="c1">// string</span>
<span class="n">C</span> <span class="o">:=</span> <span class="o">-</span><span class="mi">17</span><span class="o">;</span>                                <span class="c1">// integral type</span>
<span class="n">E</span> <span class="o">:=</span> <span class="n">BigDecimal</span><span class="p">(</span><span class="mf">6.345E-30</span><span class="p">)</span><span class="o">;</span>              <span class="c1">// floating point type</span>
</pre>

</div>

#### Constructors

Although <var>BigDecimal</var> is a record type and record constructors are no real constructors, and the syntax used can deceive you into thinking a **new** instance is allocated somewhere, I think records should have them, for initialization. But note that, if <var>A</var> is a <var>BigDecimal</var>, it doesn’t matter if you do:

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span><span class="n">A</span> <span class="o">:=</span> <span class="n">BigDecimal</span><span class="o">.</span><span class="n">Create</span><span class="p">(</span><span class="s">'1.7'</span><span class="p">)</span><span class="o">;</span>
</pre>

</div>

Or just:

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span><span class="n">A</span><span class="o">.</span><span class="n">Create</span><span class="p">(</span><span class="s">'1.7'</span><span class="p">)</span><span class="o">;</span>
</pre>

</div>

Both will do exactly the same and initialize A with the value 1.7.

The constructors defined are:

<table>

<tbody>

<tr>

<td class="fifty source">**constructor** Create(**const** UnscaledValue: BigInteger; Scale: Integer); **overload**;</td>

<td>Creates a `BigDecimal` with given unscaled value and given scale. The sign is determined by the `BigInteger`.</td>

</tr>

<tr>

<td class="source">**constructor** Create(**const** E: Extended); **overload**;</td>

<td>Creates a `BigDecimal` with the same value as the given `Extended` parameter.</td>

</tr>

<tr>

<td class="source">**constructor** Create(**const** D: Double); **overload**;</td>

<td>Creates a `BigDecimal` with the same value as the given `Double` parameter.</td>

</tr>

<tr>

<td class="source">**constructor** Create(**const** S: Single); **overload**;</td>

<td>Creates a `BigDecimal` with the same value as the given `Single` parameter.</td>

</tr>

<tr>

<td class="except" colspan="2">For parameters of type `Extended`, `Double` or `Single`, an exception of type `EInvalidArgument` is raised if the parameter contains a NaN or +/- infinity.</td>

</tr>

<tr>

<td class="source">**constructor** Create(**const** S: **string**); **overload**;</td>

<td>Creates a `BigDecimal` with the value that results from parsing the given `string` parameter.</td>

</tr>

<tr>

<td class="except" colspan="2">For a parameter of type `string`, an exception of type `EConvertError` is raised if the string cannot be parsed to a valid `BigDecimal`.</td>

</tr>

<tr>

<td class="source">**constructor** Create(**const** UnscaledValue: BigInteger); **overload**;</td>

<td>Creates a `BigDecimal` with the same value as the given `BigInteger` parameter.</td>

</tr>

<tr>

<td class="source">**constructor** Create(**const** U: UInt64); **overload**;</td>

<td>Creates a `BigDecimal` with the same value as the given unsigned 64 bit integer parameter.</td>

</tr>

<tr>

<td class="source">**constructor** Create(**const** I: Int64); **overload**;</td>

<td>Creates a `BigDecimal` with the same value as the given signed 64 bit integer parameter.</td>

</tr>

<tr>

<td class="source">**constructor** Create(U: UInt32); **overload**;</td>

<td>Creates a `BigDecimal` with the same value as the given unsigned 32 bit integer parameter.</td>

</tr>

<tr>

<td class="source">**constructor** Create(I: Int32); **overload**;</td>

<td>Creates a `BigDecimal` with the same value as the given signed 32 bit integer parameter.</td>

</tr>

</tbody>

</table>

<div class="notabene">

It may seem convenient to use floating point types to initialize a <var>BigDecimal</var>, but note that this will not always give you what you like. There is a difference between

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span><span class="n">MyBigDecimal</span> <span class="o">:=</span> <span class="n">BigDecimal</span><span class="o">.</span><span class="n">Create</span><span class="p">(</span><span class="mf">1.7</span><span class="p">)</span><span class="o">;</span>
</pre>

</div>

and

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span><span class="n">MyBigDecimal</span> <span class="o">:=</span> <span class="n">BigDecimal</span><span class="o">.</span><span class="n">Create</span><span class="p">(</span><span class="s">'1.7'</span><span class="p">)</span><span class="o">;</span>
</pre>

</div>

The former will create a <var>BigDecimal</var> with the exact value of

1.70000000000000000004336808689942017736029811203479766845703125

This is due to the fact that most floating point numbers are only approximations of the decimal values you give them. The above is the exact value of the closest possible <var>Extended</var> representation of the value 1.7, so that is the value the <var>BigDecimal</var> gets too. This is not the case for the latter piece of code, using a string. It will create a <var>BigDecimal</var> with the exact value parsed from the string, i.e. 1.7 (or, to be exact, 17 × 10<sup>−1</sup>).

Note that there are values a <var>BigDecimal</var> can not represent exactly either, for instance, you cannot express 1/3 exactly in decimal notation. But while <var>Decimal</var> and <var>BigDecimal</var> are good at representing decimal values exactly, floating point types can only represent multiples of powers of two exactly, so they are fine for 0.5 (or 1/2) and 0.375 (or 3/8), but not for, e.g. 0.1 or 1.7.

Another problem with floating point types is that the range of a floating point type is not equally spaced, i.e. the next representable value above 1.79e300 is not 1.79e300 + 1, it is approx. 1.79e300 + 1e264, and any value inbetween is rounded to one of these. This is not the case for <var>BigDecimal</var>. If you use <var>BigDecimal</var>, 1.79e300 + 1 = 1790000…0001 (middle part omitted for legibility), in other words, exactly 1 more than the original value. _There are no gaps in the range of a <var>BigDecimal</var>_.

But note that while <var>BigDecimals</var> are incredibly accurate, they are also much slower and can require a lot more memory than fixed size, hardware supported floating point types like <var>Single</var>, <var>Double</var> or <var>Extended</var>.

More on floating point types in [my article about them](../articles/articles-floats.html).

**If you need accurate decimal values, avoid floating point types to initialize <var>BigDecimals</var>. Use strings or predefined values instead**.

</div>

#### Implicit conversions and class functions

The following implicit conversion operators are defined. Implicit means that you don’t have to cast, but can, if you want to. So you can either do:

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span>  <span class="n">MyBigDecimal</span> <span class="o">:=</span> <span class="n">BigDecimal</span><span class="p">(</span><span class="s">'3.141592'</span><span class="p">)</span><span class="o">;</span>
</pre>

</div>

or you can do:

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span>  <span class="n">MyBigDecimal</span> <span class="o">:=</span> <span class="s">'3.141592'</span><span class="o">;</span>
</pre>

</div>

and the result will be exactly the same.

<table>

<tbody>

<tr>

<td class="fifty source">**class operator** Implicit(**const** E: Extended): BigDecimal;</td>

<td>Returns a `BigDecimal` with the exact value of the given Extended parameter.</td>

</tr>

<tr>

<td class="source">**class operator** Implicit(**const** D: Double): BigDecimal;</td>

<td>Returns a `BigDecimal` with the exact value of the given Double parameter.</td>

</tr>

<tr>

<td class="source">**class operator** Implicit(**const** S: Single): BigDecimal;</td>

<td>Returns a `BigDecimal` with the exact value of the given Single parameter.</td>

</tr>

<tr>

<td class="source">**class operator** Implicit(**const** S: **string**): BigDecimal;</td>

<td>Returns a `BigDecimal` with the value parsed from the given string parameter.</td>

</tr>

<tr>

<td class="source">**class operator** Implicit( **const** UnscaledValue: BigInteger): BigDecimal;</td>

<td>Returns a `BigDecimal` with the value of the given BigInteger parameter.</td>

</tr>

<tr>

<td class="source">**class operator** Implicit(**const** U: UInt64): BigDecimal;</td>

<td>Returns a `BigDecimal` with the value of the given unsigned 64 bit integer parameter.</td>

</tr>

<tr>

<td class="source">**class operator** Implicit(**const** I: Int64): BigDecimal;</td>

<td>Returns a `BigDecimal` with the value of the given signed 64 bit integer parameter.</td>

</tr>

</tbody>

</table>

The <var>string</var> parameter can have the same contents as a floating point literal, i.e. it consists mainly of decimal digits (<var>‘0’..‘9’</var>), it can have at most one decimal separator (<var>‘.’</var>), it can have one or more thousand separators (<var>‘,’</var>, or, alternatively, <var>’ ‘</var>), an exponent part, consisting of an <var>’e’</var> or <var>‘E’</var>, an optional sign (<var>‘-’</var> or <var>‘+’</var>), and an exponent consisting of decimal digits. The thousand separators can be anywhere. They are simply ignored.

Examples of valid strings are <var>‘1’</var>, <var>‘1.034’</var>, <var>‘1,000,000.345’</var>, <var>‘1.79e308’</var> and <var>‘3,456,456.4e-13’</var>. But also <var>‘1,,,2,,3.4e-99’</var>, which is simply interpreted as <var>‘123.4e-99’</var>.

Note, however, that trailing zeroes matter. So, while <var>‘1.00’</var> and <var>‘1.0000’</var> will compare as equal, they are different values. One has two, the other has four decimals, and <var>BigDecimal</var> remembers that. How this is done is explained later on (but know that the former is stored as 100 × 10<sup>-2</sup> while the latter is stored as 10,000 × 10<sup>-4</sup>, so they have different internal representations).

## Internals

Before I continue with the other methods and operators, I first want to talk a little about the internals.

A <var>BigDecimal</var> is a record type with only a few member fields. One is a <var>BigInteger</var>, which contains the significant digits of the <var>BigDecimal</var>. This is also called the _unscaled value_ (internal field <var>FValue</var>). The other important member field is the _scale_ (internal field <var>FScale</var>), which determines the power of 10 by which the unscaled value must be _divided_ to get the nominal value of the <var>BigDecimal</var>. This means that a value like 1.79 is stored as an unscaled value of 179 and a scale of 2\. In other words, the value is stored as 179 / 10<sup>2</sup> (which can also be seen as 179 × 10<sup>-2</sup>). As you see, a positive scale means dividing by a power of 10\. But, unlike in my [<var>Decimal</var>](decimals.html) type, the scale can be negative too, and then you multiply by a power of 10\. So 1.79e+308 is stored as an unscaled value of 179 too, but now with a scale of -306.

For what it’s worth, in many programming languages, including _Delphi_, <var>1.79e30</var> or <var>1.79e+30</var> are the usual _source code_ representations of the floating point number 1.79 × 10<sup>30</sup>. <var>E</var> or <var>e</var> stand for “exponent”. Likewise, <var>3.45e-8</var> stands for 3.45 × 10<sup>−8</sup> (or 0.0000000345).

The usage of a scale allows <var>BigDecimals</var> to have the same nominal values but different precisions. As I said before, 1.00 and 1.0000 compare both as exactly 1, but the former has a precision of 3, while the latter has a precision of 5 digits. The former is stored as 100 / 10<sup>2</sup>, while the latter is stored as 10000 / 10<sup>4</sup>.

The sign of the <var>BigDecimal</var> is simply the sign of the contained <var>BigInteger</var>.

Since <var>BigInteger</var> already knows how to add, subtract, multiply or divide, these operations are done by the <var>BigIntegers</var>. This does not mean that you can simply add two values with different scales. The scale must be adjusted to the larger of the two (by multiplying the <var>BigInteger</var> of the <var>BigDecimal</var> with the smallest scale by a power of 10 and adjusting the scale accordingly). Multiplication is similar: the <var>BigIntegers</var> are multiplied and the scales are added. Division is a little more difficult. You can’t simply divide the <var>BigIntegers</var>, because 1 div 3 returns 0, and you want something like 0.3333333…. That is where _precision_ comes into play. The dividend is first multiplied by 10<sup>precision</sup>, then it is divided by the divisor and the result is then rounded towards the _target scale_ as much as possible. The target scale is the difference between <var>dividend.Scale</var> and <var>divisor.Scale</var>. How the rounding is done depends on the rounding mode.

### Rounding and precision

First, let’s define _precision_ as it is used here. Precision is the number of decimal digits the unscaled value (i.e. the <var>BigInteger</var>) represents. This is equivalent to:

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span><span class="n">Precision</span> <span class="o">:=</span> <span class="n">System</span><span class="o">.</span><span class="n">Math</span><span class="o">.</span><span class="n">Ceil</span><span class="p">(</span><span class="n">UnscaledValue</span><span class="o">.</span><span class="n">BitLength</span> <span class="o">*</span> <span class="nb">Ln</span><span class="p">(</span><span class="mi">2</span><span class="p">)</span> <span class="o">/</span> <span class="nb">Ln</span><span class="p">(</span><span class="mi">10</span><span class="p">))</span><span class="o">;</span>
<span class="k">if</span> <span class="n">Precision</span> <span class="o">=</span> <span class="mi">0</span> <span class="k">then</span>
  <span class="n">Precision</span> <span class="o">:=</span> <span class="mi">1</span><span class="o">;</span>
</pre>

</div>

where <var>BitLength * Ln(2) / Ln(10)</var> is equivalent to <var>Log10(N)</var>. If the <var>BigInteger</var> is 0, then the result of the first line is 0 too, but that is seen as a precision of 1 anyway. So the precision of 1.79e+308 is only 3, not 308, because the <var>BigInteger</var> is 179 and that has only three digits.

Rounding is cutting off the least significant digits of a value to obtain a number with a lower precision. If the precision you need is higher than the current precison, you simply multiply the unscaled value by the necessary power of 10 and adjust the scale accordingly. No rounding is required. But if the required precision is lower, you must cut off digits at the right and sometimes, you must adjust the unscaled value to do the required rounding.

<var>BigDecimal</var> defines an enumeration type <var>RoundingMode</var>, which governs how values are rounded, for instance after a division. It can can have the following values:

<table>

<tbody>

<tr>

<td class="source">rmUp</td>

<td>Rounds up, away from zero</td>

</tr>

<tr>

<td class="source">rmDown</td>

<td>Rounds down towards zero, i.e. it truncates the least significant digits</td>

</tr>

<tr>

<td class="source">fmCeil</td>

<td>Rounds towards positive infinity</td>

</tr>

<tr>

<td class="source">rmFloor</td>

<td>Rounds towards negative infinity</td>

</tr>

<tr>

<td colspan="2">The following three modes round to the nearest digit, but if there is a tie, i.e. if the result is exactly halfway two next higher digits, they behave differently:</td>

</tr>

<tr>

<td class="source">rmNearestUp</td>

<td>Rounds to the nearest higher digit, but on a tie, it rounds to the nearest higher digit that is closer to zero</td>

</tr>

<tr>

<td class="source">rmNearestDown</td>

<td>Rounds to the nearest higher digit, but on a tie, it rounds to the nearest higher digit that is further away from zero</td>

</tr>

<tr>

<td class="source">rmNearestEven</td>

<td>Rounds to the nearest higher digit, but on a tie, it rounds towards the nearest higher even digit</td>

</tr>

<tr>

<td colspan="2">The following mode should only be used if you know that no rounding will take place:</td>

</tr>

<tr>

<td class="source">rmUnncessary</td>

<td>Rounding is not necessary.</td>

</tr>

<tr>

<td class="except" colspan="2">Raises an exception of type `ERoundingNecessary` if rounding turned out to be necessary after all.</td>

</tr>

</tbody>

</table>

<div class="notabene">

As you may or may not have noticed, I based most of the interface of <var>BigDecimal</var> on the Java type of the same name. There, rounding and precision are stuck together in a <var>MathContext</var> class, which must be passed in in most circumstances where rounding or a precision are required. So, in Java, to do a simple division, you either hope that the division does not cause a never-ending recurrence of digits, e.g. what happens when you divide 1 by 3, or you pass a <var>MathContext</var> with the required precision and rounding mode. Java does not have operator overloading, so that looks like:

<div class="highlight">

<pre class="language-java" data-lang="java"><span></span><span class="n">MathContext</span> <span class="n">mc</span> <span class="o">=</span> <span class="k">new</span> <span class="n">MathContext</span><span class="o">(</span><span class="mi">20</span><span class="o">,</span> <span class="n">RoundingMode</span><span class="o">.</span><span class="na">HALF_DOWN</span><span class="o">);</span> <span class="c1">// precision, rounding mode</span>
<span class="n">BigDecimal</span> <span class="n">monthly</span> <span class="o">=</span> <span class="n">total</span><span class="o">.</span><span class="na">add</span><span class="o">(</span><span class="n">fixed</span><span class="o">).</span><span class="na">divide</span><span class="o">(</span><span class="n">BigDecimal</span><span class="o">.</span><span class="na">valueOf</span><span class="o">(</span><span class="mi">12</span><span class="o">),</span> <span class="n">mc</span><span class="o">);</span>
<span class="n">BigDecimal</span> <span class="n">additional</span> <span class="o">=</span> <span class="n">monthly</span><span class="o">.</span><span class="na">multiply</span><span class="o">(</span><span class="n">BigDecimal</span><span class="o">.</span><span class="na">valueOf</span><span class="o">(</span><span class="s">"1.19"</span><span class="o">)).</span><span class="na">add</span><span class="o">(</span><span class="n">BigDecimal</span><span class="o">.</span><span class="na">valueOf</span><span class="o">(</span><span class="s">"3.2"</span><span class="o">));</span>
</pre>

</div>

But I wanted operator overloading, and then you can’t pass a precision or a rounding mode alongside the operands. That is why I gave <var>BigDecimal</var> two class properties for this, aptly called <var>DefaultPrecision</var> and <var>DefaultRoundingMode</var>. These contain the defaults for all <var>BigDecimal</var> operations. So in Delphi, you do:

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span>  <span class="n">BigDecimal</span><span class="o">.</span><span class="n">DefaultPrecision</span> <span class="o">:=</span> <span class="mi">20</span><span class="o">;</span>
  <span class="n">BigDecimal</span><span class="o">.</span><span class="n">DefaultRoundingMode</span> <span class="o">:=</span> <span class="n">rmNearestDown</span><span class="o">;</span>

  <span class="n">Monthly</span> <span class="o">:=</span> <span class="p">(</span><span class="n">Total</span> <span class="o">+</span> <span class="n">Fixed</span><span class="p">)</span> <span class="o">/</span> <span class="mi">12</span><span class="o">;</span>
  <span class="n">Additional</span> <span class="o">:=</span> <span class="n">Monthly</span> <span class="o">*</span> <span class="mf">1.19</span> <span class="o">+</span> <span class="mf">3.2</span><span class="o">;</span>
</pre>

</div>

</div>

## Back to Usage

### Mathematical operations

A type like this is of no use if you can’t calculate with it. <var>BigDecimal</var> defines the usual mathematical operators <var>+</var>, <var>-</var>, <var>*</var> and <var>/</var>. But it also defines <var>div</var> and <var>mod</var>. Of those two, the former returns an integral division result, the latter the remainder after that division. These operators have corresponding class functions as well, and the overloaded versions of these take rounding mode and precision parameters too. Here’s a table:

<table>

<tbody>

<tr>

<td class="fifty source" rowspan="2">_// Result := Left + Right;_ **class operator** Add( **const** Left, Right: BigDecimal): BigDecimal;</td>

<td>Adds two `BigDecimals`. The new scale is `Max(Left.Scale, Right.Scale)`.</td>

</tr>

<tr>

<td class="except">An exception of type `EOverflow` is raised if the result would become too big.</td>

</tr>

<tr>

<td class="source" rowspan="2">_// Result := Left – Right;_ **class operator** Subtract( **const** Left, Right: BigDecimal): BigDecimal;</td>

<td>Subtracts two `BigDecimals`. The new scale is `Max(Left.Scale, Right.Scale)`.</td>

</tr>

<tr>

<td class="except">An exception of type `EOverflow` is raised if the result would become too big.</td>

</tr>

<tr>

<td class="source" rowspan="3">_// Result := Left * Right;_ **class operator** Multiply( **const** Left, Right: BigDecimal): BigDecimal;</td>

<td>Multiplies two `BigDecimals`. The new scale is `Left.Scale + Right.Scale`.</td>

</tr>

<tr>

<td class="except">An exception of type `EOverflow` is raised if the result would become too big.</td>

</tr>

<tr>

<td class="except">An exception of type `EUnderflow` is raised if the result would become too small.</td>

</tr>

<tr>

<td class="source" rowspan="4">_// Result := Left / Right;_ **class operator** Divide( **const** Left, Right: BigDecimal): BigDecimal;</td>

<td>Divides two `BigDecimals`.  

Uses the default precision and rounding mode to obtain the result.  

The target scale is `Left.Scale - Right.Scale`. The result will approach this target scale as much as possible by removing any excessive trailing zeros.</td>

</tr>

<tr>

<td class="except">An exception of type `EZeroDivide` is raised if the divisor is zero.</td>

</tr>

<tr>

<td class="except">An exception of type `EOverflow` is raised if the result would become too big.</td>

</tr>

<tr>

<td class="except">An exception of type `EUnderflow` is raised if the result would become too small.</td>

</tr>

<tr>

<td class="source" rowspan="4">_// Result := Left div Right;_ **class operator** IntDivide( **const** Left, Right: BigDecimal): BigDecimal;</td>

<td>Divides two `BigDecimals` to obtain an integral result.</td>

</tr>

<tr>

<td class="except">An exception of type `EZeroDivide` is raised if the divisor is zero.</td>

</tr>

<tr>

<td class="except">An exception of type `EOverflow` is raised if the result would become too big.</td>

</tr>

<tr>

<td class="except">An exception of type `EUnderflow` is raised if the result would become too small.</td>

</tr>

<tr>

<td class="source" rowspan="4">_// Result := Left mod Right;_ **class operator** Modulus( **const** Left, Right: BigDecimal): BigDecimal;</td>

<td>Returns the remainder after `Left` is divided by `Right` to an integral value.</td>

</tr>

<tr>

<td class="except">An exception of type `EZeroDivide` is raised if the divisor is zero.</td>

</tr>

<tr>

<td class="except">An exception of type `EOverflow` is raised if the result would become too big.</td>

</tr>

<tr>

<td class="except">An exception of type `EUnderflow` is raised if the result would become too small.</td>

</tr>

<tr>

<td class="source">_// Result := -Value;_ **class operator** Negative( **const** Value: BigDecimal): BigDecimal;</td>

<td>Negates the given `BigDecimal`.</td>

</tr>

<tr>

<td class="source">_// Result := +Value;_ **class operator** Positive( **const** Value: BigDecimal): BigDecimal;</td>

<td>Called when a `BigDecimal` is preceded by a unary `+`. Currently a no-op.</td>

</tr>

<tr>

<td class="source" rowspan="2">_// Result := Round(Value);_ **class operator** Round( **const** Value: BigDecimal): Int64;</td>

<td>Rounds the given `BigDecimal` to an `Int64`.</td>

</tr>

<tr>

<td class="except">An exception of type `EConvertError` is raised if the result is too large to fit in an `Int64`.</td>

</tr>

<tr>

<td class="source" rowspan="2">_// Result := Trunc(Value);_ **class operator** Trunc( **const** Value: BigDecimal): Int64;</td>

<td>Truncates (rounds down towards 0) the given `BigDecimal` to an `Int64`.</td>

</tr>

<tr>

<td class="except">An exception of type `EConvertError` is raised if the result is too large to fit in an `Int64`.</td>

</tr>

<tr>

<td class="source">**class function** Add( **const** Left, Right: BigDecimal): BigDecimal; **overload**; **static**;</td>

<td>See `operator Add`</td>

</tr>

<tr>

<td class="source">**class function** Subtract( **const** Left, Right: BigDecimal): BigDecimal; **overload**; **static**;</td>

<td>See `operator Subtract`</td>

</tr>

<tr>

<td class="source">**class function** Multiply( **const** Left, Right: BigDecimal): BigDecimal; **overload**; **static**;</td>

<td>See `operator Multiply`</td>

</tr>

<tr>

<td class="source">**class function** Divide( **const** Left, Right: BigDecimal): BigDecimal; **overload**; **static**;</td>

<td>See `operator Divide`</td>

</tr>

<tr>

<td class="source">**class function** Divide( **const** Left, Right: BigDecimal; Precision: Integer; ARoundingMode: RoundingMode): BigDecimal; **overload**; **static**;</td>

<td>Like `operator Divide`, but uses the given `Precision` and `RoundingMode`</td>

</tr>

<tr>

<td class="source">**class function** Divide( **const** Left, Right: BigDecimal; Precision: Integer): BigDecimal; **overload**; **static**;</td>

<td>Like `operator Divide`, but uses the given `Precision` and the default rounding mode</td>

</tr>

<tr>

<td class="source">**class function** Divide( **const** Left, Right: BigDecimal; ARoundingMode: RoundingMode): BigDecimal; **overload**; **static**;</td>

<td>Like `operator Divide`, but uses the given `RoundingMode` and the default precision</td>

</tr>

<tr>

<td class="source">**class function** Negate( **const** Value: BigDecimal): BigDecimal; **overload**; **static**;</td>

<td>See `operator Negative`</td>

</tr>

<tr>

<td class="source">**class function** Round( **const Value**: BigDecimal): Int64; **overload**; **static**;</td>

<td>See `operator Round`</td>

</tr>

<tr>

<td class="source">**class function** Round( **const** Value: BigDecimal; ARoundingMode: RoundingMode): Int64; **overload**; **static**;</td>

<td>Like `operator Round`, but uses the given `RoundingMode`</td>

</tr>

<tr>

<td class="source">_// Result := Left – (Left div Right) * Right;_ **class function** Remainder( **const** Left, Right: BigDecimal): BigDecimal; **static**;</td>

<td>See `operator Modulus`</td>

</tr>

<tr>

<td class="source">**class function** Abs( **const** Value: BigDecimal): BigDecimal; **overload**; **static**;</td>

<td>Returns the absolute value of the given `BigDecimal`.</td>

</tr>

<tr>

<td class="source">**class function** Sqr( **const** Value: BigDecimal): BigDecimal; **overload**; **static**;</td>

<td>Returns the square (`Value * Value`) of the given `BigDecimal`.</td>

</tr>

<tr>

<td class="source">**class function** Sqrt( **const** Value: BigDecimal; Precision: Integer): BigDecimal; **overload**; **static**;</td>

<td>Returns the square root of the given `BigDecimal`, using the given `Precision`.</td>

</tr>

<tr>

<td class="source">**class function** Sqrt( **const** Value: BigDecimal): BigDecimal; **overload**; **static**;</td>

<td>Returns the square root of the given BigDecimal, using the default precision.</td>

</tr>

<tr>

<td class="source" rowspan="2">**class function** IntPower( **const** Base: BigDecimal; Exponent, Precision: Integer): BigDecimal; **overload**; **static**;</td>

<td>Returns `Base` raised to the integral power of `Exponent`, in the given `Precision`. This routine is optimized by limiting the precision of intermediate values.</td>

</tr>

<tr>

<td class="except">An exception of type `EIntPowerExponent` is raised if the exponent is outside the range -9999999..9999999.</td>

</tr>

<tr>

<td class="source" rowspan="2">**class function** IntPower( **const** Base: BigDecimal; Exponent: Integer): BigDecimal; **overload**; **static**;</td>

<td>Returns `Base` raised to the integral power of `Exponent`, in unlimited precision.</td>

</tr>

<tr>

<td class="except">An exception of type `EIntPowerExponent` is raised if the exponent is outside the range -9999999..9999999.</td>

</tr>

<tr>

<td class="source">**function** Abs: BigDecimal; **overload**;</td>

<td>Returns the absolute value of the current `BigDecimal`.</td>

</tr>

<tr>

<td class="source">**function** Int: BigDecimal;</td>

<td>Returns a `BigDecimal` with any fraction (digits after the decimal point) removed from the current `BigDecimal`.</td>

</tr>

<tr>

<td class="source">**function** Trunc: Int64;</td>

<td>Returns a signed 64 bit integer with any fraction (digits after the decimal point) removed from the current `BigDecimal`.</td>

</tr>

<tr>

<td class="source">**function** Frac: BigDecimal;</td>

<td>Returns a `BigDecimal` containing only the fractional part (digits after the decimal point) of the current `BigDecimal`.</td>

</tr>

<tr>

<td class="source" rowspan="2">**function** Reciprocal(Precision: Integer): BigDecimal; **overload**;</td>

<td>Returns the reciprocal of the current `BigDecimal`, using the given `Precision`.</td>

</tr>

<tr>

<td class="except">An exception of type `EZeroDivide` is raised if the current `BigDecimal` is zero.</td>

</tr>

<tr>

<td class="source" rowspan="2">**function** Reciprocal: BigDecimal; **overload**;</td>

<td>Returns the reciprocal of the current `BigDecimal`, using the default precision.</td>

</tr>

<tr>

<td class="except">An exception of type `EZeroDivide` is raised if the current `BigDecimal` is zero.</td>

</tr>

<tr>

<td class="source">**function** Sqrt(Precision: Integer): BigDecimal; **overload**;</td>

<td>Returns the square root of the current BigDecimal, with the given precision</td>

</tr>

<tr>

<td class="source">**function** Sqrt: BigDecimal; **overload**;</td>

<td>Returns the square root of the current BigDecimal, with the default precision.</td>

</tr>

<tr>

<td class="source">**function** Sqr: BigDecimal; **overload**;</td>

<td>Returns the square (`Self * Self`) of the current `BigDecimal`.</td>

</tr>

<tr>

<td class="source" rowspan="2">**function** IntPower( Exponent, Precision: Integer): BigDecimal; **overload**;</td>

<td>Returns the current `BigDecimal` raised to the integral power of `Exponent`, in the given `Precision`.</td>

</tr>

<tr>

<td class="except">An exception of type `EIntPowerExponent` is raised if the exponent is outside the range -9999999..9999999.</td>

</tr>

<tr>

<td class="source" rowspan="2">**function** IntPower( Exponent: Integer): BigDecimal; **overload**;</td>

<td>Returns the current `BigDecimal` raised to the integral power of `Exponent`, in unlimited precision.</td>

</tr>

<tr>

<td class="except">An exception of type `EIntPowerExponent` is raised if the exponent is outside the range -9999999..9999999.</td>

</tr>

</tbody>

</table>

### Comparison operations

All comparison operations base on the <var>Compare</var> function. Here they are:

<table>

<tbody>

<tr>

<td class="source fifty">_// Result := (Left <= Right);_ **class operator** LessThanOrEqual( **const** Left, Right: BigDecimal): Boolean;</td>

<td>Returns `True` only if `Left` is mathematically less than or equal to `Right`.</td>

</tr>

<tr>

<td class="source">_// Result := (Left < Right);_ **class operator** LessThan( **const** left, Right: BigDecimal): Boolean;</td>

<td>Returns `True` only if `Left` is mathematically less than `Right`.</td>

</tr>

<tr>

<td class="source">_// Result := (Left >= Right);_ **class operator** GreaterThanOrEqual( **const** Left, Right: BigDecimal): Boolean;</td>

<td>Returns `True` only if `Left` is mathematically greater than or equal to `Right`.</td>

</tr>

<tr>

<td class="source">_// Result := (Left > Right);_ **class operator** GreaterThan( **const** Left, Right: BigDecimal): Boolean;</td>

<td>Returns `True` only if `Left` is mathematically greater than `Right`.</td>

</tr>

<tr>

<td class="source">_// Result := (Left = Right);_ **class operator** Equal( **const** Left, Right: BigDecimal): Boolean;</td>

<td>Returns `True` only if `Left` is mathematically equal to `Right`.</td>

</tr>

<tr>

<td class="source">_// Result := (Left <> Right);_ **class operator** NotEqual( **const** Left, Right: BigDecimal): Boolean;</td>

<td>Returns `True` only if `Left` is mathematically not equal to `Right`.</td>

</tr>

<tr>

<td class="source">**class function** Compare( **const** Left, Right: BigDecimal): TValueSign; **static**;</td>

<td>Returns 1 if `Left` is mathematically greater than `Right`, 0 if `Left` is mathematically equal to `Right` and -1 if `Left` is mathematically less than `Right`.</td>

</tr>

<tr>

<td class="source">**class function** Max( **const** Left, Right: BigDecimal): BigDecimal; **static**;</td>

<td>Returns the maximum of the two given `BigDecimal` values.</td>

</tr>

<tr>

<td class="source">**class function** Min( **const** Left, Right: BigDecimal): BigDecimal; **static**;</td>

<td>Returns the minimum of the two given `BigDecimal` values.</td>

</tr>

</tbody>

</table>

Just like in mathematics, <var>Compare</var> compares two values with different scale but same nominal value as equal, so

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span>  <span class="n">X</span> <span class="o">:=</span> <span class="n">BigDecimal</span><span class="o">.</span><span class="n">Compare</span><span class="p">(</span><span class="s">'1.10'</span><span class="o">,</span> <span class="s">'1.1000'</span><span class="p">)</span><span class="o">;</span>
</pre>

</div>

returns 0, meaning equality. In the same sense,

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span>  <span class="n">Y</span> <span class="o">:=</span> <span class="n">BigDecimal</span><span class="p">(</span><span class="s">'-1.2300'</span><span class="p">)</span> <span class="o"><</span> <span class="n">BigDecimal</span><span class="p">(</span><span class="s">'-1.23'</span><span class="p">)</span><span class="o">;</span>
</pre>

</div>

returns <var>False</var>.

In _Java_, if two <var>BigDecimals</var> have the same nominal value, but different scales, the <var>equals()</var> function returns <var>false</var>. And if you use <var>==</var>, they must even be _identical_, i.e. have the same reference (address). To compare the numerical value of two <var>BigDecimals</var>, let’s call them <var>a</var> and <var>b</var>, you must do something like `areTheyEqual = (a.compareTo(b) == 0);`. This is not necessary for the Delphi <var>BigDecimals</var> described here. You can simply use <var>=</var> to compare two <var>BigDecimals</var> for numerical equality, even if they have different scales.

### Explicit conversions

Explicit conversions were made to be silent, so if this is possible, they don’t raise exceptions. In the following piece of code (without <var>BigDecimals</var>):

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span><span class="k">var</span>
  <span class="n">I64</span><span class="o">:</span> <span class="kt">Int64</span><span class="o">;</span>
  <span class="n">I32</span><span class="o">:</span> <span class="kt">Integer</span><span class="o">;</span>
<span class="k">begin</span>
  <span class="n">I64</span> <span class="o">:=</span> <span class="o">-</span><span class="mi">10000000000000</span><span class="o">;</span>
  <span class="n">I32</span> <span class="o">:=</span> <span class="kt">Integer</span><span class="p">(</span><span class="n">I64</span><span class="p">)</span><span class="o">;</span>
</pre>

</div>

<var>I32</var> ends up with a value of -1316134912, because that is the value of the low 32 bit part of the <var>Int64</var>. The same principle applies to <var>BigDecimal</var>, so instead of raising an exception because the value in the <var>BigDecimal</var> does not fit in the target type, a silent conversion is performed that makes it fit.

<table>

<tbody>

<tr>

<td class="source fifty" rowspan="2">**class operator** Explicit( **const** Value: BigDecimal): Extended;</td>

<td>Returns an `Extended` with the best possible approximation of the given `BigDecimal` value.  

The conversion uses the default rounding mode.</td>

</tr>

<tr>

<td class="except">An exception of type `ERoundingNecessary` is raised if a rounding mode `rmUnnecessary` was specified as default but rounding is necessary after all.</td>

</tr>

<tr>

<td class="source" rowspan="2">**class operator** Explicit( **const** Value: BigDecimal): Double;</td>

<td>Returns a `Double` with the best possible approximation of the given `BigDecimal` value.  

The conversion uses the default rounding mode.</td>

</tr>

<tr>

<td class="except">An exception of type `ERoundingNecessary` is raised if a rounding mode `rmUnnecessary` was specified as default but rounding is necessary after all.</td>

</tr>

<tr>

<td class="source" rowspan="2">**class operator** Explicit( **const** Value: BigDecimal): Single;</td>

<td>Returns a `Single` with the best possible approximation of the given `BigDecimal` value.  

The conversion uses the default rounding mode.</td>

</tr>

<tr>

<td class="except">An exception of type `ERoundingNecessary` is raised if a rounding mode `rmUnnecessary` was specified as default but rounding is necessary after all.</td>

</tr>

<tr>

<td class="source">**class operator** Explicit( **const** Value: BigDecimal): **string**;</td>

<td>Returns a string representation of the given BigDecimal value.  

This uses `ToString`, which generally returns the shortest possible string representation of the `BigDecimal`.</td>

</tr>

<tr>

<td class="source">**class operator** Explicit( **const** Value: BigDecimal): BigInteger;</td>

<td>Returns a `BigInteger` with the rounded value of the given `BigDecimal`.  

The conversion uses the rounding mode `rmDown`, i.e. it truncates.</td>

</tr>

<tr>

<td class="source">**class operator** Explicit( **const** Value: BigDecimal): UInt64;</td>

<td>Returns an unsigned 64 bit integer with the rounded value of the given `BigDecimal` value.  

The conversion uses the rounding mode `rmDown`, i.e. it truncates.</td>

</tr>

<tr>

<td class="source">**class operator** Explicit( **const** Value: BigDecimal): Int64;</td>

<td>Returns a signed 64 bit integer with the rounded value of the given `BigDecimal` value.  

The conversion uses the rounding mode `rmDown`, i.e. it truncates.</td>

</tr>

</tbody>

</table>

### String conversion

There are a few routines for conversion to and from a string. A valid string is like a valid floating point literal:

*   an optional sign (<var>‘+’</var> or <var>‘-’</var>)
*   a significand, consisting of
    *   an integral part, consisting of one or more decimal digits (<var>‘0’..‘9’</var>)
    *   an optional decimal point
    *   an optional fractional part, consisting of one or more decimal digits
    *   optional thousands separators or spaces — these are ignored
*   an optional exponent, consisting of
    *   an exponent delimiter, either <var>‘e’</var> or <var>‘E’</var>
    *   an optional sign (<var>‘+’</var> or <var>‘-’</var>)
    *   an exponent value, consisting of one or more decimal digits

Here are a few examples of valid (locale invariant) strings representing a <var>BigDecimal</var>:

<table>

<tbody>

<tr>

<th>string</th>

<th>unscaled value</th>

<th>scale</th>

<td class="w"></td>

<th>string</th>

<th>unscaled value</th>

<th>scale</th>

</tr>

<tr>

<td>`'0'`</td>

<td style="text-align:right;">0</td>

<td style="text-align:right;">0</td>

<td class="w"></td>

<td>`'0.00'`</td>

<td style="text-align:right;">0</td>

<td style="text-align:right;">2</td>

</tr>

<tr>

<td>`'179'`</td>

<td style="text-align:right;">179</td>

<td style="text-align:right;">0</td>

<td class="w"></td>

<td>`'-179'`</td>

<td style="text-align:right;">-179</td>

<td style="text-align:right;">0</td>

</tr>

<tr>

<td>`'1.79e3'`</td>

<td style="text-align:right;">179</td>

<td style="text-align:right;">-1</td>

<td class="w"></td>

<td>`'1.79e+3'`</td>

<td style="text-align:right;">179</td>

<td style="text-align:right;">-1</td>

</tr>

<tr>

<td>`'17.9e+7'`</td>

<td style="text-align:right;">179</td>

<td style="text-align:right;">-6</td>

<td class="w"></td>

<td>`'17.0'`</td>

<td style="text-align:right;">170</td>

<td style="text-align:right;">1</td>

</tr>

<tr>

<td>`'17.9'`</td>

<td style="text-align:right;">179</td>

<td style="text-align:right;">1</td>

<td class="w"></td>

<td>`'0.00179'`</td>

<td style="text-align:right;">179</td>

<td style="text-align:right;">5</td>

</tr>

<tr>

<td>`'-1.79e-12'`</td>

<td style="text-align:right;">-179</td>

<td style="text-align:right;">14</td>

<td class="w"></td>

<td>`'1,798.1e-4'`</td>

<td style="text-align:right;">17981</td>

<td style="text-align:right;">5</td>

</tr>

<tr>

<td>`'0e+7'`</td>

<td style="text-align:right;">0</td>

<td style="text-align:right;">-7</td>

<td class="w"></td>

<td>`'-0'`</td>

<td style="text-align:right;">0</td>

<td style="text-align:right;">0</td>

</tr>

<tr>

<td>`'123,456.78'`</td>

<td style="text-align:right;">12345678</td>

<td style="text-align:right;">2</td>

<td class="w"></td>

<td>`'1 234e+8'`</td>

<td style="text-align:right;">1234</td>

<td style="text-align:right;">-8</td>

</tr>

</tbody>

</table>

#### Parsing

There are four routines for parsing a string into a <var>BigDecimal</var>. Two use the invariant format settings, where <var>‘.’</var> is the decimal separator and <var>‘,’</var> is the thousands separator. The other two use explicit <var>TFormatSettings</var> parameters, e.g. for Germany, where I live, I could use <var>TFormatSettings.Create(‘de_DE’)</var>.

<table>

<tbody>

<tr>

<td class="source fifty">**class function** TryParse( **const** S: **string**; **const** Settings: TFormatSettings; **out** Value: BigDecimal): Boolean; **overload**; **static**;</td>

<td>Tries to parse the given string as a `BigDecimal` into `Value`, using the given format settings.  

Returns `True` if the function was successful.</td>

</tr>

<tr>

<td class="source">**class function** TryParse( **const** S: **string**; **out** Value: BigDecimal): Boolean; **overload**; **static**;</td>

<td>Tries to parse the given string as a `BigDecimal` into `Value`, using the system invariant format settings.  

Returns `True` if the function was successful.</td>

</tr>

<tr>

<td class="source" rowspan="2">**class function** Parse( **const** S: **string**; **const** Settings: TFormatSettings): BigDecimal; **overload**; **static**;</td>

<td>Returns the `BigDecimal` with a value as parsed from the given string, using the given format settings.</td>

</tr>

<tr>

<td class="except">An exception of type `EConvertError` is raised if the string cannot be parsed to a valid `BigDecimal`.</td>

</tr>

<tr>

<td class="source" rowspan="2">**class function** Parse( **const** S: **string**): BigDecimal; **overload**; **static**;</td>

<td>Returns the `BigDecimal` with a value as parsed from the given string, using the system invariant format settings.</td>

</tr>

<tr>

<td class="except">An exception of type `EConvertError` is raised if the string cannot be parsed to a valid `BigDecimal`.</td>

</tr>

</tbody>

</table>

#### Conversion to string

There are four routines that convert a <var>BigDecimal</var> to a string. The routines <var>ToString</var> generally return the shortest possible string representation. If necessary, the value is represented in scientific notation, i.e. with an exponent. So 1.79e30 is represented as <var>‘1.79e30’</var>. The routines <var>ToPlainString</var> always use the plain notation and don’t use scientific. This means that a value of 1.79e30 is represented as <var>‘1790000000000000000000000000000’</var>. But note that both representations do not lose precision, so if the precision requires thirty decimals, even <var>ToString</var> will represent all of them. An example:

<div class="highlight">

<pre class="language-delphi" data-lang="delphi"><span></span><span class="k">var</span>
  <span class="n">D1</span><span class="o">,</span> <span class="n">D2</span><span class="o">:</span> <span class="n">BigDecimal</span><span class="o">;</span>
<span class="k">begin</span>
  <span class="n">D1</span> <span class="o">:=</span> <span class="s">'1.7900000000000000000000e30'</span><span class="o">;</span> <span class="c1">// note: 20 trailing zeros</span>
  <span class="n">D2</span> <span class="o">:=</span> <span class="s">'1.79e30'</span><span class="o">;</span>
  <span class="nb">Writeln</span><span class="p">(</span><span class="nb">Format</span><span class="p">(</span><span class="s">'D1 = %s, D2 = %s'</span><span class="o">,</span> <span class="p">[</span><span class="n">D1</span><span class="o">.</span><span class="n">ToString</span><span class="o">,</span> <span class="n">D2</span><span class="o">.</span><span class="n">ToString</span><span class="p">]))</span><span class="o">;</span>
  <span class="nb">Writeln</span><span class="p">(</span><span class="nb">Format</span><span class="p">(</span><span class="s">'D1 = %s, D2 = %s'</span><span class="o">,</span> <span class="p">[</span><span class="n">D1</span><span class="o">.</span><span class="n">ToPlainString</span><span class="o">,</span> <span class="n">D2</span><span class="o">.</span><span class="n">ToPlainString</span><span class="p">]))</span><span class="o">;</span>
<span class="k">end</span><span class="o">;</span>
</pre>

</div>

The output is

<div class="highlight">

<pre class="language-text" data-lang="text"><span></span>D1 = 1.7900000000000000000000e+30, D2 = 1.79e+30
D1 = 1790000000000000000000000000000, D2 = 1790000000000000000000000000000
</pre>

</div>

In other words, <var>‘1.7900000000000000000000e+30’</var> is the shortest representation <var>D1.ToString</var> can generate, because the trailing zeros are part of the precision and they can not be cut off.

There is a way to cut off the trailing zeros of a <var>BigDecimal</var>, using <var>RemoveTrailingZeros</var>. This is discussed later on.

<table>

<tbody>

<tr>

<td class="source fifty" rowspan="2">**function** ToString: **string**; **overload**;</td>

<td>Returns the short notation of the current `BigDecimal` in the system invariant format settings. If necessary, scientific notation is used.</td>

</tr>

<tr>

<td>Because this does not use `TFormatSettings`, the result is roundtrip, so it is a valid string that can be parsed using `Parse()` or `TryParse()`.</td>

</tr>

<tr>

<td class="source">**function** ToString( **const** Settings: TFormatSettings): **string**; **overload**;</td>

<td>Returns the short notation of the current `BigDecimal`, using the given `TFormatSettings` to obtain the decimal point `Char`. If necessary, scientific notation is used.</td>

</tr>

<tr>

<td class="source">**function** ToPlainString: **string**; **overload**;</td>

<td>Returns a plain string of the current `BigDecimal`, using the system invariant format settings. This plain notation is sometimes called “decimal notation”, and represents the value without the use of exponents.</td>

</tr>

<tr>

<td class="source">**function** ToPlainString( **const** Settings: TFormatSettings): **string**; **overload**;</td>

<td>Returns a plain string of the current `BigDecimal`, using the given `TFormatSettings` to obtain the decimal point `Char`.</td>

</tr>

</tbody>

</table>

### Miscellaneous functions

There are a number of functions that return information about a <var>BigDecimal</var>, or return modified versions of the original <var>BigDecimal</var>.

#### Rounding and scaling

Rounding and scaling are closely related. Scaling down often requires rounding. The following functions return rounded or truncated versions of the original values.

<table>

<tbody>

<tr>

<td class="source fifty" rowspan="4">**function** RoundTo(Digits: Integer; ARoundingMode: RoundingMode): BigDecimal; **overload**;</td>

<td>Rounds the current `BigDecimal` to a value with at most `Digits` fractional digits, using the given rounding mode. This is more or less equivalent to the `RoundTo` function for floating point types.</td>

</tr>

<tr>

<td class="except">An exception of type `ERoundingNecessary` is raised if a rounding mode `rmUnnecessary` was specified but rounding is necessary after all.</td>

</tr>

<tr>

<td>The `System.Math.RoundTo` function uses the floating point rounding mode equivalent of `rmNearestEven`, while `System.Math.SimpleRoundTo` uses the equivalent of `rmNearestUp`. This function is more versatile.</td>

</tr>

<tr>

<td>This is exactly equivalent to `RoundToScale(-Digits, ARoundingMode)`.</td>

</tr>

<tr>

<td class="source" rowspan="2">**function** RoundTo(Digits: Integer): BigDecimal; **overload**;</td>

<td>Rounds the current `BigDecimal` to a value with at most `Digits` fractional digits, using the default rounding mode.</td>

</tr>

<tr>

<td class="except">An exception of type `ERoundingNecessary` is raised if a rounding mode `rmUnnecessary` was specified but rounding is necessary after all.</td>

</tr>

<tr>

<td class="source" rowspan="2">**function** RoundToScale(NewScale: Integer; ARoundingMode: RoundingMode): BigDecimal;</td>

<td>Rounds the current `BigDecimal` to a value with the given scale, using the given rounding mode.</td>

</tr>

<tr>

<td class="except">An exception of type `ERoundingNecessary` is raised if a rounding mode `rmUnnecessary` was specified but rounding is necessary after all.</td>

</tr>

<tr>

<td class="source" rowspan="2">**function** RoundToPrecision( APrecision: Integer): BigDecimal; **overload**;</td>

<td>Rounds the current `BigDecimal` to a certain precision (number of significant digits).</td>

</tr>

<tr>

<td class="except">An exception of type `ERoundingNecessary` is raised if a rounding mode `rmUnnecessary` was specified but rounding is necessary after all.</td>

</tr>

<tr>

<td class="source" rowspan="2">**function** RemoveTrailingZeros( TargetScale: Integer): BigDecimal;</td>

<td>Returns a new `BigDecimal` with all trailing zeroes (up to the target scale) removed from the current `BigDecimal`. No significant digits will be removed and the numerical value of the result compares as equal to the original value.  

`TargetScale` is the scale up to which trailing zeroes can be removed. It is possible that fewer zeroes are removed, but never more than necessary to reach the target scale.</td>

</tr>

<tr>

<td>Example: `BigDecimal('1234.5678900000').RemoveTrailingZeros(6)` results in `BigDecimal('1234.567890')`.</td>

</tr>

</tbody>

</table>

#### Information

The following instance methods return information about the current <var>BigDecimal</var>.

<table>

<tbody>

<tr>

<td class="source fifty">**function** IsZero: Boolean;</td>

<td>Returns `True` if the current `BigDecimal`’s value equals `BigDecimal.Zero`.</td>

</tr>

<tr>

<td class="source">**function** Sign: TValueSign;</td>

<td>Returns the sign of the current `BigDecimal`: -1 if negative, 0 if zero, 1 if positive.</td>

</tr>

<tr>

<td class="source">**function** Precision: Integer;</td>

<td>Returns the number of significant digits of the current `BigDecimal`.</td>

</tr>

<tr>

<td class="source">**function** ULP: BigDecimal;</td>

<td>Returns the unit of least precision of the current `BigDecimal`.</td>

</tr>

</tbody>

</table>

### Properties

#### Predefined BigDecimals

The unit defines a few useful constants for often needed <var>BigDecimal</var> values. These should be used preferrably to newly created <var>BigDecimals</var> with the same values. That avoids duplication of the payload of the contained <var>BigInteger</var>.

<table>

<tbody>

<tr>

<td class="source fifty">**class property** MinusOne: BigDecimal;</td>

<td>A `BigDecimal` representing -1.</td>

</tr>

<tr>

<td class="source">**class property** Zero: BigDecimal;</td>

<td>A `BigDecimal` representing 0.</td>

</tr>

<tr>

<td class="source">**class property** One: BigDecimal;</td>

<td>A `BigDecimal` representing 1.</td>

</tr>

<tr>

<td class="source">**class property** Two: BigDecimal;</td>

<td>A `BigDecimal` representing 2.</td>

</tr>

<tr>

<td class="source">**class property** Ten: BigDecimal;</td>

<td>A `BigDecimal` representing 10.</td>

</tr>

<tr>

<td class="source">**class property** Half: BigDecimal;</td>

<td>A `BigDecimal` representing 0.5.</td>

</tr>

<tr>

<td class="source">**class property** OneTenth: BigDecimal;</td>

<td>A `BigDecimal` representing 0.1.</td>

</tr>

</tbody>

</table>

#### System-wide defaults

Beside the already mentioned defaults for precision and rounding mode, there is also a default for the exponent delimiter used in string output. The default is <var>‘e’</var> and not, as in most other implementations, <var>‘E’</var>, because to me, a lower case letter between digits that generally have the height of upper case letters, is more clearly visible than an upper case <var>‘E’</var>. In other words, I prefer <var>‘1.798765432102345e+30’</var> over <var>‘1.798765432102345E+30’</var>, because I find it more readable.

<table>

<tbody>

<tr>

<td class="source fifty">**class property** DefaultRoundingMode: RoundingMode **read** … **write** …;</td>

<td>The rounding mode to be used if no specific mode is indicated, e.g. in expressions using overloaded operators.</td>

</tr>

<tr>

<td class="source">**class property** DefaultPrecision: Integer **read** … **write** …;</td>

<td>The (maximum) precision to be used for e.g. division if the operation would otherwise result in a non-terminating decimal expansion, i.e. if there is no exact representable decimal result, e.g. when dividing `BigDecimal.One / BigDecimal(3)`, resulting in the neverending 0.3333333…</td>

</tr>

<tr>

<td class="source" rowspan="2">**class property** ExponentDelimiter: Char **read** … **write** …;</td>

<td>The string to be used to delimit the exponent part in scientific notation output.</td>

</tr>

<tr>

<td>Currently, only `'e'` and `'E'` are allowed. Setting any other value will be ignored. The default is `'e'`.</td>

</tr>

</tbody>

</table>

#### Access to internals

The fields of a <var>BigDecimal</var> can be accessed read-only:

<table>

<tbody>

<tr>

<td class="source">**property** UnscaledValue: BigInteger **read** …;</td>

<td>The unscaled value of the current `BigDecimal`. This is the `BigInteger` that contains the significant digits and the sign of the `BigDecimal`. To obtain the nominal value, it is then scaled (in powers of ten) by `Scale`.</td>

</tr>

<tr>

<td class="source">**property** Scale: Integer **read** …;</td>

<td>The scale of the current `BigDecimal`. This is the power of ten by which the `UnscaledValue` must be _divided_ to get the nominal value of the `BigDecimal`. If it is positive, it represents the number of digits after the decimal point. A negative scale value stands for _multiplying_ by a power of ten.</td>

</tr>

</tbody>

</table>

A negative scale my be a little hard to understand. Note that <span>1e+3</span>, which has a precision of <span>1</span>, will be represented by an <var>UnscaledValue</var> of <span>1</span>, but to make it get the value of <span>1 × 10<sup>3</sup></span>, the scale will have to be set to <span>-3</span>. Mathematically, that is the same as <span>1000</span>, but internally, it isn’t. That is because <span>1e+3</span> has a precision of <span>1</span>, while <span>1000</span> has a precision of <span>4</span>.

## Visualizer

Since I had to write a simple parser for the debugger visualizer for <var>BigInteger</var> anyway, I amended it to parse debug output for <var>BigDecimal</var> too, so now there is a debugger visualizer for both <var>BigInteger</var> and <var>BigDecimal</var>, in the same unit. See [here](bigintegers.html#visualizer) how to get and install it.

![](../images/bigdecimalvisualizer.png)

## Notes

##### FPrecision

Currently, there is a private <var>FPrecision</var> instance field. This is meant to serve as a cache for the <var>Precision</var> function. <var>BigDecimals</var> are _immutable_, so the value of the record never changes. The idea is that if <var>FPrecision</var> is 0, it is uninitialized and the <var>Precision</var> function must calculate the precision. But once that is done, it can’t change, so it could be stored in <var>FPrecision</var> and the function could return this cached value. The problem is, however, that unlike classes, records are not zeroed out on automatic initialization. So if, in the <var>Precision</var> function, I read a value that is not 0, I can’t be sure if it was calculated before, or if it is garbage resulting from previous use of the memory. All routines that initialize or modify the internals of a new BigDecimal currently initialize <var>FPrecision</var> to 0, but the uncertainty remains.

On the other hand, if you use an <var>Integer</var> or a <var>Double</var> without initializing it, you get garbage and undefined behaviour too. So I could blame undefined values of FPrecision on the same undefined behaviour you get when you don’t initialize variables of the built-in types and simply use <var>FPrecision</var> as it was intended.

##### Mathematics

Currently, there are no functions that provide higher mathematical functions (except <var>Sqrt</var>) for <var>BigDecimals</var>. I intend to write a new unit that provides functions like <var>Cos</var>, <var>ArcTan</var>, <var>SinH</var>, <var>Ln</var>, <var>Exp</var> or <var>Pi</var> with a set precision, but that is still in the planning stage. Such functions will probably be extremely slow, compared to hardware supported floating point, but much more accurate.

##### Number formatter

I also plan to implement a unit that provides a general number formatter. To this, you pass a record containing a string of digits, a scale and some more information, and it uses a format string like <var>‘#,##000.e+000’</var>, more or less like Delphi’s <var>FloatToStr</var> does, to format the output. I intend to make it able to format the built-in floating point types, my <var>Decimal</var> type and my <var>BigDecimal</var> type by default, but it should also be able to format other types, if you can pass the data in the required record.

## Conclusion

I hope this code is useful to you. If you use some of it, please credit me. If you modify or improve the unit, please send me the modifications at [this e-mail address](mailto:mailto:Rudy%20Velthuis%20%3Carticles@rvelthuis.de%3E?subject=BigDecimals).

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