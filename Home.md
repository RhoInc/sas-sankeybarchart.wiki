Sankey diagrams provide a visual depiction of the magnitude of flow between nodes in a network. 

![sas-sankeybarchart basic sankey diagram](https://github.com/RhoInc/sas-sankeybarchart/blob/master/img/sankey.png)

The longitundal bar chart below depicts data that is collected on the number of risk factors that subjects exhibit at each of several study visits. You might collect data on risk factors when direct measurement of the disease of interest is invasive or cost-prohibitive. 

![sas-sankeybarchart basic stacked bar chart](https://github.com/RhoInc/sas-sankeybarchart/blob/master/img/barchart.png)

This repository allows for the creation of longitudinal stacked bar charts with Sankey-style overlays. The Sankey-style overlays allow the reviewer to more easily answer questions like: Which group spawned the 2% of subjects with 3 risk factors at Month 12? 

![sas-sankeybarchart sankey bar chart](https://github.com/RhoInc/sas-sankeybarchart/blob/master/img/SankeyBarChart.png)

The above Sankey Bar Chart is produced by the SAS<sup>&reg;</sup> macro [sankeybarchart.sas](https://github.com/RhoInc/sas-sankeybarchart/blob/master/src/sankeybarchart.sas). Here is what the SAS code looks like:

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
*---------- a complete macro call ----------;
*------------------------------------------------------------;

proc format;
   value xfmt
   1 = 'Baseline'
   2 = 'Month 12'
   3 = 'Month 30'
   4 = 'Month 60'
   ;
run;

options sasautos=("_your_macro_path_" sasautos);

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

See the Getting Started page for a little more explanation about what some of the above macro parameters do.