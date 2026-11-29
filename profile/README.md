**Your own streaming service.**

Overfin lets you share your films and series with family and friends the way a streaming service would: their own sign-in, profiles, kids limits that hold, wishlists and a clean app. Jellyfin runs inside Overfin as its media engine, private: nobody needs a Jellyfin account. Servers can also pair with friends' servers and share libraries.

| Repository | What it is |
| --- | --- |
| [server](https://github.com/Overfin/server) | The Overfin server: sign-in, accounts, profiles, invitations, federation, the control panel and the API. Start here. |
| [web](https://github.com/Overfin/web) | The web app people watch with, bundled in the server and yours to change. |
| [android](https://github.com/Overfin/android) | Overfin for Android: your server's site in an app, several servers, home screen icons. |
| [overtide](https://github.com/Overfin/overtide) | Optional library side: brings in what people want through Radarr and Sonarr, removes what they want least. |
| [jellyfin-plugin](https://github.com/Overfin/jellyfin-plugin) | Overfin's companion plugin for its own Jellyfin, where Jellyfin's API falls short. |
| [ui](https://github.com/Overfin/ui) | Shared Svelte components and look of the Overfin apps. |

Overfin is young (pre-releases, 0.x), on the web and Android. More at **[overfin.org](https://overfin.org)**.

Overfin's maintainer defines its product vision, architecture, security model and engineering rules, and retains authority over design decisions. Claude (Anthropic's AI) writes most of the code within those rules. Claude's commits carry a `Co-Authored-By: Claude` trailer. It hasn't had an independent security review yet. Not affiliated with the Jellyfin project.
