# Media

## BBG

### Asia Space Race: China

* https://www.bloomberg.com/graphics/2016-asia-space-race/china.html

#### Eighty Years of Major Space Launches

Characteristic | Value
--- | ---
Sizes (width) | `300px`, `600px`, `768px` and `800px`
`responsiveness` | `fixed`

**wide**

![Eighty Years of Major Space Launches (wide)](../raw/master/readme-assets/bbg-asiaspaceracechina-majorlaunches-wide.png)

**mobile**

![Eighty Years of Major Space Launches (mobile)](../raw/master/readme-assets/bbg-asiaspaceracechina-majorlaunches-mobile.png)

## NYT

### Donald Trump’s Big Bet on Less Educated Whites

* https://www.nytimes.com/interactive/2016/11/07/us/how-trump-can-win.html

#### Voting-age population, in millions

Characteristic | Value
--- | ---
Sizes (width) | `600px` and `300px`
`responsiveness` | `fixed`

**mobile**

![Voting-age population, in millions (wide)](../raw/master/readme-assets/nyt-trumpwhite-votingage-wide.png)

**mobile**

![Voting-age population, in millions (mobile)](../raw/master/readme-assets/nyt-trumpwhite-votingage-mobile.png)

![Voting-age population, in millions (broken)](../raw/master/readme-assets/nyt-trumpwhite-votingage-broken.png)

The last example shows what happens when the container becomes smaller than the smallest artboard. Here, the chart header isn’t inside the artboard, which is good practice, but leaves dangling text. Make sure to test most sizes... iPhone 5 is probably the smallest to support at `320px` width. But the actual container size, due to margins, relative widths (`92%`), will probably bring down the minimal supported size.

Another thing to note on this example is that `responsiveness` is `fixed`. In cases of charts, it’s often preferable to use `responsiveness: fixed` in your ai2html-settings box in Illustrator if you require text to be the same size as elements on the background image (such as bars).

### Syria and Rebels Battle for Aleppo as Cease-Fire Collapses

* https://www.nytimes.com/interactive/2015/09/30/world/middleeast/syria-control-map-isis-rebels-airstrikes.html

#### Where Syria’s Civil War Is Intensifying

Characteristic | Value
--- | ---
Sizes (width) | `600px`
`responsiveness` | `dynamic`
`output` | `multiple-files`

The actual artboard size is not known, but is probably 600px. The [`output`](http://ai2html.org/#ai2html-settings) is probably in `multiple-files` mode. This is when each artboard is written to separate files. You must then write custom layout HTML to arrange containers differently based on screen width or parent container width.

**wide**

![Where Syria’s Civil War Is Intensifying (wide)](../raw/master/readme-assets/nyt-syriacontrol-eventsnusra-wide.png)

**mobile**

![Where Syria’s Civil War Is Intensifying (mobile)](../raw/master/readme-assets/nyt-syriacontrol-eventsnusra-mobile.png)

Additionally, `responsiveness` is set to dynamic. It means that the ai2html divs will scale to fill the container it is placed in. In this NYT graphic, at `720px` screen width or larger, the top `<html>` tag adds a `viewport-medium` class, which applies a `display: inline-block` on the three map containers, making them appear side by side for larger screen sizes.

### A Trail of Terror in Nice, Block by Block

* https://www.nytimes.com/interactive/2016/07/14/world/europe/trail-of-terror-france.html

Characteristic | Value
--- | ---
Sizes (width x height) | `12960x960px` and `8100x600px`
`responsiveness` | `fixed`

![A Trail of Terror in Nice, Block by Block (wide)](../raw/master/readme-assets/nyt-trailterror-wide.png)

This is a cool one. It’s very very wide artboard, shown part by part using JavaScript / CSS. The base map is made in ai2html.

This is what the base image looks like.

![A Trail of Terror in Nice, Block by Block (base big)](../raw/master/readme-assets/nyt-trailterror-base-big.jpg)

## WaPo

### The history of the National Mall

* https://www.washingtonpost.com/graphics/lifestyle/the-evolution-of-the-national-mall/

#### Defining the Mall

Characteristic | Value
--- | ---
Sizes (width) | `280px` and `600px`
`responsiveness` | `fixed`

**600px**

![Defining the Mall (600px)](../raw/master/readme-assets/wapo-natmall-definingmall-600.png)

#### How the area looks now

Characteristic | Value
--- | ---
Sizes (width) | `280px`, `600px`, `980px` and `1200px`
`responsiveness` | `fixed`

**1200px**

![How the area looks like now (1200px)](../raw/master/readme-assets/wapo-natmall-arealooksnow-1200.png)

**280px**

![How the area looks like now (280px)](../raw/master/readme-assets/wapo-natmall-arealooksnow-280.png)

### How Trump redrew the electoral map, from sea to shining sea

* https://www.washingtonpost.com/graphics/politics/2016-election/election-results-from-coast-to-coast/

#### The peaks and valleys of Trump and Clinton’s support

Characteristic | Value
--- | ---
Sizes (width) | ``980px` and `1180px`
`responsiveness` | `fixed`

**wide**

![The peaks and valleys of Trump and Clinton’s support (wide)](../raw/master/readme-assets/wapo-electoralmap-peaksvalleys-wide.png)

**mobile (non-ai2html)**

![The peaks and valleys of Trump and Clinton’s support (mobile non-ai2html)](../raw/master/readme-assets/wapo-electoralmap-peaksvalleys-mobile.png)

In this case, the creators focused on making a desktop version with the smallest artboard at minimal width of `980px`. On smaller screens, the big map of the U.S. flipped on the side was replaced with screenshots. Again, they chose to use `responsiveness: fixed`.