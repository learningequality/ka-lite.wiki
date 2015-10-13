_**KA Lite A11y Style Guide - Work in Progress**_

### Font based icon sets
Irregardless of icon set you decide to use (Font Awesome, Glyphicons, etc...), here is something to keep in mind to ensure their accessibility. Basically, icon element is not enough on its own, you need to wrap it into another element which will render it invisible to screen readers (with `aria-hidden="true"`), and then add a second `span` with text only for screen readers - `class="sr-only"`: 
```
<span class="invisible_span" aria-hidden="true">
      <i class="fa fa-home"></i>
</span>
<span class="sr-only">Home</span>
```

Use the same technique inside `handlebars`:
```
<span class="invisible_span" aria-hidden="true">
    <i class="icon-{{ kind }}"></i>
</span>
<span class="sr-only">{{ kind }}</span>
``` 

For detailed explanation, see the post by @hanshillen here: 
[Making font based icon sets accessible](https://github.com/FortAwesome/Font-Awesome/issues/6133)  

***
### DO NOT use semantic tags to assign style to font based icons
Define additional class to style the icons according to your needs. 

**NO**
```
<h1 class="glyphicon ...></h1>
```  

**YES**
```
<span class="icon-h1 glyphicon ...></span>
```
```
CSS
.icon-h1 {
    (define your style here)
}
```

***

### Elements with presentational content  
Decorative images and graphics that do not have any functional, interactive, or structural relevance, should include `role=”presentation”`, preferably together with `aria-hidden="true"`. Example:  

```
<span class="glyphicon glyphicon-play-circle" aria-hidden="true" role="presentation"></span>
```  

For detailed explanation with test cases, see this resource: [HTML5 Accessibility: aria-hidden and role=”presentation”](http://john.foliot.ca/aria-hidden/). 

