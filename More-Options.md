Following are examples using additional optional parameters of the %SankeyBarChart macro.

We begin by reproducing the [Getting Started](https://github.com/RhoInc/sas-sankeybarchart/wiki/Getting-Started) example. 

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


*------------------------------------------------------------;
*---------- original ----------;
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

![sas-sankeybarchart getting started](https://github.com/RhoInc/sas-sankeybarchart/blob/master/img/mo1.png)

There is an option (`percents=`) to turn off the annotations of the percent values in each bar segment. 

```
*------------------------------------------------------------;
*---------- remove the percents ----------;
*------------------------------------------------------------;

%sankeybarchart
   (data=dummy
   ,subject=subject
   ,yvar=riskfactors
   ,xvar=visit
   ,yvarord=%quote(0, 1, 2, 3)
   ,barwidth=0.45
   ,xfmt=xfmt.
   ,legendtitle=%quote(# of Risk Factors)
   ,percents=no
   );
```

![sas-sankeybarchart getting started](https://github.com/RhoInc/sas-sankeybarchart/blob/master/img/mo2.png)

There is an option (`interpol=`) to straighten the links connecting the bar segments. 

```
*------------------------------------------------------------;
*---------- straight links ----------;
*------------------------------------------------------------;

%sankeybarchart
   (data=dummy
   ,subject=subject
   ,yvar=riskfactors
   ,xvar=visit
   ,yvarord=%quote(0, 1, 2, 3)
   ,barwidth=0.45
   ,xfmt=xfmt.
   ,legendtitle=%quote(# of Risk Factors)
   ,interpol=linear
   ,percents=no
   );
```

![sas-sankeybarchart getting started](https://github.com/RhoInc/sas-sankeybarchart/blob/master/img/mo3.png)

Lastly, there is an option (`colorlist=`) to change the default colors.

```
*------------------------------------------------------------;
*---------- new colors ----------;
*------------------------------------------------------------;

%sankeybarchart
   (data=dummy
   ,subject=subject
   ,yvar=riskfactors
   ,xvar=visit
   ,yvarord=%quote(0, 1, 2, 3)
   ,colorlist=cxfdcc8a cxfc8d59 cxe34a33 cxb30000
   ,barwidth=0.45
   ,xfmt=xfmt.
   ,legendtitle=%quote(# of Risk Factors)
   ,interpol=linear
   ,percents=no
   );
```

![sas-sankeybarchart getting started](https://github.com/RhoInc/sas-sankeybarchart/blob/master/img/mo4.png)

See the header block of the [sankeybarchart.sas](https://github.com/RhoInc/sas-sankeybarchart/blob/master/src/sankeybarchart.sas) macro for more details about the macro parameters.