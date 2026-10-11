<html>
<body>
<!--StartFragment--><h1 dir="ltr">Theming and Accents</h1>

<p dir="ltr">All colors are CSS custom properties in <code dir="ltr">styles/main.css</code>.</p>

<h2 dir="ltr">Two layers</h2>

<div dir="ltr">
Layer | Variables | Changes with
-- | -- | --
Base palette | --bg, --surface, --text, --border … | Dark / light theme
Accent pair | --accent, --accent2 | Day of the week or visitor choice

</div>

<p dir="ltr">The theme is set with <code dir="ltr">data-theme</code> on the <code dir="ltr">&lt;html&gt;</code> element and the accent with
<code dir="ltr">data-accent</code> (<code dir="ltr">sun</code>, <code dir="ltr">mon</code>, <code dir="ltr">tue</code>, <code dir="ltr">wed</code>, <code dir="ltr">thu</code>, <code dir="ltr">fri</code>, <code dir="ltr">sat</code>).</p>

<h2 dir="ltr">How the accent is chosen</h2>

<ol dir="ltr">
<li>If the visitor picked one, use it.</li>
<li>Otherwise use today's accent from the weekday.</li>
</ol>

<p dir="ltr">Both choices are stored in the browser's <code dir="ltr">localStorage</code> (<code dir="ltr">theme</code> and <code dir="ltr">accent</code>).
Nothing is sent to a server.</p>

<h2 dir="ltr">Contrast rule</h2>

<p dir="ltr">Every accent must reach <strong>4.5:1</strong> against the background in both themes, and button
text must reach 4.5:1 against the accent. Check this before adding or changing a color.</p>

<h2 dir="ltr">Adding an accent</h2>

<ol dir="ltr">
<li>Add it to the <code dir="ltr">ACCENTS</code> list in <code dir="ltr">js/partials.js</code>.</li>
<li>Add its dark and light rules in <code dir="ltr">styles/main.css</code>.</li>
<li>Check the contrast rule.</li>
</ol>

<h2 dir="ltr">Browser tab icon</h2>

<p dir="ltr">The "LF" monogram in the tab is drawn on a canvas in the current accent color, so
the tab matches the page.</p><!--EndFragment-->
</body>
</html>