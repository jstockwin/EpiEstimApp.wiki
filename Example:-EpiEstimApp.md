Analyses can be conducted using the EpiEstim App, rather than using R directly.  For a description as to how to access the App, please see [https://github.com/jstockwin/EpiEstimApp/wiki](https://github.com/jstockwin/EpiEstimApp/wiki).

Here we demonstrate how the App can be used to reproduce the analysis underlying Figure 2 of our paper, which is cited at the bottom of this page.

## Data

First save the files 'DataS1.csv' and 'DataS2.csv' - both available with our paper - on your computer.

## The App

Once you have opened the App, you should see the following:

![example](https://github.com/jstockwin/EpiEstimApp/wiki/images/AppExampleFig1.jpg)

Since we wish to upload incidence data, select "Own data" and then click next.  You will then see this:

![example](https://github.com/jstockwin/EpiEstimApp/wiki/images/AppExampleFig2.jpg)

Click "Browse..." and navigate to the file 'DataS1.csv' on your computer. Change the slider that sets the sliding time window to "6", and then click next. This then leads to:

![example](https://github.com/jstockwin/EpiEstimApp/wiki/images/AppExampleFig3.jpg)

Ensure that "No" is selected, and click next again, leading to:

![example](https://github.com/jstockwin/EpiEstimApp/wiki/images/AppExampleFig4.jpg)

Since we wish to upload data from patients in known chains of transmission, click "Patient Data" and then click next. You arrive at

![example](https://github.com/jstockwin/EpiEstimApp/wiki/images/AppExampleFig5.jpg)

We will upload our own file, so click "Own Data" and then next:

![example](https://github.com/jstockwin/EpiEstimApp/wiki/images/AppExampleFig6.jpg)

The data are from patients in known transmission chains, so click "Patient data" followed by next.

![example](https://github.com/jstockwin/EpiEstimApp/wiki/images/AppExampleFig7.jpg)

Now click "Browse..." and navigate to 'DataS2.csv' on your computer.  Click next.

![example](https://github.com/jstockwin/EpiEstimApp/wiki/images/AppExampleFig8.jpg)

Choose to conduct the analysis using an Offset Gamma distribution by selecting 'Offset Gamma', and then click "Go".  EpiEstim is now running, which could take a couple of minutes.  After that, the results of the analysis should appear, which will look something like this:

![example](https://github.com/jstockwin/EpiEstimApp/wiki/images/AppExampleFig9.jpg)

You have now produced results using the EpiEstim App!