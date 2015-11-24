#Overview
1. Introduction
2. Purpose
3. References
4. Functional Requirements
5. Functional Requirements
   * General Requirements 
   * Violation Specific Requirements 
6. Non Functional Requirements
7. Use Cases
8. Design Constraints
9. Android Application Mockups
10. Web Application Mockups


#Introduction
This section gives a scope description and overview of everything included in this SRS document. Also,
the purpose for this document is described and a list of abbreviations and definitions is provided. 

## Purpose
The SRS contains the requirements for Accessibility Violation Sharing Platform (AVSP).Listed requirements, and only these, will be implemented in AVSP,according to their priorities.
## Scope
The aim of the this project is to create an Android App and Web Application called,Accessibility Violation Sharing Platform (AVSP), which serves functionalities such as sharing accessibility problems/violations in a specified location ,editing existing problems,viewing/grouping violations.The application is made for a smart phone should run Android version 4.4 Kitkat and higher.The web part of the application is going to be "Asp.Net MVC 5" application. 
##Definitions
* AVSP: Accessibility Violation Sharing Platform
* Visitor: It can be an unregistered person or registered but hasn't logged in yet.
* Authenticated user: The person who has logged in the application.


##References
[1] Mimari Erişilebilirlik Klavuzu, Özlem Belir
##Functional Requirements
### 1. General Requirements 
Req#|Requirement|Comments|Priority|Date Rvwd
----|-----------|--------|--------|---------
1.1| Any visitor should register by providing mandatory fields which are unique email,username and strong password and also optional fields name,surname,address,age,sex,address.|  | 1 | 13/10/2015
1.2| Authenticated user should login the application by providing "Email" and "Password".|  | 1 | 13/10/2015
1.3| Authenticated user should recover his/her password by clicking "Forgot Password".|  | 1 | 13/10/2015
1.4| Authenticated user should update his/her profile by clicking  "My Profile" link.|  | 1 | 13/10/2015
1.5| Authenticated user should create violations by clicking "Create Violation" link.|  | 1 | 13/10/2015
1.6| There should be mandatory fields to select represented as section,sub section and geocode when creating violation.|  | 1 | 13/10/2015
1.7| Uploading a violation photo(except some sort of violations specified in Violation Specific Requirements) should also be mandatory when creating violation.|  | 1 | 13/10/2015
1.8| There should be status of every violation named as "Active" and "Solved".|  | 1 | 13/10/2015
1.9| The initial status of violation should be "Active".|  | 1 | 13/10/2015
1.10| Authenticated user should provide inputs when he/she creates a violation.|  | 1 | 13/10/2015
1.11| According to violation type, violation fields should be changed dynamically.|  | 1 | 13/10/2015
1.12| There should be severity for every type of violation represented as Low, Medium, High Critical and Undetermined.|  | 1 | 13/10/2015
1.13| The initial severity of violation should be "Undetermined".|  | 1 | 13/10/2015
1.14| Application should assess the severity of the violation if the violation has dynamic quantifiable areas and those are provided by any authenticated user(such as width,slope,height).|  | 1 | 13/10/2015
1.15| Authenticated user should have change the severity of the violation.|  | 1 | 13/10/2015
1.16|  The actual severity of the violation should be the one assessed by the system or any authenticated user|  | 1 | 13/10/2015
1.17| Authenticated user and visitors  should view the reports as follows;|  | 1 | 13/10/2015
1.17.1| Authenticated user and visitors  should group violations according to their "Main Section"(referred at Violation Specific Requirements).|  | 1 | 13/10/2015
1.17.2| Authenticated user and visitors  should group violations according to their "Sub Section"(referred at Violation Specific Requirements).|  | 1 | 13/10/2015
1.17.3| Authenticated user and visitors  should group violations according to their "Staus".|  | 1 | 13/10/2015
1.17.4| Authenticated user and visitors  should group violations according to their "Location".|  | 1 |13/10/2015
1.17.5| Mobile application should have an option to view nearby violations.|  | 1 |13/10/2015
1.18| Authenticated user should report abuse.|  | 1 | 13/10/2015
1.19| Authenticated user should comment on violation.|  | 1 | 13/10/2015
1.20| Authenticated user should view their previous comments and edits by clicking "My Previous Messages" link.|  | 1 | 13/10/2015
1.21| Administrator should edit,delete violations and ban users and list abuses grouped by "Date","Username".|  | 1 | 13/10/2015

### 2. Violation Specific Requirements 
Req#|Requirement|Comments|Priority|Date Rvwd
----|-----------|--------|--------|---------
2| Any share of accessibility violation should include a violation photo,description, geolocation .| It is valid for all violation types except sound related ones.| 2 | 13/10/2015
2.1| Authenticated user should create Pavement Ramp Violations.| Main Section [Pavement Ramp Violations] | 1 | 13/10/2015
2.1.1| Authenticated user should create the violation if the ramp slope exceeds the maximum limit.| Sub Section [Ramp Slope[1]] | 1 | 13/10/2015
2.1.2| Authenticated user should create the violation if the ramp width is below minimum limit.| Sub Section [Ramp Width[1]] | 1 | 13/10/2015
2.1.3| Authenticated user should create the violation if ramp surface is non standard.| Sub Section [Ramp Surface[1]] | 1 | 13/10/2015
2.1.4| Authenticated user should create the violation if there are any obstacle on/around the ramp.| Sub Section [Obstacle] | 1 | 13/10/2015
2.1.5| Authenticated user should create the violation if there is not any shelf at the beginning or the end of the ramp.| Sub Section [Shelf] | 1 | 13/10/2015
2.2| Authenticated user should create Architectural Violations.| Main Section [Architectural Violations] | 1 | 13/10/2015
2.2.1| Authenticated user should create the violation if there is any level difference that makes the pedestrian way hard or impossible to follow.| Sub Section [Level differences] | 1 | 13/10/2015
2.2.2| Authenticated user should create the violation if there is any water grating that makes the pedestrian way hard or impossible to follow.| Sub Section [Water grating] | 1 | 13/10/2015
2.2.3| Authenticated user should create the violation if there is any obstacle  that makes the pedestrian way hard or impossible to follow.| Sub Section [Obstacle] | 1 | 13/10/2015
2.2.4| Authenticated user should create the violation if the pedestrian way's surface is non standard.| Sub Section [Surface] | 1 | 13/10/2015
2.2.5| Authenticated user should create the violation if the street drain on pedestrian way has non standard gap.| Sub Section [Street drain] | 1 | 13/10/2015
2.3| Authenticated user should create Car Parking Area Violations| Main Section [Car Parking Area Violations] | 1 | 13/10/2015
2.3.1| Authenticated user should create the violation if the car parking slot number for employees of an existing Business Center is under the minimum capacity.| Sub Section [Capacity for Employee at Existing BC[1]] | 1 | 13/10/2015
2.3.2| Authenticated user should create the violation if the car parking slot number for visitors of an existing Business Center is under the minimum capacity.| Sub Section [Capacity for Visitor at Existing BC[1]] | 1 | 13/10/2015
2.3.3| Authenticated user should create the violation if the car parking slot number for employees of a new Business Center is under the minimum capacity.| Sub Section [Capacity for Employee at New BC[1]] | 1 | 13/10/2015
2.3.4| Authenticated user should create the violation if the car parking slot number for visitors of a new Business Center is under the minimum capacity.| Sub Section [Capacity for Visitor at New BC[1]] | 1 | 13/10/2015
2.3.5| Authenticated user should create the violation if the car parking slot number for employees of an existing Entertainment Center is under the minimum capacity.| Sub Section [Capacity for Employee EC[1]] | 1 | 13/10/2015
2.3.6| Authenticated user should create the violation if the car parking slot number for visitors of an existing Entertainment Center is under the minimum capacity.| Sub Section [Capacity for Visitor at EC[1]] | 1 | 13/10/2015
2.3.7| Authenticated user should create the violation if the car parking slot number for employees of an existing Rail Station, Metro parking is under the minimum capacity.| Sub Section [Capacity for Employee at RSMP[1]] | 1 | 13/10/2015
2.3.8| Authenticated user should create the violation if the car parking slot number for visitors of an existing Entertainment Center is under the minimum capacity.| Sub Section [Capacity for Visitor at RSMP[1]] | 1 | 13/10/2015
2.3.9| Authenticated user should create the violation if the car parking slot number for employees of an existing Temple parking is under the minimum capacity.| Sub Section [Capacity for Employee at Temple[1]] | 1 | 13/10/2015
2.3.10| Authenticated user should create the violation if the car parking slot number for visitors of an existing Temple  is under the minimum capacity.| Sub Section [Capacity for Visitor at Temple[1]] | 1 | 13/10/2015
2.3.11| Authenticated user should create the violation if the distance to main entrance is non standard| Sub Section [Distance to Main Entrance[1]] | 1 | 13/10/2015
2.3.12| Authenticated user should create the violation if the distance between car parking slots is non standard| Sub Section [Distance between Slots[1]] | 1 | 13/10/2015
2.3.13| Authenticated user should create the violation if the length of security zone is non standard| Sub Section [Length of SecurityZone[1]] | 1 | 13/10/2015
2.4| Authenticated user should create Bus Station Violations| Main Section [Bus Station Violations] | 1 | 13/10/2015
2.4.1| Authenticated user should create the violation if the bus is not standard one.| Sub Section [Non Standard Bus[1]] | 1 | 13/10/2015
2.4.2| Authenticated user should create the violation if the inner city bus station's back end distance to facade is non standard.| Sub Section [InnerBED to Facade[1]] | 1 | 13/10/2015
2.4.3| Authenticated user should create the violation if the inner city bus station's back end distance to road is non standard.| Sub Section [InnerBED to Road[1]] | 1 | 13/10/2015
2.4.4| Authenticated user should create the violation if the inner city bus station's front end distance to green belt is non standard.| Sub Section [InnerFED to GreenBelt[1]] | 1 | 13/10/2015
2.4.5| Authenticated user should create the violation if the country bus station has no ramp.| Sub Section [No Ramp[1]] | 1 | 13/10/2015
2.4.6| Authenticated user should create the violation if the country bus station's ramp width is non standard.| Sub Section  [Ramp Width[1]] | 1 | 13/10/2015
2.4.7| Authenticated user should create the violation if the country bus station's ramp has no textured-surface.| Sub Section [No Textured-surface[1]] | 1 | 13/10/2015
2.4.8| Authenticated user should create the violation if the pedestrian walk area width in that is front of the country bus station is non standard.| Sub Section [Pedestrian Walk Width[1]] | 1 | 13/10/2015
2.5| Authenticated user should create Street Decoration Violations.| Main Section [Street Decoration Violations] | 1 | 13/10/2015
2.5.1| Authenticated user should create the violation if the signboard height is non standard.| Sub Section [Signboard[1]] | 1 | 13/10/2015
2.5.2| Authenticated user should create the violation if the ring,card reader or diaphone height is non standard.| Sub Section [RCRD Height[1]] | 1 | 13/10/2015
2.5.3| Authenticated user should create the violation if there is any obstacle on the pedestrian way such as trash box,banks,low barriers and so on.| Sub Section [Obstacle] | 1 | 13/10/2015
2.5.4| Authenticated user should create the violation if garbage can minimum height is non standard| Sub Section [Garbage Can Height] | 1 | 13/10/2015
2.5.5| Authenticated user should create the violation if bench minimum height is non standard| Sub Section [Bench Height] | 1 | 13/10/2015
2.5.6| Authenticated user should create the violation if bicycle park slot minimum height is non standard| Sub Section [BP Slot Height] | 1 | 13/10/2015
2.6| Authenticated user should create Building Reachability Violations.| Main Section [Building Reachability Violations] | 1 | 13/10/2015
2.6.1| Authenticated user should create the violation if the entrance hasn't any distinctive sign or colour.| Sub Section [Entrance Distinction] | 1 | 13/10/2015
2.6.2| Authenticated user should create the violation if  the ramp, placed at the entrance, has a slope that exceeds the maximum limit.| Sub Section [Ramp Slope[1]] | 1 | 13/10/2015
2.6.3| Authenticated user should create the violation if  the ramp , placed at the entrance, has a width that is below minimum limit.| Sub Section [Ramp Width[1]] | 1 | 13/10/2015
2.6.4| Authenticated user should create the violation if  the ramp, placed at the entrance, has a surface that is non standard.| Sub Section [Ramp Surface[1]] | 1 | 13/10/2015
2.6.5| Authenticated user should create the violation if the stairway placed at the entrance is non standard or doesn't exists.| Sub Section [Stairway[1]] | 1 | 13/10/2015
2.6.6| Authenticated user should create the violation if the any of safety rails placed at the stairway or ramp  doesn't exists.| Sub Section [No Safety Rail[1]] | 1 | 13/10/2015
2.6.7| Authenticated user should create the violation if the safety rail,placed at the stairway or ramp, has a  height that is non standard| Sub Section [Safety Rail Height[1]] | 1 | 13/10/2015
2.6.8| Authenticated user should create the violation if the safety rail,placed at the stairway or ramp, has a  width that is non standard| Sub Section [Safety Rail Width[1]] | 1 | 13/10/2015
2.7| Authenticated user should create Building Element Violations.| Main Section [Building Element Violations] | 1 | 13/10/2015
2.7.1| Authenticated user should create the violation if there is any stoop at gate/door.| Sub Section [Stoop] | 1 | 13/10/2015
2.7.2| Authenticated user should create the violation if the  door is non standard.| Sub Section [Door[1]] | 1 | 13/10/2015
2.7.3| Authenticated user should create the violation if the reception area is non standard.| Sub Section [Reception Area[1]] | 1 | 13/10/2015
2.7.4| Authenticated user should create the violation if the corridor is non standard.| Sub Section [Corridor[1]] | 1 | 13/10/2015
2.7.5| Authenticated user should create the violation if the elevator is non in terms of area and element positions.| Sub Section [Elevator Area and Element[1]] | 1 | 13/10/2015
2.7.6| Authenticated user should create the violation if the stairway is non standard.| Sub Section [Stairway [1]] | 1 | 13/10/2015
2.7.8| Authenticated user should create the violation if the WC is non standard.| Sub Section [WC[1]] | 1 | 13/10/2015
2.7.9| Authenticated user should create the violation if the ramp is non standard or doesn't exists.| Sub Section [Ramp[1]] | 1 | 13/10/2015
2.7.10| Authenticated user should create the violation if the elevator is non in terms of voiced warning.| Sub Section [Elevator Voiced Warning[1]] | 1 | 13/10/2015
2.8| Authenticated user should create Lightning Violations| Main Section [Lightning Violations] | 1 | 13/10/2015
2.8.1| Authenticated user should create the violation if the building wall or floor is bright.| Sub Section [Bright] | 1 | 13/10/2015
2.8.2| Authenticated user should create the violation if lightning is heterogeneous.| Sub Section [Heterogeneous] | 1 | 13/10/2015
2.9| Authenticated user should create Elements Colour Violations.| Main Section [Elements Colour Violations] | 1 | 13/10/2015
2.9.1| Authenticated user should create the violation if colour tone isn't distinctive on doors,stair end points,switches,health equipment and so on.| Sub Section [Non Standard Colour] | 1 | 13/10/2015
2.10| Authenticated user should create Switch and Plug Violations.| Main Section [Switch or Plug Violations] | 1 | 13/10/2015
2.10.1| Authenticated user should create the violation if switch or plug is non standard.| Sub Section [Non Standard Switch or Plug] | 1 | 13/10/2015
2.11| Authenticated user should create Other Violations.| Main Section [Other Violations] | 1 | 13/10/2015
##Non Functional Requirements

1. Platform should be Android application that supports Android 4.4(Kit Kat) and above
2. Development should be implemented by using Android Studio 1.4.1(For mobile application)
3. Development should be implemented by Visual Studio 2015.(For web application)


##Use Cases

![Use Case 1](http://i64.tinypic.com/2m4tah2.jpg).
![Use Case 2](http://i64.tinypic.com/21o95yp.jpg).

##Design Constraints
###Android Application Storage Space

* SCALE: The application’s need of hard drive space.
* METER: MB.
* MUST: No more than 20 MB.
* PLAN: No more than 15 MB.
* WISH: No more than 10 MB.
* MB: DEFINED: Megabyte

### Android Application Memory Usage

* SCALE: The amount of Operating System Memory occupied by the application.
* METER: Observations done from the performance log during testing
* MUST: No more than 20 MB.
* PLAN: No more than 16 MB.
* WISH: No more than 10 MB.
* MB: DEFINED: Megabyte

##Mockups

### Android Application Mockups

#### Login

![Login](http://i67.tinypic.com/nl95zp.png).

#### Register

![Register](http://i67.tinypic.com/rbjude.png).

#### Forgot Password

![Forgot Password](http://i67.tinypic.com/2r73l3t.png).

#### Update Profile

![Update Profile](http://i66.tinypic.com/2wlx46g.png).

#### Create Violation

![Create Violation Step1](http://i68.tinypic.com/2vmak8x.png).
![Create Violation Step2](http://i67.tinypic.com/15x4ayb.png).


#### Edit&Comment Violation

![Edit&Comment](http://i68.tinypic.com/16k25wh.png).


#### List Violation

![List](http://i66.tinypic.com/2uesd8x.png).

### Web Application Mockups

#### Login

![Login](http://i65.tinypic.com/un0nc.png).

#### Register

![Register](http://i63.tinypic.com/fvfx8w.png).

#### Forgot Password

![Forgot Password](http://i66.tinypic.com/1z1e9o8.png).

#### Update Profile

![Update Profile](http://i67.tinypic.com/30lngp3.png).

#### Create Violation

![Create Violation Step1](http://i64.tinypic.com/zmy6ar.png).
![Create Violation Step2](http://i67.tinypic.com/wv65xg.png).


#### Edit&Comment Violation

![Edit&Comment](http://i65.tinypic.com/21e0pwm.jpg).


#### List Violation

![List](http://i64.tinypic.com/9poq6f.png).