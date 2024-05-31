- [Week 0](https://github.com/kosterm14/portfolio/wiki/Javascript-Boekenclub#week-0)
- [Week 1](https://github.com/kosterm14/portfolio/wiki/Javascript-Boekenclub#week-1)
- [Week 2](https://github.com/kosterm14/portfolio/wiki/Javascript-Boekenclub#week-2)
- [Week 3](https://github.com/kosterm14/portfolio/wiki/Javascript-Boekenclub#week-3)

## Week 0
### 13/05
David heeft een bericht gestuurd in de FDND Agency teams chat dat hij een Javascript boekenclub wil beginnen. Hij wil het boek "[You Don't Know JS Yet: Get Started](https://github.com/kosterm14/portfolio/files/15420247/you-dont-know-js-yet-get-started.pdf)" van Kyle Simpson gaan lezen en bespreken.

<img src= "https://github.com/kosterm14/portfolio/assets/61830362/7ec46bb6-3c5f-4e91-94fd-5e1f309434b3" width= 55%>

Ik ben zelf totaal niet goed genoeg in Javascript en denk er aan om lid te worden van de club. Ik kan deze Javascript kennis goed gebruiken en als David me hier mee kan helpen door het samen met me te leren is dat een leuke bonus.

### 15/05
Joost gaf vandaag een presentatie over het progressively enhancen van formulieren. Hier kwam ook Javascript bij kijken en ik merkte vandaag echt hoe weinig ik hier eigenlijk van weet. Hij had het over allemaal termen als hoisting en scopes waar ik nooit van gehoord heb.

<img src= "https://github.com/kosterm14/portfolio/assets/61830362/241b0d9a-7ee3-482e-82fa-a7cd787edc31" width= 55%>

### 21/05
Ik heb David vandaag benaderd om deel te worden van de boekenclub. Ik ben blijkbaar de eerste die zich aangesloten heeft. Ik heb met David afgesproken om elke week een meeting te houden voor de boekenclub waarin we samen door het boek gaan en bespreken wat we de voorafgaande week geleerd hebben.

## Week 1
### 23/05
Vandaag was de eerste club meeting! Ik ging met David en nieuwe leden Badr, Rayan en Danique het boek bespreken. In het boek informeert auteur Kyle Simpson de lezer over wat Javascript nou precies is en worden de basics uitgelegd. We gingen gezamelijk door de hoofdstukken lezen en hebben hier veel van opgestoken.

<img src= "https://github.com/kosterm14/portfolio/assets/61830362/4399c5ff-5b69-491d-88f3-39d083686e39" width= 40%>

### Waarom heet het Javascript
De naam Javascript is eigenlijk gewoon een marketing truc! Toen de bedenker Brendan Eich de taal bedacht had het project de code-naam Mocha. Maar toen de tijd kwam om een echte naam te kiezen werd er gekozen voor Javascript, waarom is dat? De initiële doelgroep was eigenlijk grotendeels Java programmeurs en het woord script was in die tijd een populair woord om te verwijzen naar light weight programma's.

### "Quotation marks vs `back-ticks
Het gebruik van dubbele of enkelvoudige quotation marks maakt geen verschil voor de werking van je code. Wel is er een verschil in wat back-ticks doen. Hieronder heb ik een voorbeeld uit het boek gehaald. In onderstaand voorbeeld is te zien dat bij het gebruik van zowel dubbele als enkelvoudige quotation marks de string letterlijk overgenomen wordt. Bij het gebruik van back-ticks word de firstName variabel wel de value Kyle gegeven. (Dit heeft interpolation)

```js
console.log("My name is ${ firstName }.");
// My name is ${ firstName }.
console.log('My name is ${ firstName }.');
// My name is ${ firstName }.
console.log(`My name is ${ firstName }.`);
// My name is Kyle.
```

### Het verschil tussen var, let en const
Hieronder heb ik een voorbeeld uit het boek gehaald over het verschil tussen var en let. De name is hier een var en de age is hier een let. Zoals je kunt zien is alleen de name op te halen in de console.log en krijg je een error als je de age wilt weergeven. Waarom is dit? Een let is meer limited dan een var, dit heet block scoping. De let was geblock-scoped in de if statement terwijl de var dat niet is. Hierdoor kun je de var wel console.loggen buiten de if statement maar de let niet. 

Dit klinkt als een nadeel maar dit kan ook erg handig zijn als je bijvoorbeeld meerdere variabelen hebt met dezelfde naamgeving. Je kunt deze dan block-scopen zodat je ze niet door elkaar haalt.

```js
var adult = true;

if (adult) {
    var name = "Kyle";
    let age = 39;
    console.log("Shhh, this is a secret!");
}

console.log(name);
// Kyle

console.log(age);
// Error!
```

We kunnen const natuurlijk niet vergeten! Een const is net als een let maar dan met nog een extra limitatie; je moet een const op declaratie een waarde geven en deze waarde kan je niet re-assignen.

Hieronder is een voorbeeld uit het boek te zien. Je kunt hier zien dat de const myBirthday een waarde krijgt van true bij declaratie. Er wordt geprobeerd de waarde van deze boolean hierna te re-assignen en dit kan niet met een const. Hier komt dus een error uit.

```js
const myBirthday = true;

if (myBirthday) {
    myBirthday = false; // Error!
}

```

Een interessant kenmerk van const is dat je de waarde wel kunt veranderen, je kunt het alleen niet re-assignen. Wat betekent dit? Hieronder is een voorbeeld uit het boek te vinden. In onderstaand voorbeeld worden twee dingen geprobeerd. 

Allereerst wordt actor[2] toegevoegd aan de array. Dit is een verandering aan de const die er niet voor zorgt dat een bestaande waarde in deze const ge re-assigned wordt aangezien er alleen een actor[0] en een actor[1] in de array zitten op declaratie. Dit kan!

In de tweede wijziging wordt er geprobeerd de data in de array te veranderen naar [ ] (niks dus, het wordt een lege array). Dit zou de waarden van actor[0] en actor[1] wijzigen en dus re-assignen. Dit kan niet!

```js
const actors = [
    "Morgan Freeman", "Jennifer Aniston"
];

actors[2] = "Tom Cruise"; // OK :(
actors = []; // Error!
```

In simpele woorden: Je kunt dingen toevoegen, maar niet verwijderen of wijzigen.

### Hoisting
Dit hebben we niet gezamelijk besproken maar ik vroeg me zelf gewoon af wat het betekende dus ik heb het na de club meeting nog even onderzocht. Hoisting is een Javascript mechanisme wat ervoor zorgt dat variabelen en functie declaraties naar de top van de scope verplaatst worden voordat de code execute.

In onderstaand voorbeeld zie je een functie genaamd testFunctie die ervoor zal zorgen dat "text" geconsole logged wordt. Je Javascript code wordt van boven naar beneden gelezen dus hoe kan het dat je een functie kan aanroepen voordat deze bestaat? Dit is dus wat hoisting is. De functie declaratie van de testFunctie wordt verplaatst naar de top van de scope voordat de code execute zodat de functie wel bestaat en deze kun je hierna dus gewoon oproepen.

```js
testFunctie();
// text

function testFunctie() {
    console.log("text");
}
```

## Week 2
### 30/05
We gingen vandaag weer samenzitten voor de tweede Javascript club meeting. De nieuwe leden Ivar, Trisjan en Duneya deden vandaag ook mee. We gingen gezamelijk verder waar we vorige week gebleven waren. Deze week was wat technischer dan de vorige en dus wat moeilijker te begrijpen, maar doordat we elkaar constant hielpen en dingen aan elkaar uit aan het leggen waren tijdens het lezen zijn we er toch door gekomen.

<img src= "https://github.com/kosterm14/portfolio/assets/61830362/83b5b1ff-37d5-46c8-84d9-fee412cfd7f9" width= 35%>

### Hoisting part 2
Ik ben er achter gekomen dat hoisting dieper is dan ik eerste dacht. Hoisting werkt niet met let en const. Ze worden wel naar de top van de scope verplaatst maar kunnen pas na declaratie gebruikt worden. Hoisting is dus alleen voor var en functie declaraties. Maar deze twee soorten hoisting werken beide anders.

### Function hoisting vs Variable hoisting



### Functions

### Functions vs Procedures

###