# État — CoC7 Cartes de chat thématiques

## Fait (v1.0.0)
- Thèmes Années 20, New York années 20 et Montagnes Hallucinées en CSS pur (styles/cartes.css), activés par classes sur <body> : c7cc-on + c7cc-<thème>.
- Réglage client « theme » et réglage monde « forceTheme » (le Gardien impose un thème).
- Cartes de Combat Cthulhu HUD exclues (:not(.cthud-card)).
- Ciblé : .chat-message, .message-header, .message-sender, .flavor-text, .dice-formula (success/failure/critical/fumble), .dice-total (success-regular/hard/extreme, critical, failure, fumble), .coc7-card-buttons button, .coc7-chat-header.

## À tester (14.368 + CoC7 8.15)
- Chat de la barre latérale, chat détaché (popout), notifications de chat.
- Cartes de combat (attaque, esquive, dégâts), SAN, jets opposés et combinés.
- Messages chuchotés / aveugles, thème clair et sombre de Foundry.

## v1.3.1 (06/12/2026) — charge processeur
- Les réussites critiques ne s'animent plus à l'infini dans le chat : enseigne lumineuse (New York) 4 clignotements, aurore (Antarctique 2026) un aller-retour, puis l'effet reste figé. Avant, chaque critique gardait son animation toute la séance et elles s'additionnaient.
- Test FoundyTest `s-sans-boucle.mjs` : tout OK.
