# Research for the first week
This week I am going to examine the provided video tutorial on GitHub and then proceed to finding an API on Wiki to perform some tests on it.
## Tutorial research
About 25 minutes into the video it is not clear what is going on. The presenters are using different GitHub commands but in a text editor. I am trying to figure out if this is before the current user interface or it is a proper and efficient way of using Github.

As I keep watching the video it is becoming clearer what the tutorial is all about. It seems like they are describing in detail how GitHub works under the hood. They explain how different actions modify the project by branching it out into different versions, merging and committing new work. They also stress how as a beginner it is not vital to have a clean record and "rebase" your work.

Until now, all the actions are local and do not modify the main code. To get your modifications online you can use push and pull features. They go on about how the the whole repository works in terms of tag, versions and commits and how it is all displayed.
## Wikidata

Wikidata is like a database for wikipedia, containing tagged information from the pages. You can use the built-in query function to gather the information you need and as far as I understood, there is also an option to use this data in any application through API. I will proceed with testing the query system. The system uses SPARQL as a query language. 

I will try to get information about earthquakes in Turkey as it is a very relevant topic and try to sort them in different ways.

Upon testing the query system of Wikidata I managed to get a timeline and map view of major earthquakes that happened in Turkey with their coordinates, date and magnitude, where aplicable. This database seems to be  very promising and easy to use. You can access the following link to see the results: https://w.wiki/9CQ.
SELECT ?quakeLabel ?coordinates ?date ?magnitude


'''

Where {
  
  ?quake wdt:P31 wd:Q7944 .
  ?quake wdt:P17 wd:Q43 .
  ?quake wdt:P625 ?coordinates . 
  ?quake wdt:P585 ?date .
  
  OPTIONAL {
    
  ?quake wdt:P2527 ?magnitude .
    }
  
  SERVICE wikibase:label {
    
    bd:serviceParam wikibase:language "en" .
  }

}
'''
