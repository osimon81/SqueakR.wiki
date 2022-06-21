SqueakR On Swirl
================

Swirl is an R package which allows interactive courses to be made which run directly within RStudio. The SqueakR On Swirl course trains users on how to use SqueakR for their own analyses, and breaks down some of the syntax used for those unfamiliar with R.

## Automatic Installation (recommended)

First, install the swirl package:

``` r
install.packages("swirl")
library(swirl)
```

Then, load the course.

``` r
swirl::install_course("SqueakR On Swirl")
```

## Manual Installation

1.  Download [this](http://swirlstats.com/scn/SqueakR_On_Swirl.swc)
    file from Swirl, or [this](https://github.com/osimon81/SqueakR-On-Swirl/releases/) file from GitHub if the first link doesn't work. You can also            download the development version by downloading [this](https://github.com/osimon81/SqueakR-On-Swirl/blob/main/SqueakR_On_Swirl.swc) file to help test it for bugs!
2.  Run `swirl::install_course()` in the R console.
3.  Select the file you just downloaded.

## Resources

* Swirl Courses: <https://github.com/swirldev/swirl_courses>
* SqueakR GitHub: <https://github.com/osimon81/SqueakR/>
* SqueakR Website: <https://osimon81.github.io/SqueakR/index.html>
