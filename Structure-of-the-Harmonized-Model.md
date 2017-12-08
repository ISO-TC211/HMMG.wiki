This page describes the structure of the Harmonized Model. The described structure shall also be used for new standard projects. 

See also the [ISO/TC211 Wiki on best practices for modelling geographic information in UML](https://github.com/ISO-TC211/UML-Best-Practices/wiki) for articles describing best practices for modelling geographic information in UML

## Package structure
The Harmonized Model is organized with a main package "ISO TC211" and one subpackage for each standard (i.e. "ISO 19115 All"). Within each of these subpackages, there is one package for each version and part of the standard:
![Model structure](https://github.com/ISO-TC211/HMMG/blob/master/WikiIllustrations/EA_HM_Structure.png)

## Package names
The subpackages are and shall alway be named with a specific structure: 
> ISO "project-number"-[part-number]:"published-year" "name"

* Project number: e.g. "**19115**"
* Part number: e.g. "**1**". Leave blank if there is only one part.
* Published year: the year the standard was (_or is expected to be_) published, e.g "**2014**"
* Name: The name of the standard, preferably a short version if the full name is very long. e.g. "**Metadata -  Fundamentals**"
* Complete example: "**ISO 19115-1:2014 Metadata - Fundamentals**" and "**ISO 19110:2005 Methodology for feature cataloguing**" 

## XMI File Names
Each package in the Harmonized Model is version [controlled in SVN through an XMI file](https://github.com/ISO-TC211/HMMG/wiki/About-Subversion-and-Enterprise-Architect#the-harmonized-model-in-svn). New XMI file shall also have a specific structure: 
> ISO"project-number"_[part-number]_"published-year".xmi

e.g "**ISO19115_1_2014.xmi**"
(Older files have various versions of this structure).

###Modelling
ISO/TC211 models shall be modelled according to [ISO/TC211 Best Practices for modelling geographic information in UML](https://github.com/ISO-TC211/UML-Best-Practices/wiki).
