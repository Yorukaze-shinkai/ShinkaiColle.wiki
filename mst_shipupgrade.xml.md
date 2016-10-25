[[Retour à la page d'accueil|Home]]
#### Mise en page :  
---
    <mst_shipupgrade>  
    	<Id>X</Id> #Target Ship ID  
    	<Original_ship_id>Y</Original_ship_id> #Base Ship ID  
    	<Upgrade_type>Z</Upgrade_type> #? Base Value=1, only value found in the file  
    	<Upgrade_level>n</Upgrade_level> #Remodel level, 1=Kai, 2=Ni/Zwei, 3 =Drei  
    	<Drawing_count>x</Drawing_count> #Blueprint cost  
    </mst_shipupgrade>    

#### Exemple of use :  
##### I-Class to I-Class Elite to I-Class Flagship with Blueprint cost
---
I-Class : 
--- 
    <mst_shipupgrade>
    	<Id>501</Id>
    	<Original_ship_id>501</Original_ship_id>
    	<Upgrade_type>1</Upgrade_type>
    	<Upgrade_level>0</Upgrade_level>
    	<Drawing_count>0</Drawing_count>
    </mst_shipupgrade>

---

I-Class Elite : 
--- 
    <mst_shipupgrade>
    	<Id>514</Id>
    	<Original_ship_id>501</Original_ship_id>
    	<Upgrade_type>1</Upgrade_type>
    	<Upgrade_level>1</Upgrade_level>
    	<Drawing_count>0</Drawing_count>
    </mst_shipupgrade>  

---

I-Class Flagship : 
---
    <mst_shipupgrade>
    	<Id>564</Id>
    	<Original_ship_id>501</Original_ship_id>
    	<Upgrade_type>1</Upgrade_type>
    	<Upgrade_level>2</Upgrade_level>
    	<Drawing_count>1</Drawing_count>
    </mst_shipupgrade>

#### *Utility :*  
- Put a blueprint cost for specific ships, each branch present in the file need a blueprint at some point, and others are missing from this file.