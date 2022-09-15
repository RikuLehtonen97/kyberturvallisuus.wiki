# Käytettävyyden ylläpito

## Varmuuskopiot
Varmuuskopioinnin sunnittelussa huoitava:

1. Media, johon varmistetaan: nauhat, levy, pilvipalvelut
2. Miten usein varmuuskopiot tehdään, kuinka kauan varmistaminen kestää -> varmuuskopiointistrategiat

* Täysvarmistus (full backup): kaikki tiedot varmistetaan ja kaikkien tiedostojen arkistointiatribuutti asetetaan.
* Differentiaali varmistus [differential backup): kaikki edellisen täysvarmistuksen jälkeen muuttuneet tiedostot varmistetaan, muttei merkitä varmistetuiksi.
* Inkrementaalivarmistus (incremental backup): edellisen varmistuksen jälkeen muuttuneet tai lisätyt tiedostot varmistetaan ja mekritään varmistetuiksi

Palauttaminen:

Differentiaalivarmistusstrategiassa palautetaan ensin täys varmistus ja sitten viimeinen differentiaalivarmistus. Ajan myötä differentaalivarmistusten ottaminen tarvittava aika kasvaa ja kaikkia järjestelmiä ei voi käyttää silloin, kun varmistusta ollaan ottamassa.

Inkrementiaalivarmistuksessa palautetaan ensin täysvarmistus ja kaikki inkrementaalivarmistukset samassa järjestyksessä kuin ne on otettu. Päivittäiset inkrementaalivarmistuksen vaatima aika pysyy "lyhyenä, mutta palautusaika yleensä pidempi kuin viimeisen differntiaalivarmistuksen tekniikassa.

### Miten hoidetaan varmistusten välillä lisätyt tai muutetut tiedot.

Varmistusten välillä muuttuneet tiedot eivät sisälly varmuuskopoihin. Niiden säilytystä voidaan turvata:
1. vikasietoisilla levyalijärjestelmillä -> **RAID** (redundant array of inexpensive Disks), esim. peilaus (mirroring) tai kahdennus (duplexing)

[RAID standardit wikipediasta](https://en.wikipedia.org/wiki/Standard_RAID_levels)

2. Ryvästämällä palvelimia (clustering): samat tiedot tallennetaan useampaan eri palvelimen muodostamaan ryväkseen eli klusteriin. Tiedot voidaan tallentaa samanaikaisesti tai siten, että päivitys tapahtuu yhteen palvelimeen, josta tiedot kopioidaan muihin palvelimiin (replikointi, replication)

3. Tapahtumankäsittelyä (transaction) tukevia tietokantoja käyttämällä: Tietokantaa tehdyt muutokset (CUD, Create, Update, Delete) kirjoitetaan tietokantatiedoston (database file) lisäksi erilliseen tapahtumalokitiedostoon. (transaction log), joka sijoitetaan eri fyysiselle levylle tai palvelimelle kuin varsinainen tietokanta.

Palautus: Täysvarmistus + Viimeinen differentiaalikopio / kaikki inkrementaalikopiot + häntäloki (tail log)

**Palauttamista pitää säänöllisesti testata testiympäristösä**, Varmistus median sisältö pitää myös verrata alkuperäiseen mediaan -> verify
