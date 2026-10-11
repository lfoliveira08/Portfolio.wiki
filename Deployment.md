<html>
<body>
<!--StartFragment--><h1 dir="ltr">Deployment</h1>

<p dir="ltr">The site is plain static files, so there is nothing to build.</p>

<p dir="ltr">It is hosted on <strong>Cloudflare Pages</strong>, connected to the <code dir="ltr">main</code> branch of the
repository:</p>

<div dir="ltr">
Setting | Value
-- | --
Production branch | main
Build command | none
Output directory | repository root

</div>

<h2 dir="ltr">Publishing</h2>

<p dir="ltr">When the site is connected to Git, a push to <code dir="ltr">main</code> deploys it automatically.
Other branches get preview links.</p>

<h2 dir="ltr">Before publishing</h2>

<ul dir="ltr">
<li>Open the site locally and click through every page</li>
<li>Check both themes and a phone-sized window</li>
<li>Make sure no private information is in the repository</li>
</ul>

<h2 dir="ltr">Rolling back</h2>

<p dir="ltr">Cloudflare keeps previous deployments, and any of them can be promoted back to live.</p><!--EndFragment-->
</body>
</html>