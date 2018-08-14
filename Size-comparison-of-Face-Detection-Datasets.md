    Histogram[
     {
      size /@ Flatten[imdb1],
      size /@ Flatten[wiki],
      size /@ Flatten[faces]
      },
     ChartStyle -> {Red, Green, Blue}, ChartLayout -> "Stacked", 
     PlotRange -> All
     ]

![output](https://github.com/jfrancis71/CognitoZoo/blob/master/doc/images/FaceDatasetsSizeHistogram.jpg)
