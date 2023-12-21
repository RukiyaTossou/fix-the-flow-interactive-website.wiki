# HomePage
* De home pagina begint met een header met daarin het logo en titel "Mijn"
``` 
 <header>
      <h1 class="title-hompage"> Mijn </h1>
      <img class="oba-logo" src="./image/oba.png" alt="oba-logo-rood">
 </header>
```
* De rest van de pagina bestaat uit 2 secties. De zoekbalk heb ik in een sectie gezet en de lijst met alle 'aanbevolen' boeken heb ik in een aparte sectie gezet.
* De lijst met boeken hebben list items, de code daarvoor is voor elk item bijna het zelfde. 
* Achteraf heb ik nog een sectie toegevoegd om een popup te maken. 
```
 <section class="popup" id="popup1">
                        <button id="close">&times;</button>
                        <div class="book-info">
                            <img class="li-book-img-popup" src="./image/book1 jack reacher.jpg" alt="book1">
                            <p class="boek-beschrijving">
                                Een man helpt de FBI bij de jacht op een seriemoordenaar
                                 die zijn slachtoffers achterlaat 
                                 in een bad dat is gevuld met verf
                            </p>
                        </div>   
                    </section>
``` 