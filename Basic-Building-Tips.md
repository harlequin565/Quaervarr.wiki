## Naming Convention 
Name everything that is unique (areas, npc's, equipment, clothes etc) with a two letter prefix indicating your name and an underscore. Wherever possible, make the tag and the resref the same. 

The following prefixes are taken...
Apollo: aw_
RQuark: rq_
Innuvindyl: cp_
Ultramoose: rk_
Harlequin: hq_
Generic Scripts: gs_
HCR "Borrowed" Scripts: hc_
DMFI Stuff dm_
E6 System: e6_
Jon K (ranger camp builder): jk_
ATynam: ty_


## Areas (General) 

### General 
-When creating an area, make sure the tag & resref are changed from default. This is easily done by calling the area "hq_house1" when you create it. This defaults hq_house1 to be the tagname, resref and area name. Its easy to change the area name. 
-Go into Proprties/Advanced and change the Load Screen to something other than random 
-Change music for atmosphere. 

### Invisible Items 
-If you want to enable the following, add an invisible custom item to the area, giving it the following name and setting it PLOT to avoid destruction by fireballs! 
Rural Tracker (tracking outside) - tag RQ_Tracker, name TrackerR, resref rq_tracker (WILL save = tracking DC) 
Underground Tracker (tracking underground) - tag RQ_Tracker1, name TrackerU, resref rq_tracker1 (WILL save = tracking DC) 
Safe Haven (+1HP/level when rest) - tag & resref rk_safehaven, name Safe Haven Tag 

### Doors 
-Remove the "On Death" events from all doors and add gs_doorclose to the on-open event 
-Locked doors are fine as long as you remember a thief gets to take 20 when trying to pick it. I've used DCs of 25, 30 & 35 to represent "easy", "medium" and "hard" doors.

### External Areas 
-All areas must be 12x12 
-Run a thin trigger around all four edges and put hq_areatrans script in its "OnEnter" event. 
-Put hq_area_clean in the OnExit event if you want non recovered items to disappear when all players have left an area.