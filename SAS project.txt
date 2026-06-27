/*===========================================================================================
PURPOSE: Statistical Programming with SAS, Homework 1

Topics:  Summary statistics: means, frequency, plots, ODS destinations
 
Author:  Angelos Chotza
Version: SAS 9.4 SAS Viya for Learners
Date:    March 2026
===========================================================================================*/

/* 1. Loading the csv file diabetes.csv */
PROC IMPORT DATAFILE = "/export/viya/homes/&sysuserid./Biostatistics/hw1/diabetes.csv"
				DBMS = CSV 
				 OUT = WORK.diabetes replace;
			GETNAMES = YES;
RUN;

/* 3. Defining a SAS library called “hw1” that points to SASTables directory
libname hw1 "/export/viya/homes/&sysuserid/Biostatistics/hw1"; */

/*4. Macro variable called classpath that shows the path */
%let classpath=/export/viya/homes/&sysuserid./Biostatistics;

/*5. Defining a SAS library called “hw1” that points to Biostatistics directory */
libname hw1 "&classpath./hw1" ;

/*6. Macro variable called name that takes as its value my last name */
%let name=chotza;

/*7. Importing the diabetes csv file into a sas table called diab_&name */
proc import datafile = "&classpath./hw1/diabetes.csv"
				dbms=csv
				out = hw1.diab_&name replace;
			    getnames=yes;
                run;

/*8. Printing the first 3 rows of the table and checking its contents */
proc print data = hw1.diab_&name(obs=3);
run;

proc contents data=hw1.diab_&name;
run;

/*9. New SAS Table called diab2 & labeling based on  Willems et al. (1997) and Schorling et al. (1997)*/
data hw1.diab2;
    set hw1.diab_&name;
    label "stab.glu"n = "Stabilized glucose"
    "bp.1s"n = "First Systolic Blood Pressure"
    "bp.1d"n = "First Diastolic Blood Pressure"
    "bp.2s"n = "Second Systolic Blood Pressure"
    "bp.2d"n = "Second Diastolic Blood Pressure"
    glyhb = "Glycosylated hemoglobin"
    hip = "Hip measurement"
    "time.ppn"n = "Postprandial Time when Labs were Drawn"
    gend = "Gender of patient"
    waist = "Waist measurument"
    frame = "Body frame size"
    chol = "Total cholesterol"
    hdl = "High density lipoprotein"
    ratio = "Cholesterol/HDL ratio";
run;

/*10. new variables BMI, BMI_cat and diabetes calculation */
data hw1.diab2;
    set hw1.diab_&name;

    /* BMI calculation , also doing unit conversion from inches to meters and pounds to kg*/
    BMI=(weight*0.4536)/ ((height*0.0254)**2);

     length BMI_cat $20;

     /* BMI_cat calculation to 4 categories */
    if BMI < 18.5 then BMI_cat="Underweight";
    else if BMI >= 18.5 and BMI < 25 then BMI_cat="Normal Weight";
    else if BMI >= 25 and BMI < 30 then BMI_cat="Overweight";
    else if BMI >= 30 then BMI_cat="Obese";

    /* diabetes variable calculation*/
    if glyhb > 6.5 then diabetes=1;
    else if glyhb >= 0 and glyhb <= 6.5 then diabetes=0;

run;

/*11.  */
/* frequency distribution for gender and saving it as table */
proc freq data=hw1.diab2 ;
table gender / out=hw1.diab_gender_dist nocum ; 
run;

/* frequency distribution for frame and saving it as table*/
proc freq data=hw1.diab2 ;
table frame / out=hw1.diab_frame_dist nocum ; 
run;

/*saving the gender distribution table in xlsx file */
proc export data=hw1.diab_gender_dist
    outfile="&classpath./hw1/diab_gender_dist.xlsx"
    dbms=xlsx replace;
run;

/*saving the frame distribution table in xlsx file */
proc export data=hw1.diab_frame_dist
    outfile="&classpath./hw1/diab_frame_dist.xlsx"
    dbms=xlsx replace;
run;

/* 12. boxplot of height grouped by gender */

data hw1.diab2; 
    set hw1.diab2; 
    height_m = height * 0.0254;
run;

proc format;
   value $genderfmt
      'male'   = 'Male'
      'female' = 'Female';
run;

data attrmap;
    length id $8 value $10 fillcolor $12 linecolor $12 markersymbol $16;
    id = "Gender";
    value = "Male";   
        fillcolor = "CX0000FF"; 
        linecolor = "black"; 
        markersymbol = "diamond"; 
        output;
    value = "Female"; 
        fillcolor = "CXFFFF00"; 
        linecolor = "black"; 
        markersymbol = "circle";  
        output;
run;

ods graphics / width=8in height=5in;
ods powerpoint file="&classpath./hw1/GroupedBoxplot.pptx"; 
proc sgplot data = hw1.diab2 dattrmap=attrmap;
    format gender $genderfmt.;
    vbox height_m / group=gender 
                  attrid=Gender
                  outlierattrs=(color=black)
                  lineattrs=(color=black)
                  meanattrs=(color=black);
                     scatter x=gender y=height_m / group=gender name="my_scatter";
   styleattrs datasymbols=(circlefilled diamondfilled) datacontrastcolors=(CXFFFF00 CX0000FF);
    keylegend "my_scatter" / title="Gender" valueattrs=(family="Albany AMT" size=11pt color=black weight=bold) 
    titleattrs=(family="Albany AMT" size=12pt color=black weight=bold) position=bottomright location=inside fillheight=15 ;
    yaxis label = "Height (meters)"  labelattrs=(size =12 color=black weight=bold) valueattrs=(size =12 color=black weight=bold) ;
   title font="Albany AMT" height=16pt color=black bold "Height Distribution by Gender";
   
run;
ods powerpoint close;




/* .15 */
proc format;
    value diabfmt
        0 = 'No'
        1 = 'Yes'
        . = 'Missing';
run;

ods listing gpath="&classpath./hw1/";
ods graphics / reset width=6in height=4in imagename="Age BMI" imagefmt=png attrpriority=none;
proc sgplot data=hw1.diab2;
    format diabetes diabfmt.; 
    scatter x=age y=BMI / group=diabetes;
    styleattrs datasymbols=(Square Circle X) datacontrastcolors=(orange green gray);
    keylegend / title="Diabetes" 
                valueattrs=(family="Albany AMT" size=11pt color=black weight=bold) 
                titleattrs=(family="Albany AMT" size=12pt color=black weight=bold) 
                position=topright location=inside fillheight=15 ;
    xaxis label = "Age (years)"  labelattrs=(size =12 color=black weight=bold) valueattrs=(size =12 color=black weight=bold) ;
    yaxis label = "BMI (km/m^2)"  labelattrs=(size =12 color=black weight=bold) valueattrs=(size =12 color=black weight=bold) ;
    title font="Albany AMT" height=16pt color=black bold "Distribution of Body Mass Index (BMI) Across Age Groups by Diabetic Diagnosis";
run;


/* .16 */

proc means data=hw1.diab2 noprint nway;
    class diabetes;
    var weight height chol ratio glyhb;
    
    output out=hw1.Means(drop=_type_ _freq_) 
           mean(weight height chol ratio glyhb)=weight height chol ratio glyhb;
run;

ods excel file="&classpath./hw1/means.xlsx";

proc print data=hw1.Means;
    format weight height chol ratio glyhb 8.2;
run;

ods excel close;

/* .17 */

/* Create a function that computes a specified metric */
%macro ComputeMetric(
    DataName =, 
    VarName =, 
    Metric =
);

    /* Turn off the default PROC MEANS output because we want a custom title */
    proc means data=&DataName. noprint;
        var &VarName.;
        
        /* Save the requested metric to a temporary dataset.
           We name the new column dynamically: e.g., mean_MSRP */
        output out=TempResult(drop=_type_ _freq_) 
               &Metric.(&VarName.) = &Metric._&VarName.;
    run;

    /* Print the result with a dynamic title to match Figure 3 */
    title "&Metric. of &VarName. in &DataName.";
    proc print data=TempResult;
    run;
    
    /* Clear the title for subsequent procedures */
    title;

%mend ComputeMetric;

%include "&classpath./hw1/mymacros.sas"; 

/* 1. Mean height in diab2 */
%ComputeMetric(
    DataName = hw1.diab2, 
    VarName  = height, 
    Metric   = mean
);

/* 2. Median weight in diab2 */
%ComputeMetric(
    DataName = hw1.diab2, 
    VarName  = weight, 
    Metric   = median
);

/* 3. Total (sum) chol in diab2 */
%ComputeMetric(
    DataName = hw1.diab2, 
    VarName  = chol, 
    Metric   = sum
);

/* 4. Mean MSRP in sashelp.cars (Should look like Figure 3) */
%ComputeMetric(
    DataName = sashelp.cars, 
    VarName  = MSRP, 
    Metric   = mean
);
