ArcStereoNet's tools require as input the following information:
 - Azimuth angle (both *Stereoplots* tool and *Rose Diagrams* tool)
 - Dip angle (only *Stereoplots* tool)
 - Sampling method (only *Stereoplots tool*)
 - Feature type (both *Stereoplots* tool and *Rose Diagrams* tool)

These must be stored in different fields within the attribute table of your **input shapefile**. The tools can automatically fill the required inputs if such fields are renamed as follows (not case sensitive):
 * *Azimuth* – here azimuthal values (i.e., direction, dip direction or trend) must be stored as numeric values.
 * *Dip Angle* or *Dip_Angle* – here inclination values (i.e., dip or plunge) must be stored as numeric values.
 * *Method* – here data format must be specified as text values, choosing from "RHR", "DD" and "TP" (must be written in uppercases), indicating, respectively, the following conventional sampling methods: *Right Hand Rule*, *Dip Direction/Dip* and *Trend-Plunge*.
 * *Type* – here the feature type should be specified as text values (e.g. "Main Foliation", "Fault", "Bedding", etc.). This information is not mandatory, though highly recommended. It is functional for the plot legend and guides the algorithm to a correct grouping and graphical representation of the different types of data.

You may also populate with such information a tabular data file and then import it as a new vector layer in ArcGIS; each column will be parsed as a different field. If the fields are not renamed as suggested above, it is still possible to select manually the corresponding ones within the tools interface. Extra fields can be added to the attribute table according to your requirements and preferences.
> [!TIP]
> If you have an active selection of some features in your input data, the tools will only process those!