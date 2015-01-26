Welcome to the Indian-Railways-Formal wiki!
# First Week Work
    This includes, successful retrieval of shortest path between two stations provided.
 As of now, only Station Codes are retrieved, but entire information can be easily fetched by parsing accordingly.

## Requirements
The url provided supports "POST" method rather than the get and the
 form to be submitted has to have the Source and the destination filled in. 
Initially, Requests library was tried, but it was more cumbersome to get the exact results. 
Selenium was also tried but errors start to crept in at the very beginning itself. 
So **RoboBrowser** and **BeautifulSoup** to rescue. **RoboBrowser** has further requirements to be met. SetupTools, and some other libraries has to be installed before-hand, if when RoboBrowser has to be installed.

## Work-Flow

* A function named `getSP` is defined with two parameters stn1 and stn2 where stn represents station
* The form from the url is parsed out and the values are filled in
* Then the form is submitted where the method is "POST", but not "GET"
* From the response which is the html page, the table entry is scooped out
* The Contents are retrieved using beautifulSoup library and some powerful regular expressions
* Some test cases are written to validate the output

## Accomplishment
The Objective of retrieving the results has met.  

## Comments
> Suggestions and improvements will be done after the meeting!!

## Next Objective
> Next Objective will be decided after the meeting!!

## Remarks
> Value to the project will be added after the meeting!!
 


     

