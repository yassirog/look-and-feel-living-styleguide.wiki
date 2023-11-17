# Ontwerpen
Spatwater maakt gebruik van variabelen die ze opslaan in de root
 
## Colors
Dit zijn de kleuren die worden gebruikt over de gehele website van Spatwater.
 
```css
  --first-color: hsl(var(--hue-color), 64%, 22%);
  --first-color-second: hsl(var(--hue-color), 64%, 22%);
  --first-color-alt: hsl(var(--hue-color), 64%, 15%);
  --title-color: hsl(var(--hue-color), 64%, 18%);
  --text-color: hsl(var(--hue-color), 24%, 35%);
  --text-color-light: hsl(var(--hue-color), 8%, 60%);
  --input-color: hsl(var(--hue-color), 24%, 97%);
  --body-color: hsl(var(--hue-color), 100%, 99%);
  --white-color: #FFF;
  --scroll-bar-color: hsl(var(--hue-color), 12%, 90%);
  --scroll-thumb-color: hsl(var(--hue-color), 12%, 75%);
  --spat: #7faec5;
  --lg-bg: #fafafa;
  --green: #4ecd5d;
  --darkblue: #384b61;
```
 
## Typography
Dit zijn de lettertypes, font-size en font-weight die worden gebruikt voor Spatwater.
 
```css
  --body-font: 'Open Sans', sans-serif;
  --title-font: 'Raleway', sans-serif;
  --biggest-font-size: 2.5rem;
  --h1-font-size: 1.5rem;
  --h2-font-size: 1.6rem;
  --h3-font-size: 1rem;
  --normal-font-size: .938rem;
  --small-font-size: .813rem;
  --smaller-font-size: .75rem;
  --font-medium: 500;
  --font-semi-bold: 600;
```
 
Als de screen-width minimaal 968px is da veranderen de font-sizes.
 
```css
@media screen and (min-width: 968px) {
  :root {
    --biggest-font-size: 4rem;
    --h1-font-size: 2.25rem;
    --h2-font-size: 1.75rem;
    --h3-font-size: 1.25rem;
    --normal-font-size: 1rem;
    --small-font-size: .875rem;
    --smaller-font-size: .813rem;
  }
}
```
 
### Margins
Spatwater gebruikt een lijst van margins die opgeslagen zijn in de root, deze hebben
ieder een andere grootte.
 
```css
--mb-0-25: .25rem;
  --mb-0-5: .5rem;
  --mb-0-75: .75rem;
  --mb-1: 1rem;
  --mb-1-25: 1.25rem;
  --mb-1-5: 1.5rem;
  --mb-2: 2rem;
  --mb-2-5: 2.5rem;
```
 
### Z-Index
De z-index wordt alleen gebruikt voor de scroll-to-top button en voor de nav-bar.
 
```css
  --z-tooltip: 10;
  --z-fixed: 100;
```
 
## Images
Voor de hover effect op de afbeeldingen worden transitions en scale effecten gebruikt.
 
```css
  --img-transition: .3s;
  --img-hidden: hidden;
  --img-scale: scale(1.1);
```
 
### Logo
Spatwater heeft een simpele logo met 2 kleuren waarvan ze een ronde vorm met een figuur erin gebruiken
en daarnaast de tekst SPATwater.
 
![image](https://github.com/Mossati/look-and-feel-living-styleguide/assets/47789542/ff40bc60-6319-436c-b244-e737bc4b8e5f)
 
### Icons
Er wordt maar 1 icon gebruikt en dat is alleen voor de scroll-to-top button.
 
![image](https://github.com/Mossati/look-and-feel-living-styleguide/assets/47789542/c124a502-00eb-47e0-9476-46268570fed3)
 
### Image with captions
Afbeeldingen zonder tekst eronder maar met een caption hebben een volledige border-radius.
 
![image](https://github.com/Mossati/look-and-feel-living-styleguide/assets/47789542/0af924ab-8599-4120-956c-5456a2463f0c)
 
Artikelen hebben alleen een border-radius boven.
 
![image](https://github.com/Mossati/look-and-feel-living-styleguide/assets/47789542/40ddbabe-115e-4676-a997-30c389117506)
 
```css
    width: 100%;
    transition: .4s;
    border-radius: 10px 10px 0 0;
```
## Buttons
Dit is de stijl voor de buttons.
 
```css
.button {
  display: inline-block;
  background-color: var(--green);
  color: var(--white-color);
  padding: 0.7rem 1rem;
  border-radius: 5px;
  font-weight: var(--font-semi-bold);
  transition: .3s;
}
 
.button:hover {
  background-color: var(--first-color-alt);
}
 
.button--flex {
  display: flex;
  align-items: center;
  column-gap: .25rem;
}
 
.button--link {
  background: none;
  padding: 0;
}
 
.button--link:hover {
  background: none;
}
```
 
## Navigation
Dit is de stijl die wordt gebruikt voor de navigation bar van de website.
 
### Desktop
![image](https://github.com/Mossati/look-and-feel-living-styleguide/assets/47789542/35d5d618-05db-4622-bb14-735b8406a9b0)
 
### Mobile
![image](https://github.com/Mossati/look-and-feel-living-styleguide/assets/47789542/b5bf015e-e795-45cf-a9fa-f0e4c8e2c131)
 
```css
.navbar {
  background: white;
  box-shadow: -1px 0 4px rgba(14, 55, 63, 0.15);
  height: 80px;
  width: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 1.2rem;
  position: fixed;
  top: 0;
  z-index: 999;
}
 
.navbar__container {
  display: flex;
  justify-content: space-between;
  height: 80px;
  z-index: 1;
  width: 100%;
 
  margin: 0 auto;
  padding: 0 50px;
}
 
.nav__logo {
  width: 7em;
  padding: 0.5em 0 0.5em 0;
}
 
.navbar__menu {
  display: flex;
  align-items: center;
  list-style: none;
}
 
.navbar__item {
  height: 80px;
}
 
.navbar__links {
  color: var(--spat);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem;
  text-decoration: none;
  height: 100%;
  transition: all 0.3s ease;
}
 
.navbar__btn {
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 0 1rem;
  width: 100%;
}
 
.button_nav {
  display: flex;
  justify-content: center;
  align-items: center;
  text-decoration: none;
  padding: 10px 20px;
  height: 100%;
  width: 100%;
  border: none;
  outline: none;
  border-radius: 4px;
  background: var(--green);
  color: #fff;
  transition: all 0.3s ease;
}
 
.navbar__links:hover {
  color: var(--green);
  transition: all 0.3s ease;
}
 
@media screen and (max-width: 960px) {
  .navbar__container {
    display: flex;
    justify-content: space-between;
    height: 80px;
    z-index: 1;
    width: 100%;
    max-width: 1300px;
    padding: 0;
  }
 
  .navbar__menu {
    display: grid;
    grid-template-columns: auto;
    margin: 0;
    width: 100%;
    position: absolute;
    top: -1000px;
    opacity: 1;
    transition: all 0.5s ease;
    z-index: -1;
  }
 
  .navbar__menu.active {
    background: var(--lg-bg);
    top: 100%;
    opacity: 1;
    transition: all 0.5s ease;
    z-index: 99;
    height: 100vh;
    font-size: 1.4rem;
  }
 
  .nav__logo {
    width: 7em;
    margin-left: 1em;
    padding: 0.5em 0 0.5em 0;
  }
 
  #navbar__logo {
    padding-left: 25px;
  }
 
  .navbar__toggle .bar {
    width: 25px;
    height: 2.5px;
    margin: 5px auto;
    transition: all 0.3s ease-in-out;
    background: var(--darkblue);
  }
 
  .navbar__item {
    width: 100%;
  }
 
  .navbar__links {
    text-align: center;
    padding: 2rem;
    width: 100%;
    display: table;
  }
 
  .navbar__btn {
    padding-bottom: 10rem;
  }
 
  .button_nav {
    display: flex;
    justify-content: center;
    align-items: center;
    width: 80%;
    height: 80px;
    margin: 0;
  }
 
  #mobile-menu {
    position: absolute;
    top: 25%;
    right: 10%;
    transform: translate(5%, 20%);
  }
 
  .navbar__toggle .bar {
    display: block;
    cursor: pointer;
  }
 
  #mobile-menu.is-active .bar:nth-child(2) {
    opacity: 0;
  }
 
  #mobile-menu.is-active .bar:nth-child(1) {
    transform: translateY(8px) rotate(45deg);
  }
 
  #mobile-menu.is-active .bar:nth-child(3) {
    transform: translateY(-8px) rotate(-45deg);
  }
}
```
## Componenten
Spatwater maakt alleen gebruik van een accordion.
 
![image](https://github.com/Mossati/look-and-feel-living-styleguide/assets/47789542/cfc78610-47cc-4b06-a216-61e67e065061)
 
## Body
Dit is de basis code die wordt gebruikt om te beginnen met de stijl van Spatwater.
 
```css
* {
  box-sizing: border-box;
  padding: 0;
  margin: 0;
  scroll-behavior: smooth;
}
 
html {
  scroll-behavior: smooth;
}
 
body {
  margin: var(--header-height) 0 0 0;
  font-family: var(--body-font);
  font-size: var(--normal-font-size);
  background-color: white;
  color: var(--text-color);
}
 
.section {
  padding: 6rem 0 2.5rem;
}
 
.section__title {
  font-size: var(--h2-font-size);
  color: var(--spat);
  text-align: center;
  text-transform: capitalize;
  margin-bottom: var(--mb-2);
}
 
.container {
  max-width: 968px;
  margin-left: var(--mb-1);
  margin-right: var(--mb-1);
}
 
.grid {
  display: grid;
  /* gap: 1.5rem; */
}
```
 
## Dark Mode
Dit zijn de kleuren die worden gebruikt voor de dark mode.
 
```css
body.dark-theme {
  --first-color-second: hsl(var(--hue-color), 54%, 12%);
  --title-color: hsl(var(--hue-color), 24%, 95%);
  --text-color: hsl(var(--hue-color), 8%, 75%);
  --input-color: hsl(var(--hue-color), 29%, 16%);
  --body-color: hsl(var(--hue-color), 29%, 12%);
  --scroll-bar-color: hsl(var(--hue-color), 12%, 48%);
  --scroll-thumb-color: hsl(var(--hue-color), 12%, 36%);
}
```
 
## Scrollbar
Dit is de stijl voor de aangepaste scrollbar
 
```css
::-webkit-scrollbar {
  width: .60rem;
  background-color: var(--scroll-bar-color);
}
 
::-webkit-scrollbar-thumb {
  background-color: var(--scroll-thumb-color);
}
 
::-webkit-scrollbar-thumb:hover {
  background-color: var(--text-color-light);
}
```
 
 
 
has context menu