# Editor
## Visual studio code vs Atom

Ik heb beide editors bekeken, om te kijken welke ik persoonlijk het fijnst vind.
Hiervoor maakte ik gebruik van brackets dus deze 2 editors zijn vele malen uitgebreider.
Plugins en meer gefocust op developers.

De editors waren best met elkaar te vergelijken.
<img width="855" alt="Screenshot 2020-03-19 at 20 39 13" src="https://user-images.githubusercontent.com/60734114/77107947-b583cc00-6a21-11ea-8f92-f91299ca248b.png">

Ik heb uiteindelijk toch voor Visual studio code gekozen omdat ik deze net iets fijner vond werken. Het linken met github en ingebouwde terminal was erg makkelijk in gebruik. Ook de vele plugins en thema's zorgde ervoor dat ik direct positief was over Visual studio code. En het is zeker een upgrade als je van brackets komt.

## Visual Studio Code
### Theme
Ik heb een aantal thema's gedownload om het toch iets meer te customizen.
* Dracula official
* Palenight theme
* One Dark Pro 
* Material icon theme

Zo ziet mijn editor eruit:
<img width="1525" alt="Screenshot 2020-03-19 at 21 05 39" src="https://user-images.githubusercontent.com/60734114/77110163-693a8b00-6a25-11ea-9224-e9270413eba7.png">


### Plugins
Ik heb ook nog een aantal plugins gedownload
* Beautify
* Auto rename tag
* ESLint
* EJS language support
* Live server
* Code Spell Checker
* Bracket Pair Colorizor



# Linting
Linting is een programma die analyseert of de code goed geschreven is. Een linter programma laat zien waar de fouten zijn ze kunnen laten zien dat je een var verkeerd heb geschreven of potentiele errors.
Een aantal voorbeelden zijn.
* ESLint
* Editor config
* Stylelint

## ESLint
(https://www.npmjs.com/package/eslint)
### Find Problems
ESLint statically analyzes your code to quickly find problems. ESLint is built into most text editors and you can run ESLint as part of your continuous integration pipeline.

### Fix Automatically
Many problems ESLint finds can be automatically fixed. ESLint fixes are syntax-aware so you won't experience errors introduced by traditional find-and-replace algorithms.

### Customize
Preprocess code, use custom parsers, and write your own rules that work alongside ESLint's built-in rules. You can customize ESLint to work exactly the way you need it for your project.

### Gebruik
Je kan ESLint makkelijk installeren als een npm pakketje. Bij het npm staat het stappenplan om dit helemaal te verwerken in je eigen project. Je moet een aantal stappen doorgaan om het helemaal goed te laten werken.

## Editor config
Editor config zorgt ervoor dat meerdere developers makkelijker samen kunnen werken. Verschillende developers gebruiken waarschijnlijk ook verschillende editors.  

Het EditorConfig-project bestaat uit een bestandsindeling voor het definiëren van coderingsstijlen en een verzameling plug-ins voor teksteditor waarmee editors de bestandsindeling kunnen lezen en zich kunnen houden aan gedefinieerde stijlen. EditorConfig-bestanden zijn gemakkelijk leesbaar en werken goed samen met versiebeheersystemen.(https://editorconfig.org/)

## Syntax vs stylistic errors

### Syntax

Een syntaxisfout is een fout in de broncode van een programma. Omdat computerprogramma's aan allerlei regels moet houden om het juist te laten werken. Als sommige gedeeltes van de code hier niet aan voldoen zal je een syntax error terug kunnen krijgen.

```javascript
//Good:
System.out.println("Hello World");

//Bad:
System.out.println(Hello World)
```
De tweede zal een error weergeven omdat er geen " " is gebruikt en hij is niet afgesloten.
### Stylistic
Bij stylistic errors gaat het meer om de netheid. Dit kan gaan om functies die nooit aangeroepen worden of dat je vergeet code af te sluiten met ;. Het kan ook gaan om witregels waardoor de code niet zo overzichtelijk meer is.



# Verschil airbnb en google
### Airbnb
*  maakt gebruik van const let en niet van var.
*  doet camelCase
*  Maak een variable met een korte naam van de functie, in die variable zetten ze een functie met een langere beschrijvende naam.
* Never declare a function in a non-function block(if, while, etc). Assign the function to a variable instead. Browsers will allow you to do it, but they all interpret it differently, which is bad news bears. 
* Bij een array aanmaken gebruik maken van shorthands


### Google 
* maakt ook gebruik van let en const.
* package names lower camel case ,class names upper lower camel, case methode lower camel case
* doen ze gewoon function met een description

