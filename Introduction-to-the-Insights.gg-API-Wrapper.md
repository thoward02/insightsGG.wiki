# The API Wrapper
This is an API Wrapper, designed to give optimal access to everything that insights has to offer *within reason of course*. Which in layman's terms: Think of insights as a big mansion, and that this API Wrapper is a door. You will use this door to walk into the big building yourself, thus allowing you to pick and choose what you get from insights.
<br />  
The API Wrapper is a reversed engineered product of the insights.gg website, that is still in development big time, so keep that in mind if you start seeing errors, as something may have changed and I may have not seen it.
<br />
Now `App.py` is the main library file that contains everything you need to know about the API Wrapper. It is the core client that is called to, in order to connect to insights services. The file holds **heavy** documentation on each function, so you should be able understand what each function does with a quick read through
<br />
That being said, I will go ahead and layout the background of this wrapper so that you may better understand why and how it is being written, in hopes that it will help you better understand the process. However, if you ever have questions my contact info is in the README.MD and I'd be more than happy to help you out.

## Good news the API is pretty much done ^w^
I've been overhauling the API this month, and it looks pretty much done. The only thing that really needs work in the `Examples` portion, but hopefully what follows will layout the ground work so you won't need to rely on that section as heavily

# How the API works
The API is called to fairly simply like so

```python
#Import the library
import insightsGG

#Create the Client Object
InsightsObject = insightsGG.App()
```
First we import the library, then we initialize the wrapper client and save it to the `InsightsObject` variable for later use, but before we can get into later use we must first login...
<br />
**Note:** *Any time I reference the idea of a client, or wrapper client within this piece, understand that I'm referring to, is the subclass "App" that comes from the imported library. It is essentially a client, as it is where all of the requests to insights.gg are made.*

## Connecting with insights.gg

### Login
Logging in is a simple POST request to `https://insights.gg/oauth/token`, containing the data
```json
{
  "username" : "String",
  "password" : "String"
}
```
If the username and password were both correct, the site will then return a bearer token in the following json format
```json
{
  "token_type"   : "Bearer",
  "expires_in"   : -1,
  "access_token" : "YOURINSIGHTSKEY"
}
```

**Note:** *The access token is how you'll make requests to insights.gg so if you're not following my API Wrapper, ensure you save that globally, for you'll need it to authenticate every request you make.*
<br />
However if you are using the Insights.gg Python Wrapper, this is taken care of during the `Login(Username, Password)` function, and the token is saved in the `Token` variable inside of the Client object. Logging in is done as follows:
```python
import insightsGG

#Import the library
import insightsGG

#Create the class Object
InsightsObject = insightsGG.App()

#Login
InsightsObject.Login("Username", "Password")

#Print out token to prove we're logged in
print(InsightsObject.Token)
```

The login function then takes that token and then requests for your user information, which is stored in `User` inside of wrapper client in the following json format:

```json
{
  "id": "USERID",
  "name": "USERNAME",
  "email": "USEREMAIl",
  "alias": "USERALIAS",
  "picture": "LinkToUserPicure",
  "verified": true,
  "whitelisted": true,
  "marketing": true,
  "updates": true
}
```
Most of the variables are pretty self explanatory, apart from the last 4. Verified implies user has verified their email address, whitelisted implies ?? (*note double check with insights dev as to what this means lol*), marketing and updates are both flags on whether a user will be emailed about insights updates // additions.
After storing the user information, the API then grabs a list of the users teams, and stores them in the client wrapper under the variable `Teams`, in the json format:
```json
{
  "Team_Name": {
    "id": "Team_Id",
    "description": "This is where your team description is",
    "owner": "TeamOwner",
    "VodList": [
      {
        "VodName": {
          "id": "VodId",
          "created": "2019-10-24T19:24:03.833853Z",
          "filesize": 0,
          "name": "VodName",
          "streamUrl": "A Link to the stored video",
          "remoteUrl": "A link to the outside video",
          "error": null,
          "thumbnail": "Video thumbnail",
          "progress": {
            "current": 1,
            "rate": 0,
            "total": 1
          },
          "uploaded": "True",
          "tags": [
            "TagIds"
          ],
          "duration": 7716.408,
          "comments": "True",
          "public": "True",
          "owner": {
            "id": "OwnerId",
            "name": "TeamName",
            "picture": "TeamPicture"
          },
          "userMetadata": [],
          "latestAnalysis": {
            "id": "AnalysisId",
            "type": "OVERWATCH",
            "created": "2019-11-08T00:44:27.632394Z",
            "completed": "2019-11-08T00:51:25.03306Z",
            "progress": {
              "current": 1,
              "rate": 0,
              "total": 1,
              "__typename": "Progress"
            },
            "result": {
              "matches": [
                {
                  "id": "MatchId"
                }
              ]
            }
          }
        }
      }
    ]
  }
}
```
So yeah that's a lot of data **per team**, and that's trimmed down. An example request of some teams can be upwards 100kb depending on how many vods are stored, length of vods etc etc. Now you're probably wondering why the server would return all that data right? Well insights.gg uses GraphQL for their front end system, which means the server only returns what the user asks for. If you've never heard of GraphQL, take a moment to look it up, it's a super neat system.
That being said, we got all that data because we requested all of it, which is a critical flaw of this API system as of right now, for there's no current way to edit the API requests to only grab specific data, like just the team ids, or what have you. This is due to my lack of knowledge on GraphQL, however I'm working hard to learn how GraphQL works so please bear with me.
<br />
Essentially I've just copied how the client makes request, thus we get all of the data the client needs, including all the rubbish. It's like learning how to write, only by copying other people's writing. Sure you can technically write, but you can't write your own thoughts, only a mesh of other people's words.
<br />
After grabbing the team name list, the API then goes back and writes over the "VodList" dict with a list of all the videos within a team, this way we don't have to make extra requests later on, which is shown in the example above as well. Then the API is done officially logging in.
<br />
Once you're logged in, you can run through the list of teams like so:
```python
import insightsGG

#Import the library
import insightsGG

#Create the class Object
InsightsObject = insightsGG.App()

#Login
InsightsObject.Login("Username", "Password")

#List each team name this account has access too
for Teams in InsightsObject.Teams:
  print(Teams)

```

## Insights Beta
Now if you're here reading this it's probably because you'd like to fetch the raw analysis data that the Insights Client receives, so I'll show how to get that here.

### How insights works
Now if you look above you'll notice that the `TeamObjects` within the wrapper are setup as so:
```
--> Team object
  |
  |->VodList
    |
    |->Vod Object
      |
      |->latestAnalysis Object
        |
        |-> Result Object
          |
          |-> List of Matches
```
The reason the objects are setup like this, is to allow for quick access to the analyzed vod data from insights. In order to fully explain how to fetch the analyzed stats, it'll be best if I explain how insights works.
<br />*Now most of this is theory, so don't take it as a fact*<br />
When you click `Analyze` on a vod, Insights downloads the vod and then does a run through to find where each map starts and ends, then splits the vod into sections based on those maps. So a vod like this
```
+--------+
|  VOD   |
+--------+
```
Becomes
```
+--------+--------+--------+
| Map 1  | Map 2  | Map 3  |
+--------+--------+--------+
```
Then the raw data is pulled from each map and saved into `match` objects like so
```python
List_Of_Matches = []

for(MapId in Vod):
  Map = Vod[MapId]
  AnalzyedMap = AnalyzeMap(Map)

  List_Of_Matches.append(AnalyzedMap)

return List_Of_Matches
```

So looking back to our `Team` objects, there is a `VodList` list containing every Vod belonging to that team, and in each vod the `latestAnalysis` variable exists. If you've requested and completed an analysis on vod, it will have a sub list called `Matches` within the object `Results` which contains a list of fully analyzed maps within the vod.

So the path basically becomes: Each team has a list of vods, and vods that are analyzed have a list of maps, and in those maps contain the analyzed data that you want. Now those maps are actually called `Matches` by Insights, but it's probably easier in your head to think about those as maps.

Well actually I'm lying, the `Match` data only contains the Reference ID for that match, because storing the entire match would be absolutely overkill.


### So how do we actually get the match data?
I'm going to outline the rough code, then explain it
```python
import insightsGG

#Import the library
import insightsGG

#Create the class Object
InsightsObject = insightsGG.App()

#Login
InsightsObject.Login("Username", "Password")

#Setup my team
TeamName  = "MyTeam"

#Fetch MatchId
MatchId = InsightsObject.Teams[TeamName]["VodList"][0]["latestAnalysis"]["result"]["matches"][0]

Data    = InsightsObject.GrabAnalytics([MatchId])
```
We first fetch that MatchId by going into the Wrapper Client, looking at the team saved in the variable `TeamName`, selecting the first vod in that list, then we look at the result of the latest analysis, and grab the first item within the matches section. We then pass it on to the API Wrapper Method `GrabAnalytics`, which finally fetches the stats related to that `Match` and saves it within the `Data` variable. Do note that this function takes in a list of MatchIds, thus enabling you to fetch multiple analyses at a time.
<br />
Now for an explanation as to what the data looks like check the [next page in the wiki](https://github.com/thoward02/insightsGG/wiki/Match-Statistics), but with what's given I'm sure you understand how to build upon these ideas to work through insights.  
