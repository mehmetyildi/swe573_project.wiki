1. Goal Model Abstraction
![Project Requirements](https://github.com/mehmetyildi/swe573_project/blob/master/project%20diagrams/SWE574%20Requirements.png?raw=true)

**1.1. Guerrilla Marketing:** In this marketing style, the marketer hunts for the customers who needs their products. The twitter support for guerrilla marketing therefore, shall twitter authenticate the social media admin to the application, shell fetch the filtered tweets and shall have a interface to reply to the tweets that he/she desires.

**1.1.1. Authentication:** Authentication shall be a simple Twitter Authentication. The application assumes that the social media admin has an active twitter account.

**1.1.2. Filter Tweets:** The user (social media admin will be referred as user in this document) determines the filters on an interface and the application shall filter the tweets according to the filters. The already tweeted (replied) tweets shall be shown with the users tweet if possible, or alternatively these tweets shall be hidden or marked as tweeted.

**1.1.2.1. Get Filters:** The user determines the location and the keywords of the filter. These filters will be supplied once and shall be stored for further use, however, shall be possible to edit if the user desires. The filter also have a time frame.

* Default: Yesterday

* Options: Today(Intended to be used on Friday evening), Last 2 Days (Intended to use on Monday's) and Last 3 days (In case the user didn't use the application Friday evening)

**1.1.2.1.1. Get Location:** The application shall accept only area locations such as "Kadikoy/Istanbul" (the geolocation will not be accepted) and the user can enter any number of locations.

**1.1.2.1.2. Get Keywords:** The application shall accept the keywords one by one and the user can enter any nubber of keywords.

**1.1.2.2. Filter Tweets:** The application will perform a filtering operation on the tweets according to given keywords and areas.

**1.1.3. Reply Tweets:** The application shall visualize the filtered tweets and provide a text area to let the user reply any tweets he/she desires.