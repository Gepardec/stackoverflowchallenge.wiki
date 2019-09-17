# Welcome to the stackoverflowchallenge wiki!

## Introduction
We are a software company in Vienna, Austria and want our employees to be active on Stack Overflow outside of their working hours. To motivate them, we created a challenge, were the best 3 employees get a reward.

The goal is to answer questions to a specific problem (in the case of Stack Overflow 'tags') and get upvotes for the answers.
However, upvotes do only count if the question contains at least one of the predefined tags of each challenge.
It is completely unnecessary when a question was asked, but the answer of the employee only counts if the date of the answer is later or on the same day when the employee joined the challenge.    

(If a challenge has no predefined tags, then the questions topic is not important.)  
Tracking is taking place only from the joining date of each employee until the end date of the challenge.

## Why are we working on this?
Right now we have ~15 employees who joined our current challenge and as you may think, tracking their points and validate if they are cheating or not is very time consuming. 

## Goals
* When starting the application, the page viewers can only see active and finished challenges, so basically read-only. When clicking on a challenge, a graph of all participants appears showing the progression of their total points for the period of the specific challenge.

* The application should have role based access control, which means that only administrators have full CRUD access to the challenges and other types of data.
So there should be an option in the application which allows you to switch from read-only mode to administrator mode by passing in username/password into a login-form.

* The administrator should have the possibility to view, create, modify and delete challenges.  
  This contains:
  * Setting the title, description and awards (rank 1,2,3) 
  * Adding and removing participants who take part
  * Setting allowed tags (optional - if no tags are set, then any topic is valid)
  * Setting the period (from date x to date y)
  * Applying a status  
    Possible ones are:  
    * planned (visible only for admin)
    * currently running 
    * cancelled
    * finished

## Technologies in use
The application consists of two parts:
* backend - written in JavaEE (JAX-RS, RESTEasy), while using a PostgreSQL database coupled with Hibernate JPA.
* frontend - written in Angular (TypeScript)

Both parts are separate maven modules and will be deployed as one single .war file in an OpenShift instance.  
The JavaEE application server that we are using is WildFly from JBoss ([since we have an official partnership with RedHat](https://www.gepardec.com/technologien-red-hat-premier-business-partner-in-oesterreich-wien-und-linz-openshift-java-enterprise-jboss-middleware/)).  

To build an Angular app with Maven we use the [maven frontend plugin](https://github.com/eirslett/frontend-maven-plugin).  

We are using the [StackExchange REST API](https://api.stackexchange.com/) to retrieve data of from Stack Overflow.

The JavaEE version is 8 and everything was built in IntelliJ Ultimate Edition.  

## Data Structure
### Database level
![Untitled Diagram](https://user-images.githubusercontent.com/23498895/65015456-eaec1780-d921-11e9-89e8-0856a087298e.png)
### Java Class level
####Class Hierarchy
![](https://user-images.githubusercontent.com/23498895/65019314-4242b580-d92b-11e9-81bd-987297b83fa9.png)
#### Endpoints
![](https://user-images.githubusercontent.com/23498895/65019324-466ed300-d92b-11e9-92fe-5c00a3cdf343.png)
