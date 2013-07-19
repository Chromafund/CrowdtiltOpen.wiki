**Jump to**-
* [Where do I place custom CSS?](https://github.com/Crowdtilt/Crowdhoster/wiki/CSS-Customization-Guide#where-do-i-place-custom-css)
* [Contribute button color](https://github.com/Crowdtilt/Crowdhoster/wiki/CSS-Customization-Guide#contribute-button-color)
* [Progress bar color](https://github.com/Crowdtilt/Crowdhoster/wiki/CSS-Customization-Guide#progress-bar-color)
* [Campaign title font and color](https://github.com/Crowdtilt/Crowdhoster/wiki/CSS-Customization-Guide#campaign-title-font-and-color)
* [Background color/ image](https://github.com/Crowdtilt/Crowdhoster/wiki/CSS-Customization-Guide#background-color-image)
* [External link button](https://github.com/Crowdtilt/Crowdhoster/wiki/CSS-Customization-Guide#external-link-button)
* [Hide an element](https://github.com/Crowdtilt/Crowdhoster/wiki/CSS-Customization-Guide#hide-an-element)

**Resources for identifying CSS hooks**-
* [Google Chrome Developer Tools](https://developers.google.com/chrome-developer-tools/)
* [Mozilla Firefox Page Inspector](https://developer.mozilla.org/en-US/docs/Tools/Page_Inspector)
* [Apple Safari Developer Resources](http://www.apple.com/safari/features.html#developer)

Inspecting elements is simple with Google Chrome:    
Just right click on the element you want to inspect and choose 'inspect element' from the menu.

![Chrome Inspect Element gif](https://s3.amazonaws.com/crowdhoster/github_assets/inspect.gif)

***

## Where do I place custom CSS?
Paste all custom CSS into the text field found at the bottom of the /admin/website edit page.

It is easiest to edit the CSS in a text editor and paste in the code once you're happy with it.

![Paste your custom CSS in /admin/website under advance settings](https://s3.amazonaws.com/crowdhoster/github_assets/custom-css-pre.png)

## Contribute button color

![](https://s3.amazonaws.com/crowdhoster/github_assets/conrtibute-button-pre.png)

Replace every instance of #34495e in this code snippet with the hex color value of your choice to change the button color.

```
.blue_button {
display: inline-block;
color: #fff;
text-shadow: 0 -1px 1px rgba(0,0,0,0.37);
-moz-box-shadow: 0 1px 1px rgba(255,255,255,0.92),inset 0 -1px rgba(0,0,0,0.22);
-webkit-box-shadow: 0 1px 1px rgba(255,255,255,0.92),inset 0 -1px 1px rgba(0,0,0,0.22);
background-image: #34495e;
background-image: -moz-linear-gradient(90deg, #34495e 0%, #34495e 100%);
background-image: -o-linear-gradient(90deg, #34495e 0%, #34495e 100%);
background-image: -webkit-linear-gradient(90deg, #34495e 0%, #34495e 100%);
background-image: linear-gradient(90deg, #34495e 0%, #34495e 100%);
}

.blue_button:hover {
color: white;
-moz-box-shadow: 0 1px 1px rgba(255, 255, 255, 0.92), inset 0 -1px 1px rgba(0, 0, 0, 0.22);
-webkit-box-shadow: 0 1px 1px rgba(255, 255, 255, 0.92), inset 0 -1px 1px rgba(0, 0, 0, 0.22);
box-shadow: 0 1px 1px rgba(255, 255, 255, 0.92), inset 0 -1px 1px rgba(0, 0, 0, 0.22);
background-image: #34495e;
background-image: -moz-linear-gradient(90deg, #34495e 0%, #34495e 100%);
background-image: -o-linear-gradient(90deg, #34495e 0%, #34495e 100%);
background-image: -webkit-linear-gradient(90deg, #34495e 0%, #34495e 100%);
background-image: linear-gradient(90deg, #34495e 0%, #34495e 100%);
text-decoration: none;
}
```

## Progress bar color

![](https://s3.amazonaws.com/crowdhoster/github_assets/progress-bar-pre.png)

## Campaign title font and color

![](https://s3.amazonaws.com/crowdhoster/github_assets/titles-pre.png)

## Background color/ image

![](https://s3.amazonaws.com/crowdhoster/github_assets/background-color-pre.png)

## External link button

![](https://s3.amazonaws.com/crowdhoster/github_assets/link-to-something-pre.png)

## Hide an element

![](https://s3.amazonaws.com/crowdhoster/github_assets/hide-element-pre.png)


Still have questions? Want to show us what you built and get a Crowdtilt tshirt? Email us at [team@crowdhoster.com](mailto:team@crowdhoster.com).