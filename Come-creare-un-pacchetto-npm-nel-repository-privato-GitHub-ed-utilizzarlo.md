## Autorizzazione ed utilizzo

* Nella directory del progetto (dove c'è il file package.json) creare il file ``.npmrc`` con i seguenti contenuti:

```
//npm.pkg.github.com/:_authToken=[PERSONAL TOKEN]
registry=https://npm.pkg.github.com/ORGANIZATION
```

* A questo punto è possibile installare i pacchetti del repository privato github di una ipotetica ORGANIZATION, es: `` npm install @ORGANIZATION/types.js``
* Nota: è sempre preferibile importare i pacchetti con la versione specificata


## Creazione di un pacchetto npm privato in github di ORGANIZATION

* Scaricare da github il repository contenente i file sorgenti dedicati al pacchetto (es: git clone git@github.com:ORGANIZATION/types.js.git)
* Procedere alla creazione del file ``.npmrc`` come da punto precedente
* Aggiungere al file ``package.json`` la seguente entry:

```
  "publishConfig": {
    "registry": "https://npm.pkg.github.com/@ORGANIZATION"
  }
```

* Impostare gli la entry script del file ``package.json`` come segue (sostituire types con il punto/i di entrata del proprio pacchetto): 

```
  "scripts": {
    "build": "parcel build types.js",
    "deploy": "npm publish"
  },
```

* Creare un file ``.npmignore`` in cui inserire tutte le directories / files che non devono fare parte del pacchetto npm. In questo senso attenzione che la procedura di deploy include ricorsivamente nel pacchetto tutte le directory che trova a livello di ``package.json``, quindi se non si presta attenzione potrebbero finire all'interno del pacchetto json delle cose perfettamente inutili.  All'atto dell'operazione di deploy verificare la sezione `` === Tarball Contents ===`` dell'output del comando in console.

* Per pubblicare il pacchetto eseguire: ``npm run build`` e poi se non ci sono segnalazioni di errori: ``npm run deploy``. A questo punto andando nel repository github appare il pacchetto della versione corretta nella sezione "Packages"

> ATTENZIONE: se si operano delle modifiche è necessario re-buildare e re-deployare, tra un deploy ed il successivo è necessario aumentare il numero di versione in ``package.json``, altrimenti da errore. Se la modifica riguarda una correzione minore, è possibile andare su github, elimnare la versione del pacchetto e rieseguire il deploy con la stessa versione.

### Versioni beta

Per creare dei pacchetti di prova, è **FONDAMENTALE** utilizzare il tag beta, che evita il download del pacchetto se non esplicitamente specificato dal developer utilizzatore. Deployando delle versioni instabili senza il tag beta, ma utilizzando versioni incrementali normali, comporta che qualunque developer utilizzatore facendo npm install o npm update si scarichi la versione instabile. Si può osservare che nella sezione packages del repository github le versioni marcate beta sono considerate come non definitive, di fatto resta marcata "latest version" solo l'ultima versione deployata senza tag beta.
Esempio per deployare esplicitamente un beta:

```
npm publish --tag beta
```

Esempio per utilizzare una versione beta: 

```
npm install @ORGANIZATION/types.js@beta.
```