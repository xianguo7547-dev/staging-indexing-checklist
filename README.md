# Preview-site indexing: a practical checklist

A short diagnostic sample for maintainers who want a staging or preview site excluded from Google Search while keeping production discoverable. This is not an audit of your site; behavior must be checked on your own deployments.

## Check

1. **Identify environments.** List the production hostname and every preview hostname, including temporary deployments. Confirm which environment variables are actually set in each deployment; don't assume the default represents staging.
2. **Inspect the served response, not just source files.** For representative preview HTML and non-HTML URLs, inspect the final response headers after redirects and any CDN modifications. Look for `X-Robots-Tag: noindex`. Check production separately to avoid accidentally applying `noindex` there.
3. **Check crawl access.** Fetch the actual preview host's `/robots.txt` and inspect the applicable Googlebot rules, including any edge-injected content. Google must be able to crawl a URL to see its `noindex` header or meta tag. `Disallow` alone is not a reliable way to keep a URL out of search results.
4. **Check exposure.** `noindex` is not access control. For confidential previews, use appropriate authentication or access restrictions rather than treating search directives as security.
5. **Verify and monitor.** Test the deployed responses and, where available, inspect affected URLs in Search Console. Search changes are not instantaneous; this checklist cannot guarantee removal or control every crawler.

## Why this matters

A [closed public issue](https://github.com/codustry/khaopad/issues/145) described a preview deployment with an environment default and conflicting robots rules. It is an illustrative report, not evidence that your site has the same issue or that a fix has been verified here.

Google's documentation: [robots meta tag and HTTP header](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag), [block indexing with noindex](https://developers.google.com/search/docs/crawling-indexing/block-indexing), and [robots.txt introduction](https://developers.google.com/search/docs/crawling-indexing/robots/intro).

## Feedback

What step is missing or unclear for your deployment? Open an issue in this repository. This sample does not offer payment or a contract.
