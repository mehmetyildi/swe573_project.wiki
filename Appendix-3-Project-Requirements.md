# 1. Functional Requirements
![](https://github.com/mehmetyildi/swe573_project/blob/master/project%20diagrams/SWE574%20Requirements.jpeg)

**1.1. Guerrilla Marketing:** In this marketing style, the marketer hunts for the customers who needs their products. The twitter support for guerrilla marketing, therefore, shall twitter authenticate the social media admin to the application, shell fetch the filtered tweets and shall have a interface to reply to the tweets that he/she desires.

**1.1.1. Authentication:** Authentication shall be a simple Twitter Authentication. The application assumes that the social media admin has an active twitter account.

**1.1.2. Filter Tweets:** The user (social media admin will be referred as user in this document) determines the filters on an interface and the application shall filter the tweets according to the filters. The already tweeted (replied) tweets shall be shown with the users tweet.

**1.1.2.1. Get Filters:** The user determines the location and the keywords of the filter. These filters will be provided once and shall be stored for further use, however, shall be possible to edit if the user desires. 

**1.1.2.1.1. Get Location:** The application shall accept only area locations such as "Kadikoy/Istanbul" (the geolocation will not be accepted) and the user can enter any number of locations.

**1.1.2.1.2. Get Keywords:** The application shall accept the keywords one by one and the user can enter any number of keywords.

**1.1.2.2. Filter Tweets:** The application will perform a filtering operation on the tweets according to given keywords and areas.

**1.1.2.3. Recommend Area and Keywords:** The system shall provide area and keyword recommendations to user when he/she first enters filter create page to create area and keyword filters.

**1.1.2.3.1. Recommend Keywords:** System shall keep the hit values of keywords of replied tweets in relation to markets and prepare a recommendation of top 5 hits. System shall show the recommendation on filter create page.

**1.1.2.3.2. Recommend Areas:** System shall keep the hit values of areas of replied tweets in relation to market location and prepare a recommendation of top 5 hits. System shall show the recommendation on filter create page.

**1.1.3. Interact with Tweets:** The application shall visualize the filtered tweets and provide report, reply and delete reply functionality.

**1.1.3.1. Reply Tweets:** System shall provide a text area below every tweet for user to reply the shown tweets.

**1.1.3.2. Report Tweets:** System shall provide a button below every tweet for user to report a tweet if he/she thinks it is not useful for the market needs.

**1.1.3.2. Delete Replies:** System shall provide a button below every reply tweet of active user to delete the tweets he/she replied before.

# 2. Non-Functional Requirements
**2.1.** The system shall be a web based application

**2.2.** The system shall be up all the times.

**2.3.** The system shall be easy to use for average internet user.

**2.4.** The system shall use Twitter API.

**2.5.** The system shall ask for read and write permission from the user during registration.

**2.6.** The area, market and keyword inputs shall be select inputs but the system shall allow user to enter new keyword that doesn't exist in the database if he/she desires.
