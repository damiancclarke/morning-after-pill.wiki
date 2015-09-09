**Assessing Plan B: Replication Code (Bentancor and Clarke, 2014)**

![The Morning After Pill in Chile: Teen Pregnancy](https://github.com/damiancclarke/morning-after-pill/blob/master/Figures/Reform1519.png)

1. <a href="#intro">Introduction to this wiki</a>
1. <a href="#code">Code and data</a>
1. <a href="#unix">Replicating the paper on Unix systems</a>
1. <a href="#windows">Replicating the paper on Windows</a>
1. <a href="#mac">Replicating the paper on Mac</a>
1. <a href="#FTP">Downloading a zip file and running by hand</a>




<a name="intro" />
## Introduction to this wiki

This page contains all source code, public data, and the full evolution of the source code for the paper "Assessing Plan B: The Effect of the Morning After Pill on Children and Women".  Below, details are provided regarding replicating tables and figures, accessing data, and running the source code to generate the entire project.  If you are interested in this code but are not familiar with github, further details are provided below.  If you are familiar with github, simply fork this repository, and refer to the specific instructions for your operating system (Unix, Windows, or Mac) provided at right.  If you are interested in examining particular source files, these can also be downloaded individually on the [Source page](https://github.com/damiancclarke/morning-after-pill/tree/master/Source) of this site.  

***

<a name="code" />
## Code and Data

This paper is created using the following [data](https://github.com/damiancclarke/morning-after-pill/tree/master/Data) and [source code](https://github.com/damiancclarke/morning-after-pill/tree/master/Source).  This code runs analysis using the data, and produces tables and figures, which are then incorporated into a final LaTeX document.  The data used in the code of this paper is stored in the following folders:

              Data Location  | Description
              -------------- | --------------
               Nacimientos   | Microdata recording births
               Deaths        | Microdata recording fetal deaths
               Population    | Female population by age and area
               Comunas       | Municipal-level controls
               PAE           | Data on morning after pill availability
               Alcaldes      | Data on characteristics of mayors

This code to produce this paper was mainly written in R and LaTeX (which can be downloaded for free), with a small number of Stata and Python scripts also used.  These scripts to analyse data are located in the following subfolders of the [Source](https://github.com/damiancclarke/morning-after-pill/tree/master/Source) folder:

              Code Location  | Description
              -------------- | --------------
               Births        | Code to generate birth data and estimate tables 2,5,7,9 and figures 5-6.
               Deaths        | Code to generate fetal death data and estimate tables 3,5 and 8.
               HumanCap      | Code to generate mother/child characteristic data and estimate tab 4.
               placebo       | Code to generate placebo data (birth and deaths) and estimate table 6.
               Summary       | Code to generate summary statistics table 1, and figures 1,2,3,7 and 8.

Each file automatically exports figures and tables as .eps files (figures), and .tex files (tables) into the folders [Figures](https://github.com/damiancclarke/morning-after-pill/tree/master/Figures) and [Tables](https://github.com/damiancclarke/morning-after-pill/tree/master/Tables) respectively.  These can be run one-by-one in R if individual tables and images are desired.  The sections below provide specific instructions depending on the operating system used.  In these sections, I assume that you have git installed to download this Repository to your system.  If you prefer to download a zip file without using git, please refer to the section: <a href="#FTP">Downloading a zip file and running by hand</a>.


***

<a name="unix" />
## Replicating the paper on Unix systems

***

<a name="windows" />
## Replicating the paper on Windows

***

<a name="mac" />
## Replicating the paper on Mac

***

<a name="FTP" />
## Downloading a zip file and running by hand

If you prefer to simply download a zipped file and then run individual scripts by hand, the full (zipped) file including data and code is located on the web at: ftp://107.182.225.151/


***
