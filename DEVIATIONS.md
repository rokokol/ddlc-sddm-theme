# Deviations

Where this repository takes a route the rest of the family does not, and what that trade is

## The club's frames and hop stay here

The DDLC surfaces of this family take the colours from [ddlc-palette](https://github.com/rokokol/ddlc-palette), and the club's frames and motion from `ddlc-dokis.css`, `ddlc-dokis.js` and `ddlc-dokis.qml` in [ddlc-themes](https://github.com/rokokol/ddlc-themes). The login screen keeps its own: the eight frames under `theme/assets/` and the hop in `theme/components/CharacterSprite.qml`

The screen carries what no stylesheet and no page does. A wrong password moves the club through stages — Sayori leaves, Yuri's frame turns cut and then distorted, the dot outlines break into spikes, and the third failure slides Monika to the centre. Those stages are wired to the greeter's own fail counter, and a port of the shared profile would have to be proven against them in a running greeter before it could ship, which no fast check can do: nothing short of the greeter runs this QML

The trade: one profile behind the Obsidian snippet, the web component and a page, so a change to a hop moves all of them, against this screen keeping its own numbers. They differ — the kit draws a 42px rise in 190ms, a 440ms drop and two bounces, and walks a leg in 7s, where this screen rises in 190ms, falls in 480ms through the game's own bounce and walks a leg in 4.8s — so a change to the hop in ddlc-themes does not reach the login screen, and a change here does not reach anything else

Removing the deviation means three things in one change: vendoring the frames and `dist/ddlc-dokis.qml`, rewriting `CharacterSprite.qml` as the six arcs that file gives, and watching the failure stages in `nix run .#preview` before a release
