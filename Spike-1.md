## Analyseren

Tijdens mijn analysefase, specifiek voor spike 1, ben ik begonnen met het kiezen en bedenken van een experiment om specifieke vragen te beantwoorden en informatie te verzamelen. Om dit proces te faciliteren, heb ik gebruikgemaakt van de FDND Conceptroulette (https://conceptroulette.fdnd.nl/). Het thema dat uit dit experiment naar voren kwam:

* **"Silly 90s space text animation"**.

Mijn focus ligt nu op het toepassen van dit thema op een van de titels op de homepage. Om dit te bereiken, ben ik gestart met het verkennen van inspiratie op het web. Een representatieve afbeelding van mijn inspiratie is te vinden hieronder:

_**Inspiratie Thema**_

<img width="700" alt="Schermafbeelding 2023-12-20 om 10 47 46" src="https://github.com/rosahoffer/back-to-static-creative-coding/assets/112861375/a582c751-d20b-49b3-a9d9-aeb2df3fdf0c">

## Ontwerpen

In mijn ontwerp voor "All Tournaments" met het "Silly 90s" thema streef ik naar een levendige en retro uitstraling. Mijn focus ligt op het gebruik van een groovy lettertype om de funky stijl van de jaren '90 vast te leggen. Denk aan letters met vloeiende en organische vormen. De letters zullen met elkaar verbonden zijn en een speels gekrulde uitstraling hebben om het groovy effect te versterken.

Wat betreft kleuren, ga ik voor een gedurfd palet met neonkleuren zoals elektrisch blauw, neonroze en limegroen, gecombineerd met zachte pasteltinten voor een evenwichtig contrast. Dit kleurenspel zal de typische jaren '90 vibe oproepen.

Om het thema "Space Psychedelic" te benadrukken, creëer ik een achtergrond die doet denken aan de kosmos. Diepe paars- en blauwtinten zullen hiervoor de basis vormen.

_**Schets Spike 1**_

<img width="700" alt="Schermafbeelding 2023-12-20 om 10 47 46" src="https://github.com/rosahoffer/back-to-static-creative-coding/assets/112861375/4ef7b02f-7131-4547-9ccd-b31acf1ae18d">

### Design Critique

Op woensdag 6 december had ik het genoegen mijn creatieve coding ontwerpen te presenteren aan Justus en medeklasgenoten. Mijn presentatie richtte zich voornamelijk op de esthetische aspecten van mijn project, waarbij ik mijn keuzes voor font- en kleurgebruik toelichtte.

Ik begon mijn presentatie met het idee van letters die vloeiende en organische vormen aannemen. Mijn visie omvatte neonkleuren zoals elektrisch blauw en paars, die ik wilde combineren met zachte pasteltinten om een gebalanceerd contrast te creëren. Door middel van deze kleurselectie streefde ik naar een visueel aantrekkelijk en dynamisch ontwerp.

Hoewel ik op dat moment nog niet veel specifieks kon delen over de achtergrond, gaf ik aan dat ik overwoog om een donkere achtergrond te gebruiken. Justus bracht hier interessante feedback naar voren, suggererend dat het boeiend zou zijn als de achtergrond een soort van galaxy space beweging zou hebben. Deze suggestie sloeg met mij aan als een creatieve en passende aanvulling op mijn oorspronkelijke concept.
Deze presentatie en de waardevolle feedback van Justus en mijn klasgenoten hebben mijn ontwerpproces verder verrijkt en aangescherpt.

## Bouwen

Tijdens de bouwfase zal ik de eerder beschreven elementen omzetten in concrete code. In het HTML-gedeelte implementeer ik de `startAnimation` en `stopAnimation` functies, die worden geactiveerd door op een kop (header) te klikken. Wanneer de animatie start, verschijnt een overlay en een tekstanimatie waarbij letters op een speelse manier bewegen en van kleur veranderen. Een "Stop Animation" knop wordt weergegeven om de animatie te stoppen. Bovendien wordt een kop ("All Tournaments") weergegeven, waarop kan worden geklikt om de animatie te starten als deze nog niet is gestart.

### HTML:

```html
<header>
    {#if animationStarted}
        <div class="background-overlay"></div>
        <div class="creative-coding-spike-one">
            <div class='text-animation shake jump' style='color: #7c4dff'>A</div>
            <!-- Voeg hier de rest van de tekstanimatie toe -->
            <div class='text-animation shake jump' style='color: #ff9100'>s</div>
        </div>
        <button on:click={stopAnimation}>Stop Animation</button>
    {/if}
    {#if showH2}
        <h2 on:click={startAnimation} style="cursor: pointer;">All Tournaments</h2>
    {/if}
    <p class="subtitle-medium">View all tournaments</p>
</header>
```

### CSS:

```css
@keyframes pop {
    50% {
        transform: translateY(-1.5rem) scale(1.2);
        opacity: 1;
    }
    100% {
        transform: translateY(0) scale(1);
        opacity: 1;
    }
}    

@keyframes jump {
    0%, 100% {
        transform: translateY(0);
    }
    25% {
        transform: translateY(-0.5rem);
    }
    50% {
        transform: translateY(0);
    }
    75% {
        transform: translateY(-0.5rem);
    }
}
```
