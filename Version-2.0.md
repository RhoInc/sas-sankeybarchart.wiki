**----------UNDER CONSTRUCTION----------**

At the 2016 SESUG conference there was a paper presented by Yichen Zhong titled [Sankey Diagram with Incomplete Data –
From a Medical Research Perspective](http://www.lexjansen.com/sesug/2016/LS-142_Final_PDF.pdf). In this paper the author suggested several modifications to the original macro. These included:

1. Allowing for incomplete data.  
  a. The original macro removed subjects that did not have data at every time point.
1. Allow for the display of frequencies or percents.  
  a. The original macro only allowed for percents.
1. Allow for the formatting of legend entries.

With Yichen's permission the repository has been updated to incorporate these suggestions. New parameters include:

* `completecases=`  
  * Whether or not to require non-missing `yvar` at all `xvar` values for a subject.
  * Default: yes.
