Like [Open Graph](https://github.com/elightup/slim-seo/wiki/Open-Graph), Twitter Card meta tags are auto generated.

Slim SEO uses [Summary Card with Large Image](https://developer.twitter.com/en/docs/tweets/optimize-with-cards/overview/summary-card-with-large-image.html), so the posts appear beautifully and more attractive on Twitter.

It's important to understand that [Twitter Card supports Open Graph](https://developer.twitter.com/en/docs/tweets/optimize-with-cards/guides/getting-started). So, it's redundant to output the duplicated tags.

Instead, Slim SEO only output needed tags. Here is the reference:

Tag|Description
---|---
`twitter:card`|Card type: always `summary_large_image`.
`twitter:title`|Title: uses Open Graph tag `og:title`.
`twitter:description`|Description: uses Open Graph tag `og:description`.
`twitter:image`|Image: uses Open Graph tag `og:image`.
`twitter:image:alt`|Image alt text: uses Open Graph tag `og:image:alt`.