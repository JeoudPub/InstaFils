// ==UserScript==
// @name         Instagram Hide Feed (iOS Safari)
// @namespace    https://local
// @version      1.0
// @description  Hides feed, Reels, Explore; DMs and stories remain accessible
// @match        https://www.instagram.com/*
// @run-at       document-end
// made and shared by Jeoud
// ==/UserScript==
(function () {
  const s = document.createElement("style");
  s.textContent = `
    a[href="/"], a[href="/explore/"], a[href^="/reels/"] { display: none !important; }
    main article, [role="feed"], [data-testid="feed"] { display: none !important; }
  `;
  document.documentElement.appendChild(s);
})();
