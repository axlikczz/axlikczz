![Oleksandr Hetsko — Hosting, networking and automation](./infrastructure.svg)

<p align="center">
  <a href="https://micinek.dev/"><strong>micinek.dev ↗</strong></a> &nbsp; · &nbsp;
  <a href="https://axhost.eu/">AxHost ↗</a> &nbsp; · &nbsp;
  <a href="#cesky">Česky ↓</a>
</p>

I'm **Oleksandr**, based in Brno, Czechia. I like figuring out how a request travels from a browser to a server. My favorite part is making the setup behind a short, memorable URL work reliably.

## Featured project &nbsp; / &nbsp; [micinek.dev](https://micinek.dev/)

**One domain, two HTTPS connections.** The first version redirected visitors to a hosting address with a port number. I wanted people to stay on `micinek.dev`, with HTTPS on both sides of the proxy.

| Layer | How it works |
| :--- | :--- |
| **DNS** | Cloudflare receives requests for `micinek.dev`. |
| **Reverse proxy** | A Cloudflare Worker forwards the path and query string to AxHost over HTTPS. |
| **Web hosting** | AxHost serves the site. The Worker returns the response under the original domain. |

<details>
<summary><strong>Check the HTTP response</strong></summary>

Run this without following redirects. A direct response should show `200` and leave the redirect destination empty.

~~~sh
curl -sS -o /dev/null -w 'Status %{http_code} | Redirect %{redirect_url}\n' https://micinek.dev/
~~~

</details>

## My projects

| Project | What it does |
| :--- | :--- |
| 📊 **[NodePulse](https://github.com/miciinek/NodePulse)** | Self-hosted monitoring of servers, containers, websites and Minecraft on one timeline. Go and Next.js. |
| 🔐 **[AxLogin](https://github.com/miciinek/AxLogin)** | Paper login plugin with native dialogs and `/premium`. Java. |
| ⭐ **[AxPremium](https://github.com/miciinek/AxPremium)** | A `/premium` auto-login menu that works with nLogin and AuthMe. Java. |

<a id="cesky"></a>

## Česky

Jsem **Oleksandr Hetsko** z Brna. Zajímám se o hosting, sítě a automatizaci. Baví mě sledovat, kudy prochází požadavek z prohlížeče, a hledat příčinu, když se web chová jinak, než čekám.

U [micinek.dev](https://micinek.dev/) mi vadilo, že se po otevření stránky v prohlížeči objevila adresa serveru s portem. Proto teď obsah z AxHostu načítá **Cloudflare Worker**. V adresním řádku zůstává moje doména a obě části spojení používají HTTPS.

### Projekty

- **[NodePulse](https://github.com/miciinek/NodePulse)**: vlastní monitoring serverů, kontejnerů, webů a Minecraftu na jedné časové ose.
- **[AxLogin](https://github.com/miciinek/AxLogin)**: přihlašovací plugin pro Paper s dialogy a `/premium`.
- **[AxPremium](https://github.com/miciinek/AxPremium)**: nabídka `/premium` pro automatické přihlášení s nLogin a AuthMe.
