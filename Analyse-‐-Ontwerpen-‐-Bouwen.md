# Analyse + Ontwerp

## Structuur

Ik heb voor een aantal huisstijl elementen custom properties aangemaakt en gebruikt voor leesbaarheid van de code en voor de structuur. Ik heb het toegepast in het kleurenpalette & font-size. Ik had al eerder gebruik gemaakt van custom properties maar wel met een verkeerde naamgeving (--clr-orange etc), in de volgende fase ga ik dit aanpassen.

## Naamgeving

Voor de kleuren heb ik ze vernoemd naar primair & secundaire, via het cijfer achter het primair of secundair geef ik aan of de kleurcode licht (0) of donker (100) is. Andere elementen zoals een lijstblok heb ik vernoemd naar dat elementen, ook heb ik de transition (hover) daarnaar vernoemd. Voor de tekst heb ik p, h1, h2 & h3 gebruikt om onderscheid te maken.

Voor andere thema's heb ik het vernoemd naar de type mode, zoals dark-mode en contrast-mode. :root wordt gebruikt voor de standaard (originele) modus.

# Ontwerp + Bouwen

**Door dit aan de code toe te voegen kan je het bijvoorbeeld bij background-color, color of bij tekst-elementen (p, h1, h2, etc) toevoegen en dan wordt het toegepast. Ik heb voor de verschillende thema's classes aangemaakt zodat het meer overzicht en structuur heeft en daardoor is het duidelijk wat bij wat hoort.**

`
:root {
    --clr-block: #ededed;
    --clr-blockhover: #dedede;
    --clr-light:#FFFFFF;
    --clr-gray: #666666;
    --clr-dark: #1F2123;
    --clr-primair-80: #DE9000;
    --clr-primair-50: #F7A100;
    --clr-icon: #DE9000;
    --clr-heart: #f03c2f;
    --clr-secundair-50:#0071B3;
    --clr-secundair-15: #E6F2F7;
    --font-p: 16px;
    --font-h1: 32px;
    --font-h2: 25px;
    --font-h3: 19px;
}
`

***

`
.dark-mode {
    --clr-dark: #fff;
    --clr-light: #1F2123;
    --clr-block: #333;
    --clr-blockhover: #4a4a4a;
    --clr-gray: #999999;
    --clr-secundair-50:#60C5F8;
    --clr-secundair-15: #006199;
}
`
***
`
.contrast-mode {
    --clr-light:#FFFFFF;
    --clr-block: #ededed;
    --clr-blockhover: #999999;
    --clr-gray: #525252;
    --clr-primair-50: #53241B;
    --clr-icon: #53241B;
    --clr-primair-80: #321610;
    --clr-dark: #60C5F8;
    --clr-secundair-50: #115D92;
    --clr-heart: #DB1D10;
}
` 

***
<img width="400" alt="Scherm­afbeelding 2023-11-22 om 12 19 09" src="https://github.com/lisavanmansom/look-and-feel-custom-properties/assets/144007419/91ede960-8fb0-4d3c-9ca6-de703ec7ecc4">
<img width="400" alt="Scherm­afbeelding 2023-11-22 om 12 19 12" src="https://github.com/lisavanmansom/look-and-feel-custom-properties/assets/144007419/805e4f44-fb6e-4dda-84b5-94fcc7376a01">
<img width="400" alt="Scherm­afbeelding 2023-11-22 om 12 19 04" src="https://github.com/lisavanmansom/look-and-feel-custom-properties/assets/144007419/09ef449a-b15b-4967-89e8-b0a2f888ac7e">



