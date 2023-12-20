# 📅 04-12-2023 | Wat ga ik maken?

Deze opdracht begin ik met een kijkje op de vorige opdracht, [look-and-feel-corporate-identity](https://github.com/itsValyria/look-and-feel-corporate-identity). Ik heb daar de volgende feedback gekregen:

```Volgende keer misschien proberen alle pagina's die je hebt aan elkaar te linken.```

En daarom is dat precies wat ik deze opdracht ga doen. Het doel is om 5 user stories te realiseren deze opdracht.

### 1. Initiatieven overzicht page
Deze pagina heb ik al eerder gemaakt, namelijk bij de opdracht [the-client-website](https://github.com/itsValyria/the-client-website). Voor deze website zal er een re-design plaatsvinden om hem binnen de [styleguide](https://github.com/itsValyria/look-and-feel-living-styleguide) te laten passen.

Deze pagina is gebaseerd op de volgende **user story**: <br>
```Als buurtbewoner van Amsterdam West wil ik een overzicht van alle buurtinitiatieven kunnen bekijken, zodat ik een indruk kan krijgen van wat er allemaal te doen is in de wijk.```

### 2. Initiatief informatie page
Deze pagina heb ik al twee keer eerder gemaakt, namelijk bij de opdrachten [all-human-accessible-website](https://github.com/itsValyria/all-human-accessible-website) en[look-and-feel-corporate-identity](https://github.com/itsValyria/look-and-feel-corporate-identity).

Deze pagina is gebaseerd op de volgende **user story**: <br>
```Als buurtbewoner van Amsterdam West wil ik meer informatie over een initiatief kunnen bekijken, zodat ik kan zien of ik mij bij het initiatief wil aansluiten.```

### 3. Landing page
Deze pagina heb ik deze opdracht voor het eerst gemaakt, gebaseerd op de volgende **user story**: <br>
```Als stichting of bewoner wil ik in een opslag beknopt zien wat de Buurtcampus is en wat ze doen.```

### 4. Contact page
Deze pagina heb ik deze opdracht voor het eerst gemaakt, gebaseerd op de volgende **user story**: <br>
```Als stichting of bewoner kan ik een initiatief aanmelden via een contactformulier op de website.```

### 5. Over ons page
Deze pagina heb ik deze opdracht voor het eerst gemaakt, gebaseerd op de volgende **user story**: <br>
```Als stichting of bewoner wil ik meer informatie kunnen lezen over wat de Buurtcampus is, en wat ze doen.```

# 📅 20-12-2023 | Code conventions, custom properties..!

## Code conventions
In deze opdracht heb ik 5 zelf gekozen code conventies van de [Google HTML/CSS Style Guide](https://google.github.io/styleguide/htmlcssguide.html#:~:text=Do%20not%20use%20entity%20references,as%20well%20as%20among%20teams) gevolgd. Ik ga ze hier kort uitleggen.

### 1. Two space indents
Deze is relatief simpel, namelijk, gebruik 2 spaces per keer. Gebruik geen tabs en mix geen tabs en spaces voor indents.

**Jeeeej!**
```html
<header>
  <p>Goed zo!</p>
</header>
```

**Boooo!**
```html
<header>
      <p>Goed zo!</p>
</header>
```

### 2. Remove trailing white spaces
Deze is ook niet heel moeilijk, dit betekent namelijk dat je geen spatie neer moet zetten waar hij niet hoort! 

**Jeeeej!**
```html
<p>What?!</p>
```

**Boooo!**
```html
<p>What?! </p>
```

### 3. Validate HTML
Gebruik zo veel mogelijk valide HTML! Je kunt tools gebruiken zoals de [W3C HTML Validator](https://validator.w3.org/nu/) om het te testen.

**Jeeeej!** <br>
![image](https://github.com/itsValyria/look-and-feel-corporate-identity/assets/76444716/ac07c25e-34c6-4a0d-b147-5e0f93610be4)

**Boooo!** <br>
![image](https://github.com/itsValyria/look-and-feel-corporate-identity/assets/76444716/2a47e004-a126-4a59-800b-9d31f33af8bf)

### 4. Class naming
Gebruik generieke of specifieke class names. 

**Jeeeej!**
```css
.gallery {}
.login {}
.aux {}
.alt {}
```

**Boooo!**
```css
.yeeey {}
.doei {}
.ikverzinmaarwat {}
.idk {}
```

### 5. Class Name Style
Gebruik class names die kort zijn, maar zo lang als nodig om ze goed te kunnen begrijpen. Dit verbetert de code efficiency!

**Jeeeej!**
```css
.nav {}
.author {}
```

**Boooo!**
```css
.navigation {}
.atr {}
```

## Custom Properties
Ook heb ik custom properties gebruikt voor het kleurpalet. Ik maak hierbij gebruik van een ```:root```, hiermee kan ik bepaalde waardes een naam geven en deze als variabel gebruiken in nijn CSS. Tot nu toe gebruik ik de ```:root``` alleen voor kleurcodes. Hieronder zie je een voorbeeld!

```css
:root {
  --white: #ffffff;
  --grey: #dfe4e5;
  --mint: #d4e9db;
  --green: #46aa64;
  --darkgreen: #379453;
  --navy: #0a3250;
  --black: #000000;
}
```

Ook gebruik ik in verband met toegankelijkheid een media query waarin ik indien nodig bepaalde variabelen aanpas, zodat er een extra groot en duidelijk kleurcontrast ontstaat. Hiereonder zie je een voorbeeld.

```css
@media (prefers-contrast: more) {
  :root {
    --green: #135c29;
  }
}
```