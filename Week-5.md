De laatste week waren het de puntjes op de I zetten.

Ik ben begonnen met bugs te fixen binnen de pop-up zoals het open laten staan van een pop-up als een andere docent geklikt wordt. 

## Idle timer
Ik ben een deel van mijn maandag ook bezig geweest met een timer die kijkt hoelang er geen interactie is gemaakt met het prototype/bord. Als deze timer van 5 minuten afloopt, gaat het prototype terug naar de homepagina. Dit wilde de opdrachtgever zodat een persoon niet eerst naar de hoofdpagina hoeft te gaan als degene daarvoor allang weg is. Naar mijn mening is dit een heel goed idee en wilde ik dit er ook graag in hebben. Na wat zoekwerk en meerdere dingen proberen heb ik de volgende code gebruikt:

```js
// // timeout to go back to home
function idleKick() {
  const idleDurationSecs = 300;    // X number of seconds
  const redirectUrl = '/';  // Redirect idle users to this URL
  let idleTimeout; // variable to hold the timeout, do not modify

  const resetIdleTimeout = function() {
    
      // Clears the existing timeout
      if(idleTimeout) clearTimeout(idleTimeout);

      // Set a new idle timeout to load the redirectUrl after idleDurationSecs
      idleTimeout = setTimeout(() => location.href = redirectUrl, idleDurationSecs * 1000);
  };

  // Init on page load
  resetIdleTimeout();

  // Reset the idle timeout on any of the events listed below
  ['click', 'touchstart', 'mousemove'].forEach(evt => 
      document.addEventListener(evt, resetIdleTimeout, false)
  );

}
idleKick();
```

Dinsdag ben ik weer verder gegaan met bugs fixen. Deze dag hadden Marloes en ik zo ingepland dat we deze dag zouden testen op school maar niet in de problemen zouden komen qua tijd mochten er zich grote problemen voor doen. Gelukkig viel dat alles mee en hadden we tijd om verder te werken. 

Ook heb ik de achtergrondkleur nog veranderd van het prototype aangezien dit erg fel was op een groot scherm. Ik heb dit veranderd naar een donkergrijze kleur zodat deze nog in de CMD huisstijl past maar ook de omgeving meeneemt van de medialounge waar het scherm gaat staan.

Woensdag heb ik gebruikt om echte docentnamen en betere foto's in het CMS te zetten. Daarnaast waren er een paar kleine bugs die gefixt moesten worden.

Aan het einde van deze week zag het prototype er zo uit:
**Home**

![home](https://user-images.githubusercontent.com/29593289/175131181-9385cae9-e796-48b0-884f-4e2372f94b6a.png)

**Pop-up**

![popup5](https://user-images.githubusercontent.com/29593289/175131183-7fd7cb26-221f-4b45-a884-eb1fcdefee74.png)

**Catalog**

![catalog](https://user-images.githubusercontent.com/29593289/175131176-453a2201-27b0-449d-890e-2cdf8108b85e.png)

**Detail**

![detail5](https://user-images.githubusercontent.com/29593289/175131177-d03ef5d8-1c0e-4146-aac7-9f8a6a49cb0e.png)

**Filter**

![filter5](https://user-images.githubusercontent.com/29593289/175131179-66c77089-1ab7-407e-a352-87d11c64e37c.png)

**Filter en search gecombineerd**

![filter search5](https://user-images.githubusercontent.com/29593289/175131178-2d321ad1-5187-4bc7-bc01-3f0de444209d.png)

**Search**

![search5](https://user-images.githubusercontent.com/29593289/175131173-8e0815a0-4cce-41fd-99ed-14d83eeb829c.png)

