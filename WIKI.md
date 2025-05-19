# Eerik
 keeruline otseseslt ei olnud koodi poolest midagi sest leidsin video mille kirjutasin maha suht üks ühele. Raskem osa oli telefonist testimine kuna android studio konfigureerimine võttis aega ja said ühe SDK tool-i korda ja siis tuli et midagi on veel puudu. Selle seadistamisega läks 2x kauem kui koodi endaga. siis aga hakkas tulema sama error "Build failed due to use of deleted Android v1 embedding." ehk Since Flutter 3.29 (March 2025) the entire Android v1 embedding layer has been physically deleted from the engine. Ja sinna taha meil see jäigi. Kood oli meil muidu lihtne mis pidi olema 3D objektid: sfäär, kuup ja silindr.

# Hannes
Koodis kasutasime Flutteris AR plugin pakette, et luua AR-vaade, kuhu lisasime 3D objekte: sfääri, kuubi ja silindri. 
Rakendus alustab MyApp-ga, mis kuvab MyHomePage ekraani, kus AR-vaade avaneb ArCoreView komponendi kaudu. 
AR vaate loomisel lisatakse kolm erinevat geomeetrilist objekti kindlate positsioonidega.

Kasutatud pluginid on vananenud ning ei pruugi toetada uusimaid Flutteri ja Androidi versioone. 
Klassid ja meetodid on muutunud, mis põhjustas ühilduvusprobleeme. 
Lisaks Android Embedded v1 plugin ei töötanud korralikult, mistõttu AR-funktsioon ei käivitunud ootuspäraselt. 
Kuigi kood on loogiliselt üles ehitatud, piirasid pluginaga seotud probleemid AR funktsionaalsuse kasutamist.