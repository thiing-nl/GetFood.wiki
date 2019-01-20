Voor de Android applicatie en de API hebben we gekozen voor hieronder benoemde Design Patterns ( ontwerpprincipes ).

### Android applicatie - MVP
Voor de Android applicatie is de keuze gemaakt voor MVP ( Model View Presenter ), de reden hiervoor is omdat we veel onderzoek hebben gedaan naar wat andere normaal voor android gebruiken en toen kwam er uit dat de meerderheid MVP gebruikt ook worden de android examples die google aangeeft in MVP gedaan. Ook is MVP een afleiding van MVC ( Model View Controller ) wat bij ons wel al bekend maar de reden waarom we deze niet gebruiken is omdat deze niet helemaal ideaal binnen het ontwikkelen van een android applicatie valt.

Dus toen hebben we naar MVP gekeken en kwamen wel tot de conclusie dat dit fijn voor ons werkt en ook onszelf duidelijkheid geeft met wat we aan het doen zijn. Binnen dit ontwerpprincipe werkt de applicatie als volgt:

**Model**

De model is een interface die de gegevens definieert die moeten worden weergegeven of waarop wordt gehandeld in de gebruikersinterface.

**View**

De view is een passieve interface die gegevens weergeeft (het model) en gebruikerscommando's (gebeurtenissen) naar de Presenter stuurt om op die gegevens in te werken.

**Presenter**

De Presenter reageert op het model en de view. Het haalt gegevens op uit repositories (het model) en formatteert het voor de weergave in de view.

### API - MVCS
Bij de API hebben we gekozen voor MVCS ( Model View Controller Service ).

Binnen dit ontwerpprincipe werkt de applicatie als volgt:

**Model**

**View**

**Controller**

**Service**