# What Match statistics look like
**NOTE: It is highly recommended that you copy and paste the statistic example below Into a text editor that allows for collapsible code, so you're not overwhelmed by the data.**
<br />
As well as that big thanks to Steve and Denning from Insights who really helped me understand how their system works, and what in the nine hells some of this means.
## A Heavily shortened Version of the match statistics
```json
{
    "matches": [{
            "__typename": "GeneratedOverwatchMatch",
            "id": "MatchId",
            "created": "0001-01-01T00:00:00Z",
            "owner": {
                "__typename": "Team",
                "id": "TeamId",
                "name": "TeamName",
                "picture": "Team Picture Src"
            },
            "name": "Match 0",
            "userMetadata": [],
            "gvideo": {
                "id": "GVideo Id",
                "__typename": "Video"
            },
            "analysis": {
                "id": "AnalysisId",
                "__typename": "Analysis"
            },
            "gstartTime": 0,
            "gendTime": 9999,
            "data": {
                "deaths": [
                    {
                        "index": 2,
                        "start_time": 57,
                        "end_time": 67,
                        "hero": "doomfist"
                    }
                ],
                "end_time": 275,
                "final_left_score": 1,
                "final_right_score": 1,
                "gamemode": "control",
                "kills": [
                    {
                        "start_time": 57,
                        "killer": {
                            "hero": "sigma",
                            "color": "red"
                        },
                        "killee": {
                            "hero": "doomfist",
                            "color": "blue"
                        },
                        "assists": [
                            "orisa",
                            "lucio",
                            "zenyatta"
                        ],
                        "ability": "accretion"
                    }
                ],
                "left_score": [
                    {
                        "start_time": 41.533332,
                        "value": 1
                    }
                ],
                "map": "oasisGardens",
                "map_confidence": 0.38675213675213677,
                "non_teamfight_events": [
                    {
                        "event_type": "control_swap",
                        "time": 41.533332,
                        "details": {}
                    }
                ],
                "player_ids": [
                    1000000000000001,
                    1000000000000002,
                    1000000000000003,
                    1000000000000004,
                    1000000000000005,
                    1000000000000006,
                    1000000000000007,
                    1000000000000008,
                    1000000000000009,
                    1000000000000010,
                    1000000000000011,
                    1000000000000012,
                ],
                "players": [
                    {
                        "name": "Player Name",
                        "heroes": [
                            {
                                "name": "orisa",
                                "start_time": 41
                            },
                            {
                                "name": "reinhardt",
                                "start_time": 236
                            }
                        ]
                    }
                ],
                "predicted_names": [
                  "Player 1",
                  "Player 2",
                  "Player 3",
                  "Player 4",
                  "Player 5",
                  "Player 6",
                  "Player 7",
                  "Player 8",
                  "Player 9",
                  "Player 10",
                  "Player 11",
                  "Player 12"
                ],
                "right_score": [
                    {
                        "start_time": 41.533332,
                        "value": 2
                    }
                ],
                "roster_ids": [
                    2000000000000001,
                    2000000000000002
                ],
                "score_info": {
                    "gamemode": "control",
                    "winner": "red",
                    "left_score": [
                        {
                            "start_time": 41.533332,
                            "value": 1
                        }
                    ],
                    "right_score": [
                        {
                            "start_time": 41.533332,
                            "value": 2
                        }
                    ],
                    "final_left_score": 1,
                    "final_right_score": 1,
                    "colors": [
                        {
                            "start_time": 41.533332,
                            "color": "None"
                        }
                    ]
                },
                "start_time": 41,
                "stats": [
                    {
                        "index": 0,
                        "total_kills": 0,
                        "total_deaths": 5,
                        "total_suicides": 1,
                        "total_assists": 0,
                        "total_ults_used": 2,
                        "average_time_to_charge_ult": 89.5,
                        "total_ult_hold_time": 12,
                        "average_ult_hold_time": 6.0,
                        "times_resurrected": 0,
                        "hero_playtimes": [
                            {
                                "hero": "moira",
                                "time_played": 234.03332233333344,
                                "kills": 0,
                                "deaths": 5,
                                "suicides": 1,
                                "assists": 0,
                                "teamfights": 6,
                                "total_times_ult_charged": 2,
                                "total_ults_used": 2,
                                "total_charge_time": 179,
                                "average_time_to_charge_ult": 89.5,
                                "total_ult_hold_time": 12,
                                "average_ult_hold_time": 6.0,
                                "times_resurrected": 0,
                                "niche": {
                                    "num_ult_kills": 0,
                                    "num_ult_teammate_deaths": 9
                                },
                                "abilities": {
                                    "biotic_orb_kills": 0
                                }
                            }
                        ],
                        "ults": [
                            {
                                "index": 0,
                                "color": "blue",
                                "hero": "moira",
                                "time": 124,
                                "num_kills": 0,
                                "kills": [],
                                "num_teammate_deaths": 4,
                                "teammate_deaths": [
                                    "moira",
                                    "sigma",
                                    "reaper",
                                    "orisa"
                                ]
                            }
                        ]
                    },
                ],
                "statuses": [
                    {
                        "start_time": 57.03333133333332,
                        "index": 2,
                        "color": "blue",
                        "status": "stunned",
                        "hero": "doomfist"
                    }

                ],
                "teamfight_stats": {
                    "number_of_teamfights": 6,
                    "average_blue_ults": 1.0,
                    "average_red_ults": 1.0,
                    "average_blue_kills": 1.6666666666666667,
                    "average_red_kills": 3.8333333333333335,
                    "average_blue_deaths": 4.666666666666667,
                    "average_red_deaths": 1.6666666666666667,
                    "total_blue_ults": 6,
                    "total_red_ults": 6,
                    "total_blue_kills": 10,
                    "total_red_kills": 23,
                    "total_blue_deaths": 28,
                    "total_red_deaths": 10
                },
                "teamfights": [
                    {
                        "start_time": 57,
                        "end_time": 64,
                        "winner": "red",
                        "blue_heroes": [
                            "doomfist",
                            "lucio",
                            "moira",
                            "orisa",
                            "reaper",
                            "sigma"
                        ],
                        "red_heroes": [
                            "doomfist",
                            "lucio",
                            "moira",
                            "orisa",
                            "sigma",
                            "symmetra"
                        ],
                        "blue_team_ults_before": [
                            {
                                "hero": "moira",
                                "status": 25,
                                "index": 0
                            },
                            {
                                "hero": "orisa",
                                "status": 10,
                                "index": 1
                            },
                            {
                                "hero": "doomfist",
                                "status": 9,
                                "index": 2
                            },
                            {
                                "hero": "sigma",
                                "status": 3,
                                "index": 3
                            },
                            {
                                "hero": "lucio",
                                "status": 3,
                                "index": 4
                            },
                            {
                                "hero": "reaper",
                                "status": 2,
                                "index": 5
                            }
                        ],
                        "red_team_ults_before": [
                            {
                                "hero": "orisa",
                                "status": 4,
                                "index": 6
                            },
                            {
                                "hero": "moira",
                                "status": 15,
                                "index": 7
                            },
                            {
                                "hero": "doomfist",
                                "status": 25,
                                "index": 8
                            },
                            {
                                "hero": "sigma",
                                "status": 8,
                                "index": 9
                            },
                            {
                                "hero": "lucio",
                                "status": 5,
                                "index": 10
                            },
                            {
                                "hero": "symmetra",
                                "status": 13,
                                "index": 11
                            }
                        ],
                        "blue_team_ults_used": [],
                        "red_team_ults_used": [],
                        "blue_team_ults_after": [
                            {
                                "hero": "moira",
                                "status": 44,
                                "index": 0
                            },
                            {
                                "hero": "orisa",
                                "status": 24,
                                "index": 1
                            },
                            {
                                "hero": "doomfist",
                                "status": 11,
                                "index": 2
                            },
                            {
                                "hero": "sigma",
                                "status": 18,
                                "index": 3
                            },
                            {
                                "hero": "lucio",
                                "status": 27,
                                "index": 4
                            },
                            {
                                "hero": "reaper",
                                "status": 5,
                                "index": 5
                            }
                        ],
                        "red_team_ults_after": [
                            {
                                "hero": "orisa",
                                "status": 13,
                                "index": 6
                            },
                            {
                                "hero": "moira",
                                "status": 33,
                                "index": 7
                            },
                            {
                                "hero": "doomfist",
                                "status": 6,
                                "index": 8
                            },
                            {
                                "hero": "sigma",
                                "status": 27,
                                "index": 9
                            },
                            {
                                "hero": "lucio",
                                "status": 6,
                                "index": 10
                            },
                            {
                                "hero": "symmetra",
                                "status": 42,
                                "index": 11
                            }
                        ],
                        "first_ult": "",
                        "first_kill": {
                            "team": "red",
                            "player": 9,
                            "hero": "sigma"
                        },
                        "first_death": {
                            "team": "blue",
                            "player": 2,
                            "hero": "doomfist"
                        },
                        "blue_team_kills": 0,
                        "red_team_kills": 3,
                        "blue_team_ult_kills": 0,
                        "red_team_ult_kills": 0,
                        "blue_team_deaths": 6,
                        "red_team_deaths": 0,
                        "events": [
                            {
                                "time": 57,
                                "type": "kill",
                                "killer": {
                                    "hero": "sigma",
                                    "color": "red"
                                },
                                "killee": {
                                    "hero": "doomfist",
                                    "color": "blue"
                                },
                                "ability": "accretion"
                            }
                        ]
                    }
                ],
                "teams": {
                    "blue_team": "BlueTeamId",
                    "red_team":  "RedTeamId",
                    "blue_players": null,
                    "red_players": null
                },
                "ultimates": [
                    {
                        "hero_position": 0,
                        "ults": [
                            {
                                "status": 0,
                                "start_time": 41
                            }
                        ]
                    },

                ]
            }
        }
    ]
}
```

# But what does it all mean?
Here I'll attempt to define all of the dicts, so you'll understand what each piece of data means. As always you can contact me if you do not understand.
<br />
*Note 1: It may help to Ctrl + F to find specific dicts*
<br />
*Note 2: I'll be referring to these how you would in a normal coding situation, so please ensure you understand how these are written before you go copying and pasting things Into your code <3*

## Matches
**Type** -  List
<br />
**Definition** -  This will contain every Match that you requested within the `InsightsObject.GrabAnalytics()` function.  

## Matches[0]["__typename"]
**Type** -  String
<br />
**Definition** -  This just tells you what type of object this is, in this case it being a `GeneratedOverwatchMatch` object

## Matches[0]["id"]
**Type** -  string
<br />
**Definition** -  This is the Id of the match that you requested.

## Matches[0]["created"]
**Type** -  string
<br />
**Definition** -  This is the date / time of the analysis creation.

## Matches[0]["owner"]
**Type** -  Team Object
<br />
**Definition** -  This is an object that will inform you from which team this Match came from.

## Matches[0]["owner"]["__typename"]
**Type** -  string
<br />
**Definition** -  This just tells you what type it is, in this case it being a  `Team` object

## Matches[0]["owner"]["id"]
**Type** -  string
<br />
**Definition** -  This is the ID of the team that owns this vod.

## Matches[0]["owner"]["name"]
**Type** -  string
<br />
**Definition** -  This is the name of the team that owns this vod.

## Matches[0]["owner"]["picture"]
**Type** -  string
<br />
**Definition** -  This is the profile picture of the team that owns this vod

## Match[0]["name"]
**Type** -  string
<br />
**Definition** -  This is the name of the match

## Match[0]["userMetadata"]
**Type** -  List
<br />
**Definition** -  ????????????????????????? Ask insight devs

## Match[0]["gvideo"]
**Type** - `Video` Object
<br />
**Definition** - Contains information pertaining to the insights video that the match came from

## Match[0]["gvideo"]["__typename"]
**Type** - string
<br />
**Definition** - This just tells you what type it is, in this case it being a  `Video` object

## Match[0]["gvideo"]["id"]
**Type** - string
<br />
**Definition** - This is the ID of the insights video from which the map came from

## Match[0]["Analysis"]
**Type** - Analysis Object
<br />
**Definition** - Contains information pertaining to the analysis object from which the Match came from

## Match[0]["Analysis"]["__typename"]
**Type** - string
<br />
**Definition** - This just tells you what type it is, in this case it being a  `Analysis` object

## Match[0]["Analysis"]["id"]
**Type** - string
<br />
**Definition** - This is the ID of the Analysis object from which the Match came from

## Match[0]["gstartTime"]
**Type** - Int
<br />
**Definition** - This is the time in seconds that the Match starts within the Insights Video that the Match originates from

## Match[0]["gendTime"]
**Type** - Int
<br />
**Definition** - This is the time in seconds that the Match ends within the Insights Video that the Match originates from

## Match[0]["data"]
**Type** - Object (*Not really told what specific insights object this is?*)
<br />
**Definition** - This is an object that contains the actual statistics scraped from a Match by the Insights system


## Match[0]["data"]["deaths"]
**Type** - List
<br />
**Definition** - This is a list of **every** death that happened within the Match, ordered by time of occurrence.

## Match[0]["data"]["deaths"][0]
**Type** - Object
<br />
**Definition** - This is a death object, that contains information about a specific death that happened within the match

## Match[0]["data"]["deaths"][0]["index"]
**Type** - Int
<br />
**Definition** - This is an Identifier for the player that died, and refers to their position on the Top Ult Board that a spectator sees when spectating a Overwatch Custom Match. The identifiers start at 0, which is the leftmost player, and stops at 11, which is the right most player on the Board.

## Match[0]["data"]["deaths"][0]["start_time"]
**Type** - Int
<br />
**Definition** - This is the time in which the player was actually killed, or when the program first recognized that the death popped up in the kill feed.

## Match[0]["data"]["deaths"][0]["end_time"]
**Type** - Int
<br />
**Definition** - This is the time in which the player death disappeared from the kill feed.

## Match[0]["data"]["start_time"]
**Type** - Int
<br />
**Definition** - This is the time in seconds in which the Match started

## Match[0]["data"]["end_time"]
**Type** - Int
<br />
**Definition** - This is the time in seconds in which the Match ended

## Match[0]["data"]["final_left_score"]
**Type** - Int
<br />
**Definition** - This is the final score of whichever team was on the Reft.

## Match[0]["data"]["final_right_score"]
**Type** - Int
<br />
**Definition** - This is the final score of whichever team was on the Right.

## Match[0]["data"]["gamemode"]
**Type** - String
<br />
**Definition** - This is the gamemode being played within this match.

## Match[0]["data"]["kills"]
**Type** - List
<br />
**Definition** - This is a list of Kills that occurred during the match, ordered by time of occurance.  

## Match[0]["data"]["kills"][0]
**Type** - Object
<br />
**Definition** - This is a Kill Object that stores information that pertains to a kill that happened within the map.

## Match[0]["data"]["kills"][0]["start_time"]
**Type** - Int
<br />
**Definition** - This is the time in seconds in which the Kill popped into the kill feed.

## Match[0]["data"]["kills"][0]["killer"]
**Type** - Object
<br />
**Definition** - This is a killer object that contains information pertaining to the killer within a Kill Object

## Match[0]["data"]["kills"][0]["killer"]["hero"]
**Type** - String
<br />
**Definition** - This is the hero who did the killing within a Kill Object

## Match[0]["data"]["kills"][0]["killer"]["color"]
**Type** - String
<br />
**Definition** - This is a team in which the killer was on

## Match[0]["data"]["kills"][0]["killee"]
**Type** - Object
<br />
**Definition** - This is a killee object that contains information pertaining to the hero who was killed within a Kill Object

## Match[0]["data"]["kills"][0]["killee"]["hero"]
**Type** - String
<br />
**Definition** - This is the hero who got killed within a Kill Object

## Match[0]["data"]["kills"][0]["killee"]["color"]
**Type** - String
<br />
**Definition** - This is a team in which the killee was on

## Match[0]["data"]["left_score"]
**Type** - List
<br />
**Definition** - This is a list of score objects pertaining to the left hand score info. To be quite honest I’ve not played with it enough to understand this section of data.

## Match[0]["data"]["left_score"][0]
**Type** - Object
<br />
**Definition** - This is a score object that contains info to a score change event during left side control.

## Match[0]["data"]["left_score"][0]["start_time"]
**Type** - Int
<br />
**Definition** - Time of event

## Match[0]["data"]["left_score"][0]["value"]
**Type** - Int
<br />
**Definition** - Value of score change

## Match[0]["data"]["map"]
**Type** - String
<br />
**Definition** - The map being played.

## Match[0]["data"]["map_confidence"]
**Type** - Double
<br />
**Definition** - The confidence that the system got the map right. It’s a percent divided by 10, for example `0.38675213675213677` is a confidence score of 38%. The higher the number the better.

## Match[0]["data"]["non_teamfight_events"]
**Type** - List
<br />
**Definition** - This is a list of events outside of what the system determines is a team fight.

## Match[0]["data"]["non_teamfight_events"][0]
**Type** - Object
<br />
**Definition** - This is an event that occurred outside of a teamfight

## Match[0]["data"]["non_teamfight_events"][0]["event_type"]
**Type** - String
<br />
**Definition** - This is the type of event that occurred.

## Match[0]["data"]["non_teamfight_events"][0]["time"]
**Type** - Double
<br />
**Definition** - This is the time of event that occurred in seconds.

## Match[0]["data"]["non_teamfight_events"][0]["details"]
**Type** - Object
<br />
**Definition** - ??? Haven’t used this section of data, so I couldn’t tell you at the moment.

## Match[0]["data"]["player_ids"]
**Type** - List
<br />
**Definition** - This is a list of the players that played during this Match.

## Match[0]["data"]["player_ids"][0]
**Type** - Int
<br />
**Definition** - This is a player Id, that refers to a player playing within this match. Player IDs are constant across Vods. I think.

## Match[0]["data"]["predicted_names"]
**Type** - List
<br />
**Definition** - This is a list of players that played within this match, the order directly correlating to `player_ids` section.

## Match[0]["data"]["predicted_names"][0]
**Type** - String
<br />
**Definition** - This is a predicted player name.

## Match[0]["data"]["right_score"]
**Type** - List
<br />
**Definition** - This is a list of score objects pertaining to the right hand score info. To be quite honest I’ve not played with it enough to understand this section of data.

## Match[0]["data"]["right_score"][0]
**Type** - Object
<br />
**Definition** - This is a score object that contains info to a score change event during right side control.

## Match[0]["data"]["right_score"][0]["start_time"]
**Type** - Int
<br />
**Definition** - Time of event

## Match[0]["data"]["right_score"][0]["value"]
**Type** - Int
<br />
**Definition** - Value of score change

## Match[0]["data"]["roster_ids"]
**Type** - List
<br />
**Definition** - This is a list of both rosters participating within this Match

## Match[0]["data"]["roster_ids"][0]
**Type** - Double
<br />
**Definition** - This is the ID of one of the rosters participating within this Match

## Match[0]["data"]["score_info"]
**Type** - Object
<br />
**Definition** - This is an object that contains information about the scoring within the Match.

## Match[0]["data"]["score_info"]["gamemode"]
**Type** - String
<br />
**Definition** - This is the gamemode that was played.

## Match[0]["data"]["score_info"]["winner"]
**Type** - String
<br />
**Definition** - This is the winner of the Match


## Match[0]["data"]["score_info"]["left_score"]
**Type** - List
<br />
**Definition** - The same as Match[0]["data"]["left_score"]???

## Match[0]["data"]["score_info"]["right_score"]
**Type** - List
<br />
**Definition** - The same as Match[0]["data"]["right_score"]???

## Match[0]["data"]["score_info"]["final_left_score"]
**Type** - Int
<br />
**Definition** - Final score for left team

## Match[0]["data"]["score_info"]["final_right_score"]
**Type** - Int
<br />
**Definition** - Final score for right team

## Match[0]["data"]["score_info"]["colors"]
**Type** - List
<br />
**Definition** - ???????? Utterly no idea.


## Match[0]["data"]["stats"]
**Type** - List
<br />
**Definition** - A list that stores the stats objects for each player in the Match.

## Match[0]["data"]["stats"][0]
**Type** - Object
<br />
**Definition** - An object that stores the calculated stats for a player from the Match

## Match[0]["data"]["stats"][0]["index"]
**Type** - Int
<br />
**Definition** - This is an Identifier for the player, and refers to their position on the Top Ult Board that a spectator sees when spectating a Overwatch Custom Match. The identifiers start at 0, which is the leftmost player, and stops at 11, which is the right most player on the Board.

## Match[0]["data"]["stats"][0]["total_kills"]
**Type** - Int
<br />
**Definition** - This is the total number of final blows that a Player had.

## Match[0]["data"]["stats"][0]["total_deaths"]
**Type** - Int
<br />
**Definition** - This is the total number of deaths that a Player had.

## Match[0]["data"]["stats"][0]["total_suicides"]
**Type** - Int
<br />
**Definition** - This is the total number of suicides that a Player had.

## Match[0]["data"]["stats"][0]["total_assists"]
**Type** - Int
<br />
**Definition** - This is the total number of assists a Player Had.

## Match[0]["data"]["stats"][0]["total_ults_used"]
**Type** - Int
<br />
**Definition** - This is the total number of ults a Player used.

## Match[0]["data"]["stats"][0]["average_time_to_charge_ult"]
**Type** - Double
<br />
**Definition** - This is average time it took in seconds to charge an ult.

## Match[0]["data"]["stats"][0]["total_ult_hold_time"]
**Type** - Int
<br />
**Definition** - This is the total amount of time a player held an ult for.

## Match[0]["data"]["stats"][0]["average_ult_hold_time"]
**Type** - Double
<br />
**Definition** - This is the avg amount of time in seconds a player held an ult for

## Match[0]["data"]["stats"][0]["times_resurrected"]
**Type** - Int
<br />
**Definition** - This the amount of times a player has been resurrected.

## Match[0]["data"]["stats"][0]["hero_playtimes"]
**Type** - List
<br />
**Definition** - This is a list of the former stats broken down into each hero played by the player. The name is misleading, yes.


## Match[0]["data"]["stats"][0]["hero_playtimes"][0]
**Type** - Object
<br />
**Definition** - This is a stats object that contains the previous stats broken down into each hero played by the player.

## Match[0]["data"]["stats"][0]["hero_playtimes"][0]["hero"]
**Type** - String
<br />
**Definition** - The hero this stats object is about.


## Match[0]["data"]["stats"][0]["hero_playtimes"][0]["time_played"]
**Type** - Double
<br />
**Definition** - The time the player spent playing this hero

## Match[0]["data"]["stats"][0]["hero_playtimes"][0]["kills"]
**Type** - Int
<br />
**Definition** - The amount of final blows this player got on this hero.

## Match[0]["data"]["stats"][0]["hero_playtimes"][0]["deaths"]
**Type** - Int
<br />
**Definition** - The amount of deaths the player got on this hero

## Match[0]["data"]["stats"][0]["hero_playtimes"][0]["suicides"]
**Type** - Int
<br />
**Definition** - The amount times the player killed themselves on this hero

## Match[0]["data"]["stats"][0]["hero_playtimes"][0]["assists"]
**Type** - Int
<br />
**Definition** - The amount of assists the player got on this hero

## Match[0]["data"]["stats"][0]["hero_playtimes"][0]["teamfights"]
**Type** - Int
<br />
**Definition** - The amount of Teamfights this player was in

## Match[0]["data"]["stats"][0]["hero_playtimes"][0]["total_times_ult_charged"]
**Type** - Int
<br />
**Definition** - The total amount of ults the player got within this Match on this Hero.

## Match[0]["data"]["stats"][0]["hero_playtimes"][0]["total_ults_used"]
**Type** - Int
<br />
**Definition** - The amount of ults used on this Hero in this Match by this Player.

## Match[0]["data"]["stats"][0]["hero_playtimes"][0]["total_charge_time"]
**Type** - Int
<br />
**Definition** - The total time in seconds it took for the Player to charge their ult on this hero

## Match[0]["data"]["stats"][0]["hero_playtimes"][0]["average_time_to_charge_ult"]
**Type** - Double
<br />
**Definition** - The average time in seconds it took for the Player to charge their ult on this hero

## Match[0]["data"]["stats"][0]["hero_playtimes"][0]["total_ult_hold_time"]
**Type** - Int
<br />
**Definition** - The total time in seconds that the player held their ult on this hero

## Match[0]["data"]["stats"][0]["hero_playtimes"][0]["average_ult_hold_time"]
**Type** - Double
<br />
**Definition** - The average time in seconds that the player held their ult on this hero

## Match[0]["data"]["stats"][0]["hero_playtimes"][0]["times_resurrected"]
**Type** - Int
<br />
**Definition** - The total number of times this Player was ressurrected.

## Match[0]["data"]["stats"][0]["hero_playtimes"][0]["niche"]
**Type** - Object
<br />
**Definition** - An object that holds stats that don't pertain to every hero, for example above this object contains `num_ult_teammate_deaths` which matters for support players, because their ults are meant to support their teammates. You wouldn't want to see this as often during a `highnoon` or `blade`.

## Match[0]["data"]["stats"][0]["hero_playtimes"][0]["abilities"]
**Type** - Object
<br />
**Definition** - A stats object that contains stats relating to stats about their ability usage.

## Match[0]["data"]["stats"][0]["ults"]
**Type** - List
<br />
**Definition** - A list of Ult Objects that log every ult used by the Player.

## Match[0]["data"]["stats"][0]["ults"][0]
**Type** - Object
<br />
**Definition** - An Ult object, that holds information relating to an ult

## Match[0]["data"]["stats"][0]["ults"][0]["index"]
**Type** - Int
<br />
**Definition** - This is an Identifier for the player, and refers to their position on the Top Ult Board that a spectator sees when spectating a Overwatch Custom Match. The identifiers start at 0, which is the leftmost player, and stops at 11, which is the right most player on the Board.

## Match[0]["data"]["stats"][0]["ults"][0]["color"]
**Type** - Int
<br />
**Definition** - The team that this player was on

## Match[0]["data"]["stats"][0]["ults"][0]["time"]
**Type** - Int
<br />
**Definition** - The time in seconds in which this ult occured

## Match[0]["data"]["stats"][0]["ults"][0]["num_kills"]
**Type** - Int
<br />
**Definition** - The number of kills that this player got using this ult.

## Match[0]["data"]["stats"][0]["ults"][0]["kills"]
**Type** - List
<br />
**Definition** - A list of heroes killed during the ult.

## Match[0]["data"]["stats"][0]["ults"][0]["num_teammate_deaths"]
**Type** - Int
<br />
**Definition** - The number of teammate deaths that occurred during the teammates ult

## Match[0]["data"]["stats"][0]["ults"][0]["teammate_deaths"]
**Type** - List
<br />
**Definition** - A list of heroes that died on the player's team during the ult.

## Match[0]["statuses"]
**Type** - List
<br />
**Definition** - A list of every status effect that occurred during the game (hack, stun etc etc)

## Match[0]["statuses"][0]
**Type** - Object
<br />
**Definition** - A status effect object, that has info pertaining to the status.

## Match[0]["statuses"][0]["start_time"]
**Type** - Double
<br />
**Definition** - Start time of the status effect

## Match[0]["statuses"][0]["index"]
**Type** - Int
<br />
**Definition** - This is an Identifier for the player, and refers to their position on the Top Ult Board that a spectator sees when spectating a Overwatch Custom Match. The identifiers start at 0, which is the leftmost player, and stops at 11, which is the right most player on the Board.

## Match[0]["statuses"][0]["color"]
**Type** - String
<br />
**Definition** - The team of the status effected hero

## Match[0]["statuses"][0]["status"]
**Type** - String
<br />
**Definition** - The type of status effect

## Match[0]["statuses"][0]["hero"]
**Type** - String
<br />
**Definition** - The hero that had the status effect

## Match[0]["teamfight_stats"]
**Type** - Object
<br />
**Definition** - An object containing overall stats about the team fight

## Match[0]["teamfight_stats"]["number_of_teamfights"]
**Type** - Int
<br />
**Definition** - The number of teamfights tracked

## Match[0]["teamfight_stats"]["average_blue_ults"]
**Type** - Double
<br />
**Definition** - The average number of ults by the blue team

## Match[0]["teamfight_stats"]["average_red_ults"]
**Type** - Double
<br />
**Definition** - TThe average number of ults by the red team

## Match[0]["teamfight_stats"]["average_blue_kills"]
**Type** - Double
<br />
**Definition** - The average number of kills by the blue team

## Match[0]["teamfight_stats"]["average_red_kills"]
**Type** - Double
<br />
**Definition** - The average number of kills by the red team

## Match[0]["teamfight_stats"]["average_blue_deaths"]
**Type** - Double
<br />
**Definition** - The average number of deaths by the blue team

## Match[0]["teamfight_stats"]["total_blue_ults"]
**Type** - Int
<br />
**Definition** - The total number of blue ults

## Match[0]["teamfight_stats"]["total_red_ults"]
**Type** - Int
<br />
**Definition** - The total number of red ults

## Match[0]["teamfight_stats"]["total_blue_kills"]
**Type** - Int
<br />
**Definition** - The total number of red kills

## Match[0]["teamfight_stats"]["total_red_kills"]
**Type** - Int
<br />
**Definition** - The total number of red kills

## Match[0]["teamfight_stats"]["total_blue_deaths"]
**Type** - Int
<br />
**Definition** - The total number of blue deaths

## Match[0]["teamfight_stats"]["total_red_deaths"]
**Type** - Int
<br />
**Definition** - The total number of red deaths

## Match[0]["teamfights"]
**Type** - List
<br />
**Definition** - A list of all the teamfights within a match.

## Match[0]["teamfights"][0]
**Type** - Object
<br />
**Definition** - A teamfight object, that contains all the information about a team fight

## Match[0]["teamfights"][0]["start_time"]
**Type** - Int
<br />
**Definition** - The start time of a fight

## Match[0]["teamfights"][0]["end_time"]
**Type** - Int
<br />
**Definition** - The end time of a fight

## Match[0]["teamfights"][0]["winner"]
**Type** - Int
<br />
**Definition** - The team who won the teamfight

## Match[0]["teamfights"][0]["blue_heroes"]
**Type** - List
<br />
**Definition** - A list of all of the blue heroes played in this fight

## Match[0]["teamfights"][0]["red_heroes"]
**Type** - List
<br />
**Definition** - A list of all of the red heroes played in this fight

## Match[0]["teamfights"][0]["blue_team_ults_before"]
**Type** - List
<br />
**Definition** - A list of all of the ult % for the blue team before the fight

## Match[0]["teamfights"][0]["blue_team_ults_before"][0]
**Type** - Object
<br />
**Definition** - An ult object

## Match[0]["teamfights"][0]["blue_team_ults_before"][0]["index"]
**Type** - Int
<br />
**Definition** - This is an Identifier for the player, and refers to their position on the Top Ult Board that a spectator sees when spectating a Overwatch Custom Match. The identifiers start at 0, which is the leftmost player, and stops at 11, which is the right most player on the Board.

## Match[0]["teamfights"][0]["blue_team_ults_before"][0]["hero"]
**Type** - Int
<br />
**Definition** - The hero currently being played

## Match[0]["teamfights"][0]["blue_team_ults_before"][0]["status"]
**Type** - Int
<br />
**Definition** - The ult % the hero is currently at


## Match[0]["teamfights"][0]["red_team_ults_before"]
**Type** - List
<br />
**Definition** - A list of all of the ult % for the red team before the fight

## Match[0]["teamfights"][0]["red_team_ults_before"][0]
**Type** - Object
<br />
**Definition** - An ult object

## Match[0]["teamfights"][0]["red_team_ults_before"][0]["index"]
**Type** - Int
<br />
**Definition** - This is an Identifier for the player, and refers to their position on the Top Ult Board that a spectator sees when spectating a Overwatch Custom Match. The identifiers start at 0, which is the leftmost player, and stops at 11, which is the right most player on the Board.

## Match[0]["teamfights"][0]["red_team_ults_before"][0]["hero"]
**Type** - Int
<br />
**Definition** - The hero currently being played

## Match[0]["teamfights"][0]["red_team_ults_before"][0]["status"]
**Type** - Int
<br />
**Definition** - The ult % the hero is currently at
