In many cases, users may wish to de-identify raw data so that it cannot be linked back to the imaging subject. This is done using the XSL (more commonly) or XML files. 

The XML schema which defines the MRD format is translated into a vendor-specific MRD XML using a sequence specific style sheet (XSL). Either the XML or XSL files can be modified to deidentify data during conversion from vendor raw data into MRD. In other words, the Parameter Map used to convert to vendor format to MRD format controls the patient identification fields. 

Here is an example of the patient fields from IsmrmrdParameterMap.xml:
![](/Users/campbellae/Desktop/Screen Shot 2018-10-23 at 11.48.00 AM.png)

The XML and XSL files can be specified during data conversion. It is the responsibility of the user to exclude parameters for subject deidentification. Deidentification of the resulting MRD data sets can be confirmed by reading the header into HDFView, Python or Matlab. 

Examples of subject information conversion from three vendors are shown below. 

## Siemens_to_ISMRMRD: 
From IsmrmrdParameterMap_Siemens.xsl – in this case, the subject information section is commented out. 
/Users/campbellae/Desktop/Screen Shot 2018-10-23 at 11.26.36 AM.png

## GE_to_ISMRMRD:
From default.xsl
/Users/campbellae/Desktop/Screen Shot 2018-10-23 at 11.49.39 AM.png

## Philips_to_ISMRMRD:
From IsmrmrdPhilips.xsl
/Users/campbellae/Desktop/Screen Shot 2018-10-23 at 11.58.31 AM.png