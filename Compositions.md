All compositions can be called using
<code>if (isServer) then {

	null = ["classname", getdir Object_Name, getpos Object_Name] call GLT_fnc_Comp;
	
};</code>

Example:
<code>if (isServer) then {

	null = ["glt_helipad_aaf", getdir Obj1_Comp, getpos Obj1_Comp] call GLT_fnc_Comp;
	
};</code>