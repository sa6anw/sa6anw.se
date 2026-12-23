---
title: Midsomer Murders
---

![](https://sa6anw.se/assets/Midsomer_Murders_logo.png)

:sv
**Midsomer Murders – men var är amatörradion?**<br>

Midsomer Murders är en av de mest älskade brittiska kriminalserierna – inte bara tack vare sina snillrika mordgåtor, utan för hur varje avsnitt placerar oss i en ny, udda och charmig subkultur mitt i den lantliga idyllen. Vi har fått följa historier vid allt från new age-mässor, konstnärskollektiv och IQ-sällskap till rugbyklubbar, riddarföreningar och preppers – alltid med värme, humor och ett stänk brittisk excentricitet.

Det är som att hela Midsomer är en karta över Storbritanniens (och mänsklighetens!) mest färgstarka intressegrupper. Men efter över 130 avsnitt har en värld ännu inte fått ta plats – amatörradions.

Och det är märkligt. Radioamatörer finns över hela Storbritannien, och vår subkultur är sprängfylld med teknisk kreativitet, gemenskap, internationella kontakter – och en och annan konflikt. Precis det material som ett klassiskt Midsomer-avsnitt byggs av.

Tänk dig:<br>
- En manipulerad Astatic D-104 som blir strömförande vid sändning.<br>
- Ett hemligt meddelande gömt bland QSL-kort.<br>
- En misstänkt “elallergiker” som hatar all form av RF.<br>
- En grannfejd som eskalerar på 80-metersbandet…<br>

**Visst hade det passat perfekt?**<br>
Skriv under för amatörradio i Midsomer!

Jag vill samla in namn och ev. signal för att skicka en vänlig men tydlig vädjan till manusförfattarna bakom serien:
Låt radioamatörerna få sitt avsnitt!

Oavsett om du är sändaramatör eller bara älskar serien – skriv gärna under och hjälp oss visa att detta är ett tema som många vill se!
:::

:en
**Midsomer Murders – but where is amateur radio?**<br>

Midsomer Murders is one of Britain's most beloved detective series – not just for its clever plots, but for the way each episode dives into a new, quirky subculture nestled in the peaceful countryside. We've seen episodes set among new age fairs, art collectives, IQ societies, rugby clubs, medieval reenactors, doomsday preppers – always with warmth, charm, and a distinctly British wink.

It’s as if Midsomer is a showcase of every eccentric hobby and group the UK has to offer. But after more than 130 episodes, one vibrant subculture has yet to appear: amateur radio.

And that’s surprising. Radio amateurs are found all over the UK – and the world. Our community is full of technical creativity, collaboration, international contacts, friendly rivalries – and yes, the occasional dramatic dispute. It's the perfect recipe for a classic Midsomer storyline.

Just imagine:<br>
- A booby-trapped Astatic D-104 microphone that becomes live when transmitting.<br>
- A vital clue hidden among stacks of QSL cards.<br>
- A mysterious “electrosensitive” neighbour with a motive.<br>
- A long-standing feud between operators bubbling over on the 80-meter band…<br>

**Surely, it's time for amateur radio to get its moment in the Midsomer sun?**<br>
Sign the petition for ham radio in Midsomer!

We’re gathering names to kindly but firmly ask the show's writers:
Let amateur radio have its episode!

Whether you're a licensed ham or just a loyal viewer, add your name and help us show there's real interest in this story idea.
:::

---

<style>
#namninsamling-form {
  border: 2px solid #888;
  padding: 1rem;
  border-radius: 8px;
  background-color: var(--md-default-bg-color);
  max-width: 400px;
  margin-bottom: 2rem;
}

#namninsamling-form input[type="text"],
#namninsamling-form input[type="submit"] {
  display: block;
  width: 100%;
  margin: 0.5rem 0 1rem 0;
  padding: 0.5rem;
  font-size: 1rem;
  border: 1px solid #aaa;
  border-radius: 4px;
  background-color: var(--md-code-bg-color);
  color: var(--md-typeset-color);
}

#namninsamling-form input[type="submit"] {
  background-color: var(--md-primary-fg-color);
  color: white;
  border: none;
  cursor: pointer;
  transition: background 0.2s ease-in-out;
}

#namninsamling-form input[type="submit"]:hover {
  background-color: var(--md-primary-fg-color--dark);
}
</style>

<form id="namninsamling-form" action="https://sa6anw.se/submit" method="post">
  <label>Callsign</label><br>
  <input type="text" name="signal" id="signal"><br>
  <label>{sv:Förnamn}{en:First name}</label><br>
  <input type="text" name="fornamn" required><br>
  <label>{sv:Efternamn}{en:Surname}</label><br>
  <input type="text" name="efternamn" required><br><br>
  <input type="submit" value="{sv:Skicka}{en:Send}">
</form>

&nbsp;

<style>
#namninsamling-lista-wrapper {
  max-width: 400px;
  border: 2px solid #888;
  border-radius: 8px;
  background-color: var(--md-default-bg-color);
  padding: 0;
  margin-bottom: 2rem;
  overflow: hidden;
  box-sizing: border-box;
}

#namninsamling-lista {
  width: 100%;
  height: 300px;
  border: none;
  display: block;
}
</style>

<script>
  document.addEventListener("DOMContentLoaded", () => {
    const iframe = document.getElementById("namninsamling-lista");
    if (iframe) {
      const timestamp = Date.now();
      iframe.src = `/data/namnlista.html?t=${timestamp}`;

      iframe.onload = () => {
        try {
          const contentHeight = iframe.contentWindow.document.body.scrollHeight;
          iframe.style.height = contentHeight + "px";
        } catch (e) {
          console.warn("Kunde inte mäta höjden på iframen:", e);
        }
      };
    }
  });
</script>

<div id="namninsamling-lista-wrapper">
  <iframe
    id="namninsamling-lista"
    width="100%"
    style="border: none;"
    scrolling="no"
  ></iframe>
</div>

