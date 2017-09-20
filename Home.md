# Welcome to the COMS3009-ProperNotifier wiki!

This project is for COMS3009, Software Design, at the University of the Witwatersrand

The focus is to design a system with which students could photograph their class notes, upload those photos to a cloud platform and have an OCR and layout recognition algorithm generate a latex version of those notes. They then could edit that latex as they see fit and sell their notes to other interested students through a note marketplace. Students could search for notes that they need as well as having a recommender system suggest notes related to their courses and interests while taking into account author ratings and reputations.

Team: Mamello Maseko (@Mellow-Mimz), Meriam Elabor (@1076589), Phoshoko Ernest(@1114422), Mahlekenyane Tseole(@Mahlekenyane) and Tau Merand(@TauMerand)

## High level architecture layout overview:
* ### Component Diagram:
![](https://github.com/ProperNotifier/coms3009-propernotifier/blob/StarUML/ComponentDiagram1.png)

Component diagram explanation:
* ### Class Diagram:
Class diagram explanation:

* ### Deployment Diagram:
![](https://github.com/ProperNotifier/coms3009-propernotifier/blob/StarUML/DeploymentDiagram1.png)

Deployment diagram explanation:
The web server will be used to deploy the database storing all the basic user information(i.e login details, signup details), the recommender system which will recommend notes to users based on their interests(i.e authors,courses, etc...) and the business logic which is the manner in which we communicate with node.js. This communicates to the computational server through TCP/ip. The computational server will be handling the computing of segmentation on the given image and sending to OCR and pyOCR to get all recognized texts. This communicates to the file server through TCP/ip. Once segmentation and OCR is done then on the file server a latex form of the text will generated. The file server will be handling/storing all the pdf or latex files that have been generated. The web application can be deployed on the users computer web browser or mobile web browser.