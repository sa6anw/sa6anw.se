---
title: Logbook
---

<div class="ascii-wrapper">
<pre><code><div align="center">
 __          ______      ______     _______      ______      ______     __    __ 
|\_\        /\ ____\    /\ ____\   |\ _____\    /\ ____\    /\ ____\   |\_\  /\_\
| XX       |\ XXXXXX\  |\ XXXXXX\  | XXXXXXX\  |\ XXXXXX\  |\ XXXXXX\  | XX /  XX
| XX       | XX  | XX  | XX __\XX  | XX__/ XX  | XX  | XX  | XX  | XX  | XX/  XX 
| XX       | XX  | XX  | XX|\ __\  | XX    XX  | XX  | XX  | XX  | XX  | XX  XX  
| XX       | XX  | XX  | XX \XXXX  | XXXXXXX\  | XX  | XX  | XX  | XX  | XXXXX\  
| XX_____  | XX__/\XX  | XX__| XX  | XX__/\XX  | XX__/\XX  | XX__/\XX  | XX \XX\ 
| XX ____\  \XX _\ XX   \XX __\XX  | XX _\ XX   \XX _\ XX   \XX _\ XX  | XX  \XX\
 \XXXXXXXX   \XXXXXX     \XXXXXX    \XXXXXXX     \XXXXXX     \XXXXXX    \XX   \XX

                                                                  SA6ANW 20250722

</div></code></pre>
</div>

**WaveLog**

<style>
#cloudlog-wrapper {
  border: 2px solid #888;
  border-radius: 8px;
  background-color: var(--md-default-bg-color);
  padding: 0;
  margin-bottom: 2rem;
  overflow: hidden;
  box-sizing: border-box;
}

#cloudlog {
  width: 100%;
  border: none;
  display: block;
}
</style>

<script>
  function setIframeHeight() {
    const iframe = document.getElementById("cloudlog");
    if (!iframe) return;

    const windowWidth = window.innerWidth;
    iframe.style.height = windowWidth < 612 ? "2100px" : "1600px";
  }

  document.addEventListener("DOMContentLoaded", () => {
    const iframe = document.getElementById("cloudlog");
    if (iframe) {
      iframe.src = "https://wavelog.sa6anw.se/visitor/alpha";
    }
    setIframeHeight(); // Sätt rätt höjd direkt
  });

  window.addEventListener("resize", setIframeHeight); // Ändra höjd vid fönsterändring
</script>

<div id="cloudlog-wrapper">
  <iframe
    id="cloudlog"
    width="100%"
    style="border: none;"
    scrolling="no"
  ></iframe>
</div>
