# Peer Review 

We peer reviewed team [Automated test generator for Estonian language](https://gitlab.com/nimeotsingul/automatedtestgenerator/-/wikis/home).

1. Code Review
     1. The naming convention of variables is not uniform, sometimes words are separated with underscore but sometimes not. Same thing in methods but fewer instances of that inconsistency in method names.
     1. Lots of debugging print()-s commented, which is not really a problem, especially since development is still going on, but maybe once the project is done, remove those as it makes code more difficult to read. Example:

           ![image6](https://user-images.githubusercontent.com/44437548/99910930-b039f800-2cf9-11eb-91e8-04e48b94c76a.png)
     1. Maybe all the different example .txt files could be put into a folder/directory? This would make the project structure a bit more compact.
     1. Just something I noticed in the CI yml file, but is there a reason why the CI uses python 3.6 but in the guide it is specified to use python 3.7? 
     1. Overall well commented and structured code, but more commenting in some files would definitely not hurt! Also, some comments are in English and some in Estonian, that might be something to standardize. 
1. Installation Test:
     1. I know that it’s already a task, but an english version of the guide could be a good thing to add as well.
     1. The installation seems to work, but when running your example CLI command (python cligenerator.py test.txt V None None None None False), I get the following error:

           ![image3](https://user-images.githubusercontent.com/44437548/99910991-19217000-2cfa-11eb-98b4-b66f7155b0f5.png)

        I may have missed something but it seems like there is no information about the h5ptests directory. After manually creating that directory it works though.

     1. Something else to keep in mind, if I were to generate some new tests using the CLI, it overwrites any previous tests. Example:

           ![image4](https://user-images.githubusercontent.com/44437548/99911029-5685fd80-2cfa-11eb-85c1-81952b9e7aff.png)

        Maybe it is meant like this, but I think it would be more useful if upon using the command twice it would keep any previous tests and save as new files. (so the output for the second command would start with test_1_2.h5p instead of test_1_1.h5p). 

1. Acceptance Test
     1. [First use case](https://gitlab.com/nimeotsingul/automatedtestgenerator/-/wikis/Use-cases#uc-1-generating-tests-using-the-local-generator) worked after adding the needed directory.
     1. [Second use case](https://gitlab.com/nimeotsingul/automatedtestgenerator/-/wikis/Use-cases#uc-2-generating-tests-with-the-web-based-generator)  also works as described.
     1. Regarding the [3rd](https://gitlab.com/nimeotsingul/automatedtestgenerator/-/wikis/Use-cases#uc-3-publishing-tests-via-the-web-based-generator) and [4th](https://gitlab.com/nimeotsingul/automatedtestgenerator/-/wikis/Use-cases#uc-4-publishing-tests-manually) use cases, I was a bit confused by what the “drupal website” exactly means, but upon looking into the related issue in the tracker it seems like this is under development at the moment.
     1. The [fifth use case](https://gitlab.com/nimeotsingul/automatedtestgenerator/-/wikis/Use-cases#uc-5-generating-multiple-tests) works as intended. 

