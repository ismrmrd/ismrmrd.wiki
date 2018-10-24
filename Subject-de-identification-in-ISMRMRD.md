In many cases, users may wish to de-identify raw data so that it cannot be linked back to the imaging subject. This is done using the XSL (more commonly) or XML files. 

The XML schema which defines the MRD format is translated into a vendor-specific MRD XML using a sequence specific style sheet (XSL). Either the XML or XSL files can be modified to deidentify data during conversion from vendor raw data into MRD. In other words, the Parameter Map used to convert to vendor format to MRD format controls the patient identification fields. 

The XML and XSL files can be specified during data conversion. It is the responsibility of the user to exclude specific parameters for subject deidentification. Deidentification of the resulting MRD data sets can be confirmed by reading the header into HDFView, Python or Matlab. 

Examples of subject information from three vendors can be found three vendor converters: 
### ## Siemens - https://github.com/ismrmrd/siemens_to_ismrmrd/blob/master/parameter_maps/IsmrmrdParameterMap_Siemens.xsl (in this case, the subject information section is commented out)
### ## GE - https://github.com/ismrmrd/ge_to_ismrmrd/blob/master/src/config/default.xsl
### Philips - https://github.com/ismrmrd/philips_to_ismrmrd/blob/master/IsmrmrdPhilips.xsl