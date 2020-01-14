# The API
The api is a reversed engineered product of the insights.gg website, that is still in development big time. `App.py` is the main library file, and contains everything you need to know about the API. The file holds **heavy** documentation on each function, so you should be able to get a feel for the library.
That being said I'll go ahead and lay out some specifics as of right now, in case you can't quite follow along in the file, or are new to python.

## Good news the API is pretty much done owo
I've been overhauling the API this month, and it looks pretty much done. The only thing that really needs work in the `Examples` portion, but if you can understand `App.py` we can just ggs go next until I can write out the examples portion.

# How the API works
## Connecting with insights.gg
Insights follows your typical REST API structure, meaning that all we need to do is make HTTPS post request to various URLs in order to get the data we need. All of this was written by *"reverse engineering"* the website, so all of the post requests remain identical to how the normal client makes them as well.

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
The access token is how you'll make requests to insights.gg so if you're not following my API, ensure you save that globally, for you'll need it to authenticate every request you make.


Thankfully this is all taken care of in `App.py` during the `Login(Username, Password)` function, and the token is saved in the `Token` variable inside of `App`. The login function then takes that token and then requests for your user information, which is stored in `User` inside of `App` in the following json format:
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
After storing the user information, the API then grabs a list of the users teams, and stores them in `Teams`, in the json format:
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
Essentially I've just copied how the client makes request, thus we get all of the data the client needs, including all the rubbish. It's like learning how to write, only by copying other people's writing. Sure you can technically write, but you can't write your own thoughts, only a mesh of other people's words.

After grabbing the team name list, the API then goes back and writes over the "VodList" dict with a list of all the videos within a team, this way we don't have to make extra requests later on, which is shown in the example above as well. Then the API is done officially logging in.

### Working with the data
So I'll keep it short and brief, what you care about is the `GeneratedOverwatchMatch` that comes from the `AppObject.Teams["TeamName"].VodList[VodNumber].latestAnalysis.result`.
