Datum cursus: 19-20 Januari 2017   
Cursus gegeven door: Antal Hassebar van ICN Solutions

![](https://www.brandeps.com/logo-download/T/TUe-Technische-Universiteit-Eindhoven-01.png)  

Usefull websites:  
[Inventorusers.eu](Inventorusers.eu)
  
##Starten met het opzetten van een project  

Bij het creëren van een  project is het verstandig om een "Default" project te maken en hierin een onderverdeling te maken van "subprojecten".  Hierdoor kunnen stijlen en maatvoeringen, projecties gestandaardiseerd worden.  
Het Default project word dan lijdend!.  
  
>-Default project  
--Project 1  
----Onderdelen 1  
--project 2  
----Onderdelen 2  

Kopieer de map Design Data en Templates naar een persoonlijke folder. Hierin kun je, je instellingen aanpassen en blijft het origineel onaangepast. Je moet uiteraard in jouw default projecten map hierin wel naar verwijzen! Deze verwijzing is te vinden bij het opzetten van een project, bij Folder options.     

###Instellen default drawing dimensions:  
Bij Tools > Aplication Options >file > Configure default template> MM/ISO   


#Part  
Een aantal mogelijkheden in een part  
  
### Toleranties invoegen in Part  
Bij het dimensioneren van een onderdeel is het mogelijke om aan de hand van het submenu hier een tolerantie aan te hangen.  
Hierdoor kan er in bijvoorbeeld een samenstelling naast de getekende maat, ook de uiterste maten gevisualiseerd worden.  
Bij het creëren van een werktekening un je aan de hand van: "retrieve dimensions" de tolerenties ook opgehaald worden. 
   
!! Let hierbij op  jouw assenstelsel soms worden de maten niet weergegeven, dit kan komen doordat jouw getekend assenvlak er haaks op staan. !! 

### Hole and Thread gegevens ophalen.  
Bij het plaatsen van schroefdraad in een gat door middel van "hole and thread" word gebruik gemaakt van de lookup tabel waarnaar verwezen word in jouw project folder \Design Data\XLS\en-US\thread.xls. In dit excel bestand kun je jouw voorkeur geven aan wat bijvoorbeeld bovenaan in je optielijst komt te staan en hoe de maat op de tekening weergegeven word (groene lijst)   
  
###Primitives  
Snel plaatsen van een; Box, Cilinde, Sphere en Torus.  
Kiezen uit optiemenu om toe te aam 3d model opties.  
  
Hiernaar werkt het heel snel. Aanklikken bij primitives > assenvlak aanklikken > de gevraagde gegevens invoeren > klaar!  

###View  
Normaal staat in view alleen de master. Als je hierbij een aantal views toevoegt, rechtermuisknop > new, dan kun je een aantal views als standaard toevoegen, je kunt ook verschillende appearances toevoegen.  

#Samenstelling
Een aantal mogelijkheden in een samenstelling  
### Level of Detail  
Je kunt in een samenstelling meerdere level of  details toevoegen. Door het surpressen van onderdelen worden deze NIET in het geheugen van je computer geladen. Hierdoor kun je soms sneller door een samenstelling heen lopen.   

### Constraints Limits  
Soms wil je een onderdeel binnen 2 posities bewegen. Dit kun je doen door middel van Constraint limits. Als je dit combineert met verschillende views kun je dit ook combineren op een tekening. meerder posities.
  
# Tekening  
Een aantal mogelijkheden in een tekening.  
  
### Dimensies arrangeren  
Als je een aantal maten ingevoerd heb is een snelle methode om deze in via de "auto arrange" functie uit te lijnen.  
Let hierbij wel op dat je dit per as doet!  
  
###Sketch Blocks  
Je kunt in sketch mode ook sketch blocks creëren. Deze optie staat in het pull down menu van Create.

###Multibody Parts  
In een part is het mogelijk om een extrusie als een nieuwe solid te cextruderen. Dit heet dan een multibody part.  
Via Manage> Layout> Make Part of Make Components kunnen de solids individueel geexporteerd worden. De gehele multibody word dan een assembly!

#Overig  
  
###Parameters Linken   
In Inventor is het op twee manieren mogelijk om een parameter binnen verschillende onderdelen te linken.  
1. Binnen een multibody part/ nieuw part in samenstelling  
2. Via Parameters> Link > *.ipt Let hierbij op dat in het begin alleen de genoemde parameters weergegeven worden.  
  
Methode twee is de netste oplossing, mocht bij een multiebody het origineel verwijderd worden dan word deze floatend. Deze is dan niet meer bemaat!!  

###Extra Features:  
3D PDF  Mogelijk in Inventor 2017  

### BOM in Style library  
Qty -- totale lengte of hoeveelheid
Base Qty -- Lengte per stuk  
Unit Qty -- Lengte per stuk  
Item Qty -- Hoeveelheid (aantal)  

###Extra genoemde Software:  
Nastran + CFD  
Vault  
Creo  

###Pattern sketch drive ('17):  
Patroon inporteren aan de hand van "willekeurig" geplaatste centerpunten  



  
 