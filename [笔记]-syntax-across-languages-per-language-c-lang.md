- http://rigaux.org/language-study/syntax-across-languages-per-language/
- http://rigaux.org/language-study/syntax-across-languages-per-language/C.html

---

The "Unknown:"s below indicate that an entry is incomplete.

*   either the entry exist in the language, and [please tell](mailto:pixel@rigaux.org).
*   either the entry doesn't exist in the language, and [please tell so](mailto:pixel@rigaux.org). The entry will be marked as such and won't appear as missing anymore.

* * *

*   [Category](categories.html): Statically typed
*   [Various](../syntax-across-languages/Vrs.html)

    <table border="1" cellpadding="6">

    <tbody>

    <tr>

    <td><tt>{ ... }[(1)](#1)</tt></td>

    <td>block (grouping statements, especially when statements are not expressions)</td>

    </tr>

    <tr>

    <td><tt>nothing needed</tt></td>

    <td>breaking lines (useful when end-of-line and/or indentation has a special meaning)</td>

    </tr>

    <tr>

    <td><tt>\</tt></td>

    <td>breaking lines (useful when end-of-line and/or indentation has a special meaning)</td>

    </tr>

    <tr>

    <td><tt>#if 0 ... #endif</tt></td>

    <td>commenting (nestable)</td>

    </tr>

    <tr>

    <td><tt>/* ... */</tt></td>

    <td>commenting (non nestable)</td>

    </tr>

    <tr>

    <td><tt>< > <= >=</tt></td>

    <td>comparison</td>

    </tr>

    <tr>

    <td><tt>strcmp</tt></td>

    <td>comparison (returns 3 values (i.e. inferior, equal or superior))</td>

    </tr>

    <tr>

    <td><tt>/** ... */[(2)](#2)</tt></td>

    <td>documentation comment (non nestable)</td>

    </tr>

    <tr>

    <td><tt>== !=</tt></td>

    <td>equality / inequality (shallow)</td>

    </tr>

    <tr>

    <td><tt>( ... )</tt></td>

    <td>grouping expressions</td>

    </tr>

    <tr>

    <td><tt>__LINE__ __FILE__</tt></td>

    <td>information about the current line and file</td>

    </tr>

    <tr>

    <td><tt>malloc</tt></td>

    <td>manual memory allocation (allocation)</td>

    </tr>

    <tr>

    <td><tt>free</tt></td>

    <td>manual memory allocation (deallocation)</td>

    </tr>

    <tr>

    <td><tt>case-sensitive</tt></td>

    <td>tokens (case-sensitivity (keywords, variable identifiers...))</td>

    </tr>

    <tr>

    <td><tt>[_a-zA-Z][_a-zA-Z0-9]*</tt></td>

    <td>tokens (variable identifier regexp)</td>

    </tr>

    <tr>

    <td><tt>usually lowercase or underscores, ALL_CAPS for macros</tt></td>

    <td>tokens (what is the standard way for [scrunching together multiple words](http://c2.com/cgi/wiki?CapitalizationRules))</td>

    </tr>

    <tr>

    <td><tt>=</tt></td>

    <td>variable assignment or declaration (assignment)</td>

    </tr>

    <tr>

    <td><tt>t v</tt></td>

    <td>variable assignment or declaration (declaration)</td>

    </tr>

    </tbody>

    </table>

*   [Functions](../syntax-across-languages/Fnctn.html)

    <table border="1" cellpadding="6">

    <tbody>

    <tr>

    <td><tt>f(a,b,...)</tt></td>

    <td>function call</td>

    </tr>

    <tr>

    <td><tt>f()</tt></td>

    <td>function call (with no parameter)</td>

    </tr>

    <tr>

    <td><tt>typ0 f(typ1 para1, typ2 para2, ...) { ... }</tt></td>

    <td>function definition</td>

    </tr>

    <tr>

    <td><tt>void f(typ1 para1, typ2 para2, ...) { ... }</tt></td>

    <td>function definition (procedures)</td>

    </tr>

    <tr>

    <td><tt>return[(3)](#3)</tt></td>

    <td>function return value (breaks the control flow)</td>

    </tr>

    </tbody>

    </table>

*   [Control Flow](../syntax-across-languages/CntrFlow.html)

    <table border="1" cellpadding="6">

    <tbody>

    <tr>

    <td><tt>continue / break</tt></td>

    <td>breaking control flow (continue / break)</td>

    </tr>

    <tr>

    <td><tt>goto</tt></td>

    <td>breaking control flow (goto (unconditional jump))</td>

    </tr>

    <tr>

    <td><tt>return[(3)](#3)</tt></td>

    <td>breaking control flow (returning a value)</td>

    </tr>

    <tr>

    <td><tt>if (c) ...</tt></td>

    <td>if_then</td>

    </tr>

    <tr>

    <td><tt>if (c) b1 else b2</tt></td>

    <td>if_then_else</td>

    </tr>

    <tr>

    <td><tt>c ? b1 : b2</tt></td>

    <td>if_then_else</td>

    </tr>

    <tr>

    <td><tt>do ... while (!c)</tt></td>

    <td>loop (do something until condition)</td>

    </tr>

    <tr>

    <td><tt>for</tt></td>

    <td>loop (for "a la C" (while + initialisation))</td>

    </tr>

    <tr>

    <td><tt>for (int i = 10; i >= 1; i--) ...</tt></td>

    <td>loop (for each value in a numeric range, 1 decrement)</td>

    </tr>

    <tr>

    <td><tt>for (int i = 1; i <= 10; i++) ...</tt></td>

    <td>loop (for each value in a numeric range, 1 increment (see also the entries about ranges))</td>

    </tr>

    <tr>

    <td><tt>for (int i = 1; i <= 10; i += 2) ...</tt></td>

    <td>loop (for each value in a numeric range, free increment)</td>

    </tr>

    <tr>

    <td><tt>while (c) ...</tt></td>

    <td>loop (while condition do something)</td>

    </tr>

    <tr>

    <td><tt>

    <pre>switch (val) { 
       case v1: ...; break; 
       case v2: case v3: ...; break; 
       default: ...;
     }</pre>

    </tt></td>

    <td>multiple selection (switch)</td>

    </tr>

    <tr>

    <td><tt>,</tt></td>

    <td>sequence</td>

    </tr>

    <tr>

    <td><tt>;</tt></td>

    <td>sequence</td>

    </tr>

    </tbody>

    </table>

*   [Types](../syntax-across-languages/Tps.html)

    <table border="1" cellpadding="6">

    <tbody>

    <tr>

    <td><tt>t v</tt></td>

    <td>annotation (or variable declaration)</td>

    </tr>

    <tr>

    <td><tt>(t) e</tt></td>

    <td>cast (upcast)</td>

    </tr>

    <tr>

    <td><tt>typedef t n</tt></td>

    <td>declaration</td>

    </tr>

    <tr>

    <td><tt>mutability is the default</tt></td>

    <td>mutability, constness (type of a mutable value)</td>

    </tr>

    </tbody>

    </table>

*   [Strings](../syntax-across-languages/Strng.html)

    <table border="1" cellpadding="6">

    <tbody>

    <tr>

    <td><tt>s[n]</tt></td>

    <td>accessing n-th character</td>

    </tr>

    <tr>

    <td><tt>(char) c</tt></td>

    <td>ascii to character</td>

    </tr>

    <tr>

    <td><tt>'z'</tt></td>

    <td>character "z"</td>

    </tr>

    <tr>

    <td><tt>(int) c</tt></td>

    <td>character to ascii</td>

    </tr>

    <tr>

    <td><tt>char</tt></td>

    <td>character type name</td>

    </tr>

    <tr>

    <td><tt>strndup(s + n, len)</tt></td>

    <td>extract a substring</td>

    </tr>

    <tr>

    <td><tt>strstr strchr</tt></td>

    <td>locate a substring</td>

    </tr>

    <tr>

    <td><tt>strrchr</tt></td>

    <td>locate a substring (starting at the end)</td>

    </tr>

    <tr>

    <td><tt>

    <pre>"...\n"
    "...\n"</pre>

    </tt></td>

    <td>multi-line</td>

    </tr>

    <tr>

    <td><tt>puts</tt></td>

    <td>simple print (on strings)</td>

    </tr>

    <tr>

    <td><tt>printf</tt></td>

    <td>simple print (printf-like)</td>

    </tr>

    <tr>

    <td><tt>sprintf</tt></td>

    <td>sprintf-like</td>

    </tr>

    <tr>

    <td><tt>strcat</tt></td>

    <td>string concatenation</td>

    </tr>

    <tr>

    <td><tt>strcmp</tt></td>

    <td>string equality & inequality</td>

    </tr>

    <tr>

    <td><tt>strlen</tt></td>

    <td>string size</td>

    </tr>

    <tr>

    <td><tt>"\n"</tt></td>

    <td>strings (end-of-line (without writing the real CR or LF character))</td>

    </tr>

    <tr>

    <td><tt>"..."</tt></td>

    <td>strings (with no interpolation of variables)</td>

    </tr>

    <tr>

    <td><tt>char[]</tt></td>

    <td>type name</td>

    </tr>

    <tr>

    <td><tt>toupper / tolower</tt></td>

    <td>upper / lower case character</td>

    </tr>

    </tbody>

    </table>

*   [Booleans](../syntax-across-languages/Blns.html)

    <table border="1" cellpadding="6">

    <tbody>

    <tr>

    <td><tt>NULL</tt></td>

    <td>false value</td>

    </tr>

    <tr>

    <td><tt>0[(4)](#4)</tt></td>

    <td>false value</td>

    </tr>

    <tr>

    <td><tt>'\0'</tt></td>

    <td>false value</td>

    </tr>

    <tr>

    <td><tt>!</tt></td>

    <td>logical not</td>

    </tr>

    <tr>

    <td><tt>|| / &&</tt></td>

    <td>logical or / and (short circuit)</td>

    </tr>

    <tr>

    <td><tt>anything not false</tt></td>

    <td>true value</td>

    </tr>

    </tbody>

    </table>

*   [Bags and Lists](../syntax-across-languages/BagAndLst.html)

    <table border="1" cellpadding="6">

    <tbody>

    <tr>

    <td><tt>{ a, b, c }[(5)](#5)</tt></td>

    <td>list constructor</td>

    </tr>

    <tr>

    <td><tt>a[i]</tt></td>

    <td>list/array indexing</td>

    </tr>

    </tbody>

    </table>

*   [Various Data Types](../syntax-across-languages/VrsDatTps.html)

    <table border="1" cellpadding="6">

    <tbody>

    <tr>

    <td><tt>enum typ { n1; n2; ... }[(6)](#6)</tt></td>

    <td>enumerated type declaration</td>

    </tr>

    <tr>

    <td><tt>NULL</tt></td>

    <td>optional value (null value)</td>

    </tr>

    <tr>

    <td><tt>*v[(7)](#7)</tt></td>

    <td>optional value (value)</td>

    </tr>

    <tr>

    <td><tt>.</tt></td>

    <td>record (selector)</td>

    </tr>

    <tr>

    <td><tt>-></tt></td>

    <td>record (selector)</td>

    </tr>

    <tr>

    <td><tt>struct { typ1 n1; typ2 n2; ... }</tt></td>

    <td>record (type declaration)</td>

    </tr>

    <tr>

    <td><tt>&</tt></td>

    <td>reference (pointer) (creation)</td>

    </tr>

    <tr>

    <td><tt>*[(8)](#8)</tt></td>

    <td>reference (pointer) (dereference)</td>

    </tr>

    <tr>

    <td><tt>->[(9)](#9)</tt></td>

    <td>reference (pointer) (dereference)</td>

    </tr>

    <tr>

    <td><tt>union { typ1 n1; typ2 n2; ... }</tt></td>

    <td>union type declaration</td>

    </tr>

    </tbody>

    </table>

    Unknown:

    > optional value (null coalescing)

*   [Mathematics](../syntax-across-languages/Mthmt.html)

    <table border="1" cellpadding="6">

    <tbody>

    <tr>

    <td><tt>+ / - / * / /</tt></td>

    <td>addition / subtraction / multiplication / division</td>

    </tr>

    <tr>

    <td><tt>& / | / ^</tt></td>

    <td>bitwise operators (and / or / xor)</td>

    </tr>

    <tr>

    <td><tt>~</tt></td>

    <td>bitwise operators (bitwise inversion)</td>

    </tr>

    <tr>

    <td><tt><< / >></tt></td>

    <td>bitwise operators (left shift / right shift / unsigned right shift)</td>

    </tr>

    <tr>

    <td><tt>div ldiv lldiv</tt></td>

    <td>euclidean division (both quotient and modulo)</td>

    </tr>

    <tr>

    <td><tt>pow</tt></td>

    <td>exponentiation (power)</td>

    </tr>

    <tr>

    <td><tt>log10</tt></td>

    <td>logarithm (base 10)</td>

    </tr>

    <tr>

    <td><tt>frexp</tt></td>

    <td>logarithm (base 2)</td>

    </tr>

    <tr>

    <td><tt>log</tt></td>

    <td>logarithm (base e)</td>

    </tr>

    <tr>

    <td><tt>%</tt></td>

    <td>modulo (modulo of -3 / 2 is -1)</td>

    </tr>

    <tr>

    <td><tt>-</tt></td>

    <td>negation</td>

    </tr>

    <tr>

    <td><tt>1000., 1E3</tt></td>

    <td>numbers syntax (floating point)</td>

    </tr>

    <tr>

    <td><tt>07, 0xf</tt></td>

    <td>numbers syntax (integers in base 2, octal and hexadecimal)</td>

    </tr>

    <tr>

    <td><tt>1000</tt></td>

    <td>numbers syntax (integers)</td>

    </tr>

    <tr>

    <td><tt>mathematical</tt></td>

    <td>operator priorities and associativities (addition vs multiplication)</td>

    </tr>

    <tr>

    <td><tt>rand</tt></td>

    <td>random (random number)</td>

    </tr>

    <tr>

    <td><tt>srand</tt></td>

    <td>random (seed the pseudo random generator)</td>

    </tr>

    <tr>

    <td><tt>sqrt / exp / abs</tt></td>

    <td>square root / e-exponential / absolute value</td>

    </tr>

    <tr>

    <td><tt>sin / cos / tan</tt></td>

    <td>trigonometry (basic)</td>

    </tr>

    <tr>

    <td><tt>asin / acos / atan[(10)](#10)</tt></td>

    <td>trigonometry (inverse)</td>

    </tr>

    <tr>

    <td><tt>trunc / round / floor / ceil</tt></td>

    <td>truncate / round / floor / ceil</td>

    </tr>

    <tr>

    <td><tt>float, double, long double</tt></td>

    <td>type name (floating point)</td>

    </tr>

    <tr>

    <td><tt>short, int, long</tt></td>

    <td>type name (integers)</td>

    </tr>

    </tbody>

    </table>

## Remarks

*   <a name="1">(1)</a> introduce scope
*   <a name="2">(2)</a> for C, it is not a standard convention, but it is the more widespread
*   <a name="3">(3)</a> in Lua, "return xxx" can only appear before a block end. in Matlab, only in inline('...')
*   <a name="4">(4)</a> beware of 0.0 which is true in Pike!
*   <a name="5">(5)</a> restricted to initialisation of a local variable in C and C++
*   <a name="6">(6)</a> Java: introduced in 1.5
*   <a name="7">(7)</a> optional value is only for pointers
*   <a name="8">(8)</a> prefix
*   <a name="9">(9)</a> infix
*   <a name="10">(10)</a> Ruby >= 1.7

* * *

<address>[Pixel](mailto:pixel@rigaux.org)</address>

This document is licensed under [GFDL](http://www.gnu.org/copyleft/fdl.html) (GNU Free Documentation License).  
Generated from [syntax-across-languages.html.pl](../syntax-across-languages.html.pl)  
$Id: syntax-across-languages.html.pl 408 2008-08-29 08:32:23Z pixel $