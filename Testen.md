# Micro-interactie testen
**Taak** <br>
 Voeg een aanbevolen boek toe aan je favorieten lijst. 


**Scenario**<br>
Je bent ben een student die inlogt op de mijn.oba site op je mobiel. Je hebt de afgelopen week een boek gelezen die je erg leuk vond. Je wilt kijken of er nog meer boeken zijn die overeen komen met het boek dat je hebt uitgelezen. Zodra je een boek ziet die je leuk lijkt voeg je hem toe aan je favorieten lijst. 


***
**Taak**<br>
Meer informatie bekijken van het boek <br>

**Scenario**<br>
Je ziet een boek die je wilt toevoegen aan je lijst maar je wilt nog iets meer informatie krijgen over het boek. Waar gaat het boek over? 

***

**Feedback**<br>
Ik heb een gebruikers test gedaan voor de interacties van mijn website(mobile-version). Dit is mijn feedback:

Je ziet dat je een boek kan toevoegen aan je favorieten door het hartje. het hartje word rood als ik er op klik, dat is wel duidelijk te zien. Als ik op een boek klik krijg je een pop up met meer informatie van het boek dus dat klopt. De pop up zou je duidelijker kunnen maken door een "meer informatie" knop te maken. Voor de rest ziet alles er goed uit en het werkt!

# Zero-State test
Ik heb de zero state test gedaan. Bij een zero-state test onderzoek je hoe goed een gebruiker door jouw website kan navigeren zonder extra instructies. De gebruikers moeten kunnen zien waar ze zich bevinden en waar ze naartoe kunnen aan de hand van je eigen website.
Ik heb aan een mede student 3 vragen gesteld:
1. Wat is er?
2. Waar ben ik?
3. Waar kan ik naartoe?  

Ik heb een issue gekregen met antwoord op de vragen.
Met de feedback heb een schets gemaakt met de aanpassingen. 
![Afbeelding van WhatsApp op 2023-12-20 om 11 24 33_d14db99c] height 200px (https://github.com/RukiyaTossou/fix-the-flow-interactive-website/assets/114156045/d6243cac-efc9-485d-a53c-bc7b1872cf0a)


# Code testen

## Popup interactie

![image](https://github.com/RukiyaTossou/fix-the-flow-interactive-website/assets/114156045/cb4e0d54-f147-451d-aa95-ae70cac8e18f)
![image](https://github.com/RukiyaTossou/fix-the-flow-interactive-website/assets/114156045/f3ee3a08-7aff-4e4d-85a2-05ba3c997550)
![image](https://github.com/RukiyaTossou/fix-the-flow-interactive-website/assets/114156045/83d7ebb0-204b-4078-8530-f63bd61f6ba9)
![image](https://github.com/RukiyaTossou/fix-the-flow-interactive-website/assets/114156045/9636cd33-0b69-43cf-ad80-9811599efce3)


## Hart interactie
**Javascript**


```
let button_heart = document.querySelector("#heartIcon1")
let button_heart2 = document.querySelector("#heartIcon2")
button_heart.addEventListener('click', heartfill)

function heartfill() {
    button_heart.classList.toggle('heart-fill');
    button_heart2.addEventListener('click', heartfill2);
  }
```