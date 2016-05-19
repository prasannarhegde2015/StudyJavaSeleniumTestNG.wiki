I Did quite a bit of research on how to locate ExtJs controls reliably Using relative Xpath was one of option
with Selenium Also **SLI global  solutions** came with a UFT Addin for ExtJS Controls but this was not detecting objects correctly
on one of Ext JS application tested
Then it was finally discovered that ExtJS itself can be used to detect controls natively making use of JavaScript
ExtJs methods can  be intellisened on ExJS web applications on Google Chrome browser using Developer Tools -->Console

We can get ExtJs "Ext.ComponentQuery.query("combobox")  to get collection of all comboboxes on web page

The detailed usage of code is shown in code attached on this repository: [Link](https://github.com/prasannarhegde2015/StudyJavaSeleniumTestNG/blob/master/CalcTestAndroid/src/Android/Extjsjquery.java)
