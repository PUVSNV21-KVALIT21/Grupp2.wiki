
## **Om Projektet**
[Hakimlivs.](https://hakim-livs.azurewebsites.net/) är en användarvänlig E-shop med ett enkelt interface
som kan användas för att skicka efter/hämta mat-varor som kunden vill ha. Beställningen görs genom ett intuitiv flöde.

## **Byggd i**

## **Användning**
"Enkel vägledning för användning av siten"

**Användare**
Besökaren behöver först registrera ett användarkonto genom följande process.

1. Besökaren trycker på knappen "hantera konto"
2. Besökaren trycker på "Register as a new user"
3. Besökaren fyller i formuläret.

Besökaren kan nu lägga beställningar genom följande process

1. Besökaren söker efter en mat-vara genom den manuella "sök-funktionen", "Kategori-menyn" eller via startsidans
"nyhetsprodukter"
2. Besökaren trycker på knappen "Köp" vid en vald vara
3. Besökaren upprepar denna process för alla varor som ska beställas
4. Besökaren trycker på knappen "Till Kassan"
5. Besökaren fyller i leveransalternativ och trycker på knappen "betala"

**Admin**
Ett adminkonto har tillgång till adminpanelen. Adminpanelen nås genom att logga in och klicka på knappen "adminsida"
På adminpanelen så har admin möjlighet att lägga till, ändra samt söka bland de varor som finns i E-butiken.

## **Installation**
"Steg för steg info om hur man deployar hela siten till en ny server"
Välj din host följ deras steg för deployment ändra i actions filerna enligt nya uppgifter.
För ny databas Ändra ConnectionStrings i appsettings.json och connectionString i Program.cs 

### **Azure**
"Kontaktinfo till den som har Azure-kontot"

Tommy.wikstrom@yh.nackademin.se

### **Lokalt**

### **Github**
"URL till alla GitHub-Repon (källkoden)"

Produktion:  https://github.com/PUVSNV21-KVALIT21/Grupp2/tree/main
Testing: https://github.com/PUVSNV21-KVALIT21/Grupp2/tree/test
Development: https://github.com/PUVSNV21-KVALIT21/Grupp2/tree/dev

"Info om hur man deployar koden, dvs beskriv vad Github Action gör. Ange alla nödvändiga inställningar"

code => dev => test => main

Github Action
I dev test bygger action i olika miljöer.
I test kör actions alla tester i projektet och publicerar i testmiljön på Azure.
I main kör action och publicerar i produktionsmiljön på Azure.

### **API**
"En lista över alla endpoints (API) med exempel"

api/Products
Hämtar alla produkter som JSON:
[{"id":"","name":"string","price":int,"description":"string","category":{"id":"Guid","name":"string","imageLink":"string"},"discount":{},"isNewsProduct":bool,"imgPath":"string"}]

api/Category
Hämtar alla kategorier som JSON:
[{"id":"Guid","name":"string","imageLink":"string"}]

api/Category/{category}
Hämtar vald kategori som JSON:
[{"id":"Guid","name":"string","imageLink":"string"}]

api/Products/Search/{search}
Hämtar produkter utefter sökord som JSON:
[{"id":"","name":"string","price":int,"description":"string","category":{"id":"Guid","name":"string","imageLink":"string"},"discount":{},"isNewsProduct":bool,"imgPath":"string"}]

api/Products/news
Hämtar alla produkter med isNewsProduct":true som JSON:
[{"id":"","name":"string","price":int,"description":"string","category":{"id":"Guid","name":"string","imageLink":"string"},"discount":{},"isNewsProduct":bool,"imgPath":"string"}]

api/Products/sort/{value}
Hämtar valda produkter sorterade efter value som JSON:
[{"id":"","name":"string","price":int,"description":"string","category":{"id":"Guid","name":"string","imageLink":"string"},"discount":{},"isNewsProduct":bool,"imgPath":"string"}]

/User
Hämtar information om inloggad användare som JSON:
[{"addres1":"string","addres2":string,"cart":cart,"email":"string","firstName":"string","lastName":"string","membershipLevel":membershipLevel,"phoneNumber":"string","postArea":"string","postCode":"string","userName":"string","role":string}]
