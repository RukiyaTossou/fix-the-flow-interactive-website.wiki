# HomePage
* De home pagina begint met een header met daarin het logo en titel "Mijn"
``` 
 <header>
      <h1 class="title-hompage"> Mijn </h1>
      <img class="oba-logo" src="./image/oba.png" alt="oba-logo-rood">
 </header>
```
* De rest van de pagina bestaat uit 2 secties. De zoekbalk heb ik in een sectie gezet en de lijst met alle 'aanbevolen' boeken heb ik in een aparte sectie gezet.
* De lijst met boeken hebben list items, de code daarvoor is voor elk item bijna het zelfde. Ik heb dus een `ul` met `li` items:
```
        <li class="li-book">
                    <button class="btn-heart"  id="heartIcon1">
                        <i class="fas fa-heart heart-outline"></i>
                    </button>
                    <img class="li-book-img" id="book-1" src="./image/book1 jack reacher.jpg" alt="book1">
                    <p class="genre">
                        De bezoeker
                    </p>
```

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
**JavaScript**

*  Voor de pop up heb ik Java Script gebruik. Ik zet de hele section op display none, met een JS if statement zorg ik ervoor dat alles tevoorschijn komt met een `click`. 
```
let popup1 = document.getElementById("book-1");//afbeelding boek is book-1
popup1.addEventListener('click', togglePopup);

function togglePopup() {
    let popup = document.getElementById("popup1");
    if (popup.style.display === "none") {
        popup.style.display = "block";
    } else {
        popup.style.display = "none";
    }
    
}
```

* Als er een boek van de aanbevolen lijst wordt toegevoegd aan De favorieten lijst. Komt er een melding tevoorschijn, Ik heb een ` div ` gemaakt met daarin de tekst en de link. 
```
<div class="melding"> 
               <P> 
                 Je boek is toegevoegd aan je <span><a href="leeslijst.html">favorieten!</a></span>
                </P> 
            </div>
```