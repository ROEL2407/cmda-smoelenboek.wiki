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

Dinsdag ben ik weer verder gegaan met bugs fixen. 