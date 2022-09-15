# Käytettävyyden ylläpito

## Varmuuskopiot
Varmuuskopioinnin suunnittelussa huomioitava:

1. Media, johon varmistetaan: Nauhat , levyt . pilvipalvelut
2. Miten usein varmuuskopiot tehdään, kuinka kauan varmistaminen kestää -> varmuuskopiointistrategiat

* Täysvarmistus (Full Backup): kaikki tiedot varmistetaan ja kaikkien tiedostojen arkistointiatribuutti asetetaan
* Differentiaalivarmistus (differential backup): Kaikki edellisen täysvarmistuksen jälkeen muuttuneet tiedot varmistetaan, muttei merkitä varmistetuksi
* Inkrementaalivarmistus (incremental backup): edellisen varmistuksen jälkeen muuttuneet tai lisätyt tiedostot varmistetaan ja merkitään varmistetuiksi

Palauttaminen:

**Differentaalivarmistusstrategiassa** palautetaan ensin täysvarmistus ja siihen viimeinen differentaalivarmistus. Ajan myötä differentaalivarmistusten ottamiseen tarvittava aika kasvaa ja kaikkia järjestelmiä ei voi käyttää silloin kun varmistusta ollaan ottamassa.

**Inkrementaalivarmistuksessa** palautetaan ensin täysvarmistus ja kaikki inkrementaalivarmistukset samassa järjestyksessä kuin ne on otettu. Päivittäisen inkrementaalivarmistuksen vaatima aika pysyy "lyhyenä" , mutta palautusaika on yleensä pidempi kuin differentaalivarmistuus tekniikassa.

### Miten hoidetaan varmistusten välillä lisätyt tai muutetut tiedot

Varmistusten välillä muuttuneet tiedot eivät sisälly varmuuskopioihin. Niiden säilymistä voidaan turvata:
1. Vikasietoisilla levyalijärjestelmillä -> **RAID** (Redundant Array of Inexpensive Disks), Esim peilaus (mirroring) tai kahdennus (duplexing)
[RAID-tasot wikipediassa](https://en.wikipedia.org/wiki/Standard_RAID_levels)

2. Ryvästämälla palvelimia (clustering): samat tiedot tallennetaan useamman eri palvelimen muodostamaan ryväkseen eli klusteriin. Tiedot voidaan tallentaa samanaikaisesti tai siten, että päivitys tapahtuu yhteen palvelimeen, josta tiedot kopioidaan muihin palvelimiin (replikointi, replication).

3. Tapahtumankäsittelyä (Transaction) tukevia tietokantoja käyttämällä: Tietokantaan tehdyt muutokset (CUD, Create, Update, delete) kirjoitetaan tietokantatiedoston (database file) lisäksi erilliseen tapahtumalokitiedostoon (transaction log), joka sijoitetaan eri fyysiselle levylle tai palvelimelle kuin varsinainen tietokanta.

Palautus: Täysvarmistus + viimeinen differentaalikopio / kaikki inkrentaalikopiot + häntäloki (tail log).

**Palauttamista pitää säännöllisesti testata testiympäristössä**, varmistus median sisältö pitää myös verrata alkuperäiseen mediaan -> verify.