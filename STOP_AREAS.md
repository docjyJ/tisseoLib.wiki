# Requête
## Paramètres requis 
Aucun
## Paramètres optionnels
| Nom                     | Type    |
|-------------------------|---------|
| network                 | String  |
| srid                    | String  |
| bbox                    | String  |
| displayLines            | Boolean |
| displayCoordXY          | Boolean |
| lineId                  | String  |
| terminusId              | String  |
| timeframe               | String  |
| ignoreUnservedStops     | String  |
| displayArrivalOnlyLines | Boolean |
| displayStopPoints       | Boolean |

# Réponse
# Exemple
```java
//Build Object with API Key
Tisseo tisseo = new Tisseo(API_KEY);

//stop_area Example
try {
    StopAreaResponce test = tisseo.stopAreas()
        .setLineId("11821949021892003")
        .setDisplayCoordXY(true)
        .execute();
} catch (TisseoException e) {
    e.printStackTrace();
}
```