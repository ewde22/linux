# Viikko 6: Docker, SearXNG, DynDNS ja HTTPS

- **Dokumentaatiosivu:** http://86.50.231.159/viikko6/
- **SearXNG-hakukone:** http://86.50.231.159/salainenhakukone/
- **HTTPS-virtuaalipalvelin:** https://srv022.dyn.oulu.net
- **HTTP-virtuaalipalvelin:** http://fip-86-50-231-159.kaj.poutavm.fi

## Tehtävä A: Docker ja SearXNG-metahakukone
Asensin Dockerin ja käynnistin `searxng/searxng:latest`-kontin paikalliseen porttiin `127.0.0.1:8080`. Nginx ohjaa liikenteen polusta `/salainenhakukone/` suoraan konttiin, ja hakukoneen ulkoasu on mukautettu Synkmetsä-teemalla (`mirkwood.css`).

### Kuvaruutukaappaus (`docker ps` ja `docker stats`)
![Docker ps ja docker stats](ps_stats.PNG)

## Tehtävä B: DynDNS, Wildcard-HTTPS ja virtuaalipalvelimet
- **Dynaaminen DNS:** Varasin osoitteen `srv022.dyn.oulu.net` ja päivitin sen A-tietueen osoittamaan Palvelimen B IP-osoitteeseen `86.50.231.159`.
- **Wildcard-HTTPS-varmenne:** Avasin palomuurista TCP-portin 443 (HTTPS) ja asensin `dyn.oulu.net`-wildcard-varmenteen Nginxille.
- **Kaksi virtuaalipalvelinta:** Määritin Nginxille kaksi erillistä `server`-lohkoa omilla juurihakemistoillaan (`/var/www/https-site` ja `/var/www/http-site`).

## Sivujen taustakuvat
HTTP- ja HTTPS-virtuaalipalvelinten taustakuvat ovat omia ottamiani valokuvia. Dokumentaatiosivun sekä hakukonesivun taustakuvat ovat tekoälyn generoimia.
