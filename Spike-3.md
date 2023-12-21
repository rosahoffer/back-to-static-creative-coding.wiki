## Analyseren

Tijdens mijn analysefase ben ik begonnen met het kiezen en bedenken van een experiment om specifieke vragen te beantwoorden en informatie te verzamelen. Om dit proces te faciliteren, heb ik gebruikgemaakt van de FDND Conceptroulette (https://conceptroulette.fdnd.nl/). Het thema dat uit dit experiment naar voren kwam:

* **"Outlandish Acid Graphic Breath"**.

Mijn focus ligt nu op het toepassen van dit thema op het scoren van een doelpunt is het dashboard. Om dit te bereiken, ben ik gestart met het verkennen van inspiratie op het web. Een representatieve afbeelding van mijn inspiratie is te vinden hieronder:

_**Inspiratie Thema**_

<img width="700" alt="Schermafbeelding 2023-12-20 om 12 47 00" src="https://github.com/rosahoffer/back-to-static-creative-coding/assets/112861375/b6792d0e-295c-48e3-aee8-b7b79e3ce41f">

## Ontwerpen

>Outlandish Acid Graphic Breath - Animatie na doelpunt

Voor mijn creatieve coding opdracht met het thema "Outlandish Acid Graphic Breath" heb ik ervoor gekozen om een opvallende animatie te creëren die na een gescoord doelpunt op het dashboard verschijnt. Mijn concept draait om het woord "GOAL" dat dynamisch binnenvliegt, gevolgd door een intrigerende transformatie die de essentie van het thema weerspiegelt.

### Schets

In mijn schets zie je het woord "GOAL" in een groot, opvallend lettertype dat in de animatie binnenvliegt. Hierachter heb ik bewust lijnen en vormen toegevoegd om de transformatie te illustreren. Het idee is dat deze lijnen en vormen zich uitstrekken en inkrimpen, waardoor het woord "GOAL" visueel wordt vervormd en de kijker een unieke en levendige ervaring geeft.

_**Schets spike 3**_

<img width="700" alt="Schermafbeelding 2023-12-20 om 12 47 00" src="https://github.com/rosahoffer/back-to-static-creative-coding/assets/112861375/cb0ba287-fed7-40a0-8c3c-67255c4db0c2">

### Kleurgebruik

Om te voldoen aan het thema "Outlandish Acid Graphic Breath", heb ik gekozen voor een palet van opvallende en levendige kleuren. Deze kleuren zullen niet alleen het woord "GOAL" markeren, maar ook de transformatie achter het woord versterken. Het gebruik van heldere en gedurfde kleuren voor een zwarte achtergrond zal de animatie passen bij het thema.

## Bouwen

>Bouwfase - Animatie Implementatie

In deze fase zal ik de implementatie van de animatie bespreken aan de hand van de verstrekte HTML- en CSS-code. Het doel is om het woord "GOALLL" dynamisch binnen te laten vliegen en te laten transformeren, zoals beschreven in de ontwerpfase.

**Toelichting**

- In de CSS-code wordt de animatie van het woord "GOALLL" gedefinieerd met behulp van keyframes (`@keyframes liquid`). Hier wordt de `scaleY`-transformatie gebruikt om het woord te laten uitrekken en inkrimpen op verschillende punten van de animatie.

- De `::before` en `::after` pseudo-elementen worden gebruikt om extra visuele effecten toe te voegen aan het woord "GOALLL".

- Het achtergrondelement `lines-background` maakt gebruik van `mix-blend-mode` en `repeating-linear-gradient` om een lijnachtig grafisch effect te creëren.

_Benieuwd naar de animatie? Check [hier](https://rosahoffer.github.io/back-to-static-creative-coding/spike-3.html) de animatie!_


### CSS

```css
.glitch {
  color: black;
  position: relative;
  font-size: 10rem;
  text-shadow: 0 0 10px var(--hover-background-color);
  animation: liquid 2s infinite alternate-reverse;
}

.glitch::before {
  content: attr(data-text);
  position: absolute;
  left: -0.3rem;
  color: magenta;
  text-shadow: -5px 0 var(--hover-background-color);
  animation: liquid 2s infinite alternate-reverse;
  filter: blur(1px);
}

.glitch::after {
  content: attr(data-text);
  position: absolute;
  left: 0.3rem;
  text-shadow: -5px 0 var(--button-background-color);
}

@keyframes liquid {
  0%, 50% {
    transform: scaleY(3);
  }
  10% {
    transform: scaleY(5);
  }
  30% {
    transform: scaleY(1);
  }
}

.lines-background {
  overflow: hidden;
  mix-blend-mode: difference;
}

.lines-background::before {
  content: "";
  position: absolute;
  width: 100%;
  height: 100%;
  top: 0;
  left: 0;
  background: repeating-linear-gradient(to bottom, transparent 0%, rgba(255, 255, 255, 0.05), transparent 1%);
}

```