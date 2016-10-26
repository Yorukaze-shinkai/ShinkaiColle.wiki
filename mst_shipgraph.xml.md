[[Retour à la page d'accueil|Home]]
#### Mise en page :  
---
    <mst_shipgraph>
    	<Id>X</Id> #Ship ID
    	<Sortno>X</Sortno> #Sort ID, must match the one in #mst_ship.xml for the ship
    	<Boko>W,X,Y,Z</Boko> #Distance from the center
    V/Y: -n => Left, +n => Right
    X/Z: -n => Down, +n => Up
    W,X => Normal graph, Y,Z => Damaged graph
    	<Wed>W,X,Y,Z</Wed> #See <Boko> part
    	<Face>W,X,Y,Z</Face> #See <Boko> part
    	<SlotCategory>W,X,Y,Z</SlotCategory> #See <Boko> part
    	<ShipDispCenter>W,X,Y,Z</ShipDispCenter> #See <Boko> part
    	<L2dSize>X,Y</L2dSize> #Size of the Live 2D, I think
    	<L2dBias>X,Y</L2dBias> #? Tied to the Live 2D
    </mst_shipgraph>   

#### Particularities :  
---
    <Boko></Boko> : Used in Flagship Room, Factory Screen (When creating equipment), Map Screen  
    <Wed></Wed> : Supposed use in Marriage scene  
    <SlotCategory></SlotCategory> : Used in Refit Screen
    <ShipDispCenter></ShipDispCenter> : [Used in Battle Cut-in, Ship Get Screen] <= Not sure about this part, require more tests  
  
#### Exemple of use :  
---
The same build that I've used for the Re-Class Elite in my previous picture (Y,Z => 0 because no damaged assets, so I can't test them, and no Live2D).  

    <mst_shipgraph>
    	<Id>562</Id>
    	<Sortno>562</Sortno>
    	<Boko>255,-150,0,0</Boko>
    	<Wed>0,0,0,0</Wed>
    	<Face>200,-150,0,0</Face>
    	<SlotCategory>250,-150,0,0</SlotCategory>
    	<ShipDispCenter>50,-150,0,0</ShipDispCenter>
    </mst_shipgraph>  
  
#### *Utility :*  
- Provide the game with the info about how to display the assets, without this, the game will soft freeze upon trying to load the assets.