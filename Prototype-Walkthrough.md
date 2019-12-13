# Introduction
The paper prototypes were created and iterated on during the second stage of the project. The hypothesis, that is areas for investigation were borne out of the research, specifically the pain points and opportunities for a new system.

From the user mapping exercise carried out in the research phase, the team identified that the SOR could be broken down into three main areas/stages:
- Looking up SORs for editing/viewing/printing
- The data entry - the actual editing or creating of a new SOR.
- Distribution of the SOR and how this could feed into rota creation

The primary focus during prototyping has been on the data entry stage, as it was decided that this is where the greatest pain and opportunities lie. The looking up (stage one) and distribution (stage three) were also touched on during interviews. The main recommendations are around the entering of data and what could be captured to provide a clearer picture of a plant's profile and the abstract resources.

# Hypotheses
We believe that by removing person specific information from the SOR we will build an accurate picture of the plant and the resources needed. We found through our research that the SOR has grown out to a point where it is being used partly as a resource requirement and partly as a personnel planner. We believe that the information entered into the SOR should be employee agnostic, that is not capturing if a plant will have permanent FSA or contract staff, or specific individual's working arrangements.

Within the data entry stage we believe that breaking this down into clearer sections would benefit the completion.
1. Plant information - Days and hours of premisis operation, species, **inspection points on site**, rotation staff needed
2. Data to build up a picture of each day of work
3. Activities to be carried out
4. Feedback around any additional charges based on the information given
5. Sign-off, audit capture and distribution

- List of the things we were looking to address.

# Walkthrough

# # Context

Our research shows that SORs are usually updated based on time periods (e.g. religious holidays where production will be higher) and rarely are they created from scratch as new plants coming online is a infrequent event. The scenario we presented to users was that of a Christmas period where the FBO wants to increase the through put.

For this walkthrough, the user wants to create a new SOR based on the Christmas period. They have selected the main line SOR to create a new copy from.

# # Section 1A - SOR information

# # # Page 1

* The new SOR is given an ID by the system.
* The user enters a unique name for reference purposes, in this case XMAS TEMP 2019.
* They have indicated this is a temporary change. At all times there will be a permanent SOR available. The temporary option allows this "mainline" to not be lost and so be easily and quickly reverted to after a period of time. This can be thought of like the daylight savings switch on a clock.
* The SOR is given an effective from date, once this date is reached it will automatically be switched to. The review date for the SOR will be set 6 months automatically for permanent changes and a custom period of time for temporary.
Having the review date may encourage ITLs to update SORs more regularly. Once this date is close, it is envisaged that the system will notify the ITL automatically via email and/or system notification.

# # Section 1B - Plant information

# # Page 1

* Entering the plant approval number will result in the name and type being filled from the database.

# # Page 2

This page contains the plant operating details. We are asking for quite high level information at this point.
The first questions are asked to set up if the user needs to set different times for each day or if each day is fairly regular in operation. For all the inputs that occur for everyday of operation, the table at the bottom of the page will be automatically filled in. **All inputs will always be editable by the user.**
* The user is asked to input the open and close times per day. This is the premises open and close times rather than production line working times, it is the times that FSA staff can get onto the site and when it site closes for the day. We include this information to build up a plant profile that could then be used for forecasting and other operational purposes. 
_Research with the Service Delivery Partner showed that they have comprehensive plant profiles full of useful information that the FSA does not have._
Ticking the box will then show the open close inputs.
* Again, in order to build up a plant profile, we ask for the number of production lines in use at the same time.
* And the same again for the number of shifts.
* The table at the bottom of the page will have filled up with any information entered above. Alternatively the user can manually fill and tick all the required cells of the table:
* * Tick days of operation
* * Opening time.
* * Closing time.
* * Shifts per day.
* * Production line.
It should be noted that as information about the plants is built up, this information can be brought in from a database.
# # # Page 3A - Species processed
The user selects the species to be processed. They can add multiple if needed. In the future this information can come from a database.
* The user enters the number of inspection points for each species and the number of rotation staff needed. This information will allow FSA to build up a detailed plant level view of resources needed on a national scale.
# # Page 3B - Species processed
Example of entering another species for the plant.
# # Table views for daily workload.
