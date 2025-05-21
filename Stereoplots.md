The following screenshots shows the *Stereoplots* tool layout. A detailed description for each parameter is provided below. Green dots indicate required parameters. 
> [!NOTE]
> While this screenshot is taken from *ArcStereoNet* basic version, the same parameters are available for *ArcStereoNet Pro* version.

<p>
  <img height="850" src="https://github.com/user-attachments/assets/4e8e35c5-4ae6-4e39-b65d-eb26cf0dd22f">
</p>

- **(A) Oriented dataset input parameter**\
A shapefile is required: point, line and polygon feature types are supported.

- **(B) *Azimuth*, *Dip Angle*, *Method* and *Type* fields input parameters**\
If you have formatted the shapefile fields names as recommended ([Preparing Your Data](#1-preparing-your-data)), these parameters will be automatically filled, otherwise they can be selected manually through the drop-down menus.

- **(C) Plotting data Value Table**\
The feature types can be added through the drop-down menu. For each feature type, the user can specify the plotting colour, pole or vector symbol and size, cyclographic trace style and width (Value Table columns).
> [!TIP]
> If a linear datatype is added, the corresponding cyclographic trace style and width entries will be ignored by the tool. A linear datatype is automatically identified by checking the *Method* field.

- **(D) Output image settings**\
By unchecking the *Store Image Output* checkbox, the user can prompt the tool to save a temporary output image file and automatically open it after the tool execution. Otherwise, the output image file path can be specified in the *Output Image* parameter box. The image DPI value can be set through the parameter below.

 - **(E) Contour & Statistics sub-menu (collapsed)**\
See [Contour & Statistics](#contour--statistics) for details.

 - **(F) Plot customisation sub-menu (expanded)**\
The following parameters can be set (from top to bottom): the title label that will appear in the plot (if not specified, it will be the name of the shapefile); the number of Tick Marks surrounding the plot and their type (i.e., angular values, cardinal points or a mix of them); whether to enable or disable the appearance of the stereonet grid, the legend and the number of plotted data.

 - **(G) Plotting options sub-menu (expanded)**\
The stereonet type can be chosen between equal-area (**Schmidt net**) and equal-angle (**Wulff net**). The *Write Log File* option can be checked to prompt the tool to compile a text file storing statistical information concerning the plotted data and its statistics. If *Store Image Output* **(D)** is not enabled, a temporary log file will be created and automatically opened together with the image. Otherwise, the log file will be saved in the same output directory selected for the image.


### Contour & Statistics
The following screenshot shows the expanded *Contour & Statistics* sub-menu of Stereoplots tool.

![image](https://github.com/user-attachments/assets/db4cacd8-2899-4de0-aa5d-035deb7f57af)

 - **(A) *Apply Contour* Value Table**\
The feature types can be added through the drop-down menu. You can choose the preferred contour density function under the "Method" column, as well as other parameters such as standard deviation, contour style ("filled" or "unfilled"), color and transparency through the corresponding columns.

> [!Tip]
> A warning message will pop-up if two or more contour functions are applied contemporaneously. However, it is still possible to prompt for multiple contour functions if you really want to. An "unfilled" contour style is recommended.

 - **(B) Show a contour color**\
This setting will be enabled after the *Apply Contour* Value Table has been populated. If two or more contours are applied at the same time, the colour bar will be referred to the last one.

 - **(C) *Extract Mean Vectors* Value Table**\
The feature types can be added through the drop-down menu. Under the "Algorithm" column the preferred algorithm can be chosen. The choices are:

    - **MEAD** algorithm can be used for a fully user-controlled clustering extraction, thanks to the azimuth and inclination tolerances parameters.
    - **MEAD + Fisher** algorithm adds to the previous one the extraction of Fisher statistics (mean vector magnitude, confidence radius and dispersion factor – Fisher et al., 1993<sup name="a1">[1](#f1)</sup>) that will be stored into the log file (if prompted by the user). A confidence cone surrounding the pole to extracted mean plane will also be plotted.
    - **K-means** algorithm employs a k-means approach (MacQueen, 1967<sup name="a2">[2](#f2)</sup>) modified for spherical data.
    - **Bingham** algorithm allows to extract the best fit plane of a "girdle-like" distribution pattern (Bingham, 1974<sup name="a3">[3](#f3)</sup>) of poles to planes or lines.

    The algorithm-control parameters can be set through the following columns (from left to right):

    - *Number of Clusters*, to specify the number of families to split data into.
    - *MEAD Azimuth tolerance* and *MEAD Inclination tolerance*, to constrain the algorithm to define more or less dispersed clusters.
    - *Fisher Confidence*, that influences the Fisher confidence radius computed by MEAD + Fisher algorithm.

    Each of these parameters affects only some of the algorithms, as summarised in the following table. If a not affecting parameter is specified, it will simply be skipped by the tool. Some columns within the Value Table gather graphic-related parameters such as plotting colour, pole or vector symbol and size, cyclographic trace style and width. For further information on the algorithms, please refer to the original scientific paper: [**"ArcStereoNet: A New ArcGIS® Toolbox for Projection and Analysis of Meso- and Micro-Structural Data"**](https://doi.org/10.3390/ijgi10020050) 

    ![image](https://github.com/user-attachments/assets/869dd319-9a65-44dc-935a-5cc837974301)

> [!Tip]
> Multiple feature types can be analysed contemporaneously, and the same feature type can be analysed with different algorithms as well.

 - **(D) Track MEAD clustering behaviour**\
This option will be enabled after the *Extract Mean Vectors* Value Table has been populated and will only apply on clusters extracted through the MEAD. clustering process (**MEAD** and **MEAD + Fisher** algorithms). If checked, the tool will plot the clustered data with different symbols for each extracted cluster. The users can take advantage of this option to identify the *MEAD Tolerance parameters* that best suit their preferences.
>[!Tip]
>It is likely that you will test the algorithms several times, modifying the control parameters repeatedly, until finding the ones that better suit your preferences and needs. During this phase (testing phase), it is highly recommend using the ArcGIS *Results* window to re-launch any previously used tool. In such a way you can quickly modify only the desired parameter without having to set all the others each time. We also recommend deselecting the *Store Image Output* option during the testing phase, in order to rapidly view the graphic result and save memory space on the disk.

***

 - <sup name="f1">1</sup> Bingham, C. (1974). An antipodally symmetric distribution on the sphere. The Annals of Statistics, 1201-1225. [↩](#a1)
 - <sup name="f2">2</sup> Fisher, N. I., Lewis, T., & Embleton, B. J. (1993). Statistical analysis of spherical data. Cambridge university press. [↩](#a2)
 - <sup name="f3">3</sup> MacQueen, J. (1967). Some methods for classification and analysis of multivariate observations. In Proceedings of the fifth Berkeley symposium on mathematical statistics and probability (Vol. 1, No. 14, pp. 281-297). [↩](#a3)

![image](https://github.com/user-attachments/assets/2e78d961-8f7d-4d7d-a5bd-7cc167850c8b)

