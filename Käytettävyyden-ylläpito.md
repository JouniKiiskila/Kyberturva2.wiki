## Varmuuskopiot

Varmuuskopioinnin suunnittelussa huomioitava:

1. Media, johon varmistetaan: nauhat, levyt, pilvipalvelut
2. Miten usein varmuuskopiot tehdään, kuinka kauan varmistaminen kestää -> varmuuskopiointistrategiat

* Täysvarmistus (full backup): Kaikki tiedot varmistetaan ja kaikkien tiedostojen arkistointiatribuutti asetetaan
* Differentiaali varmistus (differential backup): Kaikki edellisen täysvarmistuksen jälkeen muuttuneet tiedostot varmistetaan, muttei merkitä varmistetuiksi
* Inkrementaalivarmistus (incremental backup): edellisen varmistuksen jälkeen muuttuneet tai lisätyt tiedostot varmistetaan ja merkitään varmistetuiksi.

Palauttaminen:

Differentaalivarmistusstrategiassa palautetaan ensin täys varmistus ja sitten viimeinen differentaalivarmistus. Ajan myötä differentaalivarmistusten ottamiseen tarvittava aika kasvaa ja kaikkia järjestelmiä ei voi käyttää silloin, kun varmistusta ollaan ottamassa.

Inkrementaalivarmistuksessa palautetaan ensin täysvarmistus ja kaikki inkrementaalivarmistukset samassa järjestyksessä kuin ne on otettu. Päivittäisen inkrementaakivarmistuksen vaatima aika pysyy "lyhyenä", mutta palautusaika yleensä pidempi kuin viimeisen differentaalivarmistuksen tekniikassa.

### Miten hoidetaan varmistusten välillä lisätyt tai muutetut tiedot

Varmistusten välillä muuttuneet tiedot eivät sisälly varmuuskopioihin. Niiden säilyttämistä voidaan turvata:
1. Vikasietoisilla levyalijärjestelmillä -> **RAID** (Reduntant Array of Inexpensive Disks), esim. peilaus (mirroring) tai kahdennus (duplexing)

[RAID-tasot wikipediassa](https://en.wikipedia.org/wiki/Standard_RAID_levels)

2. Ryvästämällä palvelimia (clustering): samat tiedot tallennetaan useamman eri palvelimen muodostamaan ryväkseen eli klusteriin. Tiedot voidaan tallentaa samanaikaisesti tai siten, että päivitys tapahtuu yhteen palvelimeen, josta kopioidaan muihin palvelimiin (replikointi, replication)

3. Tapahtumankäsittelyä (transaction) tukevia tietokantoja käyttämällä: Tietokantaan tehdyt muutokset (CUD, Create, Update) kirjoitetaan tietokantatiedoston (database file) lisäksi erilliseen tapahtumalokitiedostoon (transaction log), joka sijoitetaan eri fyysiselle levylle tai palvelimelle kuin varsinainen tietokanta.

Palautus: Täysvarmistus + viimeinen differentaalikopio / kaikki inkrementaalikopiot + häntäloki (tail log)

**Palauttamista pitää säännöllisesti testata testiympäristössä**, varmistusmedian sisältöä pitää myös verrata alkuperäiseen mediaan -> verify.
