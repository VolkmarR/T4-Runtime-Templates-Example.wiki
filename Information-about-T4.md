# Some information about T4

## What is T4?

* T4 stands for Text Template Transformation Toolkit
* It's part of Microsoft Visual Studio since 2008 
* It can be used to generate text files

## Why use T4

* It's build in Visual Studio. No need to install anything
* The syntax looks very familiar, if you ever used asp.net
* You can use you use c# or vb to code the logic
* You can use the full power of the .net framework

## Designtime Templates

* Uses Custom Tool TextTemplatingFileGenerator
* Running the custom tool creates the Textfile

## Runtime Templates 

* Uses Custom Tool TextTemplatingFilePreprocessor
* Running the custom tool creates a class that can be used to generate the Textfile at Runtime

## More information about T4

Here are some useful links:

[A blogpost of Scott Hanselman](http://www.hanselman.com/blog/T4TextTemplateTransformationToolkitCodeGenerationBestKeptVisualStudioSecret.aspx) 

[MSDN]
(https://msdn.microsoft.com/en-us/library/bb126445.aspx)
