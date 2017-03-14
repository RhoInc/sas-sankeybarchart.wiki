This example illustrates a basic application of the %SankeyBarChart macro.

We begin with some dummy data generation. The resulting dataset will have one record per SUBJECT and VISIT with an outcome of RISKFACTORS. 

```
*------------------------------------------------------------;
*---------- dummy data generation ----------;
*------------------------------------------------------------;

data dummy;
   do subject = 1 to 100;
      do visit = -1, 12, 30, 60;
         random = rannor(1) + 0.5 + (visit+1)/30;
         riskfactors = min(3,floor(abs(random)));
         output;
      end;
   end;
run;
```

The simplest application of the %SankeyBarChart macro requires the user to specify four parameters:

- dataset name
- x-axis variable
- y-axis variable
- subject ID variable

Using only these four inputs the macro will produce a basic Sankey bar chart.

```
*------------------------------------------------------------;
*---------- required parameters only ----------;
*------------------------------------------------------------;

%sankeybarchart
   (data=dummy
   ,subject=subject
   ,yvar=riskfactors
   ,xvar=visit
   );
```

![sas-sankeybarchart required parameters only](https://github.com/RhoInc/sas-sankeybarchart/blob/master/img/gs1.png)

While this call did produce a plot, notice that the RISKFACTOR values are not well ordered in the legend. This is because the macro's default is to present data using the ORDER=DATA principle. Fortunately there is an optional parameter to override this default (`yvarord=`).

```
*------------------------------------------------------------;
*---------- adding yvarord ----------;
*------------------------------------------------------------;

%sankeybarchart
   (data=dummy
   ,subject=subject
   ,yvar=riskfactors
   ,xvar=visit
   ,yvarord=%quote(0, 1, 2, 3)
   );
```

![sas-sankeybarchart adding yvarord](https://github.com/RhoInc/sas-sankeybarchart/blob/master/img/gs2.png)

Several other parameters exist to further enhance the figure aesthetics, three of which (`barwidth=`, `xfmt=`, `legendtitle=`) are used to put finishing touches on the previous figure. 

```
*------------------------------------------------------------;
*---------- more optional parameters for aesthetics ----------;
*------------------------------------------------------------;

proc format;
   value xfmt
   1 = 'Baseline'
   2 = 'Month 12'
   3 = 'Month 30'
   4 = 'Month 60'
   ;
run;

%sankeybarchart
   (data=dummy
   ,subject=subject
   ,yvar=riskfactors
   ,xvar=visit
   ,yvarord=%quote(0, 1, 2, 3)
   ,barwidth=0.45
   ,xfmt=xfmt.
   ,legendtitle=%quote(# of Risk Factors)
   );
```

![sas-sankeybarchart more optional parameters](https://github.com/RhoInc/sas-sankeybarchart/blob/master/img/gs3.png)

See the [More Options](https://github.com/RhoInc/sas-sankeybarchart/wiki/More-Options) page for information about other optional parameters that are available in the macro.