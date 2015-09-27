1.  [Background](Overview#background)
2.  [Literature Overview](Overview#literature-review)
 * [Travefy](Overview#travefy)
   * [Strengths](Overview#strengths)
    * [Weaknesses](Overview#weaknesses)
 * [Tripit](Overview#tripit)
    * [Strengths](Overview#strengths-1)
     * [Weaknesses](Overview#weaknesses-1)
 * [TripCase](Overview#tripcase)
    * [Strengths](Overview#strengths-2)
     * [Weaknesses](Overview#weaknesses-2)
3. [Proposed Solution](Overview#proposed-solution)
  * [Strengths](Overview#strengths-3)
   * [Weaknesses](Overview#weaknesses-3)


# Background

The problem that is being solved is how inconvenient it is to plan and organize events/trips/parties with a large group of people. Whether you are attempting to plan an event with your friends, family, or co-workers, communicating the relevant information with everyone that is involved can become quite troublesome. Sending out invitations, creating shopping lists, budgeting expenses, adding location information, and relaying any updates are just some of the requirements to organizing an event; all of which can be extremely inconvenient when dealing with so many different people.

Our app, entitled Plan-it, is a mobile application that allows users to organize and manage events. A gathering of people can become simple just by incorporating all aspects of the event within one mobile application. Plan-It will allow event creators to invite friends to attend an event and plan the itinerary of the event including sub-events, shopping lists, tracking expenses, event time, event location, event chats and much more. The application will essentially have a hub or portal that will virtually connect all the event participants making communication and event updates integrated into one location.

***


# Literature review
Literature review listing a few similar existing applications with their strengths and weakness.

## Travefy
Travefy is free web and mobile application that essentially allows the bulk of the proposed application as well as slightly more. It allows trip planning the splitting of expenses, group decision making with polling, Itinerary creation, searching for restaurants, hotels, and activities, as well as booking the hotels.

|Strengths|
|---|
|Contact list integration with facebook and google to invite attendees
Impressive collaboration features, with polling and idea sharing
Clear, concise UI for web application |

##### Weaknesses
* Mobile Android application has loading issues
* Currency used is limited to USD when budgeting
* Mobile IOS Prone to crashing, may not be optimized for all firmware
* Overall mobile app has poor performance compared to WebApp



## Tripit
Tripit is a trip organizer where you can consolidate all the information for your trip in one place. It allows you to automatically create Itineraries automatically with the confirmation emails you receive. Most features are available for free, a pro version is available for 4.09/month that gives real time flight tracking, and some travel benefits.

##### Strengths
* Allows you to sync trip plans with google, apple and outlook calendars
* Directions and maps for each destination
* Incorporates flight tracking features with TripIt Pro to enhance travel

##### Weaknesses
* Lacks a lot of the collaborative features of Travefy
* Lacks facebook and google Login integration
* 50 dollars per year for features that might be essential for travellers


## TripCase
TripCase is a travel companion app that is similar to TripIt, however it’s free.

##### Strengths
* Great for flight status, keeps track of flight and connections and gives free flight alerts on phone, tablet, and smartwatch
* Connected with Uber to request a ride to get to your next location

##### Weaknesses
* No offline mode
* Lacks calendar integration
* Need IOS 7.0 and above

#Proposed Solution

The proposed solution will allow to eliminate the inconvenience it is to plan and organize events/trips/parties with a large group of people. Plan-it will include 3 subsystems(Web API, Photos Server, Chat Server) all integrated with a encrypted mongodb database all deployed within the cloud with an Android app and SPA web client. The Web API will be implemented as a highly scalable RESTFul API allowing the seamless integration with the Android application and the web application using a basic authentication mechanism.


##### Strengths
* Provides convenience 
* Saves time 
* Private information is safeguarded through only allowing invited friends to see posted events and backend encryption

##### Weaknesses
* Internet connectivity
* No iOS support at this time
* No social media integration
* User account is needed to participate
* Reducing mobile battery life

| Strengths                                                                                                                                            | Weaknesses |
|------------------------------------------------------------------------------------------------------------------------------------------------------|------------|
| Provides convenience Saves time Private information is safeguarded through only allowing invited friends to see posted events and backend encryption |            |

