# Week 1 (23 tot 27 november)

## Maandag

npm package en readme aangemaakt.

## Dinsdag

* Documentatie gelezen van Vue.js v3.x - Essentials, Components In-Depth (Component Registration & Props) & Reactivity in Depth.

### Woensdag

Geprobeerd om een Vue 3 project op te zetten met alleen `webpack`, zodat ik het bundelen een beetje kon begrijpen. Ik heb met `webpack` geprobeerd om een development server te starten met `webpack-dev-server`, maar dat werkte niet. Ik heb gezocht waarom het niet werkte en het bleek dat je `webpack serve` moest gebruiken. Toen werkte het bijna, maar de versies van de Vue loaders waren niet gelijk en de `vue-loader` werkte alleen met `vue-template-compiler`. Ik heb geprobeerd om `@vue/compiler-scf` te gebruiken met `vue-loader` maar dat werkte niet. Dit heeft volgens mij te maken met Vue 3 die net uitgebracht is en nog niet alle pakketjes zijn geupdate of compatibel zijn.

Nu heb ik de `vue-cli` gebruikt en een Vue 3 project gemaakt. Daarna een paar componenten gemaakt. Ik wil na een structuur te hebben gemaakt al beginnen met het toevoegen van de data-visualisatie met d3.
