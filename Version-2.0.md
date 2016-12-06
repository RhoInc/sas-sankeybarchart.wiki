**--------------------UNDER CONSTRUCTION--------------------**<br>
**--------------------UNDER CONSTRUCTION--------------------**<br>
**--------------------UNDER CONSTRUCTION--------------------**<br>
**--------------------UNDER CONSTRUCTION--------------------**<br>
**--------------------UNDER CONSTRUCTION--------------------**<br>

# Version 2.0

This repository was originally published as part of a 2015 PharmaSUG paper by Shane Rosanbalm titled [Getting Sankey with Bar Charts](http://www.lexjansen.com/pharmasug/2015/DV/PharmaSUG-2015-DV07.pdf). 

At the 2016 SESUG conference Yichen Zhong presented a follow-up paper titled [Sankey Diagram with Incomplete Data – From a Medical Research Perspective](http://www.lexjansen.com/sesug/2016/LS-142_Final_PDF.pdf). In this second paper the author suggested several enhancements to the original macro. These enhancements included:

1. Allowing for incomplete data.  
  a. The original macro removed subjects that did not have data at every time point.
1. Allowing for the display of either frequencies or percents.  
  a. The original macro only allowed for percents.
1. Allowing for the formatting of legend entries.  
  a. Not a feature of the original macro.

With Yichen's permission this repository has been updated to incorporate the above suggestions as part of version 2.0. The new macro parameters include:

* `completecases=`  
  * Whether or not to require non-missing `yvar` at all `xvar` values for a subject.
  * Default: `yes` (for backwards compatibility).
  * Valid: `yes`|`no` (`no` does not exclude subjects with missing data).
* `stat=`  
  * Show percents or frequencies on y-axis.
  * Default: `percent` (for backwards compatibility).
  * Valid: `percent`|`freq`.
* `yfmt=`  
  * Format for `yvar=` values (i.e., legend entries).
  * Default: unformatted values.
  * Gotcha: user-defined formats must utilize converted yvar values 1-N. 

Let's provide a quick example that demonstrates all 3 features at once. We begin with some dummy data generation. The resulting dataset will have one record per SUBJECT and VISIT with an outcome of RESPONSE. We will delete some records so that `completecases=no` may be demonstrated.

```
*--- make complete data ---;
data vert0;
   do subject = 1 to 210;
      do visit = -1, 1, 2, 4;
         response = ceil(4*ranuni(17));
         output;
      end;
   end;
run;

*--- make data more interesting ---;
data vert;
   set vert0;
   if visit = 2 and response = 2 then response = 3;
   if visit = 1 and 180 < subject <= 200 then delete;
   if visit = 2 and 160 < subject <= 180 then delete;
   if visit = 4 and 170 < subject <= 190 then delete;
run;
```

First we use the macro without any of the new features (i.e., a version 1.0 call).

```
proc format;
   value visit
   1 = 'Baseline'
   2 = 'Week 1'
   3 = 'Week 2'
   4 = 'Week 4'
   ;
run;

%sankeybarchart
   (data=vert
   ,subject=subject
   ,yvar=response
   ,yvarord=%str(1,2,3,4)
   ,xvar=visit
   ,xfmt=visit.
   ,barwidth=0.4
   );
```

Version 1.0 uses complete cases and percents, so the y-axis runs to 100 and all bars are the same height.

![version 1.0 call](https://github.com/RhoInc/sas-sankeybarchart/blob/master/img/version1_0.png)

Next we add three new parameters to the macro call: `completecases=no`, `stat=freq`, and `yfmt=response.`.

```
proc format;
   value response
   1 = 'Low'
   2 = 'Medium'
   3 = 'High'
   4 = 'Very High'
   ;
run;

%sankeybarchart
   (data=vert
   ,subject=subject
   ,yvar=response
   ,yvarord=%str(1,2,3,4)
   ,yfmt=response.
   ,xvar=visit
   ,xfmt=visit.
   ,barwidth=0.4
   ,completecases=no
   ,stat=freq
   );
```

Because we used `completecases=no` the bars are different heights at each visit. Using `stat=freq` gives us counts instead of percents. Using `yfmt=response.` customizes the legend entries.

![version 2.0 call](https://github.com/RhoInc/sas-sankeybarchart/blob/master/img/version2_0.png)

**--------------------UNDER CONSTRUCTION--------------------**<br>
**--------------------UNDER CONSTRUCTION--------------------**<br>
**--------------------UNDER CONSTRUCTION--------------------**<br>
**--------------------UNDER CONSTRUCTION--------------------**<br>
**--------------------UNDER CONSTRUCTION--------------------**<br>

