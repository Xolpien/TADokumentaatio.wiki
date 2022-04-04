DNS palvelu
Mika Vainio edited this page 1 hour ago · 3 revisions
 Pages 6
Find a Page…
Home
1. VMWare verkot
2. Koneiden asetukset
3. Verkkotyökalut
DHCP palvelu
DNS palvelu
Nimipalvelut
DNS-palvelu
Iteratiivinen kysely
Rekursiivinen kysely
Clone this wiki locally
https://github.com/Raision-seudun-koulutuskuntayhtyma/TADokumentaatio.wiki.git
Nimipalvelut
Käyttäjää ajatellen on helpompaa, että koneilla ja verkoilla on nimet. Datasiirrossa tarvitaan kuitenkin osoite: Internetin sisällä IP-osoite ja koneen omassa lähiverkossa lisäksi MAC-osoite. Kun IP-osoite on saatu selville, koneen käyttämä MAC-sosoite saadaan selville APR-kyselyn avulla.

Tärkein nimipalveluista on Domain Name services (DNS).

DNS-palvelu
DNS-palvelu toimi kolmen eri tekniikan sekamuotona.

Iteratiivinen kysely
Iteratiivinen nimikysely

kysytään kohteen IP-osoitetta nime perusteella: www.ibm.com. mikä on IP-osoite?
Kysy juuresta, palautetaan juuripalvelinten IP-osoitteet (tallennettu palvelimen root hint-asetukseen)
Kysy .com-päätteista vastaavalta nimipalvelimelta, palautetaan niiden IP-osoitelista
Kysy .ibm:n nimipalvelimilta, palautetaan lista ibm:n julkisista nimipalvelimista
Lopullinen vastaus: www.ibm.com + lista sen käyttämistä IP-sosoitteista
Rekursiivinen kysely
Rekursiivinen kysely

Rekursiivisessa kyselyssä oma DNS-palvelin huolehtii kyselystä asiakkaan puolesta ja tallentaa saamansa vastauksen muita asiakkaita varten välimuistiinsa (DNS Cache). Esimerkissä IBM:n DNS-palvelin kertoo Rasekon DNS-palvelimelle, kuinka kauan se saa pitää tieto välimuistissaan.