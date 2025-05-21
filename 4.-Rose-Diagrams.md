The following screenshot shows the *Rose Diagrams* tool layout. A detailed description for each parameter is provided below. Green dots indicate required parameters.
> [!NOTE]
> While this screenshot is taken from *ArcStereoNet* basic version, the same parameters are available for *ArcStereoNet Pro* version.

<p>
  <img height="850" src="https://github.com/user-attachments/assets/1f252494-316e-4417-a9b3-4271e888a56a">
</p>

 - **(A) Oriented dataset input parameter**\
A shapefile is required: point, line and polygon feature types are supported.

 - **(B) *Azimuth* and *Type* fields input parameters**\
If the user has formatted the shapefile fields names as recommended (see [Preparing Your Data](https://github.com/albdag/ArcStereoNet/wiki/Preparing-Your-Data)), these parameters will be automatically filled, otherwise they can be selected manually through the drop-down menus.

 - **(C) Plotting data Value Table**\
The feature types can be added through the drop-down menu. For each feature, the user can specify the bar colour and whether to show the mean vectors or not, with a determined number of clusters and azimuth tolerance (Value Table columns).

 - **(D) Output image settings**\
By unchecking the *Store Image Output* checkbox, the user can prompt the tool to save a temporary output image file and automatically open it after the tool execution. Otherwise, the output image file path can be specified in the *Output Image* parameter box. The image DPI value can be set through the parameter below.

 - **(E) Plot customisation sub-menu (expanded)**\
The following parameters can be set (from top to bottom):
    - The title label that will appear in the final plot (if not specified, it will be the name of the shapefile).
    - Whether to enable or disable the appearance of the polar grid, the legend, and the number of plotted data.
    - The spacing (in degrees) of the tick marks surrounding the diagram.
    - The orientation of the radial scale (in degrees from N).
    - The grid spacing (i.e., spacing of the radial scale).

 - **(F) Plotting options sub-menu (expanded).**\
If the *Mirrored behaviour* option is checked, a specular rose diagram will be generated. A warning message popups if the azimuthal dataset spreads more than 180°.\
If the *Weighted Rose Diagram* option is selected, the below *Weight Field* parameter enables and must be filled with a field of the input shapefile storing weight data. A warning message will appear if one or more weights are negative values.\
The *Write Log File* option can be checked to prompt the tool to compile a text file storing statistical information concerning the plotted data. If *Store Image Output* **(D)** is not enabled, a temporary log file will be created and automatically opened together with the image. Otherwise, the log file will be saved in the same output directory selected for the image.

***

![image](https://github.com/user-attachments/assets/d16a1501-f3ee-4ade-847c-6193435fd504)