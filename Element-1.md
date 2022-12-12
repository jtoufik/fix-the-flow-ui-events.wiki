**Analyseren**

Ik heb onderzocht welke interactie ik ga maken en hoe ik dat ga doen.

**Aanpak**

De interactie die ik wil maken is een "Rotate" interactie.


**Ontwerpen**

Hier is mijn onderzoek hoe ik de interactie ga maken met CSS en Javascript. 

**Aanpak**

Hier mijn snelle schets van de interactie en feedback/forward die je de gebruiker wilt geven;

![image](https://user-images.githubusercontent.com/112856590/207019811-4df7380e-9362-47c6-895a-9616efb8d615.png)


Maak een breakdown om te onderzoeken welke JS en CSS je nodig hebt.

![image](https://user-images.githubusercontent.com/112856590/207021354-19e3bb3c-3d29-4268-ba71-0c0090b7593e.png)


**Bouwen**

Hier mijn eerste interactie die ik ga bouwen.

**Aanpak**

In HTML
Heb ik een tijdelijke class gemaakt die de interactie goed beschrijft (class= "rotate");

Hier mijn CSS regels om de interactie werkend te maken;

``@keyframes rotate {

  30% {
    transform: scale(1.1) translateY(-1rem) rotate(40deg);
  }

  50% {
    transform: scale(1, 1) translateY(-0.5rem) rotate(-40deg);
  }

  64% {
    transform: scale(1, 1) translateY(0);
  }
  100% {
    transform: scale(1, 1) translateY(0);
  }

}
``


In Javascript
Bedenk een naam die nog niet in gebruik is en declareer die met let;
Selecteer met .js het juiste element uit de DOM met behulp van document.querySelector();
Gebruik in .js naam.addEventListener() om een event aan een element te koppelen;
Gebruik in .js naam.classList.toggle() om een andere class aan een element toe te voegen.

**Integreren**

Voer een commit uit op jouw GitHub met de interactie die je zojuist geïmplementeerd hebt. Op deze manier kan je altijd terug naar een versie waarvan je weet dat alles in orde was.

Aanpak
Voer in GitHub een commit message in, gebruik de naam van de interactie die je zojuist geïmplementeerd hebt;
Verstuur de commit naar GitHub door te pushen;
Beschrijf in de wiki hoe je het implementeren van deze layout hebt aangepakt (bijvoorbeeld: ik heb met). Beschrijf ook wat er heel goed ging en wat lastig was; Neem in je wiki een direct linkje naar de betreffende layout op.

**Testen**

Test in een browser of de versie die je net online gezet hebt ook via GitHub pages werkt.

Aanpak
Open jouw repository via de directe link;
Check of alles werkt;
Vergelijk jouw implementatie even met een klasgenoot;
Schrijf heel kort op wat je opviel bij het testen.
