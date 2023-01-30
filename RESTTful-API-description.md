# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

:pencil2: FitnesBuddy9000 is a Web API that allows the user to follow his/her daily fitness life. Ideally this API would be a part of bigger system that allows user to track his/her health in many different aspects like the quality of sleep, mood of the day and steps taken during the day. The purpose of our API is to focus more on the fitness aspects and keep track of the exercises done, calories eaten and burnt and bodyweight progression. In the end product calories eaten and burnt would be automatically tracked through some external service like a sportwatch. Exercises done and daily bodyweight measurements would be manually inputted by the user.

The interface of our API will be pretty simple. It will have all the necessary functions for posting new data, editing existing data and displaying the information in a user friendly way. This way the user can easily see if he/she has to do any changes on his/her current routine. E.g., if his/her weight is going up everyday the user might consider burning more calories by doing more exercises or reducing the calories eaten per day. This is the main motivation for developing this API. We want to offer a easy way to keep track of your diet or just generally keep track of your fitness progression.

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

:pencil2: The API permits users to note down and access their exercise records/information. The stored data in the system consists of users and their exercise entries. The exercise entries contain information such as what sports was done, when, for how long and so on. The detailed information for what exact data points will be in the database will be clarified by the second deadline (Database design and implementation).

Users themselves will have profiles containing some basic information on them as well as possibly some statistics derived from their exercise records and possibly more generally form their activity with the service/api. Users will also have some identifiers through which they can be linked to their corresponding records. 

In more general terms, the point of the API is to allow the users to edit and get their “profile” information as well as allow them to post, edit and get their exercise records. In the diagram below, a basic overview of what the API can give access to and how, is visualized. The direction of the arrow represents approximately to which direction information would flow with each type of action.

[[/uploads/dl1_diag.png|diagram]]
---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

This API could be used by anyone who is interested in fitness. For example, a service could develop a smart watch that tracks different metrics from an exercise and it needs the data to be more readable. Our API could work as data analyzer and the service just needs to show the data how they want it. A client could use the API to store their personal workout data and see their progression. 



## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---

Google Fit is a REST API that lets you use health data in their fitness store from any platforms apps. The fitness store is a central cloud repository service where all sorts of apps and devices can store their data. The sensor framework offers a high-level easy to work with representations for different data types, -points, -sources, datasets, and sessions.
Google Fit REST API is being used by a number of different Android apps. Apart from their own Google Fit application, Strava, a social fitness app for running and cycling uses this API. The Strava app seems to post the gathered Fitness info and utilizes the API. The health and fitness info consist of users medical records or symptoms and information about their fitness. Additionally, it seems to get the same fitness information and shows the users stats in a graph in the users profile.

Google Fit: https://developers.google.com/fit/overview (Accessed 28.1.2023)

Strava: Run, Ride, Hike: https://play.google.com/store/apps/details?id=com.strava&hl=en_GB (Accessed 28.1.2023)

---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|API uses|Jouni Annamaa|0.5h| 
|Related Work|Jouni Annamaa|0.5h| 
|API concepts|Lauri Sundelin|1h| 
|Overview|Lassi Tölli|1h| 
|||| 