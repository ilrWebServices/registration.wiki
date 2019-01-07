# Initial brain Dump
## Definitions
LRS - Legacy Registration System, curently in use. ColdFusion app. Pulls course/class data from Salesforce. Registrations are entered into Salesforce manually.
SDC - Decomissioned course/student management system which has been replaced by Salesforce.

## Assumptions
User is browsing search results or static lists of available courses that contain class dates/locations for which they can register

## Story Stubs
1. User can create a new account in the registration system
1. User can log in to an existing account
1. User can do an email-based password reset

1. User can add a single class to their cart
1. User can delete a class from their cart
1. User can change the date of a class in their cart
1. User can see details about a class in their cart
    1. Quick view
    1. Go to cononical web page
    1. Go to web page from which they added class

1. User can speficify a discount to be applied to classes in cart
    1. Discounts are defined in Salesforce
    1. Discounts are either a recentage or a flat rate
    1. Currently, discounts are applied to any class in the cart
        1. Some classes are not eligible and this is currently handled by the LRS
        1. There is planned future support in Salesforce for inclusion/exclusion rules for classes, courses, programs

1. User can supply us with necessary information about themselves and their employer
    1. This information is currently fixed in the LRS.
    1. In the future, we want to support differnt field sets based on program, course, class. 
    1. Phase I should support current field set in LRS but be implemented in a way that supports future flexibility

1. User can register for themselves

1. User can act as a proxy to register someone else
    1. LRS currently supports this by allowing users to create an address book of students and to supply all necessary information about each.
    1. Salesforce now has support for this (didn't exist in SDC). Users (Contacts) can be designated as group managers. 
    1. QUESTION: How can we verify that a self-provisioned account in the registration system has rights to register on behalf of other acconts? 
        1. Can we send proxied students a message letting them know that someone is asking to proxy them and then let them grant the right? 
        1. If they don't already have an account (the proxy just specified an email) how much information do they have to supply with their answer? Do they need to verify their email?

1. User can let us know how they heard about us, icluding entering a catalog code.

1. User can pay in full for their registration(s) in real time using a creit card
    1. QUESTION: Do we need to support alternate forms of payment?

1. User can register for no-cost events.

1. User can complete a post-registration survey.

1. System can create a new provisional contact record in Salesforce for a newly self-created account with suggestions of existing accounts that may be a match.

1. Registrar can review a list of provisional contact records in Salesforce.
1. Registrar can merge a provisional contact record in Salesforce with an existing contact record
1. Registrar can promote a provisional contact record in Salesforce to a permanent contact record
1. Registrar can associate a permanent contact record with a user account



## Possible API verbs

1. authenticate (returns reference to student)

1. find student
1. create new student
1. update student

1. get class info, including course and status
1. for a course, get class dates and times

1. find registration
1. create new registration
1. get registrations for a student
1. get registration by id

1. create payment (for a registration)

1. get discount by code
1. get discounts for class


