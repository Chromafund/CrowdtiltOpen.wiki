**Jump to**-
* [Where do I place custom CSS?](https://github.com/Crowdtilt/Crowdhoster/wiki/CSS-Customization-Guide#where-do-i-place-custom-css)
* [Contribute button color](https://github.com/Crowdtilt/Crowdhoster/wiki/CSS-Customization-Guide#contribute-button-color)
* [Progress bar color](https://github.com/Crowdtilt/Crowdhoster/wiki/CSS-Customization-Guide#progress-bar-color)
* [Campaign title font and color](https://github.com/Crowdtilt/Crowdhoster/wiki/CSS-Customization-Guide#campaign-title-font-and-color)
* [Background color](https://github.com/Crowdtilt/Crowdhoster/wiki/CSS-Customization-Guide#background-color)
* [Hide an element](https://github.com/Crowdtilt/Crowdhoster/wiki/CSS-Customization-Guide#hide-an-element)

**Resources for identifying CSS hooks**-
* [Google Chrome Developer Tools](https://developers.google.com/chrome-developer-tools/)
* [Mozilla Firefox Page Inspector](https://developer.mozilla.org/en-US/docs/Tools/Page_Inspector)
* [Apple Safari Developer Resources](http://www.apple.com/safari/features.html#developer)

Inspecting elements is simple with Google Chrome:    
Just right click on the element you want to inspect and choose 'inspect element' from the menu.

![Chrome Inspect Element gif](https://s3.amazonaws.com/crowdhoster/github_assets/inspect.gif)

**Resources for hex color values**-
* [FlatUIColors.com](http://flatuicolors.com/)
* [BrandColors.com](http://brandcolors.net/)
* [Adobe Kuler (iPhone)](https://itunes.apple.com/us/app/adobe-kuler/id632313714?mt=8)

***

## Where do I place custom CSS?
Paste all custom CSS into the text field found at the bottom of the /admin/website edit page.

It is easiest to edit the CSS in a text editor and paste in the code once you're happy with it.

![Paste your custom CSS in /admin/website under advance settings](https://s3.amazonaws.com/crowdhoster/github_assets/custom-css-pre.png)

## Contribute button color

![](https://s3.amazonaws.com/crowdhoster/github_assets/conrtibute-button-pre.png)

Replace every instance of `#34495e` in this code snippet with the hex color value of your choice to change the button color.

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

Replace every instance of `#1392dc` in this code snippet with the hex color value of your choice to change the button color. This color should match the color selected for both Call To Action (aka "Contribute") buttons.

```
#campaign #funding_area #progress_bg #progress {
height: 40px;
-moz-box-shadow: 0 1px 1px rgba(0, 0, 0, 0.59);
-webkit-box-shadow: 0 1px 1px rgba(0, 0, 0, 0.59);
box-shadow: 0 1px 1px rgba(0, 0, 0, 0.59);
background-image: url(data:image/svg+xml;base64,PD94bWwgdmVyc2lvbj0iMS4wIiA/Pgo8c3ZnIHhtbG5zPSJod…IgeT0iMCIgd2lkdGg9IjEiIGhlaWdodD0iMSIgZmlsbD0idXJsKCNoYXQwKSIgLz4KPC9zdmc+);
background-image: -moz-linear-gradient(90deg, #1392dc 0%, #069df4 100%);
background-image: -o-linear-gradient(90deg, #1392dc 0%, #069df4 100%);
background-image: -webkit-linear-gradient(90deg, #1392dc 0%, #069df4 100%);
background-image: linear-gradient(90deg, #1392dc 0%, #069df4 100%);
-webkit-border-radius: 30px;
-moz-border-radius: 30px;
border-radius: 30px;
min-width: 2%;
width: 100%;
max-width: 100%;
display: inline-block;
}
```

## Campaign title font and color

![](https://s3.amazonaws.com/crowdhoster/github_assets/titles-pre.png)

Change font and size. Find font options in this [MIT document](http://web.mit.edu/jmorzins/www/fonts.html).
```
#campaign #funding_area .campaign_title {
font-family: Helvetica;
font-size: 42px;
font-weight: bold;
letter-spacing: -.05em;
}
```
Change font color by replacing `#323232` with the hex color value of your choice.
```
#campaign #funding_area .campaign_title a {
color: #323232;
text-decoration: none;
}
```

## Background color

![](https://s3.amazonaws.com/crowdhoster/github_assets/background-color-pre.png)

Change page background color by replacing `#f6f6f6` with the hex color value of your choice.
```
#campaign #funding_area {
background: #f6f6f6;
}
```

## Hide an element

![](https://s3.amazonaws.com/crowdhoster/github_assets/hide-element-pre.png)

Hide an element by adding `display: none;` under the selector of the element that you want to hide.

```
#campaign #funding_area #backing #backers {
display: none;
}
```

***

Still have questions? Want to show us what you built and get a Crowdtilt tshirt? Email us at [team@crowdhoster.com](mailto:team@crowdhoster.com).