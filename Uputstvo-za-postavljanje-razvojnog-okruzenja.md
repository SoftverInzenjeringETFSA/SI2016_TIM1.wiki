Da biste postavili razvojno okruzenje za nas projekat treba da na Vasem racunaru imate instalirano:

### REST API
* MySQL Server 5.7 (Community) 64bit, koji se hosta na **localhost:3306**
* JDK 1.8
* IntelliJ Ultimate IDE
### Client
* NodeJs sa postavljenom PATH env. varijablom koja pokazuje na direktorij gdje je instaliran NodeJs
***

Nakon downloada projekta (git clone), REST API aplikacija se otvara kao na sljedecoj slici:

![Slika1](http://image.prntscr.com/image/0ec444d1793745d18ea25fc9a2184537.png)

Nakon toga, potrebno je izabrati pom.xml fajl, te kliknuti na OK:

![Slika2](http://image.prntscr.com/image/61eb10bdb9284f859239afc0192ee9e6.png)

Nakon toga, IntelliJ bi trebao da instalira potrebne dependencies i builda projekat uspjesno.

Takodjer je u MySQL serveru potrebno izvrsiti skriptu koja se nalazi na lokaciji:
**/Oglasi.REST.API/init.sql**

Time je aplikacija spremna za pokretanje.

Client aplikacija se moze otvoriti u bilo kojem IDE. Odaberite onaj koji zelite i unutar **Oglasi.Client** foldera, kroz cmd pokrenite **npm install** da bi se instalirali svi potrebni dependencies. Aplikacija se pokrece iz konzole komandom **npm start**


