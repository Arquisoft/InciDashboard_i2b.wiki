# Running Cucumber
There are several ways to run scenarios with Cucumber-JVM:

* JUnit Runner
* CLI Runner
* Android Runner
* Third party runners

## JUnit Runner
The JUnit runner uses the JUnit framework to run Cucumber. All you need is a single empty class with an annotation:

* @RunWith(Cucumber.class)

And that's what we will use.

Find all the information [here.](https://cucumber.io/docs/reference/jvm#java)

# User Stories

## User story 1


as          operator

I want      to close incidences

so that     incidents can be closed 

Scenario: An operator modifies the first of his assigned incidences

Given operator with email 

And the first of his assigned incidences

When he closes the incidence

Then the incidence is closed


## User story 2

as          operator

I want      to cancel incidences

so that     incidents can be cancelled to stop working with them

Scenario: An operator modifies the first of his assigned incidences

Given operator with email 

And the first of his assigned incidences

When he cancels the incidence

Then the incidence is cancelled

## User story 3

as          operator

I want      to log into the system

so that     I can view the dashboard page

Scenario: Login is ok

Given I am a correct operator

When I login with a user

When I login with a password

Then I should see the dashboard page

## User story 4

as          operator

I want      to open incidences

so that     incidents can be opened and work with them

Scenario: An operator modifies the first of his assigned incidences

Given operator with email 

And the first of his assigned incidences  		

When he opens the incidence

Then the incidence is opened

## User story 5

as          operator

I want      to set incidences to in progress

so that     incidents can be set to the in progress status

Scenario: An operator modifies the first of his assigned incidences

Given operator with email 

And the first of his assigned incidences    		

When he in process the incidence

Then the incidence is in processed

***
