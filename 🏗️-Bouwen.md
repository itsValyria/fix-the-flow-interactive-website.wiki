# 📅 07-12-2023 | Wireflow & Contact pagina

Vandaag heb ik de HTML/CSS/JavaScript voor [deze wireflow](https://github.com/itsValyria/fix-the-flow-interactive-website/wiki/%E2%9C%8D%F0%9F%8F%BC-Ontwerpen#-04-12-2023--wireflow) geschreven, enkel alleen voor de bovenste rij. De invalid e-mail ben ik nog niet aan begonnen wegens tijdgebrek.

Ik heb hierbij de volgende bronnen geraadpleegt:
1. [MDN - Blur event](https://developer.mozilla.org/en-US/docs/Web/API/Element/blur_event)
2. [MDN - classList property](https://developer.mozilla.org/en-US/docs/Web/API/Element/classList)
3. Op het einde een klein beetje trouble shooting (= het ook toepassen op de dropdown) met mijn vriend ^^

Eerst maak ik een item voor de form aan. In dit geval is het een text input voor de voornaam van de persoon die de form invult. Hier voeg ik een ID aan toe zodat ik deze in de JavaScript code kan aanroepen.

```html
<label for="fname">Voornaam<span>*</span></label>
<input type="text" id="vnaam" name="voornaam" placeholder="Jouw voornaam.." required>
```

Dan schrijf ik de JavaScript die dus met het ID dit stukje code aanroept. Wanneer de element out of focus gaat (ook wel blurred genoemd) voert de functie ```checkIfEmpty``` uit.

```js
let vnaam = document.getElementById('vnaam');
vnaam.addEventListener('blur', () => {
  checkIfEmpty(vnaam);
});
```

Hier declare ik wat de functie ```checkIfEmpty``` nou eigenlijk doet. Hij kijkt of de element value 0 is, of te wel, leeg. Indien dit het geval is, triggered hij de class ```form__invalid--visible``` waardoor de border van het veld rood wordt. Indien er wel wat in het veld staat,  dus de input value is **niet** 0, dan haalt hij die class weg, als die er was door bijvoorbeeld een vorige poging.

```js
function checkIfEmpty(element) {
  if(element.value == null || element.value == '') {
    element.classList.add('form__invalid--visible')
    document.getElementById('invalidFieldMessage').classList.add('form__invalid--message');
  } else {
    element.classList.remove('form__invalid--visible')
    document.getElementById('invalidFieldMessage').classList.remove('form__invalid--message');
  }
}
```

Zie hier het eindresultaat:

![image](https://github.com/itsValyria/fix-the-flow-wireflow/assets/76444716/0e8676c8-ab08-44ee-ab27-47b3a8c7fb56)
![image](https://github.com/itsValyria/fix-the-flow-wireflow/assets/76444716/7d128592-9bed-4740-a9ea-7651d3713404)

PS: De focus ring is hier oranje en hoort zwart te zijn, dit moet ik nog aanpassen. Hij was eerst wel zwart, maar toen magisch niet meer!

# 📅 12-12-2023 | Media Queries en Initiatief pagina.

Vandaag heb ik de contact pagina responsive gemaakt en gelijk ook de tweede pagina, namelijk de initiatief informatie pagina in elkaar gezet. Deze is ook responsive. Om de pagina responsive te maken maak ik gebruik van twee media queries. Ook heb ik gelijk de header en footer gestyled, en deze is dus voor **alle** pagina's al responsive.

```css
/* Size M Device - Tablet */

@media (min-width: 768px) and (max-width: 1023px) {}

/* Size L-XL Device - Laptop-Desktop */

@media (min-width: 1024px) {}
```

Dit is het eindresultaat geworden van de initiatief pagina:

![image](https://github.com/itsValyria/fix-the-flow-interactive-website/assets/76444716/dafa9f64-f6f9-4145-aee2-2facd8be5397)

# 📅 16-12-2023 | Landing & Over ons

Vandaag heb ik de landing pagina en de over ons pagina gemaakt. Bij de over ons pagina heb ik de image een klein beetje veranderd ter opzichte van de schets, omdat ik het toch anders te leeg vond.

Hier zie je het eindresultaat:

### Landing
![image](https://github.com/itsValyria/fix-the-flow-interactive-website/assets/76444716/d0d0d3b9-ca77-4cd7-aedf-7eb0756ae2b0)

### Over ons
![image](https://github.com/itsValyria/fix-the-flow-interactive-website/assets/76444716/5a321bc8-02f1-4a97-8170-ae91b1f322a9)

# 📅 19-12-2023 | Overzicht pagina

Vandaag heb ik de overzicht pagina gemaakt, hierbij ben ik tegen wat problemen aangelopen met selectors (dezelfde selectors gebruikt als bij de contact pagina) maar gelukkig heb ik dit kunnen oplossen. Dit is het eindresultaat geworden:

![image](https://github.com/itsValyria/fix-the-flow-interactive-website/assets/76444716/fe110577-0c32-46df-b5e3-9d7fc1fd703f)

