Creating POCO MSI & NuGet packages for Windows is quite simple, thanks to Gradle and its Groovy DSL.
Generally, the following steps have to be performed in order to create a MSI and a NuGet package.
In the following we assume that the release is being created from the GitHub develop branch.

## 1. Install the Oracle JDK 1.8
Gradle itself is a large Java application that needs the Oracle JDK 1.8 to run.

## 2. Customize the gradle.properties file
The gradle.properties defines various software's variable which need to be customized to match your private
environment. Above each software's variable is defined a URL from where to download the tool. All softwares should be downloaded and installed to run the Gradle build, and variables customized so far.

## 3. Very small little hack: pocomsg.h
The Poco's Gradle defines 2 Poco specific plugins
1. The CppUnitTest plugin used to build and lauch the unit test suites
2. The WindowsMessageCompiler plugin used to compile the pocomsg.mc file
Unfortunatly, the latest does not work. This little hack is to copy an existing `Foundation/src/pocomsg.h` to your `<poco>/Foundation/src/pocomsg.h` to compile Foundation without any error.

## 5. Build the Poco binaries
At your `<poco>` directory, execute: `gradle\bin\gradle poco`

## 6. Build the Poco testsuites
At your `<poco>` directory, execute: `gradle\bin\gradle testsuite`

## 7. Build the Poco samples
At your `<poco>` directory, execute: `gradle\bin\gradle sample`

## 8. Discover the Poco testsuites
At your `<poco>` directory, execute: `gradle\bin\gradle check

## 9. Run the Poco testsuites
At your `<poco>` directory, execute: `gradle\bin\gradle check -Ptest=-all`

## 10. Discover a Poco testsuite
At your `<poco>` directory, execute: `gradle\bin\gradle Zip:testsuite:check

## 11. Run a Poco testsuite
At your `<poco>` directory, execute: `gradle\bin\gradle Zip:testsuite:check -Ptest=-all`

## 12. Run a Poco single unittest
At your `<poco>` directory, execute: `gradle\bin\gradle Zip:testsuite:check -Ptest=testSingleFile`

## 13. Cover Poco 
At your `<poco>` directory, execute: `gradle\bin\gradle coverage`

## 14. Build the MSI & NuGet package of Poco in one command
At your `<poco>` directory, execute: `gradle\bin\gradle packaging`