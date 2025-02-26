# Welkom bij code documentations
Hier schrijf je kort wat elke functie in je script doet bijvoorbeeld:
## choosecommand : ICommand
* Invoke(){}: roept choosRandomCommand aan
* ChoosRandomCommand(){} kiest random command uit lijst en roept daar de invoke aan
## Waarom moet dit
Dit gaan we aanhouden omdat bij ruben ik merkte dat hij eigenlijk niet wist wat er al was om te gebruiken. In zijn geval de aidresser script, waardoor hij al bezig was met een bouwen. Dat is niet handig.

Daarnaast is het ook een handige overzicht en kun je snel dingen opzoeken. Daardoor minder vragen en meer productiviteit.

En als laatste motivatie. 
Wanneer je niet weet hoe en wat je dingen moet doen is er minder motivatie
# Dress System
## AiDresser script
* ChooseDress(){}roept de voor elke wardrobe de ChooseCloth aan
* ChooseCloth zet de texture als de output van functie wardrobe.ChooseCloth()
## Wardrobe : scriptableObject
+ List clothList
* Choose(){} kiest een random cloth
## Cloth : scriptableObject
+ texture Texture
+ int id
+ EStyles styles
+ EClothes clothKinds
## WardrobeInstantiator
+ List wardrobe
* buttonInstantiate() instantieert elke button voor de kleren te kiezen

# Eneny AI
## ICommand 
* is een interface met invoke.
## ChooseCommand
* List Commands
* Invoke() invoked een random command uit de lijst commands
## ChooseNext
Invoke() 60 procent kans om richting de juiste te gaan en 40 om de verkeerde kant op te gaan
## EnemyAI
Invoke() invokes ChooseCommand