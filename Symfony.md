# Symfony Class 
Class creates instance of Symfony Kernel, useful for use its kernel in existing subprogram.

## Case study
I had existing web application which is during refactorysation. Some parts of app was moving to Symfony but It still needs to be working before finishing migration.
For some methods the best solution was reuse Symfony services and repositories, so I created Kernel instance and decorated it.

It's one of some solutions for "_using Symfony outside of Symfony_" :)