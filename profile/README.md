**Your own streaming service.**

Overfin lets you share your films and series with family and friends the way a streaming service would: sign-in by email and invitation, profiles with PINs, kids profiles limited by age, recommendations, wishlists and a clean app. Its catalog covers every film and series, whether you have it or not, and your server can pair with friends' servers so their libraries show up on your site too.

| Repository | What it is |
| --- | --- |
| [server](https://github.com/Overfin/server) | The Overfin server: sign-in, accounts, profiles, invitations, federation, the control panel and the API. Start here. |
| [web](https://github.com/Overfin/web) | The web app people watch with, bundled in the server and yours to change. |
| [android](https://github.com/Overfin/android) | Overfin for Android: your server's site in an app, several servers, home screen icons. |
| [overtide](https://github.com/Overfin/overtide) | Optional library side: brings in what people want through Radarr and Sonarr, removes what they want least. |
| [jellyfin-plugin](https://github.com/Overfin/jellyfin-plugin) | Overfin's companion plugin for the Jellyfin it runs internally, where Jellyfin's API falls short. |
| [ui](https://github.com/Overfin/ui) | Shared Svelte components and look of the Overfin apps. |

Overfin is young (pre-releases, 0.x), on the web and Android. More at **[overfin.org](https://overfin.org)**.

Overfin's maintainer defines its product vision, architecture, security model and engineering rules, and retains authority over design decisions. Claude (Anthropic's AI) writes most of the code within those rules. Claude's commits carry a `Co-Authored-By: Claude` trailer. It hasn't had an independent security review yet. Not affiliated with the Jellyfin project.
