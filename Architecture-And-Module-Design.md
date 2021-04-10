
# Design Document

## For The G-ScalE Mini-Game Battery Project

Version 0.1.25  
Prepared by Team Ludus  
[Alice Ip](@ipa1) - 400078727  
[Jack Buckley](@bucklj4) -  400144747  
[Meijing Li](@lim147) - 400110713  
[Shuo He](@hes11) - 400023520  
[Yunfei Yang](@yangy113) - 400049426  
Instructor: [Dr. Jacques Carette](@carette)  
Course: [COMPSCI 4ZP6: Capstone Project](https://www.cas.mcmaster.ca/~carette/CS4ZP6/2020_21/index.html)  
Date: 2020-11-09   


Table of Contents
=================
[[_TOC_]]    

## 1. Likely Changes

<!--
These are the things that might change in the future, either during your implementation, or in some potential future life for your project. Common items here are a) data representation, b) behaviour, c) hardware specifics, d) configuration, e) security requirements. There are, of course, many more categories, the above are just for illustration. The rationale should trace back to the SRS (hopefully with explicit links).
-->


The following is a list of software aspects for which our product anticipates possible change in the future:

* Mini-game compatibility with alternative hardware interface devices
    - One of the requirements of our product is to have the option to take in game input using various external devices, as necessary for the measurement of target cognitive abilities. Team Ludus was assigned the task of designing mini-games with the input of just the keyboard and mouse([SRS AVL-3](Software Requirements Specification#334-availability)). However, as can be seen by the list of identified [cognitive](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#1211-list-of-lower-order-cognitive-abilities-for-player-model) and [motor abilities](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#1212-fine-motor-actions-divided-by-body-parts), there still remain a large number of identified key motor abilities that require other interface devices to gather data. For example, the shaking motor ability requires the user to move or sway the input hardware using the wrist. For obvious reasons, the keyboard is unable to detect such a movement and, as a result, cannot be used to measure this motor ability. Instead, a hand-held game controller such as a Wii remote that has movement detection hardware/software that is capable of detecting wrist-shaking movements should be used for this specific motor ability measurement. As well, test results for two different hardware interface devices for the same motor ability measurement can be analyzed for differences in performance that may be related to the interface device itself. Other examples of hardware interface devices include Android and other smartphone devices, general game controllers, and VR headsets.
    
* User interface 
    - Possible changes include visual/interface elements and instructional elements that are related to the user experience of the product. Such elements include Unity assets, bitmaps, and typography. Requirements such as those pertaining to [ease of use](Software Requirements Specification#ease-of-use-requirements), [learning](Software Requirements Specification#learning-requirements), and [usability](Software Requirements Specification#understandability-and-politeness-requirements) are verified through formal usability testing and beta testing with external users. As a result, feedback related to necessary user interface changes will not be known until a later time and so these elements may undergo significant changes during project implementation. Examples of changes  include aspects such as the format, breadth, and quantity of instructions or guidance that the subject requires in order to understand and navigate through each mini-game.

* Cognitive/motor ability analysis functions
    - The field of cognitive psychology is a popular and intricate subject of research. As use of technology is further integrated within our society, human-computer interaction in relation to cognitive psychology may reveal new measurement methods and relations between cognitive abilities that can be applied to the analysis of cognitive/motor abilities in our product. It is necessary to update our product in order to ensure that it provides relevant and accurate information. Changes to the application resulting from novel measurement techniques or advancements in the domain of cognitive psychology allow us to comply with our reliability requirement which mandates that [we measure cognitive and motor abilities in an objective manner that conforms with existing and accepted best practices for measurement](Software Requirements Specification#333-reliability).
    - As we are implementing the software, we will begin to understand the technicalities of cognitive ability measurement and interfacing on a more deeper level, and can fine-tune our software to ensure that mini-game parameters allow the mini-game to be reasonably feasible for the purposes of measuring the cognitive ability. For example if a majority of players receive a low score, the mini-game may need to be adjusted to be "easier", by modifying parameters so that small changes in ability level can be detected, evaluated, and compared.

* Data measurement methods
    - Currently, our data collection and measurement methods are closely related to the input given by the subject using the hardware interface device. For example, the amount of time between the appearance of the stimulus and the user key press/click may be a factor of the player's aptitude in a particular cognitive ability. However, currently accessible hardware interface devices are incapable of capturing other movement specific details. For example, for the selective visual cognitive ability, and related mini-games, the addition of an eye movement tracking software could provide a very large amount of information about visual processing. For the purposes of [Sasha's research and analysis of cognitive abilities related to video games](Software Requirements Specification#112-goals), such extensive user data that is only possible with software can be used in research fields such as human-computer interaction, video game/software development, and cognitive psychology.

* Addition of new mini-games
    - For the scope of our project, [we have decided to focus on a small subset of the total identified cognitive and motor abilities](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#final-product-constraints). However, in the future, Sasha may desire to analyze and measure the aptitude of users in the other abilities. Due to the modular design of our software, it will be possible to design, develop, and add new mini-games to measure and analyze the remaining cognitive and motor abilities, as necessary.


* Platform accessibility:
  - The project is developed and released under the circumstance of the outbreak of COVID. Based on the quarantine condition, the anticipations are not able to come to the lab in person to do the tests as in the normal way of cognitive testing. Considering this situation, we decide to design and export the game as a WebGL application [AVL-2](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#334-availability), which does not require any specific hardware devices and software installed. However, the WebGL platform has limitations. For example, as WebGL does not support caching, the whole system has to be fully reloaded every time the user opens the application. Therefore, the size of the application and of each game should be within a certain amount to avoid a long loading time. The platform structure may be revised and improved on to ensure that the performance of the game meets quality standards such as input latency, while taking into consideration the preciseness of measurements required for cognitive ability analysis.

  - In the future, as the quarantine ends, we anticipate that users may participate in the tests in person. Sasha may desire other platforms such as tvOS, PS4, Xbox etc., where the software can be loaded before application execution to better control the hardware/software specifications being used in the test environment. Since we are using the Unity engine platform, the system can potentially be exported to other platform formats, when desired.


* Changes by client
  - This project is part of the McMaster Gaming Scalability Environment (G-ScalE) research lab, and specifically [correlates to the research that our client Sasha Soraine has been conducting](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software%20Requirements%20Specification#112-goals). 

  - The client reserves the right to use and modify the project. After we hand off the project, Sasha may desire to edit the source code, or combine the source code and assets in our project with her existing project, as well as with the source code and assets developed by the other capstone group who works on the same project, for the purpose of developing her hypotheses regarding the outcome of mechanical experiences given identified atomic challenges.




## 2. Unlikely Changes
<!-- in this section, please state the changes that are unlikely to happen. These are some thing that will last in our project and we can rely on although it might change. We should provide with explanations about why it will not likely to change, and should linked to the SRS document -->
The following is a list of software aspects for which our product will be unlikely to change in the future:

* Development environment
    - [The interface of our project will be developed on Unity](Software Requirements Specification#solution-constraints). All the code for each mini-game will be written in C#. The design and implementation of the functionality in the mini-games will be achieved using the current Unity libraries. There might be some new technologies that could be used to develop games. However, as our project supervisor, Sasha, imposed [the constraint of using Unity from our very first meeting](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/meetings_with_supervisor/2_october#detailed-notes), we believe it to be unlikely that these core technologies will change in the further design and implementation process.


* The selected cognitive and motor ability subset   
    - Currently we have six selected cognitive and motor abilities: [object recognition, inhibition, selective/focused visual attention, time to contact, pointing, and visuospatial sketchpad](Software Requirements Specification#product-boundary). The focus of the measurement and analysis will be on these [six abilities in this project](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/meetings_with_supervisor/2_october#meeting-summary). The design of each mini-game in this current implementation will only aim to measure these abilities.

* Measurement interface
    - The interface of the application of our measurement will be conducted as a series of mini-games. The abilities of subjects will be [tested and measured](Software Requirements Specification#measuring-and-gamifying-our-chosen-cognitive-abilities) during the time that they are playing the mini-games. The challenges in the mini-games will be used to record the behaviour of players. The game data from the players will be sent to the back-end. Such data will be analyzed to generate a score that should reflect the ability level for the tested ability. Of course the way to measure these abilities may vary in the future; however, in the further development of the project, we will be using mini-games as a tool of measurement.


- Constraints:
  - We have an additional number of constraints that we have previously enumerated in our SRS. These constraints are also long standing and unlikely to change. These constraints include:
    * [Solution Constraints](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#solution-constraints)
    * [Partner or Collaborative Applications](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#partner-or-collaborative-applications)
    * [Off-the-Shelf Software](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#off-the-shelf-software)
    * [Schedule Constraints](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#schedule-constraints)
    * [Budget Constraints](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#budget-constraints)
    * [Final Product Constraints](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#final-product-constraints)

- Development team:
  * The developers for the project are unchanged in the capstone course period. Development team members include: [Alice Ip](@ipa1), [Jack Buckley](@bucklj4), [Meijing Li](@lim147), [Shuo He](@hes11), [Yunfei Yang](@yangy113). The team will be working under the supervision of the instructor of the course [Dr. Jacques Carette](@carette) and the major client [Sasha Soraine](@sorainsm).



## 3. Concepts 
<!-- in this section, please describe the main idea of the project. There should be several sub-topics such as introduction, background(not sure if necessary), description of the project, some key features, These concepts should be supported with sufficient reason. -->


### Introduction
([SRS 1.1.1](Software Requirements Specification#111-background))

Our capstone group is developing the G-ScalE Mini-Game Battery Project, a project composed of seven single-player mini games designed in Unity, to measure six out of 46 identified human cognitive and psychomotor skills. Each game will take players approximately 30 - 50 seconds to play, and will be used to establish player competencies in a specific cognitive or psychomotor group. The games will be accessible by the players through a web application that runs on a web server, and collects input through the keyboard and mouse. 

### Background

([SRS 1.1.1](Software Requirements Specification#111-background))

The G-ScalE Mini-Game Battery Project is a capstone project for COMPSCI 4ZP6 at McMaster University. This project is developed by Team Ludus, a team that consists of five fourth-year Computer Science students from McMaster University under the supervision of Sasha Soraine. Completion of this capstone project is a mandatory requirement for graduation and also a process for students to apply their knowledge in a year long project.

This project is part of the McMaster Gaming Scalability Environment (G-ScalE) research lab, and specifically correlates to the research that Sasha Soraine has been conducting. The results of the project will contribute to the research that Sasha has been doing in her PhD research to develop her hypotheses regarding the outcome of mechanical experiences given identified atomic challenges. 


### Measurement Mechanism Description

([SRS Measuring and Gamifying Our Chosen Cognitive Abilities](Software Requirements Specification#measuring-and-gamifying-our-chosen-cognitive-abilities))

The G-ScalE Mini-Game Battery Project is made up of six different short games, and each game can measure one to three different motor and cognitive abilities.

The keyboard and mouse are needed for players to complete all ability tests and accurately reflect their actual competency in the tested abilities.

In order to successfully measure the abilities, the player will be asked to fill out a questionnaire before the games begin to specify if they have a keyboard and a mouse. The players can still play most of the games if they do not have access to the mouse, and the results will still be generated for the covered abilities, leaving the result of uncovered abilities empty. However, the players cannot play all the games if they do not have access to the keyboard, as the majority of the abilities will be measured through the keyboard input.

The G-ScalE Mini-Game Battery Project will record the answers and during the gameplay, measure the results based on variables such time, accuracy, and distance (including the physical distance between two key strokes and virtual distance between two in-game objects).

Multiple types of variables are calculated through the games. When the user completes a game, the program sends a series of previously calculated variables to create numeric data.

Once all games are completed, measurement algorithms will calculate the user's results. These results are captured in an automated and detailed report, compiling the user’s cognitive strengths and weaknesses.


### Characteristics Of Project
* The games are designed for users of all ages, however a minimum age of 7 is required so that the players are able to read and understand the game instructions and correctly interact with the games ([SRS EU-2](Software Requirements Specification#ease-of-use-requirements)).

* The games are free resources and could be accessible online, whereas the collected data and measurement results that belong to each participant will be stored in a secure fashion([SRS SEC-4](Software Requirements Specification#332-security)).

* Testing results will be influenced by players' physical, mental, or sociocultural conditions. Therefore the results only reveal ability levels among a general population (generic able-bodied neurotypical persons), with specific user characteristics ([SRS 2.4](Software Requirements Specification#24-user-characteristics)).


### Key Features Of Implementation
* The game interface will be designed using Unity.
* The scripts will be developed using C#.
* The backend framework will be driven by Elasticsearch for data storage, analysis and visualization.
   - The data will be stored in a JSON-like fashion.
   - Advanced queries over relational databases are used to process the data.
   - Built-in libraries are available for analysis and visualization.
   - A simple and secured API for C# will be used to transform the gameplay data between game interface and backend in real time.
* The game set will be exported as a web application in the WebGL format, available on a public website hosted by a free web server 000Webhost.


### Ability Battery
The G-ScalE Mini-Game Battery Project by our team measures the [six abilities](Software Requirements Specification#measuring-and-gamifying-our-chosen-cognitive-abilities):

Cognitive Ability:
- Object recognition
- Inhibition
- Selective/Focused visual
- Time to contact
- Visuospatial Sketchpad

Fine Motor Ability:
- Pointing


The following is a table to match each ability with the device required:

| Ability | Device |
|--------------|-----------|
| Object recognition | Keyboard |
| Inhibition | Keyboard |
| Selective/Focused visual | Keyboard |
| Time to contact | Keyboard |
| Visuospatial Sketchpad | Mouse/Keyboard (Use the mouse by default. If the player does not have a mouse, they could still use the keyboard. ) |
| Pointing | Mouse |



### Game-Ability Weighting Table

Each mini-game focuses on different cognitive/motor abilities, and may have related abilities that are also tested. As such, the weightage of the data may be different depending on the degree that the ability is tested.
The following is a table to match each game to the tested abilities and their weightage (where 1 represents high correlation and 5 represents low correlation):

| Game Name | Evaluated ability |Weightage |
|--------------|---------------|----------|
| Image Hit| <ul><li>Object Recognition</li><li>Inhibition</li> |<ul><li>1</li> <li>2</li> |
| Catch The Thief  | <ul><li>Selective/Focused Visual</li> <li>Inhibition</li>| <ul><li>1</li> <li>2</li>|
| Catch The Ball, Save One Ball, Judge The Ball  |  Time To Contact  |0.5, 0.25, 0.25 each respectively |
| Balloons  | <ul><li>Pointing</li> <li>Selective visual</li> <li>Inhibition</li>| <ul><li>1</li> <li>3</li> <li>1</li>
| Squares  | Visuospatial Sketchpad |1





### Design/Run Time Concepts
<!--Design time: a concept that appears in your design but not in your code. 

Run time: a concept that is clearly present in your code.-->

<!--
 For example, most things to do with usability will have concepts that only appear at design time, as "the human" tends not to be reified in code (unless you're doing some funky actor-oriented architecture). 

Efficiency also tends to have artifacts that only appears outside the code itself.
-->

#### Design Time Concepts

- [User Characteristics](Software Requirements Specification#24-user-characteristics): this section defines the characteristics of the user group. The concepts only appear in design as the characteristics of the subject won't be changed by the software.


- [Ease of Use requirements](Software Requirements Specification#ease-of-use-requirements): this section defines how easy the application should be when the users navigate it. This concept only appears in design as ease of use is subjective and cannot be addressed by the code.

- [Learning Requirements](Software Requirements Specification#learning-requirements): this section defines how quickly the users would be able to learn how to play the games. This concept only appears in design as the learning process varies in individuals and cannot appear in the code.

- [Understandability and Politeness Requirements, UP-2](Software Requirements Specification#understandability-and-politeness-requirements): this table defines the words, symbol and icons used in the UI. Such symbols and icons should be easy to understand. This concept only appears in design as understandability is subject and couldn’t be addressed in the code.

- [Hardware Interface](Software Requirements Specification#312-hardware-interfaces): this section defines the running environment of the application. It depends on each user’s hardware and OS edition and is not associated with the code.

- [Performance](Software Requirements Specification#331-performance): the section defines how fast the application will run. It’s related to the efficiency of the program and is outside the code itself.

- [Security](Software Requirements Specification#332-security): the section defines how secure the system is. It’s related to the external platform we use and should be outside the code.

- [Reliability](Software Requirements Specification#333-reliability): this section defines how reliable our games are in the measurement of targeted abilities. This concept will be verified through learning and research on cognitive psychology and is outside the scope of the code.

- [Compliance](Software Requirements Specification#34-compliance): this section defines the rules and compliances we should follow in the software development. It should be outside the code.

- [Portability](Software Requirements Specification#355-portability): this section defines the platform and interface where the application should be able to run. It’s outside the code.

- [Cost](Software Requirements Specification#356-cost): this section defines the cost in the software development. It’s outside the code.

- [Interface Verification](Software Requirements Specification#interface-verification): this section defines how the users like our application interface. It could be done through a post-game questionnaire, and is outside the code.

- [Cultural Requirements](Software Requirements Specification#5-cultural-requirements): this section defines the ethnic rules the games must follow in the presentation of game content. It’s outside the code.

- [Legal Requirements](Software Requirements Specification#6-legal-requirements): this section defines the legal standards we should follow in software development. It’s outside the code.

- [Environmental Requirements](Software Requirements Specification#7-environmental-requirements): this section defines how our application follows the laws relating to environment protection. It’s outside the code.




#### Run Time Concepts

- [PUC Table](Software Requirements Specification#product-use-case-table): this section defines functionalities that our software should have. This concept should clearly appear in the code as each functionality is implemented by a specific method(s) in our [game modules](Architecture And Module Design#modules-for-games) and [helper modules](Architecture And Module Design#helper-modules).

- [States Table](Software Requirements Specification#states-table): this section defines the states of games. This concept clearly appears in the code as each state is implemented by a `state variables` in our [game modules](Architecture And Module Design#modules-for-games) and [helper modules](Architecture And Module Design#helper-modules).

- [Functional Requirements](Software Requirements Specification#32-functional): this section defines functional requirements that our software should provide. This concept should clearly appear in the code as code is written to fulfill these requirements. Each requirement table will be matched to a specific method(s) in our module:
    - [General function requirements](Software Requirements Specification#general-functional-requirements) will be matched to [Overall System Management Module](Architecture And Module Design#modules-for-overall-system).
    - [Functional requirements for specific games driven from selected abilities](Software Requirements Specification#functional-requirements-for specific-games-driven-from-selected-abilities) will be matched to [Game Module](Architecture And Module Design#modules-for-games) and [Ability Module](Architecture And Module Design#modules-for-abilities).

- [Implementation](Software Requirements Specification#35-design-and-implementation)
    - [Maintainability](Software Requirements Specification#353-maintainability): the sections define how easy we could maintain the code as well as the system. This concept appears in code as we have the concept in mind to write clean code, which includes giving meaningful names to the functions, adding comments for clarifications, avoiding big chunks of code in one function and using helper functions. In this way, the code is easy for reviewing and updating.

    - [Reusability](Software Requirements Specification#354-reusability): the section defines how our software could be reused outside this project. This concept appears in code, as we keep this concept in mind to write code in a modular way that contains abstraction layers which would potentially be more powerful than just solving the problems in our project. For example, we have an abstract module `Controller` which will match input events to the trigger variables built in Unity. So far, our games only use keyboard and mouse, but we also leave the freedom to include new input types (e.g. Touchpad, joy-cons) to the games using the `Controller` module.


- [Function Verification](Software Requirements Specification#function-verification): this section defines how we would verify the functional requirements in software development. This concept appears in code, as we would write testing code for the verification. 


### Module Interface Specification Notation
The notation used in describing the modules' functionality is quite similar to that used in the course COMPSCI 2ME3. We have made some modifications where we saw fit to best describe the syntax and semantics of the interfaces underlying the modules.

We describe the notation now:


#### Types
- ℕ : the set of natural numbers
  - $`\{0, 1, 2, ... \}`$
- ℕ+ : the set of *positive* natural numbers
  - $`\{1, 2, ... \}`$
- ℝ : the set of real numbers
- ℝ+ : the set of *positive* real numbers
  - $`\{x ∈ ℝ | x > 0 \}`$
- 𝔹 : the set of booleans
  - $`\{\mathtt{True}, \mathtt{False}\}`$
- `Seq` of `T`/`[T]`: A sequence of type `T`
  - i.e. all elements of type `T`, order matters, duplicate elements allowed
- (`A`, `B`, `C`, ...): A tuple where the first element is of type `A`, the second is of type `B`, the third is of type `C`, and so on


#### Variables
- **variableName**: A variable named `variableName`.

#### Methods
<!-- Most of the ADT follows this syntax:-->
- **methodName**: A method named `methodName` which appears inside the current module 

- **ModuleName.methodName**: A method named `methodName` defined in `ModuleName` module and is called outside the `ModuleName` module

<!--
- `ModuleName_methodName` : A method named `methodName` which appears in the module `ModuleName`
--> 

#### Definition
- `:=`: the assignment operator
  - `x := y` means `x` is assigned the value of `y`
- $`x := \begin{cases}
E_0 &\text{if $B$ } \\
E_1 &\text{otherwise}
\end{cases}`$: Expression definition by cases
  - $`x := E_0`$ if the boolean expression $`B`$ is true; $`x := E_1`$ if the boolean expression $`B`$ is false.
  - $`E_0`$ and $`E_1`$ are of the same type.
- $`\begin{cases}
S_0 \\
S_1 \\
S_2 \\
...
\end{cases}`$: Imperative definition
  - Statements are executed sequentially starting with `S_0`, then `S_1`, then `S_2`, and so on.
  - Often used where side effects in the games need to be explicitly defined



## 4. Module Secrets

The modules are designed to fulfill [product scope](Software Requirements Specification#15-product-scope), [Product Use Case table](Software Requirements Specification#product-use-case-table), [functional requirements](Software Requirements Specification#32-functional) in the implementation level.


### List Of Modules:

<!-- 
> ##### Module Name
> - **Reason for module existence**: 
>   - DESCRIBE THE Purpose of the MODULE AND WHY ITS NEEDED HERE
> - **Module Secret**: 
>   - DESCRIBE IMPLEMENTATION SECRETS
-->

#### Modules for Abilities Related Issues

##### AbilityName
- *Reason for module existence*: 
  - The [module](Architecture And Module Design#abilityname-module) is for enumerating the different abilities being measured in the battery.
    
- *Module Secret*:
    - This module enumerates all the abilites measured during games in the battery. Those abilities will be will be introduced in specific modules.

##### AbilityLevel
- *Reason for module existence*: 
  - The [module](Architecture And Module Design#abilitylevel-module) is for representing how good the player's competency in an ability is.
    
- *Module Secret*:
    - This module describes how good the player's competency in an ability is through five levels, which are `EXCELLENT`, `GOOD`, `OK`, `POOR` and `VERY_POOR`. If some abilities are not measured during some games, this level will show `NOT_KNOWN`.

##### SelectiveVisualMeasure
- *Reason for module existence*: 
  - The [module](Architecture And Module Design#selectivevisualmeasure-module) is for measuring the [Selective/Focused Visual](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#what-is-selective-visual) cognitive ability. It contains the methods that evaluate the score(s) in game(s) where the users focus attention intentionally on a visual stimuli.
  
- *Module Accessibility*: 
    - Methods `getThiefScore` and `getBalloonScore` are accessible in the `Ability` module because the two games `Catch The Thief` and `Balloons` measure this ability. Therefore we need to create methods to pass sub-scores of two games to the `Ability` and from there calculate the overall score and level for the ability.
   - The other module implementation should be hidden from the clients.
    
- *Module Secret*:
    - evaluateThiefScore(): The [Catch The Thief](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#2-selective-visual-inhibition-catchthethief) game has the data that is match to the measurement of selective visual ability. The number of correct presses as well as the duration of the reaction time will be used to derive the score.
    - evaluateBalloonsScore(): The [Balloons](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#4-pointing-balloons) game has minor elements that indicate selective visual ability levels.  Such elements include the amount of time it takes for the subject to react to the appearance of the new balloon. The `moveTime` measurement given by the Balloons Module will be used for this. Depending on the average `moveTime` value, a score will be calculated.
        
  
##### InhibitionMeasure
- *Reason for module existence*: 
    - This [module](Architecture And Module Design#inhibitionmeasure-module) is for measuring the [Inhibition](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#what-is-inhibition) cognitive ability. It contains the methods that evaluate score(s) in game(s) where users successfully tune out stimuli that are irrelevant to the task.
    
- *Module Accessibility*: 
    - Methods `getThiefScore`, `getBalloonScore` and `getImageScore` are accessible in the `Ability` module because the three games [Catch The Thief](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#2-selective-visual-inhibition-catchthethief), [Balloons](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#4-pointing-balloons) and [Image Hit](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#1-object-recognition-inhibition-imagehit) measure this ability. Therefore we need to create methods to pass sub-scores of three games to the `Ability` and from there calculate the overall score and level for the ability.
   - The other module implementation should be hidden from the clients.
    
- *Module Secret*:
    - evaluateThiefScore(): The Catch The Thief game has the data that is match to the measurement of inhibition ability. The number of times that the player correctly avoids the wrong stimulus will be used to derive the score.
    - evaluateBalloonScore(): The Balloons game has minor elements that indicate inhibition ability levels. Such elements include the amount of time it takes for the subject to react to the appearance of the new balloon. The `moveTime` measurement given by the Balloons Module will be used for this. Depending on the average `moveTime` value, a score will be calculated
    - evaluateImageScore(): It evaluates the Inhibition cognitive ability of the player by deduct scores when he/she mis-recognize an image for once in two appearances. It shows the player knows the object, but mis-presses the spacebar. This is the presentation of a bad performance on Inhibition ability.



##### PointingMeasure
- *Reason for module existence*: 
  - The [module](Architecture And Module Design#pointingMeasure-module) is for measuring the [Pointing](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#what-is-pointing) cognitive ability. It contains the methods that evaluate score(s) in game(s) where users perform the pointing motor ability.

- *Module Accessibility*:
    - Method `getBalloonScore` is accessible in the `Ability` module because the [Balloons](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#4-pointing-balloons) game measures this ability. Therefore we need to create method to pass score of the game to the `Ability` and from there calculate the level for the ability.
   - The other module implementation should be hidden from the clients.
    
- *Module Secret*: 
    - evaluateBalloonsScore(): The pointing motor ability module for the `Balloons` game counts the number of successful clicks that the subject completed in relation to the range of the balloon, as well as the time of click, using the information given by the `Balloons` module. The number of successful clicks of a range of balloon sizes will be counted and the number of successful clicks within a range of times will be used in determining the average time and size that the subject is able to perform the pointing ability. These values will then be quantified into a pointing ability level. If the subject does not click in time, the `mousePositions` list has record of the cursor placement that is also used as an attempt indicator of the pointing ability




##### TimeToContactMeasure
- *Reason for module existence*: 
    - This [module](Architecture And Module Design#timetocontactmeasurement-module) is for measuring the [Time to Contact](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#what-is-time-to-contact) cognitive ability. It contains the methods that evaluate evaluate score(s) in game(s) where users are able to successfully respond and estimate the moving targets.
    
- *Module Accessibility*:
    - Method `getContactScore` is accessible in the `Ability` module because the [Ball](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#3-time-to-contact-ball) game measures this ability. Therefore we need to create method to pass score of the game to the `Ability` and from there calculate the level for the ability.
   - The other module implementation should be hidden from the clients.
    
- *Module Secret*: 
    - The three Ball games require the players to make a reaction of a disappear moving target and predict the estimated time that it will arrive a certain contact point, this is measuring the coincidence anticipation which is under the time to contact ability. Also, this game is asking players to indicate and compare two approaching target and tell which one is first. This is measuring the ability of relative judgment under time to contact ability. Such measurement could reflect the time to contact ability of players.

 
   
##### ObjectRecognitionMeasure
- *Reason for module existence*: 
    - This [module](Architecture And Module Design#objectrecognitionmeasure-module) is for measuring the [Object Recognition](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#what-is-object-recognition) cognitive ability. It contains the methods score(s) in game(s) where users are able to identify an object by its physical properties.
    
- *Module Accessibility*:
    - Method `getImageScore` is accessible in the `Ability` module because the [Image Hit](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#1-object-recognition-inhibition-imagehit) game measures this ability. Therefore we need to create method to pass score of the game to the Ability and from there calculate the level for the ability.
   - The other module implementation should be hidden from the clients.
    

- *Module Secret*:
    - The function `evaluateScore` is to evaluate the Object Recognition ability of the user. If the user cannot successfully recognize the image for even once, he/she will get deduction of scores in this ability. The player who finishes the correct recognition in a relatively short time-period will get more scores as well.


##### VisuospatialSketchpadMeasure
- *Reason for module existence*: 
  - This module is needed for measuring the [Visuospatial Sketchpad](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#what-is-the-visuospatial-sketchpad) cognitive ability. It contains the methods that evaluate score(s) in game(s) where users perform use their visuospatial sketchpad ability.

- *Module Accessibility*:
    - Method `getSquareScore` is accessible in the `Ability` module because the [Squares](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#5-visuospatial-sketchpad-squares) game measures this ability. Therefore we need to create method to pass score of the game to the Ability and from there calculate the level for the ability.
   - The other module implementation should be hidden from the clients.


- *Module Secret*: 
    - The secret of this module will be the algorithm of how to assign the player a score out of 100 based on their visuospatial sketchpad competency. 
    - One of the module's methods, `evaulateSquaresScore`, will calculate the player's visuospatial sketchpad competency using a formula which uses the following data from the Squares game:
      - The number of correctly ordered squares recalled in the round
      - The total time duration spent recalling the square ordering
      - The number of squares in the round
      - The position that the squares were placed
      - The duration of time that a highlighted square was shown to the user
      - The duration of time between when one square was highlighted to the user and the next square was highlighted
      - If the user selected the wrong square, the distance between the wrongly identified square and the correct square
      - Whether the user identified sequence of squares was a permutation of the correct sequence


#### Modules for Games
##### ImageHit
- *Reason for module existence*: 
    - This [module](Architecture And Module Design#imagehit-module) is for setting up the front-end of the [Image Hit](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#how-will-we-gamify-our-measurement-of-object-recognition-and-inhibition) game. It contains the variables and methods that set up the game state and capture raw gameplay data. 
    
- *Module Accessibility*:
    - Methods `getGameplayData` is accessible in the `ObjectRecognitionMeasure` and `Inhibition` modules because the players apply Object Recognition and Inhibition abilities in the game, thus the gameplay data contains the raw data used for the ability measurement. We need to create a method to provide such kind of data in this game module.
   - The other module implementation should be hidden from the clients.
    
- Module Secret:
    - In this module, the player will know which types of image they need to recognize at the beginning. Then they should press the spacebar once they find the right type of images during several images consecutively show up. 
    - The method `getGamePlayData` is accessible in the module to get necessary gameplay data.
    - As the game begins, the ten images used in this round of game should be picked up and added into a list. A certain theme of images should be generate randomly. Images should be displayed one after another, aand the player should recognize whether the current image belongs to the specified theme. After displaying of the ten images, some of the images will be redisplayed to the player. 


##### CatchTheThief
- *Reason for module existence*: 
    - This [module](Architecture And Module Design#catchthethief-module) is for setting up the front-end of the [Catch The Thief](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#how-will-we-gamify-our-measurement-of-selective-visual) game. It contains the variables and methods that set up the game state and capture raw gameplay data. 

- *Module Accessibility*:
    - Methods `getGamePlayData` is accessed in the modules `SelectiveVisualMeasure` and `InhibitionMeasure` because the players apply Selective Visual and Inhibition abilities in the game, thus the gameplay data contains the raw data used for the ability measurement. We need to create a method to provide such kind of data in this game module.
   - The other module implementation should be hidden from the clients.
    
    
- *Module Secret*:
    - In this module, the police and thief image will randomly appear in different cells on the screen. Whether the images will appear in the current bout and the position of images will be driven by a random generator.
    - The appearance of images, if the player presses the key and the reaction time that the player takes for noting the image and press the button would be recorded for each bout.

 
##### Balloons
- *Reason for module existence*: 
    - This [module](Architecture And Module Design#balloons-module) is for setting up the front-end of the the [Balloons](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#how-will-we-gamify-our-measurement-of-pointing) mini-game that captures data for the pointing, object recognition, and selective visual cognitive ability. It contains the variables and methods that set up the game state and capture raw gameplay data
    
- *Module Accessibility*:
    - Methods `getGamePlayData` are accessed in the modules `SelectiveVisualMeasure`, `InhibitionMeasure`, `PointingMeasure`, because the players apply selective visual, inhibition, and pointing abilities in the game, thus the gameplay data contains the raw data used for the ability measurement.
   - The other module implementation should be hidden from the clients.
    
- *Module Secret*:
    -   The module has a function for calculating the change in the level(`level`), the amount of time between clicks (`levelClickTime`), and levelBalloonSize (`levelBalloonSize`), which is a main point of interest in testing player ability given changes in click range and time spent for a click for the pointing ability. The size of the balloon and the amount of time to click starts at a standard value. As the player successfully clicks on the balloons, the size of the balloons decreases and the amount of time allowed decreases as well, to further test the player's abilities. If the player consistently misses the balloons at a level, the size and time values stay the same, so that a consistent level can be calculated. The size and time values are recorded for analysis.
     - The module uses an timer instance to keep track of and store the time when the destination point was generated(`destinationTime`) and when the player started to move after the destination point appeared (`moveTime`) using information given by the controller. The module also keeps track of the sequence of clicks done in the game, and positions of the mouse at various points in time including when the round ends, for further pointing measurement, and passes all relevant captured information to the appropriate ability measure module.
     
     
##### AbstractBallGame
- *Reason for module existence*: 
    - This [module](Architecture And Module Design#generic-abstractballgameballstorage-ballroundstorage-module) is for setting up the front-end of the [Ball](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#how-will-we-gamify-our-measurement-of-time-to-contact) mini-game. This game is used as the interface to capture the data that could be used to measure and analysis time-to-contact ability. *Note: In a previous version of this document, this module was simply known as Ball since there was just one ball game with three rounds with different gameplay mechanics. Upon suggestion by our supervisor, we split these three rounds into three separate mini-games. Since these three mini-games contain a lot of shared mechanics, we have created this module to encapsulate them.*
    
- *Module Accessibility*:
    - This module is abstract and, as such, should not be used directly. This module should be implemented by the modules corresponding to the concrete ball games: Catch The Ball, Save One Ball, and Judge The Ball. In the case of Judge The Ball, it should be implemented directly; in the case of Catch The Ball and Save One Ball, it should be implemented indirectly via AbstractBallGameWithKeyInput.
 
- *Module Secret*:  
    - The core mechanics common to all concrete ball games compose the secret of this module. Additionally, this module provides an interface for the mechanics which are specific to the concrete ball game at hand. The common mechanics include:
      - The number of rounds within the game.
      - Game start logic
      - Ball projectile object instantiation logic
      - Kicking soccer player object instantiation logic
      - Initial ball radius generation logic
      - Actual time-to-contact generation logic

###### AbstractBallGameWithKeyInput
- *Reason for module existence*: 
    - This [module](Architecture And Module Design#generic-abstractballgamewithkeyinputballstorage-ballroundstorage-module) extends AbstractBallGame and is meant to encapsulate logic common to the mini-games where the player must press a key on the keyboard to interact with the mini-game.
    
- *Module Accessibility*:
    - This module is abstract and, as such, should not be used directly. This module should be implemented by the modules corresponding to the concrete ball games: Catch The Ball and Save One Ball.
 
- *Module Secret*:  
    - The secret of this module relates to when the implementing mini-game should end: namely waiting for a certain key to be pressed or waiting for a maximum amount of time in the case the player never presses a key.

###### CatchTheBall
- *Reason for module existence*: 
    - This module contains the front-end logic controlling the Catch The Ball game. *Note: Catch The Ball was formerly round 1 of the Ball game described in the SRS [here](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#how-will-we-gamify-our-measurement-of-time-to-contact). Upon suggestion from our supervisor, it was spun out into its own mini-game.*
    
- *Module Accessibility*:
    - This module is used by the TimeToContactMeasurement module to calculate the player's time-to-contact competency. Like other mini-games, this is done through the `getGameplayData()` method.
 
- *Module Secret*:  
    - The secret of this module is the front-end logic of the Catch The Ball mini-game: The user will be shown a soccer ball which will start out a random distance from the player's perspective. This ball will then be kicked towards the player at a random velocity. The user is expected to press any key at the time they judge to be best to catch the ball with their gloves. This module will then record such time.

###### SaveOneBall
- *Reason for module existence*: 
    - This module contains the front-end logic controlling the Save One Ball game. *Note: Save One Ball was formerly round 2 of the Ball game described in the SRS [here](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#how-will-we-gamify-our-measurement-of-time-to-contact). Upon suggestion from our supervisor, it was spun out into its own mini-game.*
    
- *Module Accessibility*:
    - This module is used by the TimeToContactMeasurement module to calculate the player's time-to-contact competency. Like other mini-games, this is done through the `getGameplayData()` method.
 
- *Module Secret*:  
    - The secret of this module is the front-end logic of the Save One Ball mini-game: The user will be shown two soccer balls which will each start out a random distance from the player's perspective. These balls will then be kicked towards the player at the same time with each ball having a random velocity. The user is expected to press a key at the time they judge to be best to catch the first-arriving ball with their gloves. This module will record if the player selected the first-arriving ball correctly and record the time they pressed a key regardless of if they selected the first-arriving ball correctly.

###### JudgeTheBall
- *Reason for module existence*: 
    - This module contains the front-end logic controlling the Judge The Ball game. *Note: Judge The Ball was formerly round 3 of the Ball game described in the SRS [here](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#how-will-we-gamify-our-measurement-of-time-to-contact). Upon suggestion from our supervisor, it was spun out into its own mini-game.*
    
- *Module Accessibility*:
    - This module is used by the TimeToContactMeasurement module to calculate the player's time-to-contact competency. Like other mini-games, this is done through the `getGameplayData()` method.
 
- *Module Secret*:  
    - The secret of this module is the front-end logic of the Judge The Ball mini-game: The user will be shown three soccer balls which will each start out a random distance from the player's perspective. The ball in the middle is the player's ball while those to the left and right are reference balls. All balls will then be kicked towards the player at the same time with each ball having a random velocity. After a random duration of time, each ball will disappear at once. The user is expected to move a slider to indicate when they believe their ball would have arrived (had it not disappeared) in relation to the two reference balls. This module will record such indication.


##### Squares
- *Reason for module existence*: 
    - This [module](Architecture And Module Design#squares-module) is for setting up the front-end of the [Squares](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#how-will-we-gamify-our-measurement-of-the-visuospatial-sketchpad-ability) mini-game. It includes the game logic. This game is used as the interface to capture the data used to measure the visuospatial ability.
    
- *Module Secret*:  
    - The game logic for how the game operates.
 



#### Modules for Overall System

##### BatterySessionManagement
- *Reason for module existence*: 
    - This [interface module](Architecture And Module Design#batterysessionmanagement-adt-module) is for controlling the whole game. It will be able to switch from one mini-game to another and store all the game play data from the mini-game and send them to Elasticsearch for data visualization purpose.
    
- *Module Accessibility*
    - The module implementation should be hidden from the clients as the clients, typically the mini-games themselves, do not need any information of the module's implementation to play the game.
   
    
- *Module Secret*:
    - The module instance will have a unique ID to identify the user which will be used in the database as primary key.
    - The play order of the mini-games will be set in advance, such that players will finish game play in a certain flow. 
    - The instruction of each game will be displayed before the game start to help players understand how to control their operation and how to finish the challenges in each mini-game.

    

    
##### AbilityManagement
- *Reason for module existence*: 
    - This [module](Architecture And Module Design#ability-adt-module) is for evaluating the overall score and level for each ability.
    
- *Module Accessibility*:
    - Method `getResult` will be accessed in the `BatterySessionManagement` module to pass the results; method `updateSubScore` will be accessed in the `main` module to insert new sub-score for an ability from a game.
   - The other module implementation should be hidden from the clients.
    

- *Module Secret*:
    - This module stores all sub-scores for abilities from games into a state variable `subScoreSeq`, and then iterates the sequence to calculate the overall score for each ability. The results are saved into another state variable `resultSeq`.
    - To derive the overall score from the su-scores, the weightage of each game in terms of the cognitive ability is taken into account.
    



#### Helper Modules:

##### CTheme
- *Reason for module existence*:
    - This [module](Architecture And Module Design#ctheme-type-module) generates a type of theme for images to store the necessary information for an image in the [Image Hit](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#1-object-recognition-inhibition-imagehit) game.
    
- *Module Secret*:
    - Each image has an attribute called theme, which is defined in this script. The specified theme for each round of `Image Hit` game is also selected in this script.

##### TimeAndKey
- *Reason for module existence*:
    - This [module](Architecture And Module Design#ctheme-type-module) is a helper object that associates a keyboard key press with the time that the key was pressed for [Image Hit](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#1-object-recognition-inhibition-imagehit) game and [Catch the Thief](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#2-selective-visual-inhibition-catchthethief) game.

- *Module Secret*:
    - A `TimeAndKey` object can hold a time value, the keycode of the key pressed, and the name of the key pressed.

##### BallProjectile
- *Reason for module existence*:
    - This [module](Architecture And Module Design#ballprojectile-module) is meant to control the projectile behaviour of a ball object in the [Ball](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#3-time-to-contact-ball) mini-games. 

- *Module Secret*:
    - It should be attached to theIt should be attached to the BallProjectile prefab.
    - This module performs a tweening animation to make the ball projectile grow from its initial size to the size of the target ring. The values needed for the tweening library are calculated using some simple ratios.

##### SoccerPlayer
- *Reason for module existence*:
    - This [module](Architecture And Module Design#soccerplayer-module) is used for the animation of a soccer player in the [Ball](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#3-time-to-contact-ball) mini-games. 

- *Module Secret*:
    - PlayerDidKickBall(): This method will be called when the animation of the kicking soccer player has finished.
    - PlayerHasKickedBall(): The `Ball` scripts will use this method to wait until the player has appeared to kick before displaying the soccer ball.


##### Timer
- *Reason for module existence*:
    - This [module](Architecture And Module Design#timer-type-module) is for creating timer. 
    - Multiple game modules need to use the timer([PUC-24, PUC-25](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#product-use-case-table)) to click the time between specific actions, that's where the module comes from.
    
- *Module Secret*:
    - This module provides methods to do the countdown timer, countup timer as will as getting current time.
    - The value of timer is processed in milliseconds in the module, but the displayed timer would be rounded to only show one decimal.
    
    
    
##### Counter
- *Reason for module existence*:
    - This [module](Architecture And Module Design#counter-type-module) is for creating counter. 
    - Multiple game modules need to use the counter([PUC-27, PUC-28](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#product-use-case-table)) to count the times that some action happens, that's where the module comes from.
    
- *Module Secret*:
    - This module provides methods to initialize a counter,  and increment the counter value.
    
    
    
##### Position2D
- *Reason for module existence*:
    - This [module](Architecture And Module Design#position2d-type-module) is for creating a two-dimensional point which has x-value and y-value.
    - Multiple game modules need to use the 2D point to specify the position of game objects, that's where the module comes from.
    
- *Module Secret*:
    - This module provides methods to create a `Point` object, set up the x-value and y-value of a point. It also provides methods `getX`, `getY` for getting x-value and y-value from outside.

##### TimeAndPosition
- *Reason for module existence*:
    - This [module](Architecture And Module Design#timeandposition-module) is for creating a pair of `Position2D` and a time duration.
    - Game modules need this value type to record for how long a game object remained at a fixed position.
    
- *Module Secret*:
    - How to record the pair of `Position2D` and time duration, and how to individually extract these values from this recording.

##### IndexAndPosition
- *Reason for module existence*:
    - This [module](Architecture And Module Design#indexandposition-module) is for creating a pair of `Position2D` and the index of a game object in a grid/array.
    - Game modules need this value type to align the position of a game object with its index in a grid. For instance, this type can be used to return the exact position that the user's mouse clicked on the screen, while providing the index of the square that surrounds this point (if applicable).
    
- *Module Secret*:
    - How to record the pair of `Position2D` and index, and how to individually extract these values from this recording.
    
    

##### RamGenerator
- *Reason for module existence*:
    - This [module](Architecture And Module Design#ramgeneratort-generic-module) is for generating random numbers and boolean values. 
    - Multiple game modules ask for generating random values([PUC-10, 11, 12, 16](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#product-use-case-table)) in setting up the states, that's where the module comes from.
    
- *Module Secret*:
    - This module provides two methods for generating numbers. `generateARamNum` will generate a random number between given two range number; `generateARamNumExcludePoint` will generate a random number between given two range number and also the generated random number should be different from the given point.
        

##### TImage
- *Reason for module existence*:
    - This [module](Architecture And Module Design#timage-type-module) generates an Image type to store the necessary information for an image in the [Image Hit](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#1-object-recognition-inhibition-imagehit) game.
    
- *Module Secret*:
    - Each image has attributes need to be updated and stored during the `Image Hit` game. This module provides variables and methods to do so.  


##### Square
- *Reason for module existence*:
    - This [module](Architecture And Module Design##square-module) is for creating an abstraction of a square shape in the Shape game.
    - [Squares](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#how-will-we-gamify-our-measurement-of-the-visuospatial-sketchpad-ability) game requires multiple squares showing on the screen in a random position and a random subset of them are highlighted one by one. That's where this object module comes from.
       

- *Module Secret*:
    - How to flip the highlighting of a particular square.
    

##### StringSimilarity
- *Reason for module existence*:
    - This [module](Architecture And Module Design#stringsimilarity-module) is for finding the similarity of two input strings.
    - It will be used to find the missing squares and wrongly identified squares between highlighted square sequence and recalled square sequence for [Visuospatial Sketchpad](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#how-can-one-measure-the-visuospatial-sketchpad-ability) measurement in [Squares](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#how-will-we-gamify-our-measurement-of-the-visuospatial-sketchpad-ability) game. That's where this object module comes from.
       
- *Module Secret*:
    - Find gaps and mismatches of square sequences represented by strings.



#### Controller Module:
##### Controller
- *Reason for module existence*:
    - This [module](Architecture And Module Design#controller-adt-module) is for mapping specific input events to the trigger variables `press` and `click`.
    - In different games, the specified input events could be different. For example, `Catch The Thief` game requires the players to press the key `SPACE` to interact with the game, whereas `Ball` game requires keys `A`, `B`, `E`, `L`, `SPACE` for players to interact. Therefore we need an abstraction layer which we can freely refer different inputs to the same trigger variables in different games. That's where the module comes from.
    
- *Module Secret*:
     - There are two trigger variable setup in the module: `press` and `click`, which are a `Seq` of keys and a `Seq` of mose buttons respectively.
     - The methods `pressTrigger`, `clickTrigger` enables to append new key and mouse button to the trigger variable `press` and `click` respectively.
     - The methods in the module for changing states of trigger variables are `pressKey`, `releaseKey`, `clickMoseButton`, `releaseMouseButton`.
     - The method `getCursorPos` enables to get the current cursor position when the specified mouse event happens. It will be used in the `Ball` game interface module that the cursor position data will be recorded for later measurement.



#### Storage Module:
 ##### ElasticsearchStorageManager
 - **Reason for module existence**: 
   - This [module](Architecture And Module Design#storage-interface-module) is responsible for permanently storing recorded gameplay data and measurements. It is needed so that this data is retained even after the player has finished playing a gameplay session and closes their browser window.
 - **Module Secret**: 
   - This module enables the data passing from our frontend to the backend.
   - The implementation secret of this module is to use Elasticsearch API to store gameplay data and measurements into the NoSQL database. The data will be saved to Elasticsearch as a JSON-like object by serializing the in-game C# data objects that we will use to record the measurements. In this way, we can create a 1-1 mapping between the Elasticsearch JSON-like objects and the C# objects and can easily reconstruct the C# object representation using the Elasticsearch representation if need be.

 ##### BatterySessionStorage
 - **Reason for module existence**: 
   - This [module](Architecture And Module Design#storage-interface-module) is responsible for controlling and recording all the gameplay data within the battery. This is needed because these data will be used to support the game during the gameplay.
 - **Module Secret**: 
   - This module stores the data for the overall games.
   - The implementation secret of this module is to use a storage class as an object in the game which can be used to store the data. And for each attribute in this object, there are get and set functions for them.

##### IBallStorage
 - **Reason for module existence**: 
   - This [module](Architecture And Module Design#storage-interface-module) is meant to act as an interface for the recording of gameplay data for the ball games: Catch The Ball, Save One Ball, and Judge The Ball. This is needed because these data will be used to support each concrete ball game during the gameplay and for the measurement at the end of the game.
 - **Module Secret**: 
   - This module provides a common interface for the concrete storage modules for the various ball games. Namely, each ball storage object is comprised of a recording of the target radius and a list of round measurements.
   - The implementation secret of this module is to use a storage class as an object in the game which can be used to store the data. And for each attribute in this object, there are get and set functions for them.

###### CatchTheBallStorage
 - **Reason for module existence**: 
   - This [module](Architecture And Module Design#storage-interface-module) is responsible for controlling and recording all the gameplay data within the CatchTheBall game. This is needed because these data will be used to support the game during the gameplay and for the measurement at the end of the game. This module implements IBallStorage.
 - **Module Secret**: 
   - This module stores the data for the CatchTheBall game.
   - The implementation secret of this module is to use a storage class as an object in the game which can be used to store the data. And for each attribute in this object, there are get and set functions for them.

###### SaveOneBallStorage
 - **Reason for module existence**: 
   - This [module](Architecture And Module Design#storage-interface-module) is responsible for controlling and recording all the gameplay data within the SaveOneBall game. This is needed because these data will be used to support the game during the gameplay and for the measurement at the end of the game. This module implements IBallStorage.
 - **Module Secret**: 
   - This module stores the data for the SaveOneBall game.
   - The implementation secret of this module is to use a storage class as an object in the game which can be used to store the data. And for each attribute in this object, there are get and set functions for them.

###### JudgeTheBallStorage
 - **Reason for module existence**: 
   - This [module](Architecture And Module Design#storage-interface-module) is responsible for controlling and recording all the gameplay data within the JudgeTheBall game. This is needed because these data will be used to support the game during the gameplay and for the measurement at the end of the game. This module implements IBallStorage.
 - **Module Secret**: 
   - This module stores the data for the JudgeTheBall game.
   - The implementation secret of this module is to use a storage class as an object in the game which can be used to store the data. And for each attribute in this object, there are get and set functions for them.

 ##### CatchTheThiefStorage
 - **Reason for module existence**: 
   - This [module](Architecture And Module Design#storage-interface-module) is responsible for controlling and recording all the gameplay data within the CatchTheThief game. This is needed because these data will be used to support the game during the gameplay and for the measurement at the end of the game.
 - **Module Secret**: 
   - This module stores the data for the CatchTheThief game.
   - The implementation secret of this module is to use a storage class as an object in the game which can be used to store the data. And for each attribute in this object, there are get and set functions for them.

 ##### BalloonStorage
 - **Reason for module existence**: 
   - This [module](Architecture And Module Design#storage-interface-module) is responsible for controlling and recording all the gameplay data within the Balloon game. This is needed because these data will be used to support the game during the gameplay and for the measurement at the end of the game.
 - **Module Secret**: 
   - This module stores the data for the Balloon game.
   - The implementation secret of this module is to use a storage class as an object in the game which can be used to store the data. And for each attribute in this object, there are get and set functions for them.

 ##### SquareStorage
 - **Reason for module existence**: 
   - This [module](Architecture And Module Design#storage-interface-module) is responsible for controlling and recording all the gameplay data within the Square game. This is needed because these data will be used to support the game during the gameplay and for the measurement at the end of the game.
 - **Module Secret**: 
   - This module stores the data for the Square game.
   - The implementation secret of this module is to use a storage class as an object in the game which can be used to store the data. And for each attribute in this object, there are get and set functions for them.

 ##### ImageHitStorage
 - **Reason for module existence**: 
   - This [module](Architecture And Module Design#storage-interface-module) is responsible for controlling and recording all the gameplay data within the ImageHit game. This is needed because these data will be used to support the game during the gameplay and for the measurement at the end of the game.
 - **Module Secret**: 
   - This module stores the data for the ImageHit game.
   - The implementation secret of this module is to use a storage class as an object in the game which can be used to store the data. And for each attribute in this object, there are get and set functions for them.

 ##### SubScoreStorage
 - **Reason for module existence**: 
   - This [module](Architecture And Module Design#storage-interface-module) is responsible for recording the score for each game. It will be used to store the intermediate score for each game section. This is needed because the overall score will use these sub-scores to generate the result.
 - **Module Secret**: 
   - This module stores the data for sub-score in each section of the game.
   - The implementation secret of this module is to use a storage class as an object in the game which can be used to store the data. And for each attribute in this object, there are get and set functions for them.

 ##### OverallScoreStorage
 - **Reason for module existence**: 
   - This [module](Architecture And Module Design#storage-interface-module) is responsible for recording the overall score for each game. This is needed because these data are the goal of our project and they need to be stored for further study.
 - **Module Secret**: 
   - This module stores the data for the overall score of the game.
   - The implementation secret of this module is to use a storage class as an object in the game which can be used to store the data. And for each attribute in this object, there are get and set functions for them.

 ##### PlayerStorage
 - **Reason for module existence**: 
   - This [module](Architecture And Module Design#storage-interface-module) is responsible for recording players' information. This is needed because in this project, it is necessary to record the difference among players to analyze how will these differences impact the performance during the gameplay.
 - **Module Secret**: 
   - This module stores the data for each player.
   - The implementation secret of this module is to use a storage class as an object in the game which can be used to store the data. And for each attribute in this object, there are get and set functions for them.

 ##### UIInteractionStorage
 - **Reason for module existence**: 
   - This [module](Architecture And Module Design#storage-interface-module) is responsible for recording the time players spend on individual Unity scenes. It is used during external testing to provide metrics on where players may be experiencing UI related issues during the overall session.
 - **Module Secret**: 
   - The implementation secret of this module is to store data relating to how long players spend on individual Unity scenes.

 ##### IStorage
 - **Reason for module existence**: 
   - This [module](Architecture And Module Design#storage-interface-module) is responsible for recording the data for each battery session. This is needed because there will be several times of play for the whole mini-game battery session, thus, such a storage class can be used to store all the information.
 - **Module Secret**: 
   - This module stores the data for all the mini-game battery sessions.
   - The implementation secret of this module is to use a storage class as an object in the game which can be used to store the data. And for each attribute in this object, there are get and set functions for them.


#### UI Module:
 ##### Questionnaire
 - **Reason for module existence**: 
   - This [module](Architecture And Module Design#questionnaire-module) enables the player to enter their information and stores these information.
 - **Module Secret**: 
   - It collects the player information such as user name, user age, if the player has a keyboard, if the player has a mouse.


##### Result
 - **Reason for module existence**: 
   - This [module](Architecture And Module Design#result-module) is for displaying the score and level for all measured abilities.
 - **Module Secret**: 
   - It displays the overall score and level for abilities Inhibition, Selective Visual, Object Recognition, Time To Contact, Pointing, Visuospatial Sketchpad. 


##### CountDownTimer
 - **Reason for module existence**: 
   - This [module](Architecture And Module Design#countdowntimer-module) is responsible for showing a timer on the left corner of the screen. It will give player the idea of the time remaining of the game.
 - **Module Secret**: 
   - The timer starts from a specific second and counts down until 0.


##### SceneSwitcher
 - **Reason for module existence**: 
   - This [module](Architecture And Module Design#sceneswitcher-module) is to load the specified scene on the screen.
 - **Module Secret**: 
   - Each scene is specified by a unique number id and the scene switcher will load the correct scene.



 ##### Menu
 - **Reason for module existence**: 
   - This [module](Architecture And Module Design#menu-module) is responsible for showing all games on the screen and freely selecting game(s) to play. 
 - **Module Secret**: 
   - Each game is represented as a button. When the player clicks the button, the system will jump to the corresponding game scene.


##### ActivateToggleAfterReading
- **Reason for module existence**: 
   - This [module](Architecture And Module Design#activatetoggleafterreading-module) The module is to only make a toggle interactable after the user has fully read some text as indicated by scrolling all the way down.
 - **Module Secret**: 
   - This module should be attached to the Toggle game object in the Info scene. It would only enable the players to click on the check-in button after they have fully read the whole product information.


##### AgeValidator
- **Reason for module existence**: 
   - This [module](Architecture And Module Design#agevalidator-module) is a validator meant to be applied to a Text Mesh Pro input field that ensures that only 2-digit ages which do not start with the digit 0 can be entered.
 - **Module Secret**: 
   - This module should be attached to the age input field in the Questionnaire scene. It would only enable the players to enter numbers 1 - 99 in this input field.
   


##### DisableGameButtons
- **Reason for module existence**: 
   - This [module](Architecture And Module Design#disablegamebuttons-module) This module is used to disable game icons when the games are already played. It's to guarantee that each game could only be played once.
 - **Module Secret**: 
   - This module should be attached to each game button object in the Menu scene. It would gray out the game buttons after the corresponding games have been played and the application goes back to the menu page again.


##### RadialScoreRing
- **Reason for module existence**: 
   - This [module](Architecture And Module Design#radialscorering-module) This module is used to show a radial ring "progress bar" to indicate the player's score.
 - **Module Secret**: 
   - This module should be attached to each ability object in the Result scene. It would show a radial ring in different colors and different lengths around an ability name based on the scores derived for the ability. 


##### SceneName  
- *Reason for module existence*:
    - This [module](Architecture And Module Design#timer-type-module) is for creating a timer. 
    - Multiple game modules need to use the timer([PUC-24, PUC-25](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#product-use-case-table)) to click the time between specific actions, that's where the module comes from.
    
- *Module Secret*:
    - This module provides methods to do the countdown timer, countup timer as will as getting the current time.
    - The value of timer is processed in milliseconds in the module, but the displayed timer would be rounded to only show one decimal.  

##### ShapedButton  
- *Reason for module existence*:  
    -  The ShapedButton module is for creating a button with a flexible shape, such as an image. For example, a balloon-shaped image could be made a button, where any part of the balloon can be clicked.    

- *Module Secret*:  
    -  In Unity, buttons are by default a rectangular shape. To change the shape of the button to an image, you can set the `alphaHitTestMinimumThreshold` value of an image to be `1f`. The smaller the value, the more the button is aligned to the shape of the image.  

##### SingleAbilityResultPage  
- *Reason for module existence*:  
    -  From the general result page, each cognitive or motor ability has a button to go to a scene dedicated to a cognitive or motor ability. This scene will describe to the user the definition of the ability and the related mini-games. All information specific to the ability can be conveyed to the user this way.

- *Module Secret*:  
    - When the user reaches the general result page, the scores are calculated and stored. The dedicated cognitive or motor ability page checks which page it is on using this module, and pulls the correct score and level to display on the screen.  

##### TextButton  
- *Reason for module existence*:  
    - Cognitive and motor abilities are described to the user through text. If the user would like to have more information about the ability, they can click on the text.

- *Module Secret*:  
    - This module inherits default classes provided by unity for the event handling. This includes `IPointerClickHandler`, `IPointerDownHandler`, `IPointerUpHandler`, `IPointerEnterHandler`, `IPointerExitHandler` interfaces. These are used for determining what happens when you hover, unhover, click, and release on the text to mimic behaviour of a regular button and provide interactivity to the user.  

##### ToggleSound  
- *Reason for module existence*:  
    - The player must be allowed to choose whether there is sound or not. The ToggleSound module provides functionality to see the current sound configuration and to change the sound configuration.

- *Module Secret*:  
    - The sound toggle is implemented as a button on the scene. The togglesound module provides the function for changing the "sound on" icon to a "sound off" icon and vice versa when the button is clicked. As well, this function turns the volume on and off when the button is clicked.  

##### Tooltip  
- *Reason for module existence*:   
    - Mini-games can only be played once in a session. When the game is done, it is grayed out in the menu scene. To further guide the user, if the user hovers over the icon of a game that is already played, a tooltip will appear to inform the user that they cannot play the game again.

- *Module Secret*:  
    - the tooltip and it's text is created at the start of the scene, but is hidden until the conditions of appearing has been met: when the user hovers over the icon of a game that they have already played. The tooltip is updated to follow the mouse regardless of if it is active in the scene.  

##### UIInteractionRecording  
- *Reason for module existence:  
    -  For testing and to monitor user experience, this module is used to record the amount of time that the user spends on a page.  

- *Module Secret*:   
    - This module has an elapsed time value that starts when the scene is loaded. The time value updates using the default update function in unity, and `deltaTime` to properly capture the number of seconds.  

##### VideoPlayerScript  
- *Reason for module existence*:  
    - On the instructions page of mini-games, a video preview supplements the instructions text by guiding the user with the visual elements of a video. Since there are many mini-games that need to be configured on different scenes, a script that can route the scene to the video location is necessary.
    
- *Module Secret*:
    - This modules allows for the developer to input the pathname of the video for this scene in the corresponding component section of this function in Unity. The pathname of the video is used by this module to ensure that the video component in this scene shows the correct video.
  


### Data Visualization and Storage on Backend

**[ElasticsearchThe Elk Stack](https://www.elastic.co/what-is/elk-stack)**
The visualization and storage of the data collected by our mini-games will be done using ELK stack, otherwise known as Elasticsearch. The ELK stack describes a combination of three popular open-source projects: Elasticsearch, Logstash and Kibana.

**[Amazon Elasticsearch Service](https://aws.amazon.com/elasticsearch-service/features/?nc=sn&loc=2)**
The Amazon Elasticsearch Service can be used for free with the Amazon Web Services (AWS) Free Tier, to manage setup, deployment, configuration, patching and monitoring of the Elasticsearch clusters. The AWS console allows creation of scalable secure and available Elasticsearch clusters with open source Elasticsearch APIs, Kibana compatability, and integration of Logstash.

**[Elasticsearch](https://www.elastic.co/elasticsearch/)**
Elasticsearch is a highly scalable and open source search and analytics engine that allows storing, searching, and analyzation of data in a JSON-like fashion. This engine supports advanced queries over relational databases, allowing for greater control over our data analysis. Our data be analyzed to show cognitive ability results using aggregations such as averages, percentiles, and deviations.

**Logstash**
 Logstash is an open source, server-side data processing pipeline used for collecting data from a variety of sources, and loading data into Elasticsearch

**[Kibana](https://www.elastic.co/kibana)**
Using queries from Elasticsearch, Kibana can be used to visualize data. Kibana offers the ability to represent the data in forms such as histograms, line graphs, pie charts, scatter plots, and more, depending on our needs, for each cognitive ability, or for the competency profile as a whole. As of right now, a bar graph will be used to represent the player's competency in the measured cognitive ability. 


### Controller
**Unity Action**
The input trigger in each mini-game will be abstracted as controller layer. For different controller, such layer will be bounded with different concrete method of inputs. The players will not be limited with their hardware device to finish the test. For this abstraction of controller, it could be done with Unity Actions framework which is already been built.

The control system of user input detection and game status change will be implemented using `Unity Action` framework as well as the [Controller](Architecture And Module Design#controller-adt-module) Module.



## 5. Module Interface
<!-- be careful to not leak the secrets
Dr.Smith example: https://gitlab.cas.mcmaster.ca/smiths/se2aa4_cs2me3/-/blob/master/Assignments/A4/A4Soln/Design%20Specification/spec.pdf
-->

### 5.1 Game Interface ADTs

#### `ImageHit` Module
----
**Uses**
 - TImage
 - Controller

**Syntax** 

**Imported Constants**: 
None  

**Imported Types**: 
- `Key`
- `MouseButton`  

**Exported Constants**: 
None  

**Exported Types**: 
None  


**Exported Access Programs**:  

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| ImageHit_init   |    |     |            |
| getGameplayData   |    |    `Seq` |            |    
  
**Semantics** 

**State Variables**
 - sprites:  `Sprite` <!-- The image object itself in editor-->
 - specifiedTheme: `string` <!-- The specified type of images-->
 - imageList: `Seq` of `Image` <!-- A list of ten images -->
 - serialNumber: N <!-- The serial number of the current image -->
 - gameplayData: `Seq` 


**State Invariant**  
(Image of ImageList & AdditionalList).ImageTime <= 3.00

**Assumptions and Design Decisions**
- `specifiedTheme` is the specified category of images.
- `imageList` is list of images displayed on the screen.
- `serialNumber` is the serial number of the current image.
- `gameplayData` is all the needed gameplay data.

**Access Routine Semantics**
- Start():
    - Description: Start is a a predefined function and is called when the attached scene is loaded. Prepares the game variables for the Image Hit mini-game.
    
- Update():
    - Description: Update is called once per frame. It updates time related variables, recognizes click events, and executes the stages in the Image Hit mini-game.


- GetGameplayData()
    - Description: Getter function for the Image Hit gameplay data.
    - Output: ImageHitData

**Local Type**:
- Type name: CTheme
    - Description: Type of themes of images. Each image has a certain theme.
   

**Local Functions**
- ImageHit_init():
    - Transition: To start the `Image Hit` game.
    - Output: None

- getImages():
    - Transition: Select the images of the specified theme and add them to the list of images needed for this round of game.
    - Output: The list of images.

- onOver():
    - Transition: This method will help `imageList` be prepared for the second part of `Image Hit` game.    If the player has done all the correct operations in the first ten images, three random images will join the image list and start the second part game. If the player makes less than 7 errors in the first ten images, the wrong images and three random correct images will be added to the image list to start the second part of the game. If the player makes 7 or more errors in the first ten images, the ten images will be re-added to the image list to enter the second stage of the game.
    - Output: None
    

- nextImg():
    - Transition: Display the image on the center of the screen.
    - Output: None

- onKey():
    -  Transition: If the player pressed the space bar to the current image, then the condition of whether hhe/she recognizes the image correctly will be recorded. The time between showing up of the image and the ppressing will be also recorded. The next image will be displayed.
    - Output: None

- pass():
    -  Transition: If the player does not press the space bar for the current image and 3 seconds has passed away, then the condition of whether hhe/she recognizes the image correctly will be recorded. The next image will be displayed.
    - Output: None

- randSort(l):
     - Transition: newList that random = new Random()
     - Output: out := new `Seq`;  ∀ item ∈ l ⇒ newList.Insert(random.Next(newList.Count), item)

- findImg():
    -  Transition: Find a certain image in image library.
    - Output: A certain image

- findTheme():
    -  Transition: Find a certain theme of images in image library.
    - Output: A certain theme of images.

- randtheme():
    -  Transition: Get a random theme from all themes of images in image library.
    - Output: A certain theme of images.

- getRandImg():
    -  Transition: Get a list of images from random themes of images in image library. The number of these iimages should be (10 - (3 or 4)).
    - Output: List of images.






#### `CatchTheThief` Module
----
**Uses**
 - Controller

**Syntax**

**Imported Constants**: 
None  

**Imported Types**: 
- `Key`
- `MouseButton` 

**Exported Constants**: 
 None  

**Exported Types**: 
 None

**Exported Access Programs**:  
  
| **Routine Name** | **In** | **Out** | **Exceptions** |  
| ----------------- | ------ | -------- | --------------- |  
| Start  |        |         |                 |
| Update   |       |      |
| GetGameplayData   |       |  `CatchTheThiefStorage`     |            

**Semantics**

**State Variables**

| **State Variable Name** | **Type** | **Description** |   
|--------------|----|-----| 
|`displayedSquares` |List<GameObject> |List of square game objects on which a thief or person image may appear |       
|`roundDuration`   |ℝ+| Amount of time spent in one round of the mini-game, in seconds |   
|`numberOfSquaresInGrid`   |$`ℕ^+`$| Number of squares in the mini-game  |  
|`thiefAppearInRound`   |𝔹| Boolean to determine if the thief appears in this round |                   
|`personAppearInRound`  |𝔹| Boolean to determine if the person appears in this round  |
|`keyPressTime`|ℝ+|Duration of time between when images appear and player presses the ThiefIdentified key|
|`iskeyPressed`|𝔹|Boolean to keep track if the player pressed the ThiefIdentified key in this round|
|`roundNumber`|$`ℕ^+`$|Round number of the "Catch The Thief" mini-game |
|`personImage`|`GameObject`|Variable to hold the person image game object|
|`thiefImage`|`GameObject`|Variable to hold the thief image game object |
|`isRoundOver`|𝔹|Boolean to keep track of if the round is over |
|`numberOfPeople`|$`ℕ^+`$|Number of regular people that will appear in this round |
|`imageOrder`|List<Images>|List of thief, person, and blank images that will appear in a round, where the index is the square index that it will appear on |
|`indexThiefAppearedLastRound`|ℕ+|List of thief, person, and blank images that will appear in a round, where the index of the images in this list indicates the index of the square the image will appear on |
|`ctfData`|CatchTheThiefStorage|Datatype to hold all game data in the "Catch The Thief" mini-game |

**Constants**:

| **State Variable Name** | **Type** | **Description** | **Value**|   
|--------------|----|-----|----|
|`MIN_PEOPLE`|ℕ+`|Minimum number of regular people when regular person appears in a round|1 |
|`MAX_PEOPLE`|ℕ+`|Maximum number of regular people when regular people appear in a round|3 |
|`MIN_ROUND_TIME`|ℝ+`|Minimum amount of round time|0.5 |
|`MAX_ROUND_TIME`|ℝ+`|Maximum amount of round time|1.5 |

**State Invariant**
- `indexThiefAppearedLastRound` ∈ [0, `numberOfSquaresInGrid`)
- `MIN_PEOPLE` ≤ `numberOfPeople` ≤ `MAX_PEOPLE`
- `MIN_ROUND_TIME` ≤ `roundDuration` ≤ `MAX_ROUND_TIME`


**Assumptions and Design Decisions**  
- `indexThiefAppearedLastRound` variable is necessary because there is no indication between each round in the game. As a result, it is possible that the thief may appear on the same square twice in two consecutive rounds. The player is only told to press the ThiefIndicated key once if the thief appears by itself, so the player may accidentally lose marks from their score in this scenario. If the thief did not appear in the previous round, or there was no previous round, this value is -1.
- `iskeyPressed` variable is necessary because we only want the first key press to be recorded, as the time of the first key press is used in the measurement of the cognitive abilities related to the game.


**Access Routine Semantics**

- Start():
    - Description:Start is a a predefined function and is called when the attached scene is loaded. It prepares the game variables for the "Catch The Thief" mini-game.
    - Transition:
        1. Call CTF_init() to initialize the game variables.
        2. Call ExecuteRound() to start the game.
    
- Update():
    - Description: Update is called once per frame. It updates time related variables, recognizes `ThiefIdentified` key presses, and executes the stages in the Catch The Thief mini-game.
    - Transition:
        1. Update `keyPressTime` according to time passed.
        2. If the player presses the `ThiefIdentified` key, and they have not pressed the key before:
            1. Toggle `isKeyPressed` to be true.
            2. Record the `keyPressTime` into the round storage.
        3. If the round is over, call ExecuteRound() to start a new round.
        
- GetGameplayData():
    - Description: Getter function for the "Catch the thief" gameplay data.
    - Output: `ctfdata`

**Local Type**:
- Type name: Images
    - Description: Images type for the different type of images that may appear in the game. The number of thief, and persons that will appear is random for each round. A thief image cannot appear on the same square as a person image. When determining the position of a thief and person image, the Images type simplifies the algorithm, because when the type is added to a list, the RamGenerator.PickNRandomElems() function can be used to shuffle the positions, after all the image items are added to the list. The index of a `THIEF` or `PERSON` type in the list indicates the square index that corresponds to the `THIEF` or `PERSON`. The `BLANK` value is for indicating when the square will have no image.
    
     | Enum Name     | Description  |
     | -------------- | ---- |
     | `THIEF` | Type to represent the appearance of a thief image in a round.|
     | `PERSON` | Type to represent the appearance of a person image in a round.|
     | `BLANK` | Type to represent the appearance of a no image in a round.|


**Local Functions**:

- CTF_init()
    - Description: Initializes all state variables and objects necessary for the Catch The Thief mini-game.
    - Transition:
        
     | Variable Name      | :=   |
     | -------------- | ---- |
     | `ctfData` | new CatchTheThiefStorage()|
     | `ctfData.Rounds` | new List<CatchTheThiefRound>()|
     | `keyPressTime` | 0|
     | `roundNumber` | 0|
     | `roundDuration` | `MAX_ROUND_TIME`|
     | `numberOfSquaresInGrid` | `displayedSquares.Count`|
     | `indexThiefAppearedLastRound` | 0|
     
    Call ClearSquares() to reset the screen displayed.
     
- ClearSquares()
    - Description: Initializes or resets the square game objects such that there are no person or thief images showing on the screen.
    - Transition:
        For each square gameobject in displayed squares: Set each image object attached to be SetActive(false).
            
- FillImageList()
    - Description: Calculates the number of thieves and people images that will appear in the round. The imageOrder list will be updated accordingly.
    - Transition:
        1. thiefAppearInRound := RamGenerator.GenerateARandomBool()
        2. If the thief appears in this round:
            1. Add a thief image to the image list.
            2. Determine if a regular person will appear in this round.
            3. If the thief does not appear in this round:
            1. Set `personAppearInRound` = true.
        3. If a person appears in this round:
            1. Randomly determine the number of people that will appear.
            2. Add one person image for each person that will appear to the image list.
        4. If the image list size is less than `numberOfSquareInGrid`, then add one blank image to the image list until the image list size and `numberOfSquaresInGrid` are the same.
        
- PrepareRound()
    - Description: Reset or Calculate the level variables for the next round.
    - Transition:
    
     | Variable Name    | := |
     | -------------- | ---- |
     |  `roundNumber`         |  `roundNumber` + 1      |
     |  `keyPressTime`  |  0 |
     |  `isRoundOver` |  false |
     |  `iskeyPressed`        |  false |
     |  `imageOrder`        |  new List<Images>()|
     
    - 1. If the `roundDuration` > `MIN_ROUND_TIME`: set `roundDuration` = `roundDuration` - `ROUND_DURATION_DECREMENT`.
    - 2. Call FillImageList().
    - 3. Initialize round variables:
        
     | Variable Name   | := |
     | -------------- | ---- |
     |  round         | new CatchTheThiefRound() |
     |  round.ThiefAppearInRound  |  thiefAppearInRound |
     |  round.PersonAppearInRound |  personAppearInRound |
     
    - 4. call RamGenerator.PickNRandomElems(`imageOrder`, `numberOfSquaresInGrid`) to randomize the appearance of police and people on the screen
    - 5. If the thief is set to appear on the same square as in the last round, randomize the list again.
        
- EndRound()
    - Description: Executes after the round duration has completed, saves round variables, and sets variable to execute the next round.
    - Transition:
        1. Store whether or not the key was pressed into the game round storage: `round.IsKeyPressed` = `isKeyPressed`.
        2. If the player did not press a key in this round (If `isKeyPressed` is false), set `round.KeyPressTime` = -1.
        3. Call ClearSquares() to clear the images from the screen.
        4. Set `isRoundOver` = true to allow the update function to call the next round.
        5. Call ctfData.Rounds.Add(round) to store the data for this game round.
                       
- DisplayImages(imagesToDisplay)
    - Description: Displays the person and thief images on the screen.
    - Transtion:
        - Go over each element in the `imagesToDisplay` list:
            - If the element at index i is Images.THIEF:
                1. Get the square at index i from `displayedSquares`.
                2. Enable the Thief image.
                3. Set `indexThiefAppearedLastRound` = i.
            - If the element at index i is Images.PERSON:
                1. Get the square at index i from `displayedSquares`.
                2. Enable the Person image.
                
- WaitRoundDuration()
    - Description: Displays the person and thief images on the screen for the duration of the round
    - Transition: Call WaitForSeconds(roundDuration).

- ExecuteRound()
    - Description: Execute one round of the CatchTheThief mini-game. StarCoroutine ensures that the function inside returns before continuing to the next function. First, the round variables are prepared. Next, the images are shown on the screen. Then the game starts for the game duration. Lastly, post-round variables are saved, and enables the next round to be executed.
    - Transition:
        1. Call StartCoroutine(PrepareRound()).
        2. Call StartCoroutine(DisplayImages(imageOrder)).
        3. Call StartCoroutine(WaitRoundDuration()).
        4. Call StartCoroutine(EndRound()).


#### Generic `AbstractBallGame<BallStorage, BallRoundStorage>` Module 
----
**Uses**
- `IBallStorage`
- `SceneSwitcher`
- `SceneName`
- `Position2D`
- `BallProjectile`
- `SoccerPlayer`
- `RamGenerator`

**Syntax**  

**Imported Constants**: 
None  

**Imported Types**: 
None

**Exported Constants**: 
- `NUMBER_OF_ROUNDS : ℕ = 3`
- `SECONDS_BETWEEN_ROUNDS = 1`

**Exported Types** : 
- `AbstractBallGame`

**Exported Access Programs**:  

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
|  `abstract` CalculateTargetRadius   |    |  ℝ+   |            |  
|  `abstract` GenerateDataForRound  |   ℝ+   |  `BallRoundStorage`   |               |
|  `abstract` SetupGame  |     |     |               |       
|  `abstract` StartRound  |     |     |               |    
|  StartGame  |     |     |               |    
|  InstantiateBallProjectile  | (`Position2D`, ℝ+, ℝ+, ℝ+, `Optional<ℝ+>`)    |  `BallProjectile`   |               |    
|  InstantiateSoccerPlayer  |  (`Position2D`, ℝ+)   |  `SoccerPlayer`   |               |  
|  GenerateInitialBallRadius  |     |    ℝ+ |               | 
|  GenerateActualTimeToContact  |     |    ℝ+ |               |
|  GetGameplayData  |     |  `BallStorage`   |               |
  

**Semantics** 
 
**State Variables**:  
- `ballStorage`: `BallStorage`


**State Invariant**:
None
 
**Assumptions and Design Decisions**: 
- `StartGame` is called before any other methods
- `GetGameplayData` is called only once the game has completed

**Access Routine Semantics**:
- CalculateTargetRadius():
    - Intent: Compute the radius of the target ring(s) in the game.
    - Exception: None
- GenerateDataForRound(`targetRingRadius` : ℝ+):
    - Intent: Generate the data used in a round of the game.
    - Exception: None
- SetupRound():
    - Intent: Performs any pre-game setup (if needed).
    - Exception: None
- StartGame():
    - Procedure: $`\begin{cases}
\texttt{ballStorage := new BallStorage()} \\
\texttt{ballStorage.Rounds = new Seq<BallRoundStorage>()} \\
\texttt{ballStorage.TargetRadius = CalculateTargetRadius()} \\
\texttt{SetupGame()} \\
\forall i \in \mathbb{N} \land 1 \le i \le \texttt{NUMBER\_OF\_ROUNDS} :         \begin{cases}
StartRound()
\end{cases} \\
\texttt{SceneSwitcher.Load(SceneName.MENU\_SCENE)}
\end{cases}`$ 
    - Output: None 
    - Exception: None
    - Note: In the C# implementation, this method's functionality is realised through two methods: this one and `Start()`. `Start()` is needed by all Unity game objects.

- InstantiateBallProjectile(`ballPosition` : `Position2D`,
            `targetRingRadius` : ℝ+, `ballInitialRadius` : ℝ+,
            `actualTimeToContact` : ℝ+, `ballTimeBeforeDisappearance` : `Optional<ℝ+>`):
    - Intent: Instantiate a ball projectile at the given position with the given initial radius such that it will grow to the target ring radius in a time equal to to the actual time-to-contact. If a disappearance time is provided, after this amount of time has elapsed since the ball has appeared, it should disappear.
   - Output: The instantiated ball.
   - Exception: None

- InstantiateSoccerPlayer(`ballPosition` : `Position2D`, `initialBallRadius` : ℝ+):
    - Intent: Instantiate a soccer player at the ball position provided and scale the player's size relative to provided initial radius of the ball.
   - Output: The instantiated soccer player.
   - Exception: None

- GenerateInitialBallRadius(`targetRingRadius`: ℝ+):
   - Output: $`\texttt{targetRingRadius * RamGenerator.GenerateARamNum(MIN\_BALL\_RADIUS\_AS\_PERCENTAGE\_OF\_TARGET\_RING\_RADIUS,
                MAX\_BALL\_RADIUS\_AS\_PERCENTAGE\_OF\_TARGET\_RING\_RADIUS)}`$
   - Exception: None

- GenerateActualTimeToContact():
   - Output: $`\texttt{RamGenerator.GenerateARamNum(MIN\_TIME\_TO\_CONTACT\_IN\_SECONDS,
                MAX\_TIME\_TO\_CONTACT\_IN\_SECONDS)}`$
   - Exception: None

- GetGameplayData():
     - Output: `ballStorage`
     - Exception: None


**Local Constants**:
- `MIN_BALL_RADIUS_AS_PERCENTAGE_OF_TARGET_RING_RADIUS : ℝ+ = 0.01F`
- `MAX_BALL_RADIUS_AS_PERCENTAGE_OF_TARGET_RING_RADIUS : ℝ+ = 0.3F`
- `MIN_TIME_TO_CONTACT_IN_SECONDS : ℕ = 5`
- `MAX_TIME_TO_CONTACT_IN_SECONDS : ℕ = 10`

##### Generic `AbstractBallGameWithKeyInput<BallStorage, BallRoundStorage>` Module
---
**Extends**
- `AbstractBallGame<BallStorage, BallRoundStorage>`

**Uses**
- `IBallStorage`
- `BallProjectile`
- `Timer`

**Syntax**  

**Imported Constants**: 
None  

**Imported Types**: 
None

**Exported Constants**: 
None

**Exported Types** : 
- `AbstractBallGameWithKeyInput`

**Exported Access Programs**:  

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
|  `abstract` EndRound   | (`BallRoundStorage`, Seq of `BallProjectile`, ℝ+, ℝ+)    |    |            |  
|  WaitForInputOrTimeExpires |  (ℝ+, ℝ+, ∅ → 𝔹, `BallRoundStorage`, Seq of `BallProjectile`)     
  

**Semantics** 
 
**State Variables**:  
None


**State Invariant**:
None
 
**Assumptions and Design Decisions**: 
- `EndRound` is called when a round is over.

**Access Routine Semantics**:
- EndRound(`ballRound`: `BallRoundStorage`, `ballProjectiles` : Seq of `BallProjectile`, `beginTime` : ℝ+, `endTime` : ℝ+):
    - Intent: Performs actions that should be done when a round has completed in the implementing ball game.
    - Exception: None
- WaitForInputOrTimeExpires(`beginTime` : ℝ+, `maxTimeToWait` : ℝ+, `inputReceived` : ∅ → 𝔹, `ballRound` : `BallRoundStorage`, `ballProjectiles` : Seq of `BallProjectile`):
    - Intent: 
      1. First, wait until either:
        - `inputReceived` returns `True`
        - `currentTime - beginTime > maxTimeToWait` where the `currentTime` is continually updated
      2. Then, call `EndRound(ballRound, ballProjectiles, beginTime, currentTime)`
   - Exception: None

##### `CatchTheBall` Module
----
**Extends**
- `AbstractBallGameWithKeyInput<CatchTheBallStorage, CatchTheBallStorage.BallRound>`

**Uses**
- `IBallStorage`
- `CatchTheBallStorage`
- `CatchTheBallStorage.BallRound`
- `BallProjectile`
- `SoccerPlayer`
- `Timer`

**Syntax**  

**Imported Constants**: 
None  

**Imported Types**: 
- Key

**Exported Constants**: 
- `SECONDS_FOR_GLOVES_TO_MOVE : ℝ+ = 0.5F`
- `SECONDS_FOR_GLOVES_TO_REMAIN_IDLE : ℝ+  = 1`

**Exported Types** : 
None

**Exported Access Programs**:  

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
|  SetupGame   |    |    |            |  
|  StartRound |     |    |               |
|  GenerateDataForRound  |   ℝ+   |  `CatchTheBallStorage.BallRound`   |               |       
|  CalculateTargetRadius  |     |  ℝ+    |               |    
|  EndRound  |  (`BallRoundStorage`, Seq of `BallProjectile`, ℝ+, ℝ+)   |     |               |    
  

**Semantics** 
 
**State Variables**:  
- `TargetRing` : `GameObject`
- `LeftGlove` : `GameObject`
- `RightGlove` : `GameObject`
- `LeftGloveStartingPosition` : `Position2D`
- `RightGloveStartingPosition` : `Position2D`


**State Invariant**:
None
 
**Assumptions and Design Decisions**: 
- The `GameObject` state variables are set from the Unity Editor.
- The target ring is invisible in the game but is what is used to calculate the actual time-to-contact.
- Gloves are only used for visual effect. All calculations are done against the target rings. As a result, using the Unity Editor, it should be ensured that the gloves are scaled so they appear the same size as the target ring and one glove is to the ring's left and one is to its right.

**Access Routine Semantics**:
- SetupRound():
    - Procedure: $`
\begin{cases}
\texttt{LeftGloveStartingPosition := LeftGlove.position} \\
\texttt{RightGloveStartingPosition := RightGlove.position}
\end{cases}`$
    - Exception: None

- StartRound():
    - Procedure: $`\begin{cases}
\texttt{BallRound ballRound := GenerateDataForRound(ballStorage.TargetRadius))} \\
\texttt{Position2D ballPosition := new Position2D(0,0)} \\
\texttt{InstantiateSoccerPlayer(ballPosition, ballRound.InitialBallRadius)} \\
\texttt{BallProjectile ballProjectile := InstantiateBallProjectile(} \\
\texttt{        ballPosition,} \\
\texttt{        ballStorage.TargetRadius,} \\
\texttt{        ballRound.InitialBallRadius,} \\
\texttt{        ballRound.ActualTimeToContact,} \\
\texttt{        null} \\
\texttt{)} \\
\texttt{WaitForInputOrTimeExpires(} \\
\texttt{          Timer.now(),} \\
\texttt{          2 * ballRound.ActualTimeToContact,} \\
\texttt{          () => Key.anyKey.isPressed,} \\
\texttt{          [ballProjectile],} \\
\texttt{          ballRound} \\
\texttt{)}
\end{cases}`$ 
    - Output: None 
    - Exception: None

- GenerateDataForRound(`targetRingRadius` : ℝ+):
    - Output: `ballRound` where:
      - `ballRound.InitialBallRadius := GenerateInitialBallRadius(targetRingRadius)`
      - `ballRound.ActualTimeToContact := GenerateActualTimeToContact()`
    - Exception: None

- CalculateTargetRadius():
    - Output: Return the target radius of the `TargetRing` object.
    - Exception: None

- EndRound(`ballRound`: `BallRoundStorage`, `ballProjectiles` : Seq of `BallProjectile`, `beginTime` : ℝ+, `endTime` : ℝ+):
    - Procedure: $`\begin{cases}
\texttt{ballRound.PredictedTimeToContact := endTime - beginTime} \\
\texttt{ballStorage.Rounds.Add(ballRound)} \\
\texttt{MoveGlovesToTargetRing(SECONDS\_FOR\_GLOVES\_TO\_MOVE)} \\
\texttt{Timer.wait(SECONDS\_FOR\_GLOVES\_TO\_MOVE)} \\
\texttt{Timer.wait(SECONDS\_FOR\_GLOVES\_TO\_REMAIN\_IDLE)} \\
\texttt{MoveGlovesToOriginalPosition()} \\
\texttt{Timer.wait(SECONDS\_FOR\_GLOVES\_TO\_MOVE)} \\
\texttt{Timer.wait(SECONDS\_BETWEEN\_ROUNDS)}
\end{cases}`$
    - Output: None
    - Exception: None


**Local Functions**:
- MoveGlovesToTargetRing(`duration` : ℝ+) -> ∅:
  - Procedure: Moves the left and right gloves inwards towards where the invisible target ring is.
  - Output: None
  - Exception: None
- MoveGlovesToOriginalPosition() -> ∅:
  - Procedure: Moves the left and right gloves back to where they were when the round started. The animation should last for a duration equal to `SECONDS_FOR_GLOVES_TO_MOVE`.
  - Output: None
  - Exception: None

##### `SaveOneBall` Module
---
**Extends**
- `AbstractBallGameWithKeyInput<SaveOneBallStorage, SaveOneBallStorage.BallRound>`

**Uses**
- `IBallStorage`
- `SaveOneBallStorage`
- `SaveOneBallStorage.BallRound`
- `BallProjectile`
- `SoccerPlayer`
- `Timer`

**Syntax**  

**Imported Constants**: 
None  

**Imported Types**: 
- Key

**Exported Constants**: 
- `SECONDS_FOR_GLOVE_TO_MOVE : ℝ+ = 0.5F`
- `SECONDS_FOR_GLOVE_TO_REMAIN_IDLE : ℝ+  = 1`
- `LEFT_BALL_KEY : Key = Key.A`
- `RIGHT_BALL_KEY : Key = Key.L`

**Exported Types** : 
None

**Exported Access Programs**:  

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
|  SetupGame   |    |    |            |  
|  StartRound |     |    |               |
|  GenerateDataForRound  |   ℝ+   |  `SaveOneBallStorage.BallRound`   |               |       
|  CalculateTargetRadius  |     |  ℝ+    |               |    
|  EndRound  |  (`BallRoundStorage`, Seq of `BallProjectile`, ℝ+, ℝ+)   |     |               |    
  

**Semantics** 
 
**State Variables**:  
- `LeftTargetRing` : `GameObject`
- `RightTargetRing` : `GameObject`
- `Glove` : `GameObject`
- `GloveStartingPosition` : `Position2D`


**State Invariant**:
None
 
**Assumptions and Design Decisions**: 
- The `GameObject` state variables are set from the Unity Editor.
- The target rings are invisible in the game but they are what is used to calculate the actual time-to-contact.
- The glove is only used for visual effect. All calculations are done against the target rings. As a result, using the Unity Editor, it should be ensured that the glove is scaled so it appears the same size as the target ring and it is placed horizontally in between both target rings.

**Access Routine Semantics**:
- SetupRound():
    - Transition: $`\texttt{GloveStartingPosition := LeftGlove.position}`$
    - Exception: None

- StartRound():
    - Procedure: $`\begin{cases}
\texttt{BallRound ballRound := GenerateDataForRound(ballStorage.TargetRadius))} \\
\texttt{Position2D leftBallPosition := LeftTargetRing.position} \\
\texttt{Position2D rightBallPosition := RightTargetRing.position} \\
\texttt{InstantiateSoccerPlayer(leftBallPosition, ballRound.InitialBallRadius)} \\
\texttt{InstantiateSoccerPlayer(rightBallPosition, ballRound.InitialBallRadius)} \\
\texttt{BallProjectile leftBallProjectile := InstantiateBallProjectile(} \\
\texttt{        leftBallPosition,} \\
\texttt{        ballStorage.TargetRadius,} \\
\texttt{        ballRound.InitialLeftBallRadius,} \\
\texttt{        ballRound.LeftActualTimeToContact,} \\
\texttt{        null} \\
\texttt{)} \\
\end{cases}`$ 
$`\begin{cases}
\texttt{BallProjectile rightBallProjectile := InstantiateBallProjectile(} \\
\texttt{        rightBallPosition,} \\
\texttt{        ballStorage.TargetRadius,} \\
\texttt{        ballRound.InitialRightBallRadius,} \\
\texttt{        ballRound.RightActualTimeToContact,} \\
\texttt{        null} \\
\texttt{)} \\
\texttt{WaitForInputOrTimeExpires(} \\
\texttt{          Timer.now(),} \\
\texttt{          2 *} min(\texttt{ballRound.LeftActualTimeToContact}, \texttt{ballRound.RightActualTimeToContact})  \\
\texttt{          () => Key.LEFT\_BALL\_KEY.isPressed} \lor \texttt{Key.RIGHT\_BALL\_KEY.isPressed} \\
\texttt{          [leftBallProjectile, rightBallProjectile],} \\
\texttt{          ballRound} \\
\texttt{)}
\end{cases}`$ 
    - Output: None 
    - Exception: None

- GenerateDataForRound(`targetRingRadius` : ℝ+):
    - Output: `ballRound` where:
      - `ballRound.InitialLeftBallRadius := GenerateInitialBallRadius(targetRingRadius)`
      - `ballRound.InitialRightBallRadius := GenerateInitialBallRadius(targetRingRadius)`
      - `ballRound.LeftActualTimeToContact := GenerateActualTimeToContact()`
      - `ballRound.RightActualTimeToContact := GenerateActualTimeToContact()`
    - Exception: None

- CalculateTargetRadius():
    - Output: Return the target radius of the `LeftTargetRing` (or equally the `RightTargetRing`) object.
    - Exception: None

- EndRound(`ballRound`: `BallRoundStorage`, `ballProjectiles` : Seq of `BallProjectile`, `beginTime` : ℝ+, `endTime` : ℝ+):
    - Procedure: $`\begin{cases}
\texttt{predictedLeftBallArrivedFirst : 𝔹 := Key.LEFT\_BALL\_KEY.isPressed} \\
\texttt{ballRound.PredictedTimeToContact := endTime - beginTime} \\
\texttt{leftBallActuallyArrivedFirst : 𝔹 := ballRound.LeftActualTimeToContact ≤ ballRound.RightActualTimeToContact} \\
\texttt{ballRound.DidPredictFirstArrivingBall := predictedLeftBallArrivedFirst ≡ leftBallActuallyArrivedFirst} \\
\texttt{ballStorage.Rounds.Add(ballRound)} \\
\texttt{MoveGlovesToTargetRing(SECONDS\_FOR\_GLOVES\_TO\_MOVE, predictedLeftBallArrivedFirst)} \\
\texttt{Timer.wait(SECONDS\_FOR\_GLOVE\_TO\_MOVE)} \\
\texttt{Timer.wait(SECONDS\_FOR\_GLOVE\_TO\_REMAIN\_IDLE)} \\
\texttt{MoveGlovesToOriginalPosition()} \\
\texttt{Timer.wait(SECONDS\_FOR\_GLOVE\_TO\_MOVE)} \\
\texttt{Timer.wait(SECONDS\_BETWEEN\_ROUNDS)}
\end{cases}`$
    - Output: None
    - Exception: None


**Local Functions**:
- MoveGloveToTargetRing(`duration` : ℝ+, `moveLeftHand` : 𝔹) -> ∅:
  - Procedure: $`\begin{cases}
\texttt{Move glove to LeftTargetRing} &\texttt{if moveLeftHand} \\
\texttt{Move glove to RightTargetRing} &\texttt{otherwise}
\end{cases}`$ 
  - Output: None
  - Exception: None
- MoveGlovesToOriginalPosition() -> ∅:
  - Procedure: Moves glove back to `GloveStartingPosition`. The animation should last for a duration equal to `SECONDS_FOR_GLOVE_TO_MOVE`.
  - Output: None
  - Exception: None

##### `JudgeTheBall` Module
---
**Extends**
- `AbstractBallGame<JudgeTheBallStorage, JudgeTheBallStorage.BallRound>`

**Uses**
- `IBallStorage`
- `JudgeTheBallStorage `
- `JudgeTheBallStorage.BallRound`
- `BallProjectile`
- `SoccerPlayer`
- `Timer`

**Syntax**  

**Imported Constants**: 
None  

**Imported Types**: 
- Key

**Exported Constants**: 
None

**Exported Types** : 
None

**Exported Access Programs**:  

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|   
|  StartRound |     |    |               |
|  GenerateDataForRound  |   ℝ+   |  `SaveOneBallStorage.BallRound`   |               |       
|  CalculateTargetRadius  |     |  ℝ+    |               |       
  

**Semantics** 
 
**State Variables**:  
- `LeftTargetRing` : `GameObject`
- `MiddleTargetRing` : `GameObject`
- `RightTargetRing` : `GameObject`
- `Slider` : `Slider`
- `SubmitButton` : `Button`
- `FirstToArriveText` : `Text`
- `LastToArriveText` : `Text`


**State Invariant**:
None
 
**Assumptions and Design Decisions**: 
- The `GameObject` state variables are set from the Unity Editor.
- `Slider`, `SubmitButton`, `FirstToArriveText`, and `LastToArriveText` are all initially invisible. 

**Access Routine Semantics**:
- StartRound():
    - Procedure: $`\begin{cases}
\texttt{BallRound ballRound := GenerateDataForRound(ballStorage.TargetRadius))} \\
\texttt{Position2D fastBallPosition := LeftTargetRing.position} \\
\texttt{Position2D playerBallPosition := MiddleTargetRing.position} \\
\texttt{Position2D slowBallPosition := RightTargetRing.position} \\
\texttt{InstantiateSoccerPlayer(fastBallPosition, ballRound.InitialBallRadius)} \\
\texttt{InstantiateSoccerPlayer(playerBallPosition, ballRound.InitialBallRadius)} \\
\texttt{InstantiateSoccerPlayer(slowBallPosition, ballRound.InitialBallRadius)} \\
\texttt{BallProjectile fastBallProjectile := InstantiateBallProjectile(} \\
\texttt{        fastBallPosition,} \\
\texttt{        ballStorage.TargetRadius,} \\
\texttt{        ballRound.InitialFastBallRadius,} \\
\texttt{        ballRound.FastBallActualTimeToContact,} \\
\texttt{        ballRound.TimeBeforeDisappearence} \\
\texttt{)} \\
\end{cases}`$ 
$`\begin{cases}
\texttt{BallProjectile playerBallProjectile := InstantiateBallProjectile(} \\
\texttt{        playerBallPosition,} \\
\texttt{        ballStorage.TargetRadius,} \\
\texttt{        ballRound.InitialPlayerBallRadius,} \\
\texttt{        ballRound.PlayerBallActualTimeToContact,} \\
\texttt{        ballRound.TimeBeforeDisappearence} \\
\texttt{)} \\
\texttt{BallProjectile slowBallProjectile := InstantiateBallProjectile(} \\
\texttt{        slowBallPosition,} \\
\texttt{        ballStorage.TargetRadius,} \\
\texttt{        ballRound.InitialSlowBallRadius,} \\
\texttt{        ballRound.SlowBallActualTimeToContact,} \\
\texttt{        ballRound.TimeBeforeDisappearence} \\
\texttt{)} \\
\end{cases}`$ 
$`\begin{cases}
\texttt{Timer.wait(ballRound.TimeBeforeDisappearence)} \\
\texttt{Slider.MakeVisible()} \\
\texttt{SubmitButton.MakeVisible()} \\
\texttt{Slider.minValue := ballRound.FastBallActualTimeToContact} \\
\texttt{Slider.maxValue := ballRound.SlowBallActualTimeToContact} \\
\texttt{Slider.value := (Slider.minValue + Slider.maxValue) / 2} \\
\end{cases}`$
$`\begin{cases}
\texttt{buttonHasBeenClicked : 𝔹 := false} \\
\texttt{SubmitButton.OnClick := () =>}
\begin{cases}
\texttt{ballRound.PredictedTimeToContact = Slider.value} \\
\texttt{ballStorage.Rounds.Add(ballRound)} \\
\texttt{Slider.MakeInvisible()} \\
\texttt{SubmitButton.MakeInvisible()} \\
\texttt{buttonHasBeenClicked := true}
\end{cases} \\
\texttt{Timer.wait(() => buttonHasBeenClicked ≡ true)}
\end{cases}`$
    - Output: None 
    - Exception: None

- GenerateDataForRound(`targetRingRadius` : ℝ+):
    - Output: `ballRound` where:
      - `ballRound.InitialFastBallRadius := GenerateInitialBallRadius(targetRingRadius)`
      - `ballRound.InitialPlayerBallRadius := ballRound.InitialFastBallRadius * RamGenerator.GenerateARamNum(MIN_PLAYER_BALL_RADIUS_AS_PERCENTAGE_OF_FAST_BALL_RADIUS,
                MAX_PLAYER_BALL_RADIUS_AS_PERCENTAGE_OF_FAST_BALL_RADIUS)`
      - `ballRound.InitialSlowBallRadius := ballRound.InitialPlayerBallRadius * RamGenerator.GenerateARamNum(MIN_PLAYER_BALL_RADIUS_AS_PERCENTAGE_OF_FAST_BALL_RADIUS,
                MAX_PLAYER_BALL_RADIUS_AS_PERCENTAGE_OF_FAST_BALL_RADIUS)`
      - `ballRound.FastBallActualTimeToContact := GenerateActualTimeToContact()`
      - `ballRound.PlayerBallActualTimeToContact := ballRound.FastBallActualTimeToContact + RamGenerator.GenerateARamNum(MIN_ADDITIONAL_SECONDS_IN_TIME_TO_CONTACT,
                MAX_ADDITIONAL_SECONDS_IN_TIME_TO_CONTACT)`
      - `ballRound.SlowBallActualTimeToContact := ballRound.PlayerBallActualTimeToContact + RamGenerator.GenerateARamNum(MIN_ADDITIONAL_SECONDS_IN_TIME_TO_CONTACT,
                MAX_ADDITIONAL_SECONDS_IN_TIME_TO_CONTACT)`
      - `ballRound.TimeBeforeDisappearence := MIN(ballRound.SlowBallActualTimeToContact,
                ballRound.FastBallActualTimeToContact)
                - RamGenerator.GenerateARamNum(MIN_SECONDS_BEFORE_BALL_DISAPPEARANCE,
                MAX_SECONDS_BEFORE_BALL_DISAPPEARANCE)`
    - Exception: None

- CalculateTargetRadius():
    - Output: Return the target radius of the `LeftTargetRing` (or equally the `MiddleTargetRing` or `RightTargetRing`) object.
    - Exception: None

**Local Constants**:
- `MIN_PLAYER_BALL_RADIUS_AS_PERCENTAGE_OF_FAST_BALL_RADIUS : ℝ+ = 0.01`
- `MAX_PLAYER_BALL_RADIUS_AS_PERCENTAGE_OF_FAST_BALL_RADIUS : ℝ+  = 0.3`
- `MIN_SLOW_BALL_RADIUS_AS_PERCENTAGE_OF_FAST_BALL_RADIUS : ℝ+ = 0.5`
- `MAX_SLOW_BALL_RADIUS_AS_PERCENTAGE_OF_FAST_BALL_RADIUS : ℝ+ = 0.8`
- `MIN_ADDITIONAL_SECONDS_IN_TIME_TO_CONTACT : ℕ = 1`
- `MAX_ADDITIONAL_SECONDS_IN_TIME_TO_CONTACT : ℕ = 3`
- `MIN_SECONDS_BEFORE_BALL_DISAPPEARANCE : ℕ  = 2`
- `MAX_SECONDS_BEFORE_BALL_DISAPPEARANCE : ℕ = 4`


#### Balloons Module
----
**Uses**    
 - Timer  
 - Storage
 - TimeAndPosition
 - BalloonsStorage
 - Controller  
 - Position2D  

**Syntax**  

**Imported Constants**: 
None  

**Imported Types**: 
- `Key`
- `MouseButton` 

**Exported Constants:**  
None  

**Exported Types** :  
None  

**Exported Access Programs**:  
  
| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
|Start      |    |     |            | 
|Update      |    |     |            | 
|GetGameplaydata   |    | `BalloonsStorage`  |            |

**Semantics**  

**State Variables**:

| **State Variable Name** | **Type** | **Description** |   
|--------------|----|-----| 
|`level`     |ℕ    |Variable for which round number the game is currently on.|             
|`levelBalloonSize`   |ℝ+    | The balloon size, which starts at 1.5. This value will be used for the x and y scale values in the unity object. This variable decrements by a value of 0.2 every level, until it reaches a minimum value of 0.3.|   
|`destinationPoint`   |`Position2D` | x and y position of the random balloon.|  
|`destinationClickTime`   |ℝ+ | Amount of time between when the random balloon appeared, and when the player clicked on the random balloon. |                   
|`clicks`  |`List<TimeAndPosition>`  | Sequence of unsuccessful clicks in the current round, including the time when the click was done, and the position of the click. If there are no unsuccessful clicks, this list is empty .|
|`isBeingHeld`|`boolean`|Boolean value for cueing function execution upon recognizing click actions by the player.|
|`isBallonInCenter`|`boolean`|Boolean value for cueing function execution upon recognizing a successful balloon click action.|
|`initClickTime`|ℝ+|Time value between each unsuccessful click.|
|`balloonSizeAfterDecrement`|ℝ+|Size of the balloon after decrement.|
|`worldMousePos`|`Vector3`|Vector representation of conversion of the mouse position to world position.|
|`pos`|`Position2D`|Position2D representation of the world position.|
|`balloonsData`|`BalloonsStorage`|Holds all game data in the balloons mini-game.|
|`round`|`BalloonsRound`|Holds all game data in each round of the balloons mini-game.|
  
  
**Constants**:

| **State Variable Name** | **Type** | **Description** | **Value**|   
|--------------|----|-----|----|
|`MINX`|ℝ+|Minimum x pixel on the screen where the balloon could appear.|-5.8 |
|`MAXX`|ℝ+|Maximum x pixel on the screen where the balloon could appear.|5.8 |
|`MINY`|ℝ+|Minimum y pixel on the screen where the balloon could appear.|-3.4 |
|`MAXY`|ℝ+|Maximum x pixel on the screen where the balloon could appear.|3.4 |
|`GAME_DURATION`|ℝ+|Maximum game time duration, constant to be 40 seconds.|40 |
|`centerPoint`|`Vector3`|x and y coordinates of the center point, is constant.|(0, 0, 0) |
|`MIN_BALLOON_SIZE`|ℝ+|Minimum balloon size that can appear on the screen.|0.05  |
|`MAX_BALLOON_SIZE`|ℝ+|Minimum balloon size that can appear on the screen.|0.25  |
|`BALLOON_SIZE_DECREMENT`|ℝ+|Decrement value when balloon size decreases.|0.2 |
  
  
**Game Animation Variables**:

| **Variable Name** | **Type** | **Description** | |   
|--------------|----|-----|----|
|`balloonAnimationDisplayTime`|ℝ+|The time duration for the balloon popping animation.|
|`previousBalloonPos`|`Vector3`|The position of the previous balloon image in the animation.|
|`previousBalloonSize`|`Vector3`|The scale of the previous balloon image in the animation.|
|`balloonFrame1`|`GameObject`|Frame 1 of the balloon popping animation.|
|`balloonFrame2`|`GameObject`|Frame 2 of the balloon popping animation.|
|`balloonFrame3`|`GameObject`|Frame 3 of the balloon popping animation.|

**State Invariants**:
- `gameTimer`  $`\lt`$  40 
- `MIN_BALLOON_SIZE` $`\leq`$ `levelBalloonSize` $`\leq`$ `MAX_BALLOON_SIZE`
- `MINX` $`\leq`$ `destinationPoint`.x $`\leq`$ `MAXX`
- `MINY` $`\leq`$ `destinationPoint`.y $`\leq`$ `MAXY`
- `level` $`\geq`$ 0

**Assumptions and Design Decisions:**   
- Instructions of the game: In each round of the game, a random balloon will appear on the screen. The player must try to press the center of the balloon as fast as possible, with as little clicks as possible. The player does not move to the next round until they successfully click on the balloon on the screen at least once. As the rounds continue, the balloons that appear on the screen get smaller aand smaller.

**Access Routine Semantics:**   

- Start():
   - Description: Start is a a predefined function and is called when the attached scene is loaded.
   - Transition: Balloon_init() 
   
- Update():
   - Description: Update is a predefined function in unity and is called at every frame.
   - Transition:
       1. Increment `destinationClickTime`, `initClickTime` and `balloonPiecesDisplayTime`.
       2. Call DisplayBalloonPiecesImg() to display the balloon image.
       3. If there is a successful click action in the game.
           1. If the balloon should appear in the center for the next round:
               1. Call ClickOnCenterBalloon$`()`$`.
           2. If the balloon should appear in a random position in the next round:
               1. Call PrepareDestinationBalloon$`()`$ to prepare the variables for the next round.
               2. Call StoreDestinationBalloonInfo to store the round variables.
            3. Set `isBeingHeld` to false to disallow click actions.
        4. If there is not a successful click action, call PressNotOnObject() to record unsuccessful click information.
   
- GetGameplayData():
    - Description: Getter function for the Balloons gameplay data
    - Output: `balloonsData`
   
**Local Functions:**   

- Balloon_init():  
  - Description: Initializes all state variables necessary for the Balloons mini-game.
  - Transition: The following variables are set in the order the are listed in the table

     | Variable Name      | :=   |
     | -------------- | ---- |
     | `balloonsData` | new balloonsStorage$()$|
     | `balloonsData.Rounds` | new List`<balloonsRound>`$()$|
     | `level` | 0|
     | `levelBalloonSize` | 1.5|
     | `destinationPoint` | new Position2D(0, 0)|
     | `clicks` | new List`<TimeAndPosition>`$()$|
     | `gTimer` | GAME_DURATION|
     | `isBeingHeld` | false|
     | `isBalloonInCenter` | false|
     | `balloonPiecesDisplayTime` | 100|
  
- ClickOnCenterBalloon()
    - Description: ClickOnCertainBalloon is called when the player is going to click on the balloon object that would appears on the center. It will set up the game state for the next round and store the gameplay data for the finished round.
    - Transition
        1. Set variables to prepare for the variable calculations of the next round
        
         | Variable Name      | :=   |Description |
         | -------------- | ---- | -- |
         | `previousBalloonPosition` | this.gameObject.transform.localPosition|Save the previous balloon round info. |
         | `previousBallonSize` | this.gameObject.transform.localScale|Save the previous balloon round info. |
         | `balloonSizeAfterDecrement` | this.gameObject.transform.localScale.x - BALLOON_SIZE_DECREMENT|Determine balloon size after the predefined size decrementinfo. |
         
         2. Decrease the balloon size if balloon size after decrement is no less than the minimum allowed balloon size.
         3. Set the balloon position to be the center position.
         4. Set variables for the next round.
        
         | Variable Name      | :=   |Description |
         | -------------- | ---- | -- |
         | `isBalloonInCenter` | false|Toggle the isBallooInCenter bool for the next balloon. The next balloon should appear in a random position. |
         | `level` | level+1|Increment the round number. |
         
         5. Save variables for the previous round
         
         | Variable Name      | :=   |Description |
         | -------------- | ---- | -- |
         | `round.DestinationClickTime` | destinationClickTime|Update the finished round's game play data. |
         | `round.SuccessClickPoint` | convertWorldToPosition2D()|Get and set the position of the finished round's successful click. |
         6. Call balloonsData.Rounds.Add(round) to add the round information into the storage.
  
- PrepareDestinationBalloon
    - Description: PrepareDestinationBalloon is called when the player is going to click on the balloon that would appears on a random position. It will set up the game state for the current round.
    - Transition:
            1.

         | Variable Name      | :=   |Description |
         | -------------- | ---- | -- |
         | `previousBalloonPos` | this.gameObject.transform.localPosition| Save the previous balloon round info. |
         | `previousBalloonSize` | this.gameObject.transform.localScale| Save the previous balloon round info. |
         | `localX` | RamGenerator.GenerateARamNum(MINX, MAXX)| Generate random x values for the random balloon position (local position). |
         | `localY` | RamGenerator.GenerateARamNum(MINY, MAXY)| Generate random y values for the random balloon position (local position). |
         | `destinationClickTime` | 0| Reset destinationClickTime when the balloon appears in ramdom position. |
         | `initClickTime` | 0| Reset the click time timer for the time between clicks. |
         | `isBalloonInCenter` | true| Toggle the isBalloonInCenter value because The next balloon should appear at the center. |
         | `levelBalloonSize` | this.gameObject.transform.localScale.x| Set the local state variables. |
         | `destinationPoint` | new Position2D(localX, localY)| Set the local state variables. |
         
         2. Display balloon at the random position calculate.

- StoreDestinationBalloonInfo
    - Description: StoreDestinationBalloonInfo is called after PrepareDestinationBalloon is called. It will store the position and size of the destination balloon in the current round to a round object.
    - Transition:

         | Variable Name  | :=   |
         | -------------- | ---- | 
         | `round` | new BalloonsRound()| 
         | `round.DestinationPoint` | destinationPoint| 
         | `round.LevelBalloonSize` | levelBalloonSize| 
         | `round.Clicks` | new List`<TimeAndPosition>``()|

- OnMouseDown():
   - Description: OnMouseDown is a predefined function in unity and is called when the user presses the select button while over the collider.To use this function, you need to add the collider component into Unity. DO NOT CHANGE THE METHOD NAME.
   - Transition: If the click button is held down, then:

     | Variable Name      | :=   |
     | -------------- | ---- |
     | Vector3 worldMousePos | Camera.main.ScreenToWorldPoint(Input.mousePosition)|
     | isBeingHeld | true|
     | balloonAnimationDisplayTime|0 |

- convertWorldToPosition2D():
   - Description: Gets the world position and converts it into a Position2D object.
   - Transition:

     | Variable Name      | :=   |
     | -------------- | ---- |
     | Vector3 worldMousePos | Camera.main.ScreenToWorldPoint(Input.mousePosition)|
     | Position2D pos | new Position2D(worldMousePos.x, worldMousePos.y)|
  - Output: pos

   
- PressNotOnObject():
   - Description: PressNotOnObject is the function called when there is a click action, and this click attempt on the balloon is unsuccessful.
   - Transition: If the select button is held down, then:

     | Variable Name      | :=   |
     | -------------- | ---- |
     | Position2D pos | convertWorldToPosition2D()|
     | TimeAndPosition timeAndPosition | new TimeAndPosition(initClickTime, pos)|
     | round.Clicks | round.Clicks.Add(timeAndPosition)|
     | initClickTime | 0|

- DisplayBalloonPopAnimation():
    - Description: DisplayBalloonPopAnimation controls the display of game objects balloonFrame1, balloonFrame2, balloonFrame3. It will generate the explosion animation of a balloon when the balloon is clicked.
    - Transition:
        1. Show frame 1 of animation and set all others to false.
        2. Show frame 2 of animation and set all others to false.
        3. Show frame 3 of animation and set all others to false.

 #### Squares Module
----
**Uses**    
 - Timer   
 - Controller  
 - RamGenerator
 - Square  
 - SquaresStorage  

**Syntax**  

**Imported Constants**: 
None

**Imported Types**: 
- `MouseButton`
- `Square` 

**Exported Constants:**

| **Variable Name** | **Type** | **Value** | 
|--------------|----|-----|
|`SQUARE_WIDTH`      |ℝ+    |1     |
|`SQUARE_CANVAS_WIDTH`  |ℝ+    | 10  |
|`SQUARE_CANVAS_HEIGHT`  |ℝ+    | 10  |
|`STARTING_NUMBER_OF_HIGHLIGHTED_SQUARES`|ℕ+ | 3  |
|`CLICK_SQUARE_HIGHLIGHT_DURATION`|ℝ+ | 0.25  |
|`MAX_HIGHLIGHTED_SQUARES`|ℕ+ | 10  |
|`HIGHLIGHTED_COLOR`|`Color` | Color32(0xFF, 0xFF, 0, 0xFF)  |
|`UNHIGHLIGHTED_COLOR`|`Color` | Color32(0xAA, 0xAA, 0xAA, 0xFF)  |
|`PRIMARY_BUTTON`|ℕ+ | 0  |
|`MAXIMUM_RECORDED_CLICKS`|ℕ+ | 20  |

**Exported Types** :  
None  

**Exported Access Programs**:  
  
| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
|Squares_init      |    |     |            | 
|getGameplayData   |    | `Seq`  |            |

**Semantics**  

**State Variables**:

| **Variable Name** | **Type** |  **Description** |  
|--------------|----|------------|  
|`displayedSquares`  |[`GameObject`]    | List of square game objects in the Unity Squares scene.               | 
|`doneButton` | `Button`   | Button for when the user is finished recalling the square sequence.             |
|`squareHighlightInterval` | ℝ+   | Time duration between each square highlight.      |
|`squareHighlightDuration` | ℝ+    | Time duration that square is highlighted for.    |
|`numberOfHighlightedSquares` | ℕ+   | Number of highlighted squares in a round.            |
|`squaresToHighlight` | [`GameObject`]    | List of square objects in the game that will be highlighted.             |
|`highlightedSquares` | [`IndexAndPosition`]   | List of squares in the order that the game highlighted them.             |
|`recalledSquares` | [`IndexAndPosition`]   | List of squares in the order inputted by the player.            |
|`recallTime` | ℝ+    | Duration of time spent recalling squares.       |
|`doneButtonPressed` | `bool`   | Boolean for whether the done button was pressed.            |
|`canClick` | `bool`   | Boolean for if the player can click on the squares.            |
|`isClicked` | `bool`   | Boolean for if the player clicked on a square.            |
|`squareScript` | `Square`   | Square object to hold the script attached to the square.           |
|`clickedSquareId` | ℕ+   | Id of the square game object.            |
|`squarePosition` | `Position2D`   | Position of the square game object.            |
|`squareIndexAndPosition` | `IndexAndPosition`   | Index and position of a square game object.            |
|`roundNumber` | ℕ+   | Round number of the square mini-game.            |
|`worldMousePos` | `Vector3`   | Mouse position.             |
|`col` | `Collider2D`   | 2D collider variable.             |
|`squareObjectToHighlight` | `GameObject`   | Variable to hold game object.             |
|`totalSquareClicks` | ℕ+   | Number of clicks in a round.             |
|`squareSpriteRenderer` | `SpriteRenderer`   | SpriterRenderer object variable.             |
|`squaresData` | `SquaresStorage`   | Datatype to hold all game data in the balloons mini-game.          |
|`round` | `SquaresRound`   | `Datatype to hold game data for every round in balloons mini-game.`|            

**State Invariant:**   
- `highlightedSquares` ⊆ `displayedSquares`
- `recalledSquares`  ⊆ `displayedSquares`
- `highlighedSquares.length` = `numOfHighlightedSquares`


**Assumptions and Design Decisions:**
- `Squares_init` is called before any other method
- `SQUARE_HIGHLIGHT_INTERVAL`, and `SQUARE_HIGHLIGHT_DURATION` are in seconds

**Access Routine Semantics:**    
- Start():
    - Description: Start is a a predefined function and is called when the attached scene is loaded. Prepares the game variables for the Squares mini-game.
    - Transition: 
        1. Call Squares_init() to initialize game variables.
        2. Call ExecuteRound() to begin the first round of the squares mini-game.
    
- Update():
    - Description: Update is called once per frame. It updates time related variables, recognizes click events, and executes the stages in the Squares mini-game.
    - Transition: 
        1. Update the timer value.
        2. If the player clicks on a square, call ClickOnSquare().
        3. If the player clicks the "done" button, call ExecuteRound().

- GetGameplayData()
    - Description: Getter function for the Squares gameplay data.
    - Output: squaresData
    
**Local Functions:**

- Squares_init()
     - Description: Initializes all state variables and objects necessary for the Squares mini-game.
     - Transition: AssignSquareIdValue() and
 
    | **Variable Name** | **:=** |  
    |--------------|------------|  
    |squaresData        | new SquaresStorage()       |   
    |squaresData.Rounds | new List`<SquaresRound>`()   |  
    |numberOfHighlightedSquares |       STARTING_NUMBER_OF_HIGHLIGHTED_SQUARES  |  
    |squareHighlightInterval | 0.7   |  
    |squareHighlightDuration | 0.7   |  
    |recallTime | 0 |  
    |roundNumber |0 |  


- AssignSquareIdValue()
    - Initializes the id value of each square in the game object list.Regardless of the number of square game objects, this ensures that each square has a unique id.
    - Transition: For every square in displayedSquares, assign an Id to it.

- FlipSquareColour(squareObjectToChangeColour, colourToChangeTo)
    - Description: Changes the colour of the square game object given to the colour given.
    - Transition: 
        1. Get the script of the square game object given.
        2. Call the function in the script to change the square colour  
        
- HighlightSquare(indexOfSquareToHighlight,highlightDuration)
    - Description: Highlight an individual square for a predetermined number of seconds. This function is type IEnumerator because it is called as a coroutine and ensures that all actions within this function execute with the correct wait duration in between. The square is highlighted for a specified amount of time, and during that time,it must stay that color.
  - Transition:
      1. Get the correct square object from displayedSquares using the indexOfSquareToHighlight.
      2. Call FlipSquareColour() with the square object and `HIGHLIGHTED_COLOUR`.
      3. Wait for the highlightDuration.
      4. Call FlipSquareColour() again to change the colour of the square to the regular colour.
  
- HighlightSequenceStage()
    - Description: Function for displaying the highlight sequence.
    - Transition: 
      1. Initialize the gameplay data variables for the round.
      2. Select the squares for the highlight sequence.
      3. Display the square highlight sequence.
      4. Clear the list of squares recalled by the player for the new round.

- HighlightSquareSequence(listOfSquares, durationToWaitBetweenHighlight)
    - Description: Highlight a sequence of squares one by one with each lit up for a predetermined number of seconds.This function is type IEnumerator because it is called as a coroutine and ensures that all actions within this function execute with the correct wait duration in between.
    - Transition:
      1. Go through each square that was selected for highlighting in listOfSquares.
          1. Highlight the square using HighlightSquare function.
          2. Add the highlighted square to HighlightedSquares to record that it was in the highlight. sequence.
          
- RecallSequenceStage()
    - Function for preparing the game to get the recall sequence from player.
    - Transition:
      1. Set the game variables for the upcoming round, enable the "done" button and enable click inputs.
      2. Calculate game variables for the upcoming round.
     
- EndRound()
    - Description: Executes after the player presses the "done" button. Stores all the information of the round. 
    - Transition:
      1. Disables the "done" button and disable click inputs.

- DoneButtonPressAction()
    - Description: Function recognizing that the player is done recalling the square sequence. This function is attached to the "done" button.
    - Transition:
        1. Record the recall time.
        2. Disable the "done" button.
        3. Add the round information to the storage object.

- GameObjectToIndexAndPosition(targetSquareObject)
    - Description: Given a game object, get an index and position object.
    - Output: Position2D object with the game object's index and position.

- ClickOnSquare()
    - Description: Executes after the player on a square in the recall sequence stage. The square clicked is identified and added to the gameplay data variable.
    - Transition:
        1. Get the mouse position.
        2. Check if the click is on the 2D collider.
        3. Identify the square clicked and highlight it.
        4. Record the square clicked in the RecalledSquares list, if the number of squares recalled in this round is less than MAXIMUM_RECORDED_CLICKS.

- ExecuteRound()
    - Description:Execute one round of the Squares mini-game. StarCoroutine ensures that the function inside returns before continuing to the next function. First, the "done" button and clicks must be disabled, since the highlight square sequence stage should not allow submitting a recall sequence. Next, the recall stage enables the "done" button and allows the player to click on squares to indicate their answer.
    - Transition:
        1. Call EndRound().
        2. Call HighlightSequenceStage().
        3. Call RecallSequenceStage().
        
- PrepareRound()
    - Description: Set the level variables for the next round. The number of squares that are highlighted increase until a maximum of MAX_HIGHLIGHTED_SQUARES at a time.
    - Transition:
        1. If numberOfHighlightedSquares < MAX_HIGHLIGHTED_SQUARES, then numberOfHighlightedSquares += 1
        
 
### 5.2 Ability Measurement Related ADTs

##### `AbilityName` Module
------
**Uses**  
N/A

**Syntax**

**Imported Constants**  
None

**Imported Types**  
None

**Exported Constants**  
None

**Exported Types**  
AbilityName = {POINTING, INHIBITION, SELECTIVE_VISUAL, VISUOSPATIAL_SKETCHPAD, TIME_TO_CONTACT, OBJECT_RECOGNITION}

  
**Exported Access Programs**  
None


  
**Semantics**

**State Variables**  
None


**State Invariant**  
None
   


##### `AbilityLevel` Module
------
**Uses**  
N/A

**Syntax**

**Imported Constants**  
None

**Imported Types**  
None

**Exported Constants**  
None

**Exported Types**        
AbilityLevel = {EXCELLENT, GOOD, OK, POOR, VERY_POOR, NOT_KNOWN}

  
**Exported Access Programs**     
None


  
**Semantics**    

**State Variables**    
None


**State Invariant**  
None

#### `SelectiveVisualMeasure` Module
------
**Uses**  
- CatchTheThief  
- Balloons  
- Squares

**Syntax**

**Imported Constants**  
None

**Imported Types**  
None

**Exported Constants**  
None

**Exported Types**  
None

  
**Exported Access Programs**

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| evaluateBalloonsScore |     |  ℕ           |           | 
| evaluateCTFScore |     |  ℕ           |           | 
| evaluateSquaresScore |     |  ℕ           |           | 
| getSubScoreForBalloons |     |  `SubscoreStorage`      |    | 
| getSubScoreForCTF |     |  `SubscoreStorage`      |    | 
| getSubScoreForSquares |     |  `SubscoreStorage`      |    |

  
**Semantics**

**State Variables**
- `balloonsData`:`Seq`
- `ctfData`: `Seq`
- `squaresData` : `Seq`
- `balloonsScore`: ℕ
- `ctfScore`: ℕ
- `squaresScore`: ℕ
- `subScoreBalloons`: `SubscoreStorage`
- `subScoreCTF`: `SubscoreStorage`
- `subScoreSquares`: `SubscoreStorage`


**State Invariant**  
None
   
**Assumptions and Design Decisions**
- (0 ≤ ctfScore ≤ 100) ∧ (0 ≤ balloonsScore ≤ 100) ∧ (0 ≤ squaresScore ≤ 100) : the score is evaluated over 100

   
**Access Routine Semantics**

- getGamePlayData()
    - Transition: 

    |         | **:=** |
    |--------------|----|
    | balloonsData |Balloons.getGamePlayData()  |
    | ctfData |CatchTheThief.getGamePlayData()  |
    | squaresData | Squares.getGameplayData()|

    
- evaluateSquaresScore()
   - Transition: The score will be the average score of the score for each round. ∀ ctfData.Rounds: Compare the highlighted score sequence and recalled square sequence and adjust score based on number of missing squares. The mark deduction for a missing square is `100 / numberOfHighlightedSquares`.
    
     

- evaluateCTFScore()
    - Transition: 

      The score will be calculated based on the average move time between when the balloon object appears on the screen, and when the player moves the cursor to the balloon and clicks on it.

         | **Avg Key Pressing Time** | score |  
         |--------------|-------|  
         |  ≤ 0.15         | 100     |
         |  > 0.15           | - (Avg Key Pressing Time - 0.15) / 0.015    |
        


- evaluateBalloonsScore()
    - Transition: 

      The score will be calculated based on the average move time between when the balloon object appears on the screen, and when the player moves the cursor to the balloon and clicks on it.

         | **Avg Move Time** | score |  
         |--------------|-------|  
         |  ≤ 0.15         | 100     |
         |  > 0.15           | - (Avg Move Time - 0.15) / 0.015    |
        



- getSubScoreForCTF()
   - Output: out := subScoreCTF
   - Exception: None

- getSubScoreForSquares()
   - Output: out := subScoreSquares
   - Exception: None

 
- getSubScoreForBalloons()
   - Output: out := subScoreBalloons
   - Exception: None





#### `InhibitionMeasure` Module
----
**Uses**  
- Balloons
- CatchTheThief  
- ImageHit  

**Syntax**

**Imported Constants**  
None

**Imported Types**  
None

**Exported Constants**  
None

**Exported Types**  
None

  
**Exported Access Programs**

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| evaluateBalloonsScore |     |  ℕ           |           | 
| evaluateCTFScore |     |  ℕ           |           | 
| evaluateImageHitScore |     |  ℕ           |           | 
| getSubScoreForBalloons |     |  `SubscoreStorage`      |    | 
| getSubScoreForCTF |     |  `SubscoreStorage`      |    | 
| getSubScoreForImageHit |     |  `SubscoreStorage`      |    |


**Semantics**

**State Variables**
- `balloonsData`:`Seq`
- `ctfData`: `Seq`
- `imageHitData` : `Seq`
- `balloonsScore`: ℕ
- `ctfScore`: ℕ
- `imageHitScore`: ℕ
- `subScoreBalloons`: `SubscoreStorage`
- `subScoreCTF`: `SubscoreStorage`
- `subScoreImageHit`: `SubscoreStorage`



**State Invariant**  
None
   
**Assumptions and Design Decisions**
- (0 ≤ balloonsScore ≤ 100) ∧ (0 ≤ ctfScore ≤ 100) ∧ (0 ≤ imageHitScore ≤ 100): the score is evaluated over 100
- In the measurement based on Balloons, a quick and success first click on the balloon object in its destination position will result in a higher `score`.
- In the measurement based on Catch The Thief game, a success void of pressing when the Police appears will result in a higher `score`.
- In the Image Hit game, if the player misrecognizes the image for one time, his gameplay data will be reflected in measurement of this ability.
   
**Access Routine Semantics**

- getGamePlayData()
  - Transition: 

    |  | **:=** |
    |--------------|----|
    | balloonsData |Balloons.getGamePlayData()  |
    | ctfData |CatchTheThief.getGamePlayData()  |
    | imageHitData | ImageHit.getGameplayData()|



- evaluateThiefScore()
   - Transition:

    |  | **:=** |
    |--------------|----|
    | thiefScore | <ul>∀ ctfData.Rounds:  <li>isThiefAppeared ∧ isPersonAppeared ∧ isKeyPressed ⇒ score - 10</li> <li>¬ isThiefAppeared ∧ isPersonAppeared ∧ isKeyPressed ⇒ score - 10</li> <li>isThiefAppeared ∧ ¬ isPersonAppeared ∧ ¬ isKeyPressed ⇒ score - 5</li> </ul> | 
    
- evaluateImageScore()
  - Transition: Set the initial imageScore as 100. For every unique image.ImageId in ImageList, if its corresponding image.ImageMark is `False` for only one time, imageScore - 10. 



- evaluateBalloonsScore()
    - Transition: 

      The score will be calculated based on the average move time between when the balloon object appears on the screen, and when the player moves the cursor to the balloon and clicks on it.

         | **Avg Move Time** | score |  
         |--------------|-------|  
         |  ≤ 0.15         | 100     |
         |  > 0.15           | - (Avg Move Time - 0.15) / 0.015    |
        

      If the player did not click on the balloon at the first try, we will cutdown marks for the unsuccessful click; if the player completes all rounds perfectly, they would also get bonus mark. We decide to implement it through score multiplier variable:

         | **Number Of Un Success Click** | score multiplier |  
         |--------------|-------|  
         |  0           | 1.2     |
         |  ≤ 3         | 1.1   |
         |  ≤ 5         | 1   |
         |  ≤ 10         | 0.9   |
         |  ≤ 15         | 0.8   |
         |  > 15         | 0.6   |

    The adjusted score will be `score * score multiplier*.




- getSubScoreForCTF()
   - Output: out := subScoreCTF
   - Exception: None

- getSubScoreForImageHit()
   - Output: out := subScoreImageHit
   - Exception: None

 
- getSubScoreForBalloons()
   - Output: out := subScoreBalloons
   - Exception: None








#### `ObjectRecognitionMeasure` Module
----
**Uses**  
- ImageHit

**Syntax**

**Imported Constants**  
None

**Imported Types**  
None

**Exported Constants**  
None

**Exported Types**  
None

  
**Exported Access Programs**

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| getImageScore |     |  ℕ           |           |  

  
**Semantics**

**State Variables**
- `od`: `Seq`
- `imageScore`: ℕ


**State Invariant**  
None
   
**Assumptions and Design Decisions**
- (0 ≤ imageScore ≤ 100) : the score is evaluated over 100
- In the Image Hit game, if the player recognizes the image correctly for one time, his gameplay data will be reflected in measurement of this ability.

   
**Access Routine Semantics**

- getGamePlayData()
  - Transition: od = ImageHit.getGameplayData()
  - Output: None


- evaluateImageScore()
   - Transition: 
       - For first ten images in ImageList, if image.ImageMark is `True`, `imageScore` + 8; else, for the images started from the eleventh, if the image.ImageMark with the same image.ImageId turns to `True`, imageScore + 8. 
        - In this way, the highest score player can get is 80. Players with great performance of average image.ImageTime (only counts when it ≠ 3. and image.ImageMark is `True`) may get different bonus points from the rest 20 points.
   - Output: none
    



- getImageScore()
   - Transition: none
   - Output: out := imageScore






#### `TimeToContactMeasurement` Module
------
**Uses**  
- Ball

**Syntax**

**Imported Constants**  
None

**Imported Types**  
None

**Exported Constants**  
None

**Exported Types**  
None

**Exported Access Programs**

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| getContactScore |     |  ℕ           |           |  

  
**Semantics**

**State Variables**
- `gameData` : `Seq`
- `contactScore`: ℕ



**Assumptions and Design Decisions**
- Init is called before any other method
- (0 ≤ contactScore ≤ 100): the score is evaluated over 100
- In the Ball game round one, the more accurate that estimated time of the target to arrive at contact point would result in higher score.
- In the Ball game round two, the short time for player to pick the correct target will result in higher score.
- In the Ball game round three, the more correct trials will result in higher score.

**Access Routine Semantics**
- TimeToContactMeasurement_Init()
    - Transition: 

      |  | **:=** |
      |--------------|----|
      |gameData |Ball.getGamePlayData()|
      |contactScore     |  0|
                  

- getContactScore()
   - Output: out := contactScore
   - Exception: None



    
- evaluateScore()
    - Transition: 
    
      |  | **:=** |
      |--------------|----|
      |contactScore | <ul><li>GameData.RespondTime = GameData.DistanceR1 ÷ GameData.TargetR1.GetSpeed() ⇒ score + 5</li><li>GameData.RespondTime - GameData.DistanceR1 ÷ GameData.TargetR1.GetSpeed() ∈ (0,1] ⇒ score + 3</li><li>GameData.RespondTime - GameData.DistanceR1 ÷ GameData.TargetR1.GetSpeed() ∈ (1, 2] ⇒ score + 1</li><li>GameData.PickedTarget = GameData.TargetR2A ∧ GameData.TargetR2B.GetSpeed() ≤ GameData.TargetR2A.GetSpeed() ⇒ score +5</li><li>GameData.PickedTarget = GameData.TargetR2B ∧ GameData.TargetR2B.GetSpeed() $`\ge`$ GameData.TargetR2A.GetSpeed() ⇒ score +5 </li><li>GameData.DistanceR3 ÷ GameData.TargetR3.GetSpeed() > GameData.ReferenceTime ∧ GameData.TargetEarlier = False ⇒ score +5</li><li>GameData.DistanceR3 ÷ GameData.TargetR3.GetSpeed() ≤ GameData.ReferenceTime ∧ GameData.TargetEarlier = True ⇒ score +5 |


#### `PointingMeasure` Module
------
**Uses**  
- Balloons

**Syntax**

**Imported Constants**  
None

**Imported Types**  
None

**Exported Constants**  
None

**Exported Types**
  
**Exported Access Programs**

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| EvaluateBalloonsScore |     |             | 
| GetSubScoreForBalloons |     |  ℕ           |           | 

  
**Semantics**

**State Variables**

| **Variable Name** | **Type** | **Value**|   
|--------------|----|---|
| `balloonsData` |`BalloonsStorage`  |Balloons.GetGameplayData()|
| `balloonsScore` |ℕ+  |0|
| `subScoreBalloons` |`SubscoreStorage`  |SubscoreStorage()|


**State Invariant**  
None
   
**Assumptions and Design Decisions**
- (0 ≤ balloonsScore ≤ 100): the score is evaluated over 100
- If the player did not successfully click within the time limit, there is still a score calculated using the distance the cursor was, from the destination point at the time limit. 
- If the player was very close to the balloon radius, or on the balloon radius, they would get a higher score for their attempt.
   
**Access Routine Semantics**  

- EvaluateBalloonsScore()
    - Description: Calculates the pointinging score of a player in the Balloons mini-game by taking the average of the player's time to click, distance of successful click, number of clicks in a round, and the size of the successful click.
    - Transition:
        1. Initialize variables for score calculation.
        2. For each round in balloonsData.Rounds.
            3. Call MatchLevelClickTimeToScoreBalloons() to calculate the score depending on amount of time it took to click on the balloon.
            4. Call MatchMultipleClicksToScore() to calculate score depending on number of clicks before successful click.
            5. Call Position2D.Distance2D() to calculate score depending on the distance that the successful click was from the center of the balloon.
        3. For each unsuccessful click in each round, calculate a score depending on the distance the unsuccessful click was from the center of the balloon.
        4. Using all the scores calculated so far, determine an average score for each round.
        5. Calculate the average score in the entire game.
        6. Multiply the game average score by a multiplier depending on the number of rounds played.
        7. Call UpdateSubScoreForBalloons() to save the Balloon's score value.

- GetSubScoreForBalloons()
    - Description: Gets the pointing score record of a player in the Balloons mini-game.
    - Output: balloonsScore

**Local Functions:

- UpdateSubScoreForBalloons()
    - Description: Create an subscore object to store the score and weight for the balloons minigame pointing score.
    - Transition: Sets the score values for the Balloons game:

| **Variable Name** | **Value**|
|--------------|---|
| `subScoreBalloons.AbilityName`  |AbilityName.POINTING|
| `subScoreBalloons.GameName`  |GameName.BALLOONS|
| `subScoreBalloons.Score`  |balloonsScore|
| `subScoreBalloons.Weight`  |2|

- MatchLevelClickTimeToScoreBalloons(clickTime)
    - Description: Determines the player's click score based on the time that they spent to click on the balloon.
    - Transition: 
        1. The player's `score` starts at 100.
        2. If the `clickTime`  $\leq$ 0.15, then return 100.
        3. Else, subtract 0.15 from `clickTime` and deduct 1.5 points from the `score` for every 0.015 units between the click position and balloon center.
        4. Ensure that the `score` is not less than 0
    - Output: `score`

- MatchDistanceToScore(closenessToCenter)
    - Description: Calculates a score depending on how close the successful click was from the center of the balloon.
    - Transition:
        1. The player's `score` starts at 100.
        2. If the `closenessToCenter` $\leq$ 0.05, then return 100. 
        3. Else, subtract 0.05 from the `score` and  deduct 5 points for every 0.05 units that the click was from the center of the balloon.

- MatchMultipleClicksToScore(numOfClicks)
    - Description: Calculates the accuracy of the clicks, if there is more than one click, with the other clicks being unsuccessful.
    - Transition: Return a score based on the following:

| **`numOfClicks` value** | **Score**|   
|--------------|---|
| 1 |100|
| 2  |95|
| 3 |90|
| Any other value  |85|

- MatchRoundsPlayedToScore(roundsPlayed)
    - Description: Calculates a consistency score depending on the number of rounds the player played. If a player does not play enough rounds, their score may inaccurate, or too high, as the earlier balloons are easier.
    - Transition: Return a multiplier value based on the following:

| **`roundsPlayed` value** | **Multiplier value**|   
|--------------|---|
| < 10 |0.4|
| < 15 |0.6|
| < 20 |0.8|
| < 23 |0.9|
| Any other value |1|

#### `VisuospatialSketchpadMeasure` Module
------
**Uses**  
- Squares
- StringSimilarity

**Syntax**

**Imported Constants**  
None

**Imported Types**  
None

**Exported Constants**  
None

**Exported Types**
  
**Exported Access Programs**

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| evaluateSquaresScore |     |            |           | 
| getSubScoreForSquares |     |   `SubscoreStorage` |           |

  
**Semantics**

**State Variables**
- `squaresData`: `SquaresStorage`
- `squaresScore`: ℕ
- `subScoreSquares`: `SubscoreStorage`


**State Invariant**  
None
   
**Assumptions and Design Decisions**
- (0 ≤ squaresScore ≤ 100): the score is evaluated over 100
   
**Access Routine Semantics**

- getGamePlayData()
  - Transition: squaresData := Squares.getGamePlayData()

- evaluateSquaresScore()
    
    - Transition: 
         tempScore := 100, ∀ rounds in squaresData, calculate the scores for each round, calculate an average, and use the averages to calculate a final balloonScore. 

         In the current round, the the highest score that the player could reach is as in the table:

         | **Values for `NumberOfHighlightedSquares`** |highest **squaresScore** |  
         |--------------|----|  
         |  3     | 60       |  
         |  4     | 70       |
         |  5     | 80       |  
         |  6     | 90       |
         |  7 or more    | 100  |
         

         The player's mark will be cut down based on the `Recall Time`. If after the cut down, the score is lower than 0, then the score should be 0 instead of a negative value.

         Values for `RecallTime`:

         | `RecallTime` - (`NumberOfHighlightedSquares`*0.5 + 1) | cut down of **squaresScore** |  
         |--------------|----|  
         |  ≤ 0       | - 0        |  
         |  ≤ 0.3     | - 5        |
         |  ≤ 0.6     | - 10       |  
         |  ≤ 0.9     | - 15       |
         |  ≤ 1.2     | - 20       |
         |  > 1.2      | - 30       |

         If the player fails to reproduce the order and positions of highlighted squares, the number of gaps(the number of skips), as well as the number and position distance of mismatches(the number of wrongly selected squares) will be used to calculate the the cut down of score:


         | **Number of Gaps** |cut down of **balloonScore** |  
         |--------------|----|  
         |  n  | (highest **squaresScore**/n) * n      |
         

         | **Distance of Mismatch** |cut down of **balloonScore** |  
         |--------------|----|  
         |  closenessToCorrectSquare  | - (8 + closenessToCorrectSquare / 40)  |
         


        To make the player play enough rounds, there will be mark deduction for not playing enough rounds:

         | **Count Of Rounds** |cut down of **balloonScore** |  
         |--------------|----------|  
         |  0           | - 100    |
         |  1           | - 60     |
         |  2           | - 50     |
         |  3           | - 40     |
         |  4           | - 30     |
         |  5           | - 10     |
         |  6           | - 0      |
         |  7 or more   | + 5      |



        The player would get some bonus marks if they correctly recall a long enough highlighted square sequence:

         | **Number Of Highlighted Squares** | bonus mark |  
         |--------------|-------|  
         |  < 6         | 0     |
         |  6           | 5     |
         |  7           | 10    |
         |  8 or more   | 20    |
         



- getSubScoreForSquares()
   - Output: out := subScoreSquares
   - Exception: None






### 5.3 Overall System Management




#### `BatterySessionManagement` ADT Module
----
**Uses**:  
- Storage   
- Games
- UI

**Syntax** 
 
**Imported Constants**:  
None    

**Imported Types** :  
`GameStorage`    

**Exported Constants**:  
None    

**Exported Types** :  
None    

**Exported Access Programs**:  

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| start()  |    |     |            | 
| ifMeasureCalled    |  | 𝔹 |  |
  
**Semantics** 
 
**State Variables**:  
- player: `PlayerStorage`
- sessionId: Guid  
- gameOrder: [`GameName`]  
- gameData: [`GameStorage`]  
- measureResult: [(AbilityName, ℕ, AbilityLevel)]  
- batteryStartTime: ℝ  
- batteryEndtime: ℝ
- measureEnd : 𝔹 
 
**State Invariant**:   
  
**Assumptions and Design Decisions**:
- `sessionId` is a string that is global unique. It's to identify each battery session.
- `measureEnd` is a bool variable to represent whether all measurement modules are called.

**Access Routine Semantics**: 
-  Start():
     - Transition: 
     <ul>
     <li>Fill in player, sessionId, gameOrder, gameData;</li>
     <li>AbilityManagement.Measure();</li>
     <li>Fill in subScoreSeq and overallScoreSeq;</li>
     <li>Fill in batterySessionStorage;</li>
     <li>storeGameData();</li>
     </ul>

     - Output:None
     - Exception:None

-  ifMeasureCalled()
     - Transition: None
     - Output: measureEnd
    - Exception: None
 


**Local Functions**: 
- storeGameData():
     - Transition: ∀ m ∈ `games` 
        - Storage.store(sessionId, (user, sessionId, games, m.getGamePlayData())
     - Output: None
     - Exception: None
 

 




#### `AbilityManagement` ADT Module
----
**Uses**:  
- SelectiveVisualMeasure  
- InhibitionMeasure  
- ObjectRecognitionMeasure  
- TimeToContactMeasurement  
- PointingMeasure  
- VisuospatialSketchpadMeasure

**Syntax**  

**Exported Constants**:  
None  

**Exported Types** :  
None  

**Exported Access Programs**:  

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| getSubScoreSeq      |[(AbilityName, GameName, ℕ, ℝ)]  |     |       | 
| getOverallScoreSeq  |[(AbilityName, ℕ, AbilityLevel)]  |     |     | 
| measure     |       |    |            | 
  
**Semantics** 
 
**State Variables**:  
- `subScoreSeq`: [(AbilityName, GameName, ℕ, ℝ)]
- `overallScoreSeq`: [(AbilityName, ℕ, AbilityLevel)]
 
**State Invariant**:   
None

**Assumptions and Design Decisions**
- This module imports all measurement modules as it need to call methods from them to get score of the ability in games.
- `subScoreSeq` is an object, where the object has the fields: ability name, the game name, the score of the ability in that game, and the weightage of that game in terms of the cognitive ability, i.e. (AbilityName, GameName, Score, Weight)
    - Weightage value should be a set of {1, 2}
    
- `overallScoreSeq` is an object, where the object has the fields: ability name, the overall score of the ability, and the level of the ability, i.e. (Abilityname, Score, Level)


**Access Routine Semantics**: 
- measure():
    * Transition: measureAllGames(); updateSubScoreSeq; calculateOverallScoreSeq;
    * Output: None
    * Exception: None


- getSubScoreSeq()
  * Transition: None
  * Output: out := subScoreSeq

- getOveralScoreSeq()
  * Transition: None
  * Output: out := overallScoreSeq



**Local Functions**:   

- measureAllGames()
    * Transition:


    |         | **:=** |
    |--------------|----|
    | If game Balloons is played |<ul><li>PointingMeasure.EvaluateBalloonsScore();</li><li>SelectiveVisualMeasure.EvaluateBalloonsScore();</li><li>InhibitionMeasure.EvaluateBalloonsScore();</li></ul>  |
    | If game Squares is played |<ul><li>SelectiveVisualMeasure.EvaluateSquaresScore();</li><li>VisuospatialSketchpadMeasure.EvaluateSquaresScore();</li></ul>  |
    | If game Catch The Thief is played  | <ul><li>InhibitionMeasure.EvaluateCTFScore();</li><li>SelectiveVisualMeasure.EvaluateCTFScore();</li></ul>  |
    | If game Image Hit is played  | <ul><li>InhibitionMeasure.EvaluateImageHitScore();</li><li>SelectiveVisualMeasure.EvaluateImageHitScore();</li><li>ObjectRecognition.EvaluateImageImageHitScore();</li></ul>  |
    | If game Ball is played  | <ul><li>TimeToContact.EvaluateBallScore();</ul>  |

    * Output: None



- updateSubScoreSeq()
    * Transition: subScoreSeq := 

     `∀ game ∈ GameName |  ∀ ability that is measured in game • subScoreSeq || ability.GetSubScoreForGame()`

    * Output: None
    * Exception: None



- calculateOverallScoreForOneAbility(aName):
    * Transition: None
    * Output: 

    ∀ s ∈ subScoreSeq ∧ s.AbilityName = aName • (∑ s.score * s.weightage) ÷ (∑ s.weightage) 
    * Exception: None
<!-- https://math.stackexchange.com/questions/2445193/how-to-calculate-weighted-average-when-the-weights-do-not-equal-100-percent -->




- evaluateLevel(score)
    - Output:
     
    |  | **:=** |
    |--------------|----|
    | out | <ul><li>90 < score ≤ 100 ⇒ Excellent</li> <li>75 < score ≤ 90 ⇒ Good</li> <li>50 < score ≤ 75 ⇒ Okay</li> <li>25 < score ≤ 50 ⇒ Poor</li><li>0 ≤ score ≤ 25 ⇒ Very Poor</li><li> score < 0 ⇒ Not Known </li>| 
    
    

- calculateOverallScoreSeq():  
    * Transition: overallScoreSeq := ∀ x ∈ AbilityName • overallScoreSeq  || (x, s, l) where 
        - s = calculateOverallScoreForOneAbility(x), 
        - l = evaluateLevel(s)
    
    * Output: None
    * Exception: None   



**Local Types**
- AbilityName = {Object Recognition, Inhibition, Selective Visual, Time To Contact, Visuospatial Sketchpad, Pointing}
- GameName = {Image Hit, Catch The Thief, Ball, Balloons, Squares}
- AbilityLevel = {Excellent, Good, Okay, Poor, Very Poor, Not Known}






### 5.4 Helper modules
#### `Square` Module
-----
**Uses**  
- Position2D

**Syntax**  

**Exported Types**  
`Square`  

**Exported Access Programs**

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| Start |    |          |           |  
| ChangeColor | `Color`      |     |            |
  
**Semantics**  

**State Variables**  

| **Variable Name** | **Type** | 
|--------------|----|
| `Id`|ℕ   |
| `Position` |`Position2D`|       
|`squareSpriteRenderer` |`SpriteRenderer`|   

**State Invariant**
   
**Assumptions and Design Decisions**
- `Start` is called when the object is instantiated.
   
**Access Routine Semantics**
- Start()
  - Transition:
 
    | **Variable Name** | := | 
    |--------------|----|
    | `positionVector3` |square.transform.position    |
    | `Position` |new Position2D(positionVector3.x,positionVector3.y)|       
    |`squareSpriteRenderer` |square.GetComponent`<SpriteRenderer>`()|       

- ChangeColor(c)
  - Transition: squareSpriteRenderer.color = colourToChangeTo;


#### `Timer` Type Module
----
**Uses**:  
None    

**Syntax**  

**Exported Constants**:  
None  

**Exported Types** :  
None  

**Exported Access Programs**:  

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| countDownStart |  |    ℝ      |            | 
| countUpStart |  |         |            |  
| displayTime  |       |          |            |  
| wait  |       |          |            |      
  
**Semantics**  

**State Variables**:  
- currentTime:float  
- startingTime: float
- timerText: string  
  
**State Invariant**:   
- currentTime ≥ 0  
- startingTime ≥ 0  
  
**Access Routine Semantics**: 
- countDownStart(i):
    * Transition: 
        - startingTime := i
        - decrementUpdate()
    * Output: None
    * Exception: i < 0 ⇒ IndexOutOfBoundsException

- countUpStart(i):
    * Transition: 
        - startingTime := 0
        - incrementUpdate()
    * Output: None
    * Exception: None

- displayTime():  
* transition:   

| Condition 1       | Condition 2        | Output                                                                   |
|------------------|--------------------|--------------------------------------------------------------------------|
| currentTime > 5  | True               | window := displays timerText  ^ timerText.colour = black                 |
| currentTime ≤ 5  | currentTime ≥ 0.1 | window := displays timerText ^ timerText.colour = red                    |
|                  | currentTime < 0.1  | window := displays timerText ^ currentTime = 0  ^ timerText.colour = red |

- wait(t):  
    * Side Effect: returns control to the caller after `t` seconds have elasped

**Local Functions**:   
- incrementUpdate():
    * Transition: currentTime decreases by 0.1 after 0.1 seconds
    * Output: None
    * Exception: None

- decrementUpdate():
    * Transition: currentTime decreases by 0.1 after 0.1 seconds
    * Output: None
    * Exception: None

#### `TimeAndPosition`  Module
----
**Uses**:  None    

**Syntax**  

**Exported Constants**:  None  

**Exported Types** :  None  

**Exported Access Programs**:  

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
|  new TimeAndPosition|      ℝ, Position2D      | TimeAndPosition    |  |
|  getTime|        | ℝ    | |
|  getPosition|        | Position2D   | |
 
**Semantics**  

**State Variables**:  
- `Time`:ℝ  
- `Position`: `Position2D`
  
**State Invariant**:   

**Assumptions and Design Decisions**
- The public state variables may be defined using the default getter and setters
  
**Access Routine Semantics**: 
- new TimeAndPosition(t,p):
    * Transition: 
        - Time := t
        - Position :
    * Output: None
    * Exception: None

**Local Functions**: None  

#### `IndexAndPosition`  Module
----
**Uses**:  None    

**Syntax**  

**Exported Constants**:  None  

**Exported Types** :  None  

**Exported Access Programs**:  

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
|  new IndexAndPosition|   ℕ , Position2D      | IndexAndPosition    | |
|  getIndex|        | ℕ    |  |
|  getPosition|        | Position2D   | |
 
**Semantics**  

**State Variables**:  
- `Index`:ℕ  
- `Position`: `Position2D`
  
**State Invariant**:   

**Assumptions and Design Decisions**
- The public state variables may be defined using the default getter and setters
  
**Access Routine Semantics**: 
- new IndexAndPosition(t,p):
    * Transition: 
        - Index := t
        - Position :
    * Output: None
    * Exception: None

**Local Functions**: None  

#### `Counter` Type Module
----
**Uses**:  
None    

**Syntax**
  
**Exported Constants**:  
None  

**Exported Types**:  
None  

**Exported Access Programs**:  

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| Counter_Init   |    |     |            |  
| getCounter   |    | ℕ   |            |  
| increment    |    |     |            |    
  
**Semantics**
  
**State Variables**:  
- value: ℕ 
  
**State Invariant**:   
- value ≥ 0  
  
**Access Routine Semantics**: 
- Counter_Init():
  * Transition: value := 0
  * Output: None
  * Exception: None

- getCounter():  
  * Transition: none
  * Output: out := value
  * Exception: None

- increment():  
  * Transition: value += 1
  * Output: None
  * Exception: None


#### `Position2D` Type Module
----
**Uses**   
None

**Syntax**  

**Imported Constants**    
None

**Imported Types**    
None

**Exported Constants**    
None

**Exported Types**  
`Position2D`

  
**Exported Access Programs**

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| Position2D_init |  (ℝ, ℝ)   |          |           |  
| getX     |            | ℝ            | |
| getY       |         |  ℝ        | |
  
**Semantics**
  
**State Variables**
- `x`: ℝ
- `y`: ℝ

**State Invariant**  
None
   
**Assumptions and Design Decisions**
- The first argument is the `x` position, and the second argument is the `y` position
   
**Access Routine Semantics**
- Position2D_init(x', y')
  - Transition: (`x`, `y`) := (`x'`, `y'`)
  - Exception: None

- getX()
  - Output: `x`
  - Exception: None

- getY()
  - Output: `y`
  - Exception: None





#### `TImage` Type Module
----
**Uses**  
None

**Syntax**

**Exported Constants**:  
None

**Exported Types**: 
None


  
**Exported Access Programs**:

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| addData |  ImageHitRound   |          |          |  
| getAvgTime |   |     ℝ     |           | 
| getRNum |   |   ℕ     |           | 
| getTime |   |     ℝ   |           | 

**Semantics**

**State Variables**
 - sp: `Sprite` <!-- The image-->
 - specifiedTheme: `string` <!-- The theme of the image-->
 - rightNum: ℕ  <!-- The number that one image being recognized correctly in the game -->
 - dlist: `Seq` <!-- Game data-->

**State Invariant**:
   
**Assumptions and Design Decisions**
- This type is about the information of an image we need for the game Image Hit.
- `specifiedTheme`is the category of the image.
- `rightNum` represents the mark that whether an image is misrecognived by the player.

**Access Routine Semantics**
- addData():
     - Transition: Add game data.
     - Output: none
- getAvgTime():
    - Transition: none
    - Output: Average reaction time of the player for one image
- getRNum(): 
    - Transition: none
    - Output: The right recoginition number of the player for an image
- getTime(): 
    - Transition: none
    - Output: The total reaction time of the player for one image






#### `RamGenerator<T>` Generic Module
------
**Uses**  
None

**Syntax**

**Imported Constants**  
None

**Imported Types**  
None

**Exported Constants**  
None

**Exported Types**  
None

  
**Exported Access Programs**

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| generateARamBool |    |     𝔹    |           |  
| generateARamNum    |   (`T`, `T`)     | `T`           | |
| generateARamNumExcludePoint  |   (`T`, `T`, `T`)      |    `T`        | |
| pickNRandomElems  |   ([`T`], ℕ+)      |    [`T`]        | |
  

**Semantics**

**State Variables**
- `from` : `T`
- `to`: `T`
- `excludedP` : `T`

**State Invariant**  
None
   
**Assumptions and Design Decisions**
- T specifies a numeric data type, including ℕ, ℝ
- `from` < `to`
   
**Access Routine Semantics**
- generateARamBool():
  - Output: out := randomly pick a boolean from {`True`, `False`}
  - Exception: None

- generateARamNum<T>(from, to)
  - Function Description: Generate a random number within the "from" and "to" parameter values. The from and to parameter values are inclusive
  - Output: out := randomly pick a value `r` such that: $`r : T | r ∈ [from, to]`$ 
  - Exception: None

- generateARamExcludePoint<T>(from, to, excludedP)
  - Output: out := randomly pick a value `r` such that: $`r : T | r ∈ [from, to] ∧ r ≠ excludedP`$ 
  - Exception: None

- pickNRandomElems<T>(list, n)
  - Output: out := randomly pick `n` distinct elements from `list` 
  - Exception: None



#### `StringSimilarity` Module
----
**Uses**:  
- None

**Syntax** 
 
**Imported Constants**:  
None    

**Imported Types** :      

**Exported Constants**:  
None    

**Exported Types** :  
None    

**Exported Access Programs**:  

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| computeSimilarity  |  `string`, `string`  |     |            | 
| getComputedString1  |  | `string` |  |
| getComputedString2  |  | `string` |  |
| getTotalDiff        |  |     ℕ    |  |
  
**Semantics** 
 
**State Variables**:  
- COST_OF_MISMATCH:  ℕ
- COST_OF_GAP:   ℕ
- totalDiff:  ℕ
- computedString1 : `string`
- computedString2 : `string`  

 
**State Invariant**:  
- COST_OF_MISMATCH = 1
- COST_OF_GAP = 1 
  
**Assumptions and Design Decisions**:
- The module calculates the similarity between two strings, by finding the gaps and mismatches between the input strings. It will generate the computed input strings by filling gaps with char `-`.

**Access Routine Semantics**: 
-  computeSimilarity(string string1, string string2)
     - Transition: 
     <ul>
     <li>Tuple<int, string, string> result = Compute(string1, string2);</li>
     <li>totalDiff = result.Item1;</li>
     <li>computedString1 = result.Item2;</li>
     <li>computedString2 = result.Item3</li>
     </ul>

     - Output:None
     - Exception:None

-  getComputedString1()
     - Transition: None
     - Output: computedString1
     - Exception: None
 
-  getComputedString2()
     - Transition: None
     - Output: computedString2
     - Exception: None

- getTotalDiff()
     - Transition: None
     - Output: totalDiff
     - Exception: None



**Local Functions**: 
- Compute(string string1, string string2):
     - Transition: Implement dynamic algorithm "string similarity" to compare the gaps and mismatches between input string1 and string2.
     - Output: Tuple<int, string, string> result where
         * result.Item1 is the total differences between input strings
         * result.Item2 is the computed input string1
         * result.Item3 is the computed input string2
     - Exception: None
 
- MinOfThree(int number1, int number2, int number3)
   - Transition: None
   - Output: Int min where 
        $`((min = number1) ∨ (min = number2) ∨ (min = number3)) ∧
          ((min ≤ number1) ∧ (min ≤ number2) ∧ (min ≤ number3))`$


- Append(char characterToAppend, int numberOfTimesToAppend, string stringToAppend)
   - Transition: None
   - Output: stringToAppend || charToAppend * numberOfTimesToAppend


#### `CTheme` Type Module
----
**Uses**  
None

**Syntax**

**Exported Constants**:  
None

**Exported Types**: 
None


  
**Exported Access Programs**:

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| getImages |   |   `Seq`<TImage>     |           | 
| getRandImages |  ℕ |     `Seq`<TImage>   |           | 

**Semantics**

**State Variables**
 - sp: `Sprite` <!-- The image-->
 - specifiedTheme: `string` <!-- The theme of the image-->
 - images: `Seq`<TImage> <!-- The list of images of one theme used for Image Hit game-->

**State Invariant**:
   
**Assumptions and Design Decisions**
- This type is about the information of the theme of images we need for the game Image Hit.
- `specifiedTheme`is the category of the image.

**Access Routine Semantics**
- getImages():
     - Transition: none
     - Output: Select the images of the specified theme and add them to the list of images needed for this round of game.
- getRandImages():
    - Transition: none
    - Output: In addition to the specified theme, Image Hit game also needs some random theme images. This method gets these images by random numbers and add them to the list.


#### `BallProjectile` Module
----
**Uses**  
None

**Syntax**

**Exported Constants**:  
None

**Exported Types**: 
None


  
**Exported Access Programs**:

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| MakeBallInvisibleAfterNSeconds |  ℝ   |          |          |  
| CalculateScaleToApplyToBall |  ℝ |     ℝ     |           | 

**Semantics**

**State Variables**
 - BallInitialRadius: ℝ <!-- The radius of the ball initially-->
 - TargetRingRadius: ℝ <!-- The radius of the target ring is needed as this is the final size that the ball will grow to-->
 - ActualTimeToContact: ℝ  <!-- The actual value of Time To Contact ability-->
 - BallTimeBeforeDisappearance: ℝ <!-- The appearing time of ball before its disappars from the screen-->
 - ballSprite: ``SpriteRenderer`` <!-- The ball object-->
 - ballCircleCollider: ``CircleCollider2D`` <!-- The ball circle collider-->

**State Invariant**:
   
**Assumptions and Design Decisions**
- The ball is a 2D circle, so we need only scale the x and y values and give them an equal value.
- The real pixel size of the ball radius is obtained from the circle collider of the ball relative to the ball's scale in the scene.

**Access Routine Semantics**
- MakeBallInvisibleAfterNSeconds():
     - Transition: Renders the ball projectile invisible to the user `n` seconds.
     - Output: none
- CalculateScaleToApplyToBall():
    - Transition: none
    - Output: targetRingRadius * ballInitialScale / ballRadius


#### `SoccerPlayer` Module
----
**Uses**  
None

**Syntax**

**Exported Constants**:  
None

**Exported Types**: 
None


  
**Exported Access Programs**:

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| PlayerDidKickBall |     |          |          |  
| PlayerHasKickedBall |   |     `boolean`     |           | 

**Semantics**

**State Variables**
 - hasPlayerKickedBall: `boolean` <!--Whether the player has kicked the ball -->


**State Invariant**:
   
**Assumptions and Design Decisions**   
None

**Access Routine Semantics**
- PlayerDidKickBall():
     - Transition: To record if the kicking if finished.
     - Output: none
- PlayerHasKickedBall():
    - Transition: none
    - Output: hasPlayerKickedBall

#### `TimeAndKey` Module
----
**Uses**:  None    

**Syntax**  

**Exported Constants**:  None  

**Exported Types** :  None  

**Exported Access Programs**:  

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
|  new TimeAndKey|   ℝ, `KeyCode`    | TimeAndKey    | |
 
**Semantics**  

**State Variables**:  
- `Time`:  ℝ
- `KeyCode`: `KeyCode`
- `KeyName`: `String`
  
**State Invariant**:   

**Assumptions and Design Decisions**   
None
  
**Access Routine Semantics**: 
- new TimeAndKey(t,k):
    * Transition: 
        - Time := t
        - Keycode := k
    * Output: None
    * Exception: None



### 5.5 Controller Module

#### `Controller` ADT Module
------
**Uses**  
- Position2D

**Syntax**

**Imported Constants**  
None

**Imported Types**  
None

**Exported Constants**  
None

**Exported Types**  
- `Key` = a set of name of keys on keyboard
- `MouseButton` = {Right Button, Left Button}

  
**Exported Access Programs**

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| pressTrigger |  `Key`  |          |           |  
| clickTrigger |  `MouseButton`      |            | |
| pressKey     |  `Key`  |           | |
| releaseKey  |   `Key` |    | |
| clickMouseBotton    |  `MouseButton`   |           | |
| releaseMouseButton  |  `MouseButton`  |    | |
| isPressed    |  `Key`   |   𝔹 |    |
| isClicked    |  `MouseButton`    |   𝔹 |    |
| getCursorPos | mouseButton       | `Position2D` |  |
  

**Semantics**

**State Variables**
- `press`: [`Key`]
- `click`: [`MouseBotton`]
- `isPressing`: Dictionary<`key`, 𝔹>
- `isClicking`: Dictionary<`MouseBotton`, 𝔹>

**State Invariant**  
None
   
**Assumptions and Design Decisions**
- `press` and `click` are two input triggers that would be applied in the Unity Action Framework.
- `pressTrigger` method must be called before `pressKey` and `releaseKey` called.
- `clickTrigger` method must be called before `clickMouseButton` and `releaseMouseButton` called.

**Access Routine Semantics**
- pressTrigger(key):
  - Transition: `press`.insert(key)
  - Exception: None

- clickTrigger(mouseButtom):
  - Transition: `click`.insert(mouseButton)
  - Exception: None

- pressKey(key)
  - Transition: `isPressing`.key := `True`

- releaseKey(key)
  - Transition: `isPressing`.key := `False`

- clickMouseButton(mouseButton)
  - Transition: `isClicking`.mouseButton := `True`

- releaseMouseButton(mouseButton)
  - Transition: `isClicking`.mouseButton := `False`

- isPressed(key)
  - Output: out := `isPressing`.key 


- isClicked(mouseButton)
  - Output: out := `isClicking`.mouseButton


- getCursorPos(mouseButton)
  - pre-condition: isClicked(mouseButton) = `True`
  - Output: out := new Position2D(x, y) where x, y are the cursor position when the mouseButton is clicked








### 5.6 Storage Module
#### `ElasticsearchStorageManager` Module
----
**Uses**:  
None   

**Syntax**  

**Exported Constants**:  
None  

**Exported Types** :  
None

**Exported Access Programs**:  

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| store   |  BatterySessionStorage |     |            |
| UploadBatterySession   |  BatterySessionStorage  |     |            |
| AuthenticateRequest   |  UnityWebRequest  |     |            |

  
**Semantics**  

**State Variables**:  
None  
 
**State Invariant**:  
None   


**Access Routine Semantics**: 
- store(s):
    * Transition: store s in online NoSQL database on Elasticsearch platform
    * Output: None
    * Exception: None


**Local Functions**:
- UploadBatterySession()
  * Transition:  Uploads BatterySessionStorage data to Elasticsearch

- AuthenticateRequest()
  * Transition:  Authenticates the request to the Elasticsearch endpoint by using ELASTICSEARCH_USERNAME and ELASTICSEARCH_PASSWORD

#### `BatterySessionStorage` Module
----
**Uses**:  
Games  

**Syntax**  

**Exported Constants**:  
None  

**Exported Types** :  
None

**Exported Access Programs**:  
None

  
**Semantics**  

**State Variables**:  
- BatterySessionId:  Guid
- Player:   PlayerStorage
- SubScoreSeq:  `Seq`<SubscoreStorage>
- OverallScoreSeq: `Seq`<OverallScoreStorage>
- MiniGameOrder : `Seq`<GameName>
- BalloonsData:  BalloonsStorage
- SquaresData: SquaresStorage
- CatchTheThiefData : CatchTheThiefStorage
- ImageHitData: ImageHitStorage
- BallData : BallStorage
 
**State Invariant**:  
None   


**Access Routine Semantics**: 
None

#### Generic `IBallStorage<BallRoundStorage>` Interface Module
**Uses**:  
- Generic `BallRoundStorage`

**Syntax**  

**Exported Constants**:  
None  

**Exported Types** :  
- `IBallStorage`

**Exported Access Programs**:  

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| `abstract` SetTargetRadius |  ℝ+ |     |            |
| `abstract` GetTargetRadius   |   |  ℝ+    |            |
| `abstract` SetRounds   |  Seq of `BallRoundStorage`  |     |            |
| `abstract` GetRounds   |   | Seq of `BallRoundStorage`     |            |

  
**Semantics**  

**State Variables**:  
None  
 
**State Invariant**:  
None   
**Access Routine Semantics**: 
- SetTargetRadius(targetRadius):
    - Intent: Record the radius of the target ring in a ball game
    - *Note: In the C# implementation, this method is a property `TargetRing` with a setter and getter.*
- GetTargetRadius():
    - Intent: Obtain the radius of the target ring in a ball game
    - *Note: In the C# implementation, this method is a property `TargetRing` with a setter and getter.*
- SetRounds(rounds):
    - Intent: Record the information used in each round of a ball game.
    - Assumption: The order of the rounds in the sequence is the order of the rounds as they were played in a ball game. That is, the first round is at the beginning of the sequence and the last round is at the end of the sequence.
    - *Note: In the C# implementation, this method is a property `Rounds` with a setter and getter.*
- GetRounds():
    - Intent: Obtain the information used in each round of a ball game.
    - Assumption: The order of the rounds in the sequence is the order of the rounds as they were played in a ball game. That is, the first round is at the beginning of the sequence and the last round is at the end of the sequence.
    - *Note: In the C# implementation, this method is a property `Rounds` with a setter and getter.*

**Local Functions**:  
None

##### `CatchTheBallStorage` Module
**Implements**:  
- `IBallStorage<BallRoundStorage>` 

**Syntax**  

**Exported Constants**:  
None  

**Exported Types**:  
None

**Exported Access Programs**:  

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| SetTargetRadius |  ℝ+ |     |            |
| GetTargetRadius   |   |  ℝ+    |            |
| SetRounds   |  Seq of `BallRound`  |     |            |
| GetRounds   |   | Seq of `BallRound`     |            |

  
**Semantics**  

**State Variables**:  
- `TargetRadius`: ℝ+
- `Rounds`:  Seq of `BallRound` 
 
**State Invariant**:  
None   
**Access Routine Semantics**: 
- SetTargetRadius(targetRadius):
    - Transition: `TargetRadius := targetRadius`
    - *Note: In the C# implementation, this method is a property `TargetRing` with a setter and getter.*
- GetTargetRadius():
    - Output: `TargetRadius`
    - *Note: In the C# implementation, this method is a property `TargetRing` with a setter and getter.*
- SetRounds(rounds):
    - Transition: `Rounds := rounds`
    - Assumption: The order of the rounds in the sequence is the order of the rounds as they were played in a ball game. That is, the first round is at the beginning of the sequence and the last round is at the end of the sequence.
    - *Note: In the C# implementation, this method is a property `Rounds` with a setter and getter.*
- GetRounds():
    - Output: `rounds`
    - Assumption: The order of the rounds in the sequence is the order of the rounds as they were played in a ball game. That is, the first round is at the beginning of the sequence and the last round is at the end of the sequence.
    - *Note: In the C# implementation, this method is a property `Rounds` with a setter and getter.*

**Local Data Object**:  
- `BallRound` with public fields:
  - `InitialBallRadius`: ℝ+
    - The starting radius of the ball before it is kicked.
  - `ActualTimeToContact`: ℝ+
    - The duration of time in seconds it will actually take the ball to reach the target ring once it has been kicked.
  - `PredictedTimeToContact`: ℝ+
    - The duration of time in seconds the player estimates it will take the ball to reach the target ring once it has been kicked.
 

##### `SaveOneBallStorage` Module
**Implements**:  
- `IBallStorage<BallRoundStorage>` 

**Syntax**  

**Exported Constants**:  
None  

**Exported Types**:  
None

**Exported Access Programs**:  

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| SetTargetRadius |  ℝ+ |     |            |
| GetTargetRadius   |   |  ℝ+    |            |
| SetRounds   |  Seq of `BallRound`  |     |            |
| GetRounds   |   | Seq of `BallRound`     |            |

  
**Semantics**  

**State Variables**:  
- `TargetRadius`: ℝ+
- `Rounds`:  Seq of `BallRound` 
 
**State Invariant**:  
None   
**Access Routine Semantics**: 
- SetTargetRadius(targetRadius):
    - Transition: `TargetRadius := targetRadius`
    - *Note: In the C# implementation, this method is a property `TargetRing` with a setter and getter.*
- GetTargetRadius():
    - Output: `TargetRadius`
    - *Note: In the C# implementation, this method is a property `TargetRing` with a setter and getter.*
- SetRounds(rounds):
    - Transition: `Rounds := rounds`
    - Assumption: The order of the rounds in the sequence is the order of the rounds as they were played in a ball game. That is, the first round is at the beginning of the sequence and the last round is at the end of the sequence.
    - *Note: In the C# implementation, this method is a property `Rounds` with a setter and getter.*
- GetRounds():
    - Output: `rounds`
    - Assumption: The order of the rounds in the sequence is the order of the rounds as they were played in a ball game. That is, the first round is at the beginning of the sequence and the last round is at the end of the sequence.
    - *Note: In the C# implementation, this method is a property `Rounds` with a setter and getter.*

**Local Data Object**:  
- `BallRound` with public fields:
  - `InitialLeftBallRadius`: ℝ+
    - The starting radius of the left ball before it is kicked.
  - `InitialRightBallRadius`: ℝ+
    - The starting radius of the right ball before it is kicked.
  - `LeftActualTimeToContact`: ℝ+
    - The duration of time in seconds it will actually take the left ball to reach the target ring once it has been kicked.
  - `RightActualTimeToContact`: ℝ+
    - The duration of time in seconds it will actually take the right ball to reach the target ring once it has been kicked.
  - `DidPredictFirstArrivingBall`: 𝔹
    - Whether the player chose the first-arriving ball correctly.
  - `PredictedTimeToContact`: ℝ+
    - The duration of time in seconds the player estimates it will take the ball they predicted as the first-arriving ball to reach the target ring once it has been kicked.

##### `JudgeTheBallStorage` Module
**Implements**:  
- `IBallStorage<BallRoundStorage>` 

**Syntax**  

**Exported Constants**:  
None  

**Exported Types**:  
None

**Exported Access Programs**:  

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| SetTargetRadius |  ℝ+ |     |            |
| GetTargetRadius   |   |  ℝ+    |            |
| SetRounds   |  Seq of `BallRound`  |     |            |
| GetRounds   |   | Seq of `BallRound`     |            |

  
**Semantics**  

**State Variables**:  
- `TargetRadius`: ℝ+
- `Rounds`:  Seq of `BallRound` 
 
**State Invariant**:  
None   
**Access Routine Semantics**: 
- SetTargetRadius(targetRadius):
    - Transition: `TargetRadius := targetRadius`
    - *Note: In the C# implementation, this method is a property `TargetRing` with a setter and getter.*
- GetTargetRadius():
    - Output: `TargetRadius`
    - *Note: In the C# implementation, this method is a property `TargetRing` with a setter and getter.*
- SetRounds(rounds):
    - Transition: `Rounds := rounds`
    - Assumption: The order of the rounds in the sequence is the order of the rounds as they were played in a ball game. That is, the first round is at the beginning of the sequence and the last round is at the end of the sequence.
    - *Note: In the C# implementation, this method is a property `Rounds` with a setter and getter.*
- GetRounds():
    - Output: `rounds`
    - Assumption: The order of the rounds in the sequence is the order of the rounds as they were played in a ball game. That is, the first round is at the beginning of the sequence and the last round is at the end of the sequence.
    - *Note: In the C# implementation, this method is a property `Rounds` with a setter and getter.*

**Local Data Object**:  
- `BallRound` with public fields:
  - `InitialSlowBallRadius`: ℝ+
    - The starting radius of the left ball, which will be the slowest to arrive to the target ring, before it is kicked.
  - `InitialPlayerBallRadius`: ℝ+
    - The starting radius of the middle ball, which will be the player's ball, before it is kicked.
  - `InitialFastBallRadius`: ℝ+
    - The starting radius of the right ball, which will be the fastest to arrive to the target ring, before it is kicked.
  - `SlowBallActualTimeToContact`: ℝ+
    - The duration of time in seconds it will actually take the slow ball to reach the target ring once it has been kicked.
  - `PlayerBallActualTimeToContact`: ℝ+
    - The duration of time in seconds it will actually take the player's ball to reach the target ring once it has been kicked.
  - `FastBallActualTimeToContact`: ℝ+
    - The duration of time in seconds it will actually take the fast ball to reach the target ring once it has been kicked.
  - `TimeBeforeDisappearence`: ℝ+
    - The duration of time in seconds before all three balls disappear at the same time.
  - `PredictedTimeToContact`: ℝ+
    - The duration of time in seconds the player estimates it will take their ball to reach the target ring once it has been kicked.

#### `CatchTheThiefStorage` Module
----
**Uses**:  
Helper 

**Syntax**  

**Exported Constants**:  
None  

**Exported Types** :  
None

**Exported Access Programs**:  
None

  
**Semantics**  

**State Variables**:  
- Rounds:  `Seq`<CatchTheThiefRound>
- IsKeyPressed: bool
- KeyPressTime : double
- ThiefAppearInRound:  bool
- PersonAppearInRound: bool
 
**State Invariant**:  
None   


**Access Routine Semantics**: 
None

#### `BalloonsStorage` Module
----
**Uses**:  
Helper

**Syntax**  

**Exported Constants**:  
None  

**Exported Types** :  
- BalloonsStorage
- BalloonsRound

**Exported Access Programs**:  
| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
|getRounds   |    | List<BalloonsRound>    |            | 
|setRounds   | List<BalloonsRound>   |     |            | 
|getBalloonSize   |    |double     |            |
|setBalloonSize   |double     |     |            |
|getDestinationPoint   |    |Position2D     |            |
|setDestinationPoint   |Position2D    |     |            |
|getDestinationClickTime   |    |double     |            |
|setDestinationClickTime   |double    |     |            |
|getClicks   |    |List<TimeAndPosition>     |            |
|setClicks   |List<TimeAndPosition>    |     |            |
|getSuccessClickPoint   |    |Position2D     |            |
|setSuccessClickPoint   |Position2D    |     |            |

  
**Semantics**  

**State Variables**:  
- Rounds:  `Seq`<BalloonsRound>
- BalloonSize: double
- DestinationPoint : Position2D
- DestinationClickTime:  double
- Clicks: `Seq`<TimeAndPosition>
- SuccessClickPoint: Position2D
 
**State Invariant**:  
None   

**Access Routine Semantics**: 
None

#### `SquaresStorage` Module
----
**Uses**:  
Helper

**Syntax**  

**Exported Constants**:  
None  

**Exported Types** :  
None

**Exported Access Programs**:  
None
  
**Semantics**  

**State Variables**:  
- Rounds:  `Seq`<SquaresRound>
- HighlightedSquares: `Seq`<IndexAndPosition>
- RecalledSquares : `Seq`<IndexAndPosition>
- RecallTime:  double
- SquareHighlightInterval: double
- SquareHighlightDuration: double
 
**State Invariant**:  
None   

**Access Routine Semantics**: 
None

#### `ImageHitStorage` Module
----
**Uses**:  
- `TimeAndKey`

**Syntax**  

**Exported Constants**:  
None  

**Exported Types** :  
- `IdentifiedKeyCode : Key = Key.SPACE`
- `IdentifiedKeyName : String = "SPACE"`

**Exported Access Programs**:  
None
  
**Semantics**  

**State Variables**:  
- Rounds:  Seq of Seq of `ImageHitRound`
 
**State Invariant**:  
None   

**Access Routine Semantics**: 
None

**Local Data Object**
- `ImageHitRound` with public fields:
  - `isCorrectlyIdentified : 𝔹`
    - If the recognition of the player is correct for the current image.
  - `isKeyPressed : 𝔹`
    - If the space bar is pressed by the player for the current image.
  - `isSpaceKey : 𝔹`
    - If the pressed bar is the space bar.
  - `UnidentifiedKeysPressed` : Seq of `TimeAndKey`
    - Other unidentified keys pressed during the round.
  - `keyPressTime` : ℝ+
    - The time duration between when the image shows on screen and when
      the player presses the button to react to the image.
  - `imageTheme` : String
    - The theme of the image.
  - `imageName` : String
    - The name of the image
  - `testTheme` : String
    - The specified theme of the this game

#### `SubscoreStorage` Module
----
**Uses**:  
Games
Measurement

**Syntax**  

**Exported Constants**:  
None  

**Exported Types** :  
None

**Exported Access Programs**:  
None

  
**Semantics**  

**State Variables**:  
- AbilityName: AbilityName
- GameName: GameName
- Score : int
- Weight:  int

 
**State Invariant**:  
None   


**Access Routine Semantics**: 
None

#### `OverallScoreStorage` Module
----
**Uses**:  
Measurement

**Syntax**  

**Exported Constants**:  
None  

**Exported Types** :  
None

**Exported Access Programs**:  
None

  
**Semantics**  

**State Variables**:  
- AbilityName: AbilityName
- Level : AbilityLevel
- Score:  int

 
**State Invariant**:  
None   


**Access Routine Semantics**: 
None

#### `PlayerStorage` Module
----
**Uses**:  
None

**Syntax**  

**Exported Constants**:  
None  

**Exported Types** :  
None

**Exported Access Programs**:  
None

  
**Semantics**  

**State Variables**:  
- Name:  string
- UserId: Guid
- Age : int
- KeyBoard:  bool
- Mouse: bool
 
**State Invariant**:  
None   


**Access Routine Semantics**: 
None

#### `UIInteractionStorage` Module
---
**Uses**:  
None

**Syntax**  

**Exported Constants**:  
None  

**Exported Types** :  
None

**Exported Access Programs**:  
None
  
**Semantics**  

**State Variables**:  
- `TimeStayOnStartScene`: ℝ+
  - Elapsed time in seconds between when the player enters the StartScene and when the person
   presses the "Start" button to leave the scene.
- `TimeStayOnInfoScene`: ℝ+
  - Elapsed time in seconds between when the player enters the InfoScene and when the person
    clicks on the check-in box to leave the scene.
- `TimeStayOnQuestionnaireScene`: Seq of ℝ+
  - Elapsed time in seconds between when the player enters the QuestionnaireScene and when the person presses the "Submit" button to leave the scene. Since if the required field(Age) is not entered, pressing "Submit" will not go to the next scene. Therefore it's sequence to also record this information. All items will be the elapsed time between the moment of scene entry and the moment the button is pressed.
- `TimeStayOnMenuScene`: Seq of ℝ+
  - Elapsed time in seconds between when the player enters the MenuScene and when the person either clicks on a game button or presses the "Finish" button to leave the scene. Since a player may go to the MenuScene multiple times, it's a sequence to store the navigation time in order.
- `TimeStayOnCatchTheBallInstructionsScene`: ℝ+
  - Elapsed time in seconds between when the player enters the CatchTheBallInstructionsScene and when the person presses the "Start" button to leave the scene.
- `TimeStayOnSaveOneBallInstructionsScene`: ℝ+
  - Elapsed time in seconds between when the player enters the SaveOneBallInstructionsScene and when the person presses the "Start" button to leave the scene.
- `TimeStayOnJudgeTheBallInstructionsScene`: ℝ+
  - Elapsed time in seconds between when the player enters the JudgeTheBallInstructionsScene and when the person presses the "Start" button to leave the scene.
- `TimeStayOnBalloonsInstructionsScene`: ℝ+
  - Elapsed time in seconds between when the player enters the BalloonInstructionsScene and when the person presses the "Start" button to leave the scene.
- `TimeStayOnSquaresInstructionsScene`: ℝ+
  - Elapsed time in seconds between when the player enters the SquaresInstructionsScene and when the person presses the "Start" button to leave the scene.
- `TimeStayOnCTFInstructionsScene`: ℝ+
  - Elapsed time in seconds between when the player enters the CatchTheThiefInstructionsScene and when the person presses the "Start" button to leave the scene.
- `TimeStayOnImageHitInstructionsScene`: ℝ+
  - Elapsed time in seconds between when the player enters the ImageHitInstructionsScene and when the person presses the "Start" button to leave the scene.
 
**State Invariant**:  
None   

**Access Routine Semantics**: 
None

#### `IStorage` Module
----
**Uses**:  
Measurement

**Syntax**  

**Exported Constants**:  
None  

**Exported Types** :  
None

**Exported Access Programs**:  
| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| Store   |  BatterySessionStorage |     |            |

  
**Semantics**  

**State Variables**:  
None

 
**State Invariant**:  
None   


**Access Routine Semantics**: 
-  Store()
     - Transition: Stores the data recorded from a battery session
     - Output:None



### 5.7 User Interface Modules

#### `Questionnaire` Module
----
**Uses**:  
- Storage

**Syntax** 
 
**Imported Constants**:  
None    

**Imported Types** :      

**Exported Constants**:  
None    

**Exported Types** :  
None    

**Exported Access Programs**:  

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| clickOnSubmitButton  |    |     |            | 
| getPlayer  |  | `PlayerStorage` |  |

  
**Semantics** 
 
**State Variables**:  
- Username:  `InputField`
- Userage:  `InputField`
- HasKeyboard:  `Toggle`
- HasKeyboard:  `Toggle`
- player: `PlayerStorage`


 
**State Invariant**:  
None
  
**Assumptions and Design Decisions**:
- The module is to collect the information entered by the player.
- It will be attached to the Questionnaire Scene of Unity.

**Access Routine Semantics**: 
-  clickOnSubmitButton()
     - Transition: createPlayer(); getPlayer();
     - Output:None
     - Exception:None

-  getPlayer()
     - Transition: None
     - Output: player
     - Exception:None



**Local Functions**: 
- createPlayer()
     - Transition: 
         * player.userId = Guid.NewGuid();
         * player.name = Username.text;
         * player.age = int.Parse(Userage.text);
         * player.KeyBoard = HasKeyboard.isOn;
         * player.KeyBoard = HasMouse.isOn;
     - Output:None
     - Exception:None





#### `Result` Module
----
**Uses**:  
- Storage
- Management

**Syntax** 
 
**Imported Constants**:  
None    

**Imported Types** :      

**Exported Constants**:  
None    

**Exported Types** :  
None    

**Exported Access Programs**:  

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| update  |    |     |            | 

  
**Semantics** 
 
**State Variables**:  
- subScoreSeq: `Seq of SubscoreStorage`
- overallScoreSeq:  `Seq of OverallScoreStorage`
- \<ability\>Score:  `TextMeshProUGUI`
- \<ability\>Level:  `TextMeshProUGUI`
- isFilled : 𝔹


 
**State Invariant**:  
None
  
**Assumptions and Design Decisions**:
- The module is to display the measured ability score and level.
- It will be attached to the Result Scene of Unity.

**Access Routine Semantics**: 
-  update()
     - Transition: 
       * subScoreSeq = AbilityManagement.GetSubScoreSeq();
       * overallScoreSeq = AbilityManagement.GetOverallScoreSeq();
       * getScoreAndLevel();
       * isFilled = true;
     - Output:None
     - Exception:None



**Local Functions**: 
- getScoreAndLevel()
     - Transition: 
         ` ∀ overallScore ∈ overallScoreSeq | overallScore.AbilityName = AbilityName.<ability> • <ability>Score.text = overallScore.Score.ToString() ∧  <ability>Level.text = overallScore.Level.ToString();
         `
     - Output:None
     - Exception:None




#### `CountDownTimer` Module
----
**Uses**:  
None   

**Syntax**  

**Exported Constants**:  
None  

**Exported Types** :  
None

**Exported Access Programs**: 
 
| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| Start   |   |     |            |
| Update  |   |   |            |

  
**Semantics**  
- The CountDownTimer module is for the game timer that is shown during the mini-game 

**State Variables**:  


| **Variable** | **Type** | **Description** |  
|--------------|----|-----|  
| `currentTime`   |  float  | Time value that is updated and decreased    |
| `startingTime`   |  float  | Constant time for the countdown    |
| `timerText`   |  Text  | Text object that displays the time value    |

   
**State Invariant**:  

| **Variable** | **Type** | **Description** | **Value**|  
|--------------|----|-----|-----|
| `HIGHLIGHTED_TIME`   |  float | Constant for the number of seconds remaining before displaying text with the highlighted colour       |5|
| `HIGHLIGHTED_COLOUR`   |  Color  | The highlight colour for the end of the timer    |Color.red|

**Access Routine Semantics**: 
- Start(): 
    * Description: Start is a a predefined function and is called when the attached scene is loaded. Sets the timer value to be the starting time, and should be called first for initialization.
    * Transition: currentTime = startingTime
    * Output: None
    * Exception: None
    
- Update():
    * Transition:
    
| **Variable** |  **=** |  
|--------------|-----|  
| `currentTime` |currentTime -= Time.deltaTime, and if currentTime is less than 0.1, the currentTime = 0 and call SceneSwitcher.nextScene()  |
| `timerText.text`   | currentTime.ToString("f1") and if (currentTime is less than HIGHLIGHTED_TIME), then timerText.color = HIGHLIGHTED_COLOUR    |



#### `SceneSwitcher` Module
----
**Uses**:  
None   

**Syntax**  

**Exported Constants**:  
None  

**Exported Types** :  
None

**Exported Access Programs**:  

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| nextScene   |   |     |            |
| buttonPressNextScene  |   |   |            |
| restartGame  |   |   |            |
  
**Semantics**  
- The SceneSwitcher module contains the functions responsible for moving between scenes in the mini-game

**State Variables**:  None
   
**State Invariant**:  

| **Variable** | **Type** | **Description** | **Value**| 
|--------------|----|-----|----|
| `FIRST_SCENE`   |  int  | The index of the first scene in the application  |0|

**Access Routine Semantics**: 
- nextScene(): 
    * Description: Moves to the next scene in the scene order after a script event.
    * Transition: SceneManager.LoadScene(SceneManager.GetActiveScene().buildIndex + 1)
    * Output: None
    * Exception: None
    
- buttonPressNextScene(): 
    * Description: Moves to the next scene in the scene order after a player input.
    * Transition: SceneManager.LoadScene(SceneManager.GetActiveScene().buildIndex + 1)
    * Output: None
    * Exception: None
    
- restartGame(): 
    * Description: Moves to the first scene in the scene order.
    * Transition: SceneManager.LoadScene(FIRST_SCENE)
    * Output: None
    * Exception: None
   


#### `Menu` Module
----
**Uses**:  
- Games

**Syntax** 
 
**Imported Constants**:  
None    

**Imported Types** :      

**Exported Constants**:  
None    

**Exported Types** :  
None    

**Exported Access Programs**:  

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| start  |    |     |            | 
| update  |  |  |  |
| setFinishButtonStatus  |  |  |  |
| jumpTo\<Game\>        |  |         |  |
| showTooltip\<Game\> |  |         |  |
  
**Semantics** 
 
**State Variables**:  
- CatchTheThief:  `Button`
- Squares:  `Button`
- Balloons:  `Button`
- ImageHit:  `Button`
- CatchTheBall:  `Button` 
- SaveOneBall:  `Button`
- JudgeTheBall:  `Button`
- Finish: `Button` 

 
**State Invariant**:  
None
  
**Assumptions and Design Decisions**:
- The module is to navigate the mini-games on the menu page.
- It will be attached to the Menu Scene of Unity.

**Access Routine Semantics**: 
-  start()
     - Transition: set the state of the buttons to determine if they are selectable
     - Output:None
     - Exception:None

-  update()
     - Transition: update the state of the buttons to determine if they are selectable
     - Output:None
     - Exception:None

-  setFinishButtonStatus()
     - Transition: determines if the finish button should appear on the screen
     - Output:None
     - Exception:None


-  jumpTo\<Game\>()
     - Transition: controls the Unity to jump to the game instruction scene
     - Output:None
     - Exception:None

- showTooltip\<Game\>()
     - Transition: show the message of "Game already played" tooltip for the game when the game is not selectable and the mouse goes over the game.
     - Output:None
     - Exception:None

**Local Functions**: 
None



#### `ActivateToggleAfterReading` Module 
----
**Uses**:  
None

**Syntax** 
 
**Imported Constants**:  
None    

**Imported Types** :      

**Exported Constants**:  
None    

**Exported Types** :  
None    

**Exported Access Programs**:  

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| start  |    |     |            | 
| onPointerClick  | `PointerEventData`|  |  |

  
**Semantics** 
 
**State Variables**:  
- Scrollbar:  `Scrollbar`
- PleaseFullyReadFirstText:  `Text`

 
**State Invariant**:  
None
  
**Assumptions and Design Decisions**:
- The module is to set the state of the toggle so that it will be interactble after some condition.

**Access Routine Semantics**: 
-  start()
     - Transition: Check if the text has been scrolled all the way to the bottom. If not, set the state of the toggle as non-selectable.
     - Output: None
     - Exception: None



-  onPointerClick(PointerEventData data)
     - Transition: Show the message on the scene when the toggle is clicked but in the not interactable state.
     - Output:None
     - Exception:None




#### `AgeValidator` Module
----
**Uses**:  
None

**Syntax** 
 
**Imported Constants**:  
None    

**Imported Types** :      

**Exported Constants**:  
None    

**Exported Types** :  
None    

**Exported Access Programs**:  

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| validate  | `string`, ℕ, `char`   |  `char`   |       | 

  
**Semantics** 
 
**State Variables**:  
None

 
**State Invariant**:  
None
  
**Assumptions and Design Decisions**:
- The module is to set the range of the digits allowed to be entered in the text input field.

**Access Routine Semantics**: 
-  validate(ref string text, ref int pos, char ch)
     - Transition: check the first two digits and validate each should not be zero. Ignore the more digits other than the first two.
     - Output: Return the character that would be allowed into the text.
     - Exception: None




#### `DisableGameButtons` Module
----
**Uses**:  
- Games

**Syntax** 
 
**Imported Constants**:  
None    

**Imported Types** :      

**Exported Constants**:  
None    

**Exported Types** :  
None    

**Exported Access Programs**:  

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| disable\<Game\>  |   |    |       | 

  
**Semantics** 
 
**State Variables**:  
None

 
**State Invariant**:  
None
  
**Assumptions and Design Decisions**:
- This module is used to disable game icons when the games are already played.

**Access Routine Semantics**: 
-  disable\<Game\>()
     - Transition: Set the state of the corresponding game button as non-selectable; insert the game name to the game order list.
     - Output: None
     - Exception: None






#### `RadialScoreRing` Module
----
**Uses**:  
None

**Syntax** 
 
**Imported Constants**:  
None    

**Imported Types** :      

**Exported Constants**:  
None    

**Exported Types** :  
None    

**Exported Access Programs**:  

| **Routine Name** | **In** | **Out** | **Exceptions** |  
|--------------|----|-----|------------|  
| start  |   |    |       | 
| beginAnimation |   |    |       | 
  
**Semantics** 
 
**State Variables**:  
- BadColour: `Color`
- GoodColour: `Color`
- DurationInSeconds: ℝ+

 
**State Invariant**:  
- BadColour = Color.red
- GoodColour = Color.green
- DurationInSeconds = 3.0

  
**Assumptions and Design Decisions**:
- This module is to show radial ring "progress bar" around a score.

**Access Routine Semantics**: 
-  start ()
     - Transition: Check if the score is greater than 0. If so, set a color in the medium of `BadColor` and `GoodColour` as well as the length of the rings based on the score.
     - Output: None
     - Exception: None 

- beginAnimation()
     - Transition: Show the animation of displaying the ring. The duration of the animation is `DurationInSeconds`.
     - Output: None
     - Exception: None 



#### SceneName Module
----

**Syntax**


**Exported Constants**: 

| **Variable Name** | **Type** | **Description** | **Value**|   
|---------|----|-----|----|
|`START_SCENE`|string |Start scene, which is the first scene of the application.Start scene|"StartScene"|
|`INFO_SCENE`|string|Information scene, which informs the player of the disclaimers and information about the application.|"InfoScene"|
|`QUESTIONNAIRE_SCENE`|string|Questionnaire scene, which collects the necessary player information. |"QuestionnaireScene" |
|`MENU_SCENE`|string|Menu scene, which shows all games to play.|"MenuScene"|
|`NO_KEYBOARD_SCENE`|string|No keyboard scene, which will be loaded if the player checks-on "No" toggle for keyboard.|"NoKeyboardScene"|
|`SQUARES_SCENE`|string|Scene for the Squares mini-game.|"SquaresScene"|
|`SQUARES_INSTRUCTIONS_SCENE`|string|Scene for the Squares mini-game instructions.|"SquaresInstructions"|
|`BALLOONS_SCENE`|string|Scene for the Balloons mini-game.|"BalloonsScene"|
|`BALLOONS_INSTRUCTIONS_SCENE`|string|Scene for the Balloons mini-game instructions.|"BalloonsInstructions"|
|`CATCHTHETHIEF_SCENE`|string|Scene for the Catch The Thief mini-game.|"CatchTheThiefScene"|
|`CATCHTHETHIEF_INSTRUCTIONS_SCENE`|string|Scene for the Catch The Thief mini-game instructions.|"CatchTheThiefInstructions"|
|`IMAGEHIT_SCENE`|string|Scene for the ImageHit mini-game.|"ImageHitScene"|
|`IMAGEHIT_INSTRUCTIONS_SCENE`|string|Scene for the ImageHit mini-game instructions.|"ImageHitInstructions"|
|`CATCH_THE_BALL_SCENE`|string|Scene for the Catch The Ball mini-game.|"CatchTheBall"|
|`SAVE_ONE_BALL_SCENE`|string|Scene for the Save One Ball mini-game.|"SaveOneBall"|
|`JUDGE_THE_BALL_SCENE`|string|Scene for the Judge The Ball mini-game.|"JudgeTheBall"|
|`CATCH_THE_BALL_INSTRUCTIONS_SCENE`|string|Scene for the CatchTheBall mini-game instructions.|"CatchTheBallInstructions"|
|`SAVE_ONE_BALL_INSTRUCTIONS_SCENE`|string|Scene for the SaveOneBall mini-game instructions.|"SaveOneBallInstructions"|
|`JUDGE_THE_BALL_INSTRUCTIONS_SCENE`|string|Scene for the JudgeTheBall mini-game instructions.|"JudgeTheBallInstructions"|
|`RESULT_SCENE`|string|Result scene, which shows scores and levels for all measured abilities.|"ResultScene"|
|`POINTING_RESULT_SCENE`|string|Pointing result scene, which shows score and level for Pointing ability.|"PointingResultScene"|
|`INHIBITION_RESULT_SCENE`|string|Inhibition result scene, which shows score and level for Inhibition ability.|"InhibitionResultScene"|
|`OBJECT_RECOGNITION_RESULT_SCENE`|string|Object Recognition result scene, which shows score and level for Object Recognition ability.|"ORResultScene"|
|`SELECTIVE_VISUAL_RESULT_SCENE`|string|Scene for the Judge The Ball mini-game.|"SVResultScene"|
|`TIME_TO_CONTACT_RESULT_SCENE`|string|Time To Contact scene, which shows score and level for time to contact ability.|"TTCResultScene"|
|`VISUOSPATIAL_SKETCHPAD_RESULT_SCENE`|string|Visuospatial Sketchpad scene, which shows score and level for Visuospatial Sketchpad ability.|"VSResultScene"|  



#### ShapedButton Module
----
**Uses**:  
None

**Syntax**

**Imported Constants**: 
None  

**Exported Constants**: 
None  

**Exported Types**: 
 None

**Exported Access Programs**:  
  
| **Routine Name** | **In** | **Out** | **Exceptions** |  
| ----------------- | ------ | -------- | --------------- |  
| Start  |        |         |                 |  

**Semantics**

**State Variables**

| **State Variable Name** | **Type** | **Description** |   
|--------------|----|-----| 
|`AlphaThreshold` |ℝ+|AlphaThreshold is to set in which pixel level of the image the button's shape will be adjusted to. |       

**Assumptions and Design Decisions**  
- The ShapedButton is for creating a button of a flexible shape. The button's shape will be the same as the shape of the attached image.To apply this module, attach this module to the button object.

**Access Routine Semantics**

- Start():
    - Description: Start is a predefined function and is called when the scene of the object with this attached script is loaded.
    - Transition: Set the image threshold to be `AlphaThreshold`.  



#### SingleAbilityResultPage Module
  
----
**Uses**:  
None

**Syntax**

**Exported Types**: 
 None

**Exported Access Programs**:  
  
| **Routine Name** | **In** | **Out** | **Exceptions** |  
| ----------------- | ------ | -------- | --------------- |  
| Start  |        |         |                 |

**Semantics**

**State Variables**

| **State Variable Name** | **Type** | **Description** |   
|--------------|----|-----| 
|`scoreValue` |`TextMeshProUGUI` |Ability score text. | 
|`levelValue` |`TextMeshProUGUI` |Ability level text. | 
|`currentSceneName` |`string` |Name of current active scene. | 
|`overallScoreSeq` |List<OverallScoreStorage> |Datatype to hold overall scores for each cognitive and motor ability tested.| 

|`MAX_ROUND_TIME`|ℝ+`|Maximum amount of round time|1.5 |

**State Invariant**
- 0 ≤ `scoreValue` ≤ 100

**Assumptions and Design Decisions**  
- The module is for displaying the score and level of one cognitive or motor ability on screen.

**Access Routine Semantics**

- Start():
    - Description:Start is a predefined function and is called when the attached scene is loaded.
    - Transition:
        1. Get the cognitive and motor ability scores and levels.
        2. Display the correct cognitive and motor ability score and level.

**Local Functions**:

- UpdateScoreAndLevelText()
    - Description: Depending on the current scene, display the correct score and level, for a specific cognitive ability scene.
    - Transition:
        
     | Scene name     | Variable assignment  |
     | -------------- | ---- |
     | `SceneName.INHIBITION_RESULT_SCENE` | scoreAndLevel = GetOverallScoreStorageForOneAbility(AbilityName.INHIBITION);|
     | `SceneName.OBJECT_RECOGNITION_RESULT_SCENE` | scoreAndLevel = GetOverallScoreStorageForOneAbility(AbilityName.OBJECT_RECOGNITION)|
     | `SceneName.POINTING_RESULT_SCENE` | scoreAndLevel = GetOverallScoreStorageForOneAbility(AbilityName.POINTING)|
     | `SceneName.SELECTIVE_VISUAL_RESULT_SCENE` | scoreAndLevel = GetOverallScoreStorageForOneAbility(AbilityName.SELECTIVE_VISUAL)|
     | `SceneName.TIME_TO_CONTACT_RESULT_SCENE` | scoreAndLevel = GetOverallScoreStorageForOneAbility(AbilityName.TIME_TO_CONTACT)|
     | `SceneName.VISUOSPATIAL_SKETCHPAD_RESULT_SCENE` | scoreAndLevel = GetOverallScoreStorageForOneAbility(AbilityName.VISUOSPATIAL_SKETCHPAD)|
     
    1. Set the level and score values on the scene.
    2. Animate the score ring graphic.
    
- GetOverallScoreStorageForOneAbility(abilityName)
  - Description:Get the overallScoreStorage object for the specified input ability from the overallScoreSeq.
  - Transition: Get the correct score and level from the overall score storage.  


#### TextButton Module
  
----
**Uses**:  
None

**Syntax**

**Imported Constants**: 
None  

**Imported Types**:  
None

**Exported Constants**: 
None  

**Exported Types**: 
 None

**Exported Access Programs**:  
  
| **Routine Name** | **In** | **Out** | **Exceptions** |  
| ----------------- | ------ | -------- | --------------- |  
| Start  |        |         |                 |
| OnPointerClick   | `eventData`      |      |
| OnPointerUp   |  `eventData`      |      |
| OnPointerDown   |  `eventData`      |     |
| OnPointerEnter   | `eventData`       |      |  
|OnPointerExit   |  `eventData`     |      | 

**Semantics**

**State Variables**

| **State Variable Name** | **Type** | **Description** |   
|--------------|----|-----| 
|`onClick` |`UnityEvent` |Add callbacks in the inspector like for buttons. |       
|`normalTextComponent`   |string|The text component that will shown when it's not selected. |   
|`selectedTextComponent`   |string| The text component that will shown when it's clicked or hovered. |  
|`TextComponent`   |TextMeshProUGUI| Text that can be clicked. | 

**Constants**:


**Assumptions and Design Decisions**  
- This module is to make text clickable, similar to buttons.


**Access Routine Semantics**

- Start():
    - Description:Start is a a predefined function and is called when the attached scene is loaded. This sets the initial variable values.
    
- OnPointerClick(pointerEventData):
    - Description:  Implements the IPointerClickHandler interface.

- OnPointerDown(pointerEventData):
    - Description: Implements the IPointerDownHandler interface: will add underline to text when it's pressed.
    
- OnPointerUp(pointerEventData):
    - Description: Implements the IPointerUpHandler interface: will remove underline to text when it's released.
    
- OnPointerExit(pointerEventData):
    - Description: Implements the IPointerExitHandler interface: will remove underline to text when it's not selected.  

#### ToggleSound Module  

----
**Uses**:  
None

**Syntax**

**Imported Constants**: 
None  

**Imported Types**:  
None

**Exported Constants**: 
None  

**Exported Types**: 
 None

**Exported Access Programs**:  
  
| **Routine Name** | **In** | **Out** | **Exceptions** |  
| ----------------- | ------ | -------- | --------------- |  
| Start  |        |         |                 |           

**Semantics**

**State Variables**

| **State Variable Name** | **Type** | **Description** |   
|--------------|----|-----| 
|`SoundOff` |`Sprite` |The icon to show that sound is off. |       
|`SoundOn`   |`Sprite`| The icon to show that sound is on. |   
|`soundToggle`   |`Toggle`| Number of squares in the mini-game  |  

**Assumptions and Design Decisions**  
- A simple script to toggle all sound. This script should be attached to a Toggle.


**Access Routine Semantics**

- Start():
    - Description:Start is a a predefined function and is called when the attached scene is loaded. This function sets the initial variables for controlling sound.

**Local Functions**:

- SetIcon()
    - Description/Transition: Sets the icon shown on the scene according to the current setting, and changes the setting from off to on, or from on to off.  

#### Tooltip Module  
----
**Uses**:  
None

**Syntax**

**Imported Constants**: 
None  

**Imported Types**:  
None

**Exported Constants**: 
None  

**Exported Types**: 
 None

**Exported Access Programs**:  
  
| **Routine Name** | **In** | **Out** | **Exceptions** |  
| ----------------- | ------ | -------- | --------------- |  
| ShowGamePlayedTooltip |       |         |                 |
| HideGamePlayedTooltip   |       |      |        

**Semantics**

**State Variables**

| **State Variable Name** | **Type** | **Description** |   
|--------------|----|-----| 
|`camera` |`Camera` |Camera that is attached to the current scene. |       
|`tooltipText`   |`Text`| Text object for the tooltip text. |   
|`backgroundRect`   |`RectTransform`| Background for the tooltip  |  
|`tooltipInstance`   |`Tooltip`| Boolean to determine if the thief appears in this round |                   

**Assumptions and Design Decisions**  
- This is a module to display a tooltip for the grayed out game icons when the player hovers over the icons again.


**Access Routine Semantics**

- ShowGamePlayedTooltip():
    - Description:Show the tooltip of the string that the game is already played.
    - Transition:
        1. Set the tooltip string.
        2. Show the tooltip on the scene.
    
- HideGamePlayedTooltip():
    - Description: Hide the tooltip text.
    - Transition:
        1. Set the tooltip text status to false.

**Local Functions**:

- Start()
    - Description: Initializes all state variables and objects necessary for the tooltip.

     
- Update()
    - Description: Configure the tooltip to follow the mouse if the mouse moves while over the icon.
            
- ShowTooltip(tooltipString)
    - Description: Show the tooltip on the screen with the specified string.
    - Transition:
        1. Set the tooltip object to be active.
        2. Set the tooltip text and the UI configurations.
        
- HideTooltip()
    - Description: Hide the tooltip.
    - Transition: Set the tooltip object

- TooltipFollowMouse()
    - Description: Make the tooltip follow the mouse.
    - Transition: When the mouse position changes and the mouse is above the icon area, the tooltip position should also change to follow the mouse.  


#### UIInteractionRecording Module
----
**Uses**:  
None

**Syntax**

**Imported Constants**: 
None  

**Imported Types**:  
None

**Exported Constants**: 
None  

**Exported Types**: 
 None

**Exported Access Programs**:  
  
| **Routine Name** | **In** | **Out** | **Exceptions** |  
| ----------------- | ------ | -------- | --------------- |  
| RecordElapsedTime  |        |         |                 |

**Semantics**

**State Variables**

| **State Variable Name** | **Type** | **Description** |   
|--------------|----|-----| 
|`elapsedTime` |ℝ+ |To store elapsedTime in seconds. |       
|`currentSceneName`   |string| To store the name of current active scene. | 



**Assumptions and Design Decisions**  
- This module is used to record the time the player stays on non-game scenes.

**Access Routine Semantics**

- RecordElapsedTime():
    - Description: Depending on which scene is currently active, record the amount of time spent on the scene.


**Local Functions**:
- Start():
    - Description:Start is a a predefined function and is called when the attached scene is loaded. 
    - Transition: Initializes the elapsed time to 0.
    
- Update():
    - Description: Update is called once per frame.
    - Transition: Updates the elapsed time. 


#### VideoPlayerScript Module
----
**Uses**:  
None

**Syntax**

**Imported Constants**: 
None  

**Imported Types**:  
None

**Exported Constants**: 
None  

**Exported Types**: 
 None

**Exported Access Programs**:  
  
| **Routine Name** | **In** | **Out** | **Exceptions** |  
| ----------------- | ------ | -------- | --------------- |  
| Start  |        |         |                 |
          

**Semantics**

**State Variables**

| **State Variable Name** | **Type** | **Description** |   
|--------------|----|-----| 
|`videoPlayerSpace` |`GameObject` |List of square game objects on which a thief or person image may appear |       
|`nameOfVideoFile`   |`string`| Amount of time spent in one round of the mini-game, in seconds |   
|`videoPlayerComponent`   |`UnityEngine.Video.VideoPlayer`| Number of squares in the mini-game  |  

**Assumptions and Design Decisions**  
- This script is used to display videos used in the instruction scenes of the various mini-games.

**Access Routine Semantics**

- Start():
    - Description:Start is a a predefined function and is called when the attached scene is loaded. It starts the video.
    - Transition:
        1. Calls the default component function to play the video.

**Local Functions**:

- PlayVideo()
    - Description: PlayVideo is for playing video specified by the filepath given in the scene.
    - Transition: 
       1. Get the video component.
       2. Using the filepath given, configure the video
       3. Play the video.



## 6. Dependency Diagram
<!-- in this section, please give a workflow of all the modules. In the workflow, the order and structure of the modules in the project should be displayed. Such as, when module A finished, or information from X are received, the next modules will start. It must be a 'depends on' diagram. Usually make a balloon diagram is bad idea. 
-->

In this section, a workflow of all the modules is given to display the order and structure of the modules in the project.


![](https://i.imgur.com/XlRbn0u.png)


Note:
- $`A \rightarrow B`$ means that `A` depends on `B`, indicating that module *A* needs module *B* evaluated first before *A* can be evaluated.
- We build an arrow from *A* to *B* if and only if module *A* **USES** module *B* as specified in [Module Interface](Architecture And Module Design#5-module-interface).





## 7. Significant Design
<!-- state the significant algorithms or maintain non-trivial in-variants in the modules-->

The G-ScalE Mini-Game Battery Project has three major [goals](Software Requirements Specification#112-goals) that require non-trivial functions:
1. Collect accurate and relevant cognitive/motor ability data.
2. Calculate/Analyze the subject's aptitude in the cognitive/motor abilities.
3. Display the subject's ability level.

To ensure that our product fulfills all requirements as stated by the  
[Software Requirements Specification](https://gitlab.cas.mcmaster.ca/bucklj4/capstone-mini-game-battery-project/-/wikis/Software-Requirements-Specification#3-requirements), and fit industry software quality standards, our software design focuses on concepts such as [maintainability](Software Requirements Specification#353-maintainability), [reusability](Software Requirements Specification#354-reusability), separation of concerns, modularity for the interaction of the modules.

**1. Collect accurate and relevant cognitive/motor ability data.**
For goal 1, One of the major points of interest is [BatterySessionmanagement Module](Architecture And Module Design#batterysessionmanagement-adt-module), the main module responsible for invoking the instances of each game. The software undergoes the following general steps after initialization of the `BatterySessionManagement` module and the player data:

1. The `BatterySessionManagement` module calls a Mini-game module.
2. `Mini-game` executes and gathers gameplay data.
3. When mini-game gameplay is complete, gameplay data is sent to the related [cognitive ability measurement modules](Architecture And Module Design#52-ability-measurement-adts).
4. The related cognitive ability measurement modules calculates a score depending on the mini-game, and send the data to the [Ability module](Architecture And Module Design#ability-adt-module).
5. When the `Mini-game` module returns, the `BatterySessionManagement` module calls the next `Mini-game` module.
6. Repeat steps 2-5 until all the mini-games have been executed.
7. `BatterySessionManagement` module calls the `Ability` ADT Module to calculate scores and gets the subject's ability scores for the tested cognitive/motor abilities.

The following is a sequence diagram of an example of how one loop of steps 1-5 may look like using actual modules in the software.

![](https://i.imgur.com/iUAYvX5.png)

**2. Calculate/Analyze the subject's aptitude in the cognitive/motor abilities.**

As seen in the [module secrets](Architecture And Module Design#4-module-secrets) section, separate modules are made, one for each mini-game, and one for each cognitive ability. In this way, modules can be categorized into: 
- [Game Interface ADTs Modules](Architecture And Module Design#51-game-interface-adts): Each mini-game has it's own module for collecting cognitive ability data
- [Ability Measurement ADTs Module](Architecture And Module Design#52-ability-measurement-adts):  Each module in this category only evaluates one cognitive/motor ability
- [Overall System Management Modules](Architecture And Module Design#53-overall-system-management): General modules that server as a template for the modules that inherit functions and properties, as well as modules that manage the other modules
- [Helper modules](Architecture And Module Design#54-helper-modules): Modules that perform tasks or represents data that can be decoupled from other modules to perform functions as per separation of concerns

**3. Display the subject's ability level.**

As seen in the [Data Visualization](Architecture And Module Design#data-visualization-and-storage), section, visualization and analysis portions of the software are decoupled and modularized. The [ELK stack](https://www.elastic.co/what-is/elk-stack) in the mentioned section consists of several portions that will be used in combination with our modules:
- Logstash, the interface and pipeline for transforming cognitive ability data to Elasticsearch
- Elasticsearch, the interface for data query of subject cognitive/motor ability levels, generation of a player profile and analysis/comparison with existing subject data
- Kibana, the interface for displaying the ability level.



### Life Cycle 

The below are life cycle disgrams for designing the system as well as running time of the application.

#### Designing System
![](https://i.imgur.com/cbnLja8.png)

 Note:
 - The inner cycles indicates that the parts were sent for client review and refined based on the feedback.
 - Touchpoint document is a short document(within 10 pages) that provides high-level key points of design decisions. It is sent to Sasha to gather feedback before expanding on it and making it formal in our official design document. The touchpoint document could be found [here](https://docs.google.com/document/d/1z5ArBJVRzXONMq-AhfL-B4Y7H9EhDYsFcpcD75kgmJI/edit).


#### Running Games
![](https://i.imgur.com/riMR7Ar.png)

Note:
- The Questionnaire Page requires the users to fill their accessible devices (keyboard, mouse), age, name.
- The duration of reading instruction for each game is no more than 10 seconds; the duration of playing each round of the game is 20 to 40 seconds.
- The duration of generating the results of ability battery in the Result Page is no more than 5 seconds.


## 8. Traceability Table

In this design document, we add hyperlinks in the content tracing back to particular parts of the SRS.

The following table explicitly lists out the matching sections of the design document to SRS. This table will be used for the purpose of:
- Quick look up
- Summary
- Checking the completeness of design document: design document adequately covers everything that was discussed in SRS

| Design Document Session | SRS | 
| -------------- | ------- |
| Likely Changes | <ul><li>[1.3](Software Requirements Specification#13-mandated-constraints)</li> <li>[3.1.1](Software Requirements Specification#311-user-interfaces)</li> <li>[3.3](Software Requirements Specification#33-quality-of-service)</li> <li>[12.1](Software Requirements Specification#121-identified-cognitive-and-motor-abilities)</li> |
| Unlikely Changes| <ul><li>[1.3](Software Requirements Specification#13-mandated-constraints)</li> <li>[1.5](Software Requirements Specification#15-product-scope)</li>  |
| Concepts | <ul><li>[1.1.1](Software Requirements Specification#111-background)</li> <li>[1.5](Software Requirements Specification#15-product-scope)</li> <li>[2.4](Software Requirements Specification#24-user-characteristics)</li> <li>[3.1](Software Requirements Specification#31-external-interfaces)</li> <li>[3.3](Software Requirements Specification#33-quality-of-service)</li>  <li>[3.4](Software Requirements Specification#34-compliance)</li> <li>[3.5](Software Requirements Specification#35-design-and-implementation)</li> <li>[4](Software Requirements Specification#4-verification)</li> <li>[5](Software Requirements Specification#5-cultural-requirements)</li> <li>[6](Software Requirements Specification#6-legal-requirements)</li> <li>[7](Software Requirements Specification#7-environmental-requirements)</li>|
| Module Secret, Module Interface | <ul><li>[1.5](Software Requirements Specification#15-product-scope)</li><li>[3.2](Software Requirements Specification#32-functional)</li> |
| Significant Design |  <ul><li>[1.1.2](Software Requirements Specification#112-goals)</li> <li>[3.5](Software Requirements Specification#35-design-and-implementation)</li> |

## 9. Group Milestones and Meetings

| Date        | Objectives and Assignments                                                                                                                                                                                                                                                                                                                            |
|-------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| November 15 | (12:00pm) Meeting with group to edit and review Architecture and Module Design documentation                                                                                                                                                                                          |          
| November 16 | <ul><li>Meeting with group to discuss final changes for Architecture and Module Design documentation.</li><li>Send the Architecture and Module Design Documentation to TA & Professor for review.</li><ul>                                                                                                                                                                                          |                                                                                                                                                                                    
| November 18 | Submit the Architecture And Module Design Documentation.                                                                                                                                                                                           |
| December 9  | <ul><li>Polish and merge into master branch (Everyone)</li><li>Decouple existing methods if possible (Everyone)</li><li>Complete updating Balloons mini-game documentation in SRS and design document (Alice)</li><li>Complete Balloons mini-game instructions scene (Alice)</li><li>Complete the documentation in Balloons mini-game code (Each person does the code they worked on)</li></ul> |
| December 16 | <ul><li>Tentative date to meet with Sasha</li><li>Implement at least one more mini-game: Squares (Everyone)</li><li>Complete updating Squares mini-game documentation in SRS and design document (Tentative)</li><li>Finalize our testing suite design for frontend and backend (Everyone)</li></ul>                                                                                                                                                       |
| December 30 | <ul><li> Implement at least one more mini-game: Ball (Everyone)</li><li>Complete updating Ball mini-game documentation in SRS and design document (Tentative) </li></ul>                                                                                                                                                                                                  |
| January 6   |<ul><li> Implement at least one more mini-game: Catch the Thief (Everyone)</li><li>Complete updating Catch the Thief documentation in SRS and design document (Tentative)</li></ul>                                                                                                                                                                                        |
| January 13  | <ul><li>Due date of prototype 2</li><li>Before this date, meet up to go over code for the four implemented games (Everyone)</li><li>Before this date, read over the SRS and design document (Everyone)</li><li>Before this date, go over checklist of implemented features and update such information in Architecture And Module Design (?) (Everyone)</li></ul>                                                                                                                                                                  |
| February 5  | <ul><li> Due date of testing</li><li>Implement: Image Hit (Everyone)</li><li>Complete updating Image Hit documentation in SRS and design document (Tentative)  </li></ul>                                                                                                                                                                                                       |
