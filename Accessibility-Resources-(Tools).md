# Recommended A11y tools

## Style Guides
### [A11Y Style Guide ](http://a11y-style-guide.com/style-guide/)
Living style guide, generated from KSS documented styles...with an accessibility twist.

## Firefox Add-ons
### [WAVE Web Accessibility Extension](https://addons.mozilla.org/en-US/firefox/addon/wave-accessibility-tool/)
When activated, the WAVE extension injects icons and indicators into your page to give feedback about accessibility and to facilitate manual evaluation.
### [OpenAjax Alliance (OAA) Accessibility Extension](https://addons.mozilla.org/EN-US/firefox/addon/openajax-accessibility-exte/)  
Sidebar presenting full WCAG support with the possibility to generate and export reports.
### [AInspector Sidebar](https://addons.mozilla.org/en-US/firefox/addon/ainspector-sidebar/) 
Uses the OpenAjax open source evaluation library, rules and rulesets, but cannot generate reports, [docs and latest release on GitHub](http://ainspector.github.io/).
### [aXe Accessibility Engine](https://addons.mozilla.org/en-us/firefox/addon/axe-devtools/)  
Open-source accessibility testing tool by Deque.
### [Opquast Desktop](https://desktop.opquast.com/en/)  
Originally in French; A11y, UX, SEO and more.
### [WCAG Contrast checker](https://addons.mozilla.org/ca/firefox/addon/wcag-contrast-checker/)  
Very complete sidebar contrast checker, on top of which is provided a filter to simulate 4 types of colorblindness.
### [Juicy Studio Accessibility Toolbar](https://addons.mozilla.org/en-uS/firefox/addon/juicy-studio-accessibility-too/)  
Good for checking ARIA features, tables and color contrast. Needs updates.
### [Fangs Screen Reader Emulator](https://addons.mozilla.org/en-US/firefox/addon/fangs-screen-reader-emulator/)
Renders a text version of a web page similar to how a screen reader would read it. While somewhat outdated and not a substitute for testing with the screen-reader, it proved to be a useful first-time tool for inexperienced designers and developers, that helped to better understand how blind and visually impaired learners perceive a web application. 
### [Accessibility Evaluation Toolbar](https://addons.mozilla.org/en-US/firefox/addon/accessibility-evaluation-toolb/)  
Good set of a11y checkers, no updates for a while.
### [Colorblind Design](https://addons.mozilla.org/en-US/firefox/addon/colorblind-design/)  
Simulates colorblindness through a dedicated drop-down in the Responsive Design tool. Needs updates.

## Chrome Extensions

### [WAVE Evaluation Tool](https://chrome.google.com/webstore/detail/wave-evaluation-tool/jbbplnpkjmmeebjpijfedlgcdilocofh)
Web accessibility evaluation tool developed by WebAIM.org.
### [Accessibility Developer Tools](https://chrome.google.com/webstore/detail/accessibility-developer-t/fpkknkljclfencbdbgkenhalefipecmb)
Adds an Accessibility audit and an Accessibility sidebar pane to the Elements tab of your Chrome Developer Tools.
### [aXe Accessibility Engine](https://chrome.google.com/webstore/detail/axe/lhdoppojpmngadmnindnejefpokejbdd)
Open-source accessibility testing tool by Deque.
### [Accessibility monitor](https://chrome.google.com/webstore/detail/accessibility-monitor/gddplijpjcadnhpnlpkjoppgedpengbo)
Continuously monitor accessibility failures in a page as it's being used, rather than a single audit on page load.
### [NoCoffee vision simulator](https://chrome.google.com/webstore/detail/nocoffee/jjeeggmbnhckmgdhmgdckeigabjfbddl)
Evaluation tool helpful for understanding several vision problems and deficiencies.
### [Spectrum](https://chrome.google.com/webstore/detail/spectrum/ofclemegkcmilinpcimpjkfhjfgmhieb)
Evaluation tool for different types of color vision deficiency.
### [WCAG Luminosity Contrast Ratio Analyzer](https://chrome.google.com/webstore/detail/wcag-luminosity-contrast/lllpnmpooomecmbmijbmbikaacgfdagi)
Pick colors, compute contrast, get suggestions & preview with challenged visions.

## Bookmarklets/Favelets (browser independent)

### [tota11y - an accessibility visualization toolkit](http://khan.github.io/tota11y/)
Helps visualize the most common accessibility violations (and successes).
### [HTML_CodeSniffer](http://squizlabs.github.io/HTML_CodeSniffer/)
Detects violations of both Web Content Accessibility Guidelines (WCAG) 2.0 (all three conformance levels), and the web-related components of the U.S. "Section 508" legislation.
### [Visual ARIA Bookmarklet](http://whatsock.com/training/matrices/visual-aria.htm)
Allows any sighted person to physically see the use of ARIA on public websites.
### [Jim Thatcher’s Favelets](http://jimthatcher.com/favelets/)  
Several handy a11y assessment favelets/bookmarklets.

## Color Contrast tools
### [Contrast Ratio](http://leaverou.github.io/contrast-ratio/)
By Lea Verou.
### [Accessibility Color Wheel](http://gmazzocato.altervista.org/colorwheel/wheel.php)
Find an accessible color pair and compare contrast with simulation of three types of color deficiency: deuteranopia, protanopia and tritanopia.  
### [Color Safe](http://colorsafe.co/)
Accessible color palettes based on WCAG Guidelines of text and background contrast ratios.
### [Color Palette Accessibility Evaluator](https://accessibility.oit.ncsu.edu/create-a-color-palette-accessibility-evaluator/) 
Online tool for analyzing color combinations that meet WCAG 2 a11y specifications.
### [Contrast Analyzer](http://www.paciellogroup.com/resources/contrastanalyser/)
Standalone tool; provides a pass/fail check for WCAG 2.0 contrast criteria; simulates certain visual conditions. 

## Online A11y validation tools
### [AChecker](http://achecker.ca/checker/index.php)  
Full HTML, CSS, WCAG & Section 508 online assessment tool.
### [Functional Accessibility Evaluator 2.0](http://fae20.cita.illinois.edu/) 
Sitewide evaluation and reports (requires registration).
### [Cynthia Says](http://www.cynthiasays.com/)
### [TENON](http://tenon.io)

## Automated A11y testing  
[Choosing an Automated Accessibility Testing Tool: 13 Questions you should ask](http://www.karlgroves.com/2013/06/28/choosing-an-automated-accessibility-testing-tool-13-questions-you-should-ask/) 
### [axe-core](https://github.com/dequelabs/axe-core)
The Accessibility Engine for automated testing of HTML-based user interfaces.
### [pa11ly](https://github.com/nature/pa11y)
Requires Node.js and PhantomJS; **[Custom Reporters option](https://github.com/nature/pa11y#custom-reporters)**.  
### [Tanaguru](https://github.com/Tanaguru/Tanaguru) 
Very complete website a11y assessment tool; **[basic](http://tanaguru.readthedocs.org/en/develop/userdoc-scenario-audit/)** and **[advanced](http://tanaguru.readthedocs.org/en/develop/userdoc-scenario-audit-advanced/)** Scenario audits based on Selenium).