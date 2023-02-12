# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

:pencil2: *The table can have the following structure*

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|**Exercise**|
|id|int|-|exercise id|unique, required|primary key| 
|name|string|max length 64|exercise name (e.g. "jogging")|not unique, required|| 
|duration|float|>= 0|duration of exercise in minutes|not unique||
|date|datetime|-|day of the exercise|not unique, required||
|user_id|int|-|user id|not unique, required|foreign key|

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|**User**|
|id|int|-|user id|unique, required|primary key| 
|name|string|max length 64|user's name|not unique, required|| 
|email|string|max length 64|user's email|not unique, required||
|age|float|>= 0|user's age|not unique, required||
|user_creation_date|datetime|-|the day user was created|not unique, required||

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|**Measurements**|
|id|int|-|measurements id|unique, required|primary key| 
|date|datetime|-|measurements date|not unique, required|| 
|weight|float|>= 0|user's weight|not unique||
|calories_in|float|>= 0|calories eaten|not unique||
|calories_out|float|>= 0|calories burned|not unique||
|user_id|int|-|user id|not unique, required|foreign key|

:pencil2: *Do not forget to include a diagram presenting the relations*

In this project, we use a basic database that consists of three tables. The User table and the Exercise table have a one to many relationship, as a user can have many exercises and one exercise is tied to a user. User table and Measurements table have a one to many relationship, as one person can make many measurements but one measurement is tied to a user. 

The Exercise table holds the basic information of a exercise, such as id. name of exercise, how long the user did the exercise, when the user did the exercise, and the foreign key user id that ties the correct user to a correct exercise. 

The User table is for maintaining basic user information. This could be any information, but we chose to have basic id that works as a primary key, name of the user, email for possibly contacting the user if they, for example, want to change their password, age, and the user creation date.

The Measurements table also has its measurement id  as the primary key and the user id as a foreign key. The measurements consist of date of the measurement, user's weight, calories eaten during day, and calories burnt during the day. 

![fitnessbuddytable](https://user-images.githubusercontent.com/55877078/218313055-9a2909c0-8b70-4b76-8fb5-9b89e5f6f842.png)
Database diagram
---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

Instructions: https://github.com/0LTSU0/PWP-FitnessBuddy9000/tree/main/database

---

## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Population script, tests and instructions|Lauri Sundelin|4h| 
|Writing database design|Jouni Annamaa|1h| 
|Database models, contribution to wiki|Lassi Tölli|1.5h| 
|||| 
|||| 