# Information
All calls to the server should be made using an ```HttpConnection``` with URL parameters.

A Java implementation of this API is available at: https://github.com/wdavies973/RobluCloud-API (Now at [https://github.com/widavies/RobluCloud-API](https://github.com/widavies/RobluCloud-API))

General parameter and miscellaneous definitions:
* ```code``` is the unique string used to identify teams, it's a secret code that only team members should use, it determines which team's data should be modified in the requests below.
* ```time``` generally refers to the milliseconds UNIX time stamp of the last successful sync, if the server's internal time stamp is greater than the ```time``` parameter, it will return updated information, otherwise, nothing will be returned. Note: the server will divide every milliseconds time stamp by 1000 to get seconds so it doesn't need to store as big of numbers.
* Parameters should be added to the end of the server's IP address, the official cloud IP address is: ```http://ec2-13-59-164-241.us-east-2.compute.amazonaws.com/```. See the ```/sync/cloud/API``` in Roblu Scouter to see a working Java implementation of the Roblu Cloud API.
* ```auth``` is the unique random string used to identify server admins that have elevated privileges
* Roll:
    * "Master" means the method is primarily used by Roblu Master
    * "Scouter" means the method is primarily used by Roblu Scouter.

# Teams
* ```GET /teams/getTeam```
    * Parameters: ```code```
    * Returns: Team model (```FRC number```, ```active_event_name```, ```last_ui_edit```, ```last_edit```, ```active```, ```form```, ```ui```)
    * Roll: Scouter
* ```GET /teams/isActive```
    * Parameters: ```code```
    * Returns: true if the client should continue to sync with the server
    * Roll: Scouter
* ```GET /teams/regenerateCode```
    * Parameters: ```code```
    * Returns: newly regenerated code for the team
    * Roll: Master
* ```POST /teams/pushForm```
    * Parameters: ```content``` containing serialized, compressed ```RForm``` model
    * Returns: none
    * Roll: Master
* ```POST /teams/pushUI```
    * Parameters: ```content``` containing serialized, compressed ```RUI``` model
    * Returns: none
    * Roll: Master
# Checkouts
* ```POST /checkouts/init```
    * Description: Sets all the parameters to the team model, updates its timestamp, and sets the team model to active
    * Parameters: ```code```, ```number``` (FRC team number), ```active_event_name```, ```form```, ```ui```
    * Roll: Master
* ```GET /checkouts/purge```
    * Description: Tells the server to stop managing the event, the event will be deleted, and all Roblu Scouters will be cleared
    * Parameters: ```code``` - Team code, for authentication
    * Roll: Master
* ```POST /checkouts/pushCheckouts```
    * Parameters: 
         * ```code``` - Team code, for authentication
         * ```content``` serialized array of ```RCheckout``` models
    * Returns: Nothing
    * Roll: Scouter
* ```GET /checkouts/pullCheckouts```
    * Pulls a list of checkouts on the server, filtered by timestamp
    * Parameters:
        * ```code``` - The team code, for authentication
        * ```teamNumber``` (Optional) - If the team has opted in, the teamNumber may be used to obtain read-only data instead of ```code```.
        * ```pullAll``` (Optional) - set to true to return all checkouts regardless of timestamp (```syncIDs``` is not required if this parameter is provided)
        * ```syncIDs``` - A serialized array of checkout ID and their corresponding timestamp (the last time they were pulled). Look [here](https://github.com/INeedCaffeine/RobluScouter/blob/master/app/src/main/java/com/cpjd/robluscouter/sync/SyncHelper.java#L211) for the proper serialization technique. 
    * [Example return](https://pastebin.com/rF2sTtFA)
    * Roll: Scouter
* ```GET /checkouts/pullCompletedCheckouts```
    * Pulls a list of checkouts from the server, filtered by timestamp & status (=completed)
    * Parameters:
        * ```code```- The team code, for authentication
        * ```syncIDs``` - A serialized array of checkout ID and their corresponding timestamp (the last time they were pulled). Look [here](https://github.com/INeedCaffeine/RobluScouter/blob/master/app/src/main/java/com/cpjd/robluscouter/sync/SyncHelper.java#L211) for the proper serialization technique. 
    * Returns: The same as ```checkouts/pullCheckouts``` except checkouts have a status like: (3, "completed")
    * Usedy by: Master
# Admin
* ```GET /admin/getTeam```
    * Parameters: ```auth```, ```ownerEmail```
    * Returns: the requested team model
* ```GET /admin/createTeam```
    * Parameters: ```auth```, ```ownerEmail```, ```secret```, ```officialName```
    * Returns: the newly created team
* ```GET /admin/deleteTeam```
    * Parameters: ```auth```, ```ownerEmail```, ```officialName```
    * Returns: the deleted team
* ```GET /admin/regenerateCode```
    * Parameters: ```auth```, ```officialName```, ```ownerEmail```
    * Returns: new team code

# Examples of raw JSON response
* [RForm](https://pastebin.com/UrJ4zQd8)
* [RCheckout](https://pastebin.com/X2rdNR3V)


This is a slightly edited for clarity and readability version in my own local repo.

Original repo's version can now be found at [https://github.com/widavies/RobluCloud-legacy/wiki/Server-API](https://github.com/widavies/RobluCloud-legacy/wiki/Server-API)