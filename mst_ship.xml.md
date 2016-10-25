#### [[Retour à la page d'accueil|home]] 
--- 
_**Information for mst_ship.xml :**_   

	<Id>x</Id>							= The ID used in other files
	<Sortno>x</Sortno>					= Must be the same as the ID (For adding abyssals)
	<Bookno>x</Bookno>					= Self-explaining, leave to 0 for abyssals
	<Name>x</Name>						= As in, the name of the ship
	<Yomi>X</Yomi>						= Ship Intern ID, to avoid duplicate in a fleet    
	<Stype>X</Stype>					= Ship Type  
	<Ctype>X</Ctype>					= Ship Class (Ex: Fubuki Class)  
	<Cnum>X</Cnum>						= Ship number inside the class   
	<backs>X</backs>					= Rarity background, 4=silver, 5=gold, 6=holo, 7=holo sakura  
	<taik>X,Y</taik>					= Initial Life Points, max  
	<Souk>X,Y</Souk>					= Initial Armor, max  
	<Kaih>X,Y</Kaih>					= Initial Evasion, max  
	<Tous>X,Y</Tous>					= Air Power for 1 slot, for all slots (Total planes/4,Total planes)  
	<Sokuh>X</Sokuh>					= ? (Tied to speed, 0=Slow, 1=Fast?)  
	<Soku>X</Soku>						= Ship speed, 0=None (installation), 5=Slow, 10=Fast   
	<Leng>x</Leng>						= Ship's range, 1=low (DD), 2=Medium(CL), 3=Long(BB)  
	<Houg>X,Y</Houg>					= Initial Firepower, max  
	<Raig>X,Y</Raig>					= Initial Torpedo, max  
	<Tyku>X,Y</Tyku>					= Initial Anti-Air, max  
	<Tais>X,Y</Tais>					= Initial ASW, max  
	<Saku>X,Y</Saku>					= Initial Recon, max  
	<Luck>X,Y</Luck>					= Initial Luck, max  
	<Slot_num>X</Slot_num>				= Equip slots  
	<Maxeq>V,W,X,Y,Z</Maxeq>			= Planes/slot, Z must be 0 no matter what 
	<Defeq>V,W,X,Y,Z</Defeq>			= Default equipment, consult #mst_slotitem.xml, non used slots must be -1  
	<After>W,X,Y,Z</After>				= Remodel parameters, W=Level, X=Ammo cost, Y=Steel cost, Z=Target Ship ID  
	<Buildtime>X</Buildtime>			= Construction required time
		References = 	
						Mutsuki	Class		-> 18  
						Akatsuki Class		-> 20  
						Furutaka Class		-> 60  
						Kongou Class 		-> 240  
						Bismarck			-> 300  
						Taihou 				-> 400  
						Yamato Class		-> 480  
	<Broken>F,A,S,B</Broken>			= Scrap gain, Fuel Ammo Steel Bauxite  
	<Powup>FP,T,AA,AR</Powup>			= Remodel gain, FirePower Torpedo Anti-Air ARmor  
	<Use_fuel>X</Use_fuel>				= Fuel consumption, 1/5 max by default  
	<Use_bull>X</Use_bull>				= Ammo consuption, 1/5 max by default  
	<Fuel_max>X</Fuel_max>				= Fuel capacity  
	<Bull_max>X</Bull_max>				= Ammo capacity  
	<Raim>0,0</Raim>					= ? Do not touch  
	<Append_ship_id>X</Append_ship_id>	= ? Do not touch  
	<Event_limited>X</Event_limited>	= ? Do not touch  
	<Btp>X</Btp>						= ? Do not touch