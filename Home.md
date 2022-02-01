# plan 1

use selenium to click on announces page -> we arrive on the first page of sales

we click again on the first annouce/appartment/house

once inside we create a soup and start scraping the info

click back somehow to get to the next appart and start again



# plan 2

get the url of the main page "https://www.immoweb.be/en"

use selnium to click on "For sale"

click on "house and apartment"

OR SHORTCUT : use direcectly with the next url : "https://www.immoweb.be/en/search/house-and-apartment/for-sale?countries=BE"



# new/main plan

check if main url is working

OR start with THIS ONE : https://www.immoweb.be/en/search/house-and-apartment/for-sale?countries=BE&page=1&orderBy=relevance


scrape all the hrefs
example : "<a id="" href="https://www.immoweb.be/en/classified/flat-studio/for-sale/leuven/3000/9725336?searchId=61f3bd7798115" aria-label="Studio for sale, Leuven (147000€)" class="card__title-link">Studio </a>"
and add to a list of urls
or use set (does not add duplicates)
we then go to the next page "https://www.immoweb.be/en/search/house-and-apartment/for-sale?countries=BE&page=2&orderBy=relevance"
(we automate the change of the page number in the url to scrape the house/apart hrefs in every page)

bs4 for every href

after adding requests on list of url start different threads for scraping each property on the page

store object (the house, etc.) basic properties (surface, n° of rooms, etc.) - we create a class with a cleaning function (regex, etc.)

write all the object properties on a csv file



# first tries

try on a single href  
try on all the hrefs of a page  
try on all the pages



# steps

collect the urls
    - writing a program that automatically changes the page number parameter
souping/scraping them
    - find the right hrefs
    - scrape them
    - add them on a data structure (list, dict, set...)
cleaning data
    - check what we obtain
    - choose relevant information
    - format the obtained data
adding to csv file
    -



# things to put in mind

be sure we have data from all over the country

# work for Tuesday 1st February

add the threading with locks in the script => Quentin Saina Vincent  
build a function to create the csv file => Kivanc  

improve the keyword list (with the few missing attributes)  
update the readme file  
comment and document the code (docstring)