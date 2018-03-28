# [MavenPlugin] Usage Example 02

## Description
* We want to extract country codes from wikipedia [URL](https://en.wikipedia.org/wiki/ISO_3166-1)
* We use a CSS selector to locate to the table we want 
** if the css selector selects a specific value in the table it also works because the code goes up until a table has been found
* We want to use column 1 to be used as our enum constant names.
* We also want the data of column 2,3, and 4 stored as additional fields.

## pom.xml
    <build>
        <plugins>
            <plugin>
                <groupId>com.tcmj.plugins</groupId>
                <artifactId>pug-enum-maven-plugin</artifactId>
                <version>LATEST_VERSION</version>
                <configuration>
                    <className>com.tcmj.html.test.MyCountriesEnum2</className>
                    <sourceDirectory>target/generated-test-sources/project-to-test</sourceDirectory>
                    <url>https://en.wikipedia.org/wiki/ISO_3166-1</url>
                    <tableCssSelector>[title=Afghanistan]</tableCssSelector>
                    <constantColumn>1</constantColumn>
                    <subDataColumns>
                        <value>2</value>
                        <value>3</value>
                        <value>4</value>
                    </subDataColumns>
                </configuration>
            </plugin>
        </plugins>
    </build>

	
## Output :

    package com.tcmj.html.test;

    /** <div>Data has been fetched from 'https://en.wikipedia.org/wiki/ISO_3166-1'.</div> */
    public enum MyCountriesEnum2 {
       AFGHANISTAN("AF", "AFG", "004"),
       ALAND_ISLANDS_("AX", "ALA", "248"),
       ALBANIA("AL", "ALB", "008"),
       ALGERIA("DZ", "DZA", "012"),
       AMERICAN_SAMOA("AS", "ASM", "016"),
       ...
	   WESTERN_SAHARA("EH", "ESH", "732"),
       YEMEN("YE", "YEM", "887"),
       ZAMBIA("ZM", "ZMB", "894"),
       ZIMBABWE("ZW", "ZWE", "716");

       private final String alpha2Code;
       private final String alpha3Code;
       private final String numericCode;

       MyCountriesEnum2(String alpha2Code, String alpha3Code, String numericCode) {
         this.alpha2Code = alpha2Code;
         this.alpha3Code = alpha3Code;
         this.numericCode = numericCode;
       }
       public String getAlpha2code() {
         return this.alpha2Code;
       }
       public String getAlpha3code() {
         return this.alpha3Code;
       }
       public String getNumericCode() {
         return this.numericCode;
       }
    }


## Testcases can be found at:
* https://github.com/tcmj/tcmj-pug-enums/blob/master/maven-plugin/src/test/java/com/tcmj/pug/enums/mvn/GenerateEnumHtmlMojoTest.java

* https://github.com/tcmj/tcmj-pug-enums/blob/master/maven-plugin/src/test/resources/projects/html2/pom.xml
 