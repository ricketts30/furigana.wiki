Welcome to the furigana wiki!

Furigana are additional pnoteic readings that are applied to japanese Kanji characters to indicate which reading is meant in a particular piece of text.

There is good support for furigana in HTML via the &lt;ruby&gt; element.  The following is an exmaple of the furigana-annotated japanese word "kanji" (literally: 'chinese characters') <ruby>
                    漢 <rp>(</rp><rt>かん</rt><rp>)</rp>
                    字 <rp>(</rp><rt>じ</rt><rp>)</rp>
                </ruby>

<pre>&lt;ruby&gt;
  漢 &lt;rp&gt;(&lt;/rp&gt;&lt;rt&gt;かん&lt;/rt&gt;&lt;rp&gt;)&lt;/rp&gt;
  字 &lt;rp&gt;(&lt;/rp&gt;&lt;rt&gt;じ&lt;/rt&gt;&lt;rp&gt;)&lt;/rp&gt;
&lt;/ruby&gt;</pre>

* The &lt;ruby&gt; element encloses the annotated word (and it's annotation)
* The &lt;rt&gt; element encloses the ruby text (the phonetic annotation)
* The &lt;rp&gt; element encloses the right and left parentheses (brackets to you and me!)

In browsers that support the &lt;ruby&gt; element the parentheses are hidden, and in browsers (and screen readers) they are rendered as:

<pre>漢(かん)字(じ)</pre>



