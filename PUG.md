## Lazy loading image
> img.lazyload(data-sizes="auto", data-src="/images/other/image-placeholder.jpg", data-srcset="/images/other/image-placeholder.jpg 1x, /images/other/image-placeholder@2x.jpg 2x")

## Past SVG element with classes
Path looking in: <u>./src/images/svg/</u><br>
Default className: <u>svg</u>
> :svg(path="checkmark" className="svgClass svgClass2")

## Filters

### `:svg(file="fileName", class="addonClass")`
Include svg element from `src/images/svg/`.

## Elements

### `.sr-only`
> a.sr-only(href="#goToElementId") Skip section

### Email address
```text
a.js_email.email-address.link.link--secondary(title="Email contact")
 span.email-address__text
  :text-reverse
   email@address.com
 span.sr-only
 | W celu zabezpieczenia przed SPAM, adres pisany od prawej do lewej
```