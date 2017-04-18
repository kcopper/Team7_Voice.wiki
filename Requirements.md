**Information From Client (Dr. Bourbakis):** 1 page document (contract), client will sign it. How long it will take to do it, how much per hour to do it, what kind of requirements needed to do it. Find open source voice recognition. We need to make 2 major changes. Define simple words to use as passwords. Check pattern of the doctor (plus/minus up and down pattern), if you don’t exceed 75% of matching voice or above, then try again / rejection. Gets 2-3 tries, exceed that, then that is not the correct doctor and don’t allow them access. 

**Application Domain:** Health care, doctors office, hospital

**Need:** Voice detection is used to authenticate a user (doctor) so that he/she can read out the vitals, data, information for that patient (from their medical device).

**Perform:** Doctor inputs voice into device for authentication. If the voice patterns match the user who has access privileges to that medical device, then authenticate that user and begin moving on to the next module (i.e. reading off vitals, data, etc).

**Properties:**  

**Users:** People using this software will be the doctor of that patient (HIPPA / privacy).

**Deadline:** April 27th, 2017

**Reliability:** Product must be operational 99% of the time or the mean time between failures must be at least 4 months.

**Is the software affordable / profitable:** Yes. Needed in health care industry. 

**Glossary:** "Confidential Information" means all business-related information, written or oral, that the Customer discloses or makes available to the Developer, directly or indirectly, through any means of communication or observation. "Software" means the programs created/used for the medical device voice detection system, and all associated documentation and other instructions. 

**Business Model:** With the application domain defined, you can build a business model using UML diagrams to describe the client’s business processes. The business model is used to determine client’s initial requirements, then iteration.

![business diagram example](http://i.imgur.com/D4L474Z.png)

Business Model XML Here: https://github.com/kcopper/Team7_Voice/blob/master/business_model.xml

**Use Case models:** show interaction between software product and environment (i.e. Customer -> [banking software] -> Teller). 

**Use Case 1 (Doctor Successfully Authenticated):**
![use case example1](http://i.imgur.com/RpA8jHD.png)

**Use Case 2 (Authentication Failed 3+ Times(Access Denied)):**
![use case example2](http://i.imgur.com/5EkIx9e.png)

**Use Case 3 (Authentication Failed Less Than 3 Times (Reattempt Authentication)):**
![use case example2](http://i.imgur.com/HLYfFYG.png)