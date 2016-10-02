# FAT App: Requirements Document

Document Status: _Initial_

## 1. Introduction
This document contains system requirements for Fat App. These requirements have been derived from:
* the [project description document](https://piazza-resources.s3.amazonaws.com/it9skmsd1051n6/itcoe37u1oh311/SWE573_projectdescription.pdf?AWSAccessKeyId=AKIAIEDNRLJ4AZKBW6HA&Expires=1475446511&Signature=JSQcDNl4uWaVLpKIvbLQXJuQRek%3D) provided by the instructor.
* the interview made with the instructor who acted as the customer

 ### 1.1 Scope of the Product
The main purpose of this application is to **track food consumption and physical activities** of an individual in order them to gain insight into their fitness.

## 2. General Description
The application is to track food consumption and activities. Based on this data the application will provide the user information about their performance in a given time interval. The USDA Food Database API will be used to fetch food related nutritional data. \[[1]\]

The user will be able to provide profile information, such as:
* Date of birth
* Gender
* Height
* Weight
* Notes: Goals, desired weight, nutrition, etc.

User must be able to update weight as they lose or gain weight. The various updates must be kept as a history. Other fields can be modified.

The user also be able to add information about food consumed and energy expended. \[[2]\]  The food consumed will be entered using information from  nutristrategy.com \[[2]\]. User will be able to search and find the type of food and enter the quantity so that the application can determine the nutritional value.

Similarly, the user will enter information about energy spent by entering information about the type of activity and duration. The application will calculate total expenditure. 

Based on the information provided, the system will compute information about the user’s energy intake and output as well as the balance (in terms of calories). It will provide ideal requirements for the given profile for calories, gender, height). It will show information about the food in terms of its weight and percentage of recommended intake (based on published recommendations. \[[3]\]

It will calculate BMI (Body Mass Index) \[[3]\] according to BMI = Mass(kg) / Height(m)<sup>2</sup>

The system will also keep a list of foods that a person has had before (My Foods). The user will be able to search and browse these items and see their details.

Finally the system will show the trend of nutritional and energy output for a given interval.

An important consideration is to gain and keep the attention of the users so that they enter data regularly and improve their fitness. User experience must be motivating.

The system may be developed using Tomcat/Java or Tornado/Python.


[1]: https://ndb.nal.usda.gov/ndb/doc/
[2]: http://www.nutristrategy.com/activitylist4.htm
[3]: https://en.wikipedia.org/wiki/Body_mass_index

\[[1]\] https://ndb.nal.usda.gov/ndb/doc/

\[[2]\] http://www.nutristrategy.com/activitylist4.htm

\[[3]\] https://en.wikipedia.org/wiki/Body_mass_index

