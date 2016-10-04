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

## 3. Specific Requirements
### 3.1 User Requirements

**1 Registration**

 1.1 The user must register to the system to use it

 1.2 The use must provide the following information to register: Date of birth, gender, height, weight

 1.3 Goals of the user is optional during registration (desired weight, nutrition etc.) (??)


**2. Updating Weight**

 2.1 User can update his/her weight.

 2.2 The update moment (day | time) must be recorded.

 2.3 The user can view his/her previous recordings (through timeline).

**3. Entering Consumed Food Information**

 3.1 User can enter the consumed food and its quantity via searching from the data provided by the USDA Api.

 3.2 The application must store this data, and the record moment.

 3.3 The user can modify this data later on. (??)

 3.4 The user can enter free data providing the required information (nutritional data) (??)

 3.5 The user can enter past data.(??)

**4. Entering Activity Information**
 
 4.1 The user can enter his/her activity by selecting from the list provided nutristrategy.com.

 4.2 This information must be recorded.

 4.3 The user can modify this data later. (??)

 4.4 The user can enter free data providing the required information (calories burnt) (??) 

 4.5 The user can enter past data. (??)

**5. BMI**

 5.1 The application must calculate the BMI according to the data user provided by the following formula (BMI = Mass(kg) / Height(m)<sup>2</sup>)

 5.2 The BMI must be updated as the user updates his/her weight information.

**6. Timeline**

 6.1 The application must keep a timeline of the data user provided.

 6.2 Timeline must contain following information: activities, food.

 6.3 Timeline can be viewed daily, weekly or monthly.

 6.4 Timeline must be limitless. No retention. (??)

**7. Recommendations**

The app can recommend following
 
 7.1 Starting daily goal. Daily activity and/or food consumption. (??)

 7.2 Can warn the user to make activity or consume less (??)

**8. Reports**

What kind of reports are expected?

Need for backend reports? 

**8. Admin Panel**

It's obvious, the system needs a backend. What features are expected? (eg. Delete user, suspend user, reset user's password?)

### 3 System Requirements
Questions to the customer:

How many client users expected?

Are there any SLAs? (eg. Search must not take more than 3 seconds?)

### 3.3 Interface Requirements


[1]: https://ndb.nal.usda.gov/ndb/doc/
[2]: http://www.nutristrategy.com/activitylist4.htm
[3]: https://en.wikipedia.org/wiki/Body_mass_index

\[[1]\] https://ndb.nal.usda.gov/ndb/doc/

\[[2]\] http://www.nutristrategy.com/activitylist4.htm

\[[3]\] https://en.wikipedia.org/wiki/Body_mass_index

