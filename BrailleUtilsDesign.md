# Design #
The software should be:
  * Small
  * Extensible
  * Platform independent
  * Independent from third party libraries
  * Informative enough to build user friendly user interfaces on
  * Runnable as a Jar-file

Code written for this project must work under Java 7.

## XSLT and XPath ##
Some operations are best handled using XSLT and XPath. Where these technologies have been used, only the versions directly supported by Java has been used, i.e.
  * XSLT 1.0
  * XPath 1.0

Note that care must be taken not to use XSLT 2.0, since it is readily available in the coding environment. Saxon 8 is used for the validation functionality, but should not be used elsewhere.

## Jar Libraries ##
The goal to avoid using additional libraries if possible has been successful, except in validation and testing. Therefore, in order to use the PEF validator, the following libraries must be included in the class path:
  * isorelax.jar
  * jing.jar
  * saxon8.jar
  * xercesImpl.jar
  * xml-apis.jar

To run unit tests using Ant, "junit-4.4.jar" must be in the class path.

_If validation is not needed, no jar-files have to be included in the distribution._
