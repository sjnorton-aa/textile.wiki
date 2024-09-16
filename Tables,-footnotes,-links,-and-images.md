The following instructions are courtesy of the Textile Language Development Team at [https://textile-lang.com/](https://textile-lang.com/)

## Tables

This text:<br />
`| A | simple | table | row |`<br />
`| And | another | table | row |`<br />
`| With an | | empty | cell |`

generates this result:
<table>
		<tr>
			<td> A </td>
			<td> simple </td>
			<td> table </td>
			<td> row </td>
		</tr>
		<tr>
			<td> And </td>
			<td> another </td>
			<td> table </td>
			<td> row </td>
		</tr>
		<tr>
			<td> With an </td>
			<td> </td>
			<td> empty </td>
			<td> cell </td>
		</tr>
</table>

## Footnotes
The following Textile markup:

`A table, a chair, a bowl of fruit and a violin; what else does a man need to be happy?[1]`

`fn1. "Albert Einstein":http://www.brainyquote.com/quotes/quotes/a/alberteins148867.html`

generates this in the browser:

> <p>A table, a chair, a bowl of fruit and a violin; what else does a man need to be happy?<sup class="footnote" id="fnrev22340725066e8a48181ab7-1"><a href="#fn22340725066e8a48181ab7-1">1</a></sup></p>
>
> <p class="footnote" id="fn22340725066e8a48181ab7-1"><sup>1</sup> <a href="http://www.brainyquote.com/quotes/quotes/a/alberteins148867.html">Albert Einstein</a></p>

## Links

This text:

`"Wikipedia":https://en.wikipedia.org/`

generates this: <p><a href="https://en.wikipedia.org/">Wikipedia</a></p>

<h3>More about: Links</h3>
                
<p><strong>1.</strong> A local link:</p>

<pre class="language-textile"><code>&quot;link text&quot;:/example</code></pre>

<p><strong>2.</strong> A link with a <code>title</code> attribute:</p>

<pre class="language-textile"><code>&quot;link text(with title)&quot;:https://example.com/</code></pre>

<p><strong>3.</strong> An email link:</p>

<pre class="language-textile"><code>&quot;(classname)link text(title tooltip)&quot;:mailto:someone@example.com</code></pre>

<p><strong>4.</strong> Combine with a link with an image link:</p>

<pre class="language-textile"><code>!carver.png!:https://textpattern.com/</code></pre>

<p><strong>5.</strong> Usage of a link alias:</p>

<pre class="language-textile"><code>This is &quot;a link to Textpattern&quot;:txp, and &quot;another link&quot;:txp to the same site.

[txp]https://textpattern.com/</code></pre>

<p><strong>6.</strong> If you wish to link to a <span class="caps">URL</span> and want the <span class="caps">URL</span> itself in the text, you can use the following ‘dollar’ shorthand:</p>

<pre class="language-textile"><code>&quot;$&quot;:https://textpattern.com/start</code></pre>

<p><strong>7.</strong> Class names can be added in parentheses before the link (requires Textile v2.5.1 or later):</p>

<pre class="language-textile"><code>&quot;(various fancybox.iframe)Cats and cheese&quot;:https://example.com/video/cheesecatvideo?autoplay=1</code></pre>

## Images

Images can be included by using exclamation marks around a local path or a URL:

`The original Textpattern carver: !https://textile-lang.com/carver.png!`

yields

<p>The original Textpattern carver: <img alt="" src="https://textile-lang.com/carver.png"></p>

<h3>More about: Images</h3>
                
<p><strong>1.</strong> An image from a local path:</p>

<pre class="language-textile"><code>!/example.png!</code></pre>

<p><strong>2.</strong> Use <code>()</code> parentheses to include <code>alt</code> text and <code>title</code> at the same time:</p>

<pre class="language-textile"><code>!/carver.png(the carver)!</code></pre>

<p><strong>3.</strong> Combine a link with an image link:</p>

<pre class="language-textile"><code>!/carver.png!:https://textpattern.com/</code></pre>

<p><strong>4.</strong> Images can be aligned left:</p>

<pre class="language-textile"><code>!&lt;/carver.png!</code></pre>

<p>Or right:</p>

<pre class="language-textile"><code>!&gt;/carver.png!</code></pre>

<p>Or centered:</p>

<pre class="language-textile"><code>!=/carver.png!</code></pre>

<p><strong>5.</strong> An image can have <span class="caps">CSS</span> styles:</p>

<pre class="language-textile"><code>!{border:1px solid #333; padding:5px;}/carver.png!</code></pre>

<p>Or <span class="caps">CSS</span> classes:</p>

<pre class="language-textile"><code>!(classy-image bevel)/carver.png!</code></pre>

<p><strong>6.</strong> To center an image, you may use this <code>style</code>:</p>

<pre class="language-textile"><code>!{display:block; margin:0 auto;}/carver.png!</code></pre>

<p><strong>7.</strong> To include an image with a complex formula using latex, you can link to a remote service and have it sent back as an image:</p>

<pre class="language-textile"><code>!http://www.codecogs.com/eq.latex?\int_{-\infty}^{\infty}e^{-x^{2}}dx=\sqrt{\pi}!</code></pre>

<p>This would produce:  <img alt="" src="http://www.codecogs.com/eq.latex?\int_{-\infty}^{\infty}e^{-x^{2}}dx=\sqrt{\pi}" /></p>

<p><strong>8.</strong> For the generation of relative images and to better support content for responsive layouts,  the automatic generation of image width and height can be suppressed by a Textile parser option as of <a rel="external" href="[https://github.com/textile/php-textile/releases/tag/v2.5.1](view-source:https://github.com/textile/php-textile/releases/tag/v2.5.1)">Textile v2.5.1</a>.</p>