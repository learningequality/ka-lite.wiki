_**KA Lite A11y Style Guide - Work in Progress**_

## Font based icon sets
Irregardless of icon set you decide to use (Font Awesome, Glyphicons, etc...), here is something to keep in mind to ensure their accessibility. Basically, icon element is not enough on its own, you need to wrap it into another element which will render it invisible to screen readers (with aria-hidden="true"), and then add a second span with text only for screen readers (class="sr-only"): 
```
<span aria-hidden="true">
      <i class="fa fa-home"></i>
</span>
<span class="sr-only">Home</span>
```
For detailed explanation, see the post by @hanshillen here: 
[Making font based icon sets accessible](https://github.com/FortAwesome/Font-Awesome/issues/6133) 
