# Welcome to the COMS3009-ProperNotifier wiki!

This project is for COMS3009, Software Design, at the University of the Witwatersrand

The focus is to design a system with which students could photograph their class notes, upload those photos to a cloud platform and have an OCR and layout recognition algorithm generate a latex version of those notes. They then could edit that latex as they see fit and sell their notes to other interested students through a note marketplace. Students could search for notes that they need as well as having a recommender system suggest notes related to their courses and interests while taking into account author ratings and reputations.

The key non-functional requirements for this project are:
* Scalability 
* Ease of use (usability)
* Robustness (reliability)
* Deployment
* Agility (the ability to respond quickly to a constantly changing environment.)

The architectural pattern of our system is a mixture of an event-driven and micro-service architecture because,we created a website it follows naturally that the system designed has an aspect of being an even-driven architecture.

To create a micro-service system it is easy to develop when considering each section of the system as a module. We view the entire system as a collection of modules that work independently but, create one big system. In the creation of the system we were not too concerned about the speed performance but, on the points mentioned above.   

Team: Mamello Maseko (@Mellow-Mimz), Meriam Elabor (@1076589), Phoshoko Ernest(@1114422), Mahlekenyane Tseole(@Mahlekenyane) and Tau Merand(@TauMerand)

# High level architecture layout overview:
* ## Component Diagram:
![](https://github.com/ProperNotifier/coms3009-propernotifier/blob/StarUML/ComponentDiagram1.png)

**Component diagram explanation:**

The diagram consists of the Webapp which will be hosted on the web browser. Business Logic which will control how things communicate with one another based on what we hold as priority(i.e performance). It communicates with the recommender system through the interface irecommend to post on the app all the notes it recommends. This is done through the SQL interface which connects the user database to the recommender system thus making the recommended notes user specific. From the py_func interface we get the results in pyOCR retrieved from the segmentation which uses the sk_image and sk_learn libraries, the resulting text obtained by OCR through the REC interface which will be communicated to the Latex Generator to generate the latex document through the interface Lat_Gen. These latex files will be stored on the file database through DB API. These documents will be made available to the user through the business logic which communicates via the node.js interface.

* ## Sequence Diagrams:
* ### Log-in Sequence Diagram:
![](https://github.com/ProperNotifier/coms3009-propernotifier/blob/StarUML/LogIn%20SequenceDiagram.png)

* ### Web-application upload sequence diagram:
![](https://github.com/ProperNotifier/coms3009-propernotifier/blob/StarUML/WebApp%20Upload%20Sequence%20diagram1.png)

* ### Web-application read, delete and edit sequence diagram:
![](https://github.com/ProperNotifier/coms3009-propernotifier/blob/StarUML/WebApp%20Read%20and%20Edit%20Sequence%20diagram.png)

* ### Market place sequence diagram:
![](https://github.com/ProperNotifier/coms3009-propernotifier/blob/StarUML/Market%20Place%20SequenceDiagram.png)

**Sequence diagrams explanation:**

The sequence diagram give an overview how process work and how they are connected. As a new user, you can sign-up to become an authenticated user via an email notification and login to use Noted anytime. You can use the application to create, read, edit, delete and buy notes. To create notes, you upload an image and the business logic calls PyOCR to perform segmentation and recognition(OCR) and generates a latex file and pdf document which get stored. To read you notes, you can either read the latex or pdf document. You can edit notes either when you have just uploaded the image or through the latex file. In order to delete notes, it can be done when editing the latex file. To buy notes, the user can find the available books on the store page and simply purchase it buy clicking on it.

* ### Deployment Diagram:
![](https://github.com/ProperNotifier/coms3009-propernotifier/blob/StarUML/DeploymentDiagram1.png)

**Deployment diagram explanation:**

The web server will be used to deploy the database storing all the basic user information(i.e login details, sign up details), the recommender system which will recommend notes to users based on their interests(i.e authors,courses, etc...) and the business logic which is the manner in which we communicate with node.js. This communicates to the computational server through TCP/ip. The computational server will be handling the computing of segmentation on the given image and sending to OCR and pyOCR which is a service that gets all recognized texts. This communicates to the file server through TCP/ip. Once segmentation and OCR is done then on the file server a latex form of the text will generated. The file server will be handling/storing all the pdf or latex files that have been generated. The web application can be deployed on the users computer web browser or mobile web browser.

* ## UML diagram of database structure:
![](https://github.com/ProperNotifier/coms3009-propernotifier/blob/StarUML/noted_UML.png)

**UML diagram explanation:**

Each authenticated user can have none or multiple books. Each book that a user can put up multiple books on the market to be sold or previewed by other users. Each book that the user owns can be rated by multiple users using the web-application.
