# Framework-vergelijking SnappThis

Welk framework past het best bij SnappThis? Ik heb drie onderdelen van mijn project SnappThis (gebouwd in SvelteKit) nagebouwd in 11ty, Next.js en Astro, en ze vergeleken op UX en DX.

## Inhoudsopgave
* [Live versies](#live-versies)
* [Aanpak](#aanpak)
* [Conclusie](#conclusie)
* [Bronnen](#bronnen)

## Live versies
| Framework | Branch | Live |
|---|---|---|
| SvelteKit (bron) | – | [snappthis-dev.netlify.app](https://snappthis-dev.netlify.app/groups) |
| 11ty | `11ty` | [framework-11ty.netlify.app](https://framework-11ty.netlify.app/groups) |
| Next.js | `react-next` | [framework-next.netlify.app](https://framework-next.netlify.app/groups) |
| Astro | `astro` | [framework-astro.netlify.app](https://framework-astro.netlify.app/groups) |

## Aanpak
- Nagebouwd: het groepenoverzicht (`/groups`), het groepsmenu en de detailpagina (`/groups/[slug]`), met de Header en Footer.
- Bron: één vaste versie van SnappThis (`dev`, commit `5a61a34`). In elk framework dezelfde HTML en CSS, zodat de vergelijking eerlijk is.
- Getest op **UX** (Lighthouse via Speedlify, focus, hoeveelheid JavaScript, traag netwerk) en **DX** (functies, gemak, helderheid, betrouwbaarheid).

Het volledige plan, de resultaten en de interpretatie staan in de issues (zie [Bronnen](#bronnen)).

## Conclusie
**SvelteKit is de beste keuze voor SnappThis.** De eindvergelijking en de onderbouwing staan in het [Plan van aanpak](https://github.com/Mete2004/framework-vergelijking/issues/1#conclusie) en het [Argumentatieschema](https://github.com/Mete2004/framework-vergelijking/issues/4).

## Bronnen
- [Plan van aanpak, interpretatie en conclusie](https://github.com/Mete2004/framework-vergelijking/issues/1)
- [Testresultaten UX](https://github.com/Mete2004/framework-vergelijking/issues/2)
- [Testresultaten DX](https://github.com/Mete2004/framework-vergelijking/issues/3)
- [Argumentatieschema](https://github.com/Mete2004/framework-vergelijking/issues/4)
- [Speedlify-metingen](https://mete2004.github.io/framework-vergelijking-speedlify/)
