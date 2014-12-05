1.  [GLT_fnc_Camp] (#fnc-camp)
2.  [GLT_fnc_Crate] (#fnc-crate)

GLT_fnc_Camp
------------
<code>["group", "radius", "string"] call GLT_fnc_Camp;</code>

Parameter 1: group that should be worked with (must be predefined in the editor)
Parameter 2: patrol radius of the group
Parameter 3: optional - select if you wish to use the function within a base or in the outskirts

Examples:
West group is resting at a small camp with campfire and tents
[gw1, 50, ""] call GLT_fnc_Camp; 

East group is resting at a fire inside of base
[ge1, 50, "base"] call GLT_fnc_Camp; 

Or call the function in the initline of the groupleader!

Examples:
[group this, 50, "base"] call GLT_fnc_Camp;
[group this, 150, ""] call GLT_fnc_Camp;

The group will always patrol at daylight! The group will always stay at the camp during the night!


GLT_fnc_Crate
-------------

<code>nul = [this, "string"] spawn GLT_fnc_Crate;</code>

Possible strings are
* aaf_launchers
* aaf_weapons
* bw_launchers
* bw_weapons
* civ_weapons
* csat_diver
* csat_launchers
* csat_weapons
* glt_diver
* glt_launchers
* glt_weapons
* glt_weapons_ksk
* glt_weapons_tropentarn
* ndk_weapons
* usa_diver
* usa_launchers
* usa_weapons
* vid_launchers
* vid_weapons