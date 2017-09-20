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
The database with all the users and the recommender system is deployed on the web server and communicates to the computational server through a transmission control protocol. In this communication portal the information returned by the segmentation and optical character recognition is  
The web application is deployed on the Desktop web browser and communicates
