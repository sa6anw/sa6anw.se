---
title: Cloudlog
---

<div class="ascii-wrapper">
<pre><code><div align="center">
  ______     __          ______     __    __    _______     __          ______      ______  
 /\_____\   |\_\        /\_____\   |\_\  |\_\  |\______\   |\_\        /\_____\    /\_____\ 
|\ XXXXXX\  | XX       |\ XXXXXX\  | XX  | XX  | XXXXXXX\  | XX       |\ XXXXXX\  |\ XXXXXX\
| XX   \XX  | XX       | XX  | XX  | XX  | XX  | XX  | XX  | XX       | XX  | XX  | XX __\XX
| XX        | XX       | XX  | XX  | XX  | XX  | XX  | XX  | XX       | XX  | XX  | XX|\ __\
| XX   __   | XX       | XX  | XX  | XX  | XX  | XX  | XX  | XX       | XX  | XX  | XX \XXXX
| XX__/\_\  | XX_____  | XX__/\XX  | XX__/\XX  | XX__/\XX  | XX_____  | XX__/\XX  | XX__| XX
 \XX _\/XX  | XX ____\  \XX _\/XX   \XX _\/XX  | XX _\/XX  | XX ____\  \XX _\/XX   \XX __\XX
  \XXXXXX    \XXXXXXXX   \XXXXXX     \XXXXXX    \XXXXXXX    \XXXXXXXX   \XXXXXX     \XXXXXX 

                                                                             SA6ANW 20250721
</div></code></pre>
</div>

<style>
#cloudlog-wrapper {
  max-width: 800px;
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
      iframe.src = "https://cloudlog.sa6anw.se/visitor/alpha";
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
