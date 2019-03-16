# Changelog of tcmj-pug-enums

## Version 1.3.6 (current development version)
* tbd

## Version 1.3.5
* MetaDataExtractor overworked (regexified)
* Do not override existing files (Option) #37. Instead maven clean plugin should be used

## Version 1.3.4 
* change default lifecycle phase to GENERATE_SOURCES
* rename sourceDirectory to outputDirectory (deprecated the old one)
* maven will be informed to use our outputDirectory during plugin execution
* some minor changes in logging output

## Version 1.3.3 
* added some missing files which made previous version not useable

## Version 1.3.2 <does not work due to missing files>
* Issue #10 Fix File Encoding Issues when writing java files
* Route all slf4j loggings to the maven logger
* New NamingStrategies: removeCommas, aToZandNumbersOnly
* Fixed a file not found issue when starting from a maven parent project
* Improved loading of source url when using maven-plugin


## Version 1.3.1 
* Removed withClassname from Fluent API - it should be set on the ClassBuilder instead
* It is also possible to set the classname via the dataprovider as an alternative way
* New property in the maven plugin 'keepFirstRow' to not skip record number one (see Example 7)
* New property 'valuesToSkip' implemented which can be filled via constant names or row numbers .this closes #22
* Implemented to create static get method via the API
* Many improvements, fixes ...


## Version 1.2.9.15
* Support for NamingStrategies in the maven plugin for constants and fields


## Version 1.2.7.15
* Bugfix: URLHtmlDataProvider Subcolumns must be ordered #15
* Refactor: ExportOptions architecture changed #8
* Refactor: CleanUp Fluent API #9


## Version 1.2.7.1
* Feature: Override Subfield Names #3
* Cosmetic: Change system parameter names #4
* Maven plugin does not work without subfields #5
* Ability to define javadoc on class level in maven-plugin #6


## Version 1.2.6.15
* First Release Version with a working version of all modules.
