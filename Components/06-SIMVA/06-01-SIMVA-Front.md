## 06.01. SIMVA Front 

Simva frontend is used to manage studies, groups, activities, etc.
It use a backend to manage the session cookie and give a routing structure.
It is accessible at https://external.test/.

![Screenshot](img/06-SIMVA.png?raw=true "SIMVA")

Simva-front is "almost" a SPA (Single Page Application), as it gets the data to populate its content from simva-api.

All activities have an associated painter that extracts data specific to each activity type and generates a unique visualization to represent the activity status.

SIMVA plataform is composed of : 
#### 06.01.01. User and group management system
It is a system for flexible user management, including participants and administrators.
A unified access point requiring authentication and authorization, focusing on the anonymization of participants, as well as the creation and reuse of groups. Two specific functionalities are included: 
* creation of users with anonymous identifiers to comply with the European privacy and data protection regulation GDPR,
* downloading a printable PDF with the anonymization codes to facilitate the development of the face-to-face experimental session. 

![Screenshot](img/06-SIMVA-UserManagement.png?raw=true "SIMVA User Management")

This capture present the user and group management system in Simva (B), showing the built-in capabilities for creating batches of pseudo-anonymized users with a simple form (A), along with a printable PDF representing the group created (C). 

## 06.01.02. Activity system. 
The activities represent the tasks to be performed in the evaluation stages, and may include games, quizzes, or online activities. Activities need to automate and simplify the configuration of those external tools that are necessary, with an architecture that separates the functionality of each activity from the core of the tool. This allows the behavior of the studies to be better adapted to the component activities and their individual requirements, which improves the capabilities and facilitates the use of the tool for researchers. 
The system of activities must include the following mandatory activities: 
1. Gameplay activity, which is the core of the experiment, directs the user to the game, enables automatic panels for the teacher to exploit Game Learning Analytics and provides a data store (in xAPI vocabulary, a Learning Record Store - LRS) for the serious game where to store the traces. 
Parameters : 
    * trace_storage: Enables minio storage (true/false)
    * realtime: Enables RAGE Analytics - Consumes Analytics Realtime API and uses it as a wrapper (True/false).
    * backup: Save traces in mongodb (True/false).
    * game_uri: 

2. Survey Activity, which manages surveys and handles LimeSurvey, performing deployment, participant management, status control and obtaining responses automatically.
Parameters : 
    * rawsurvey: uses a plain text lss file and imports it into limesurvey
    * copysurvey: Use the identifier of a survey to copy it without the need to use lss.

3. Online activity, which is controlled manually by the researcher, allowing the validation of other types of educational resources such as online presentations or videos with lessons to be validated.
Parameters : 
    * user_managed : uses to determine if the learner can self-determine the completeness of the activity.

4. Package activities: allows the management of packaged games through standards and their storage in Simva. This type of activity has required additional development given the number of existing packaging standards mentioned in the state of the art and their different support and implementation by third parties. Currently, IMS CP or CMI-5 support has been implemented. This activity arises from the need to find a place to store the serious game in order to distribute it as a standard package. These types of standards allow Simva to distribute the games, authenticate their access, as well as provide student data to the game, in addition to enabling GLA by providing means to add the configuration of an analytics storage (LRS). 
Parameters : 


5. Activities with external tools: allows the inclusion of other types of external tools or platforms such as LMS, or external virtual campuses, where a course to be validated can be developed. Unlike package activities, this activity between autonomous tools requires that both tools support interoperability (e.g. LTI) and exchange the necessary security keys beforehand. In this way users can make the transition without losing their authentication, as well as send status and results of the activities in a secure way. This activity encompasses all this functionality, allowing to manage external tools, add new ones, and link the activity with an activity belonging to the external tool. 
Parameters : 


6. Ad-hoc default activity: This activity is designed to provide researchers who do not have any in-game resources or interactive tools to generate analytics, do not have a tracker to track, or do not implement the xAPI standard, a place in Simva to communicate with web requests to add plain text results, and mark the activity as completed. 
Parameters : 



![Screenshot](img/06-SIMVA-ActivitiesManagement.png?raw=true "SIMVA Activity Management")

This screenshot represent activities implemented in Simva, including: LimeSurvey activity for surveys, Gameplay activity for playing the game, Manual activity where the researcher manually dials, plus the LTI activity that connects to an external tool. 

## 06.01.03. System for managing studies
The studies encompass the management and implementation of the experimental design, which include different tests branchs (e.g. control group, A/B testing), and are constructed using as basic blocks the different activities that compose it. This system also allows the organization of study participants to be managed, including a system that allows participants to be assigned to the different study branchs (randomly or in some other way considered by the researcher). 

![Screenshot](img/06-SIMVA-StudyManagement.png?raw=true "SIMVA Study Management")

This SIMVA screenshot show the studios interface with two different survey branches, one with gameplay only and one with pre-post surveys. 

## 06.01.04. Study experiment

With the activities developed, it is straightforward to replicate the experimental design using SurveyManager, focusing on using a pre-survey, game session, and post-survey. The next figure shows a screenshot of a running experiment, including links to access the results of all the activities. The screenshot shows different colors, green, reddish and yellow, which help to easily identify the status of the experiment. In this way it is easy to graphically detect where there are problems and help participants who require it. 

![Screenshot](img/06-SIMVA-StudyInProgress.png?raw=true "SIMVA Teacher view")

This screenshot from Simva shows the studios interface with two different survey branches, one with gameplay only and one with pre-post surveys. 

With everything defined, it is necessary to provide tools to guide the participants through the flow of the study, allowing to control its status, limiting the participants to prevent them from performing activities ahead of time without completing the previous ones. This system includes an API where the different services consult and use the plan generated by Simva, as well as a Web interface that, with a participation link and a token, allows the whole experiment to be executed through a browser. 

This figure shows the data-science processing using Simva and T-Mon, a project that allows running the default visualisation developed in Jupyter Notebook.

![Screenshot](img/06-SIMVA-StudentView.png?raw=true "SIMVA Student View")

Simva is running a study for participant "o57j" where it first performs the pre-survey, and then performs the game session. The transition between activities is made automatically by the planner when it identifies that the activities have been completed.

## 06.01.05. Connexion with data science system

Another great advantage of this architecture is that it can be easily connected to other external systems. For example, it is possible to connect it and export the data to be analyzed with generic data science tools such as Jupyter Notebooks . This has made it possible to connect it with another system developed in the e-UCM group called T-Mon (system available in the GitHub repository: https://github.com/e-ucm/t-mon). The TxMon project was developed to provide a simple analysis of the information collected from analytics to researchers who do not want to use Realtime and RAGE Analytics. It offers a set of analyses similar to those presented and developed using the default LAM. But in this case the analysis of the traces is performed externally in Jupyter Notebooks, on demand and with full control of the data analysts who can include new analyses or modify existing ones without relying on Simva. The next figure presents the Simva exploitation process using TxMon, including authorization and access to game logs, as well as the interactions of both projects.

![Screenshot](img/06-SIMVA-T-mon-connection.png?raw=true "SIMVA T-mon connexion")

This figure shows the data-science processing using Simva and T-Mon, a project that allows running the default visualisation developed in Jupyter Notebook.