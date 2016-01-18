#**Developers info**  
* **API**  
<p>
&nbsp;&nbsp;&nbsp;&nbsp;**game.saveplace(pos,name)**    saves a new place into the registery  
&nbsp;&nbsp;&nbsp;&nbsp;**game.moveplayer(name,place)**    moves a player to one of the preset places  
&nbsp;&nbsp;&nbsp;&nbsp;**game.get_closest_string(pos)**   gets the closest place to a pos  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*returns name, distance, compass direction, formatted string of place  
&nbsp;&nbsp;&nbsp;&nbsp;**game.adjust_to_lvl(base, lvl, multiplier)**    returns the adjusted value  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*multiplier optional  
&nbsp;&nbsp;&nbsp;&nbsp;**game.hp_loss(pos, damage, color)**    displays a visable number for damage  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*color is optional  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*uses standard minetest colorize string ex=> **"#FF00FF:200"**  
&nbsp;&nbsp;&nbsp;&nbsp;**game.get_time()**    gets ingame time  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*returns "hh:mm", "am/pm"  
&nbsp;&nbsp;&nbsp;&nbsp;**game.damage_player(player, damage, lvl)**    damages player  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*optional lvl not used yet  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*player can be a name or object ref of the player  
&nbsp;&nbsp;&nbsp;&nbsp;**game.kill_player(player, return_home)**    kills player  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*optional return_home not used yet  
&nbsp;&nbsp;&nbsp;&nbsp;**game.add_lvl(player, lvl)**    adds lvl to a player  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*player can be a name or object ref of the player  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*optional lvl can add more than 1 lvl  
&nbsp;&nbsp;&nbsp;&nbsp;**game.add_exp(player, amount, lvl, divider)**    adds exp to a player  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*optional lvl adds extra exp if lvl is higher than players (input lvl of mob or other player)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*optional divider to be used to divide exp by divider (must input lvl as nil to use)  
&nbsp;&nbsp;&nbsp;&nbsp;**game.set_pvp(name, param)**    sets a players pvp status (param is a boolean)    
&nbsp;&nbsp;&nbsp;&nbsp;**game.register_race(race, def, list)**    registers new race  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**def**={  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;mesh = "<model_name>",  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;texture = {"<texture>"},  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;collisionbox = <standard_format_collision_box>,  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;physics = {speed=<int>, jump=<int>, gravity=<int>},  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;armor_groups = {<group>=<int>},  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;size = {x=<int>, y = <int>, z = <int>},  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\*list (boolean) weather or not to list as a playable race  
&nbsp;&nbsp;&nbsp;&nbsp;**game.savehome(name,pos)**    sets a players home pos  


</p> 
