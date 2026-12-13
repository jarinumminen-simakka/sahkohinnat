# Pörssisähkö ja sää

[Sivusto](https://jarinumminen-simakka.github.io/sahkohinnat/) toimii suoraan tiedostosta `index.html`. Vanhoja iPadeja varten sivu käyttää ES5-syntaksia ja XMLHttpRequest-pyyntöjä. Kellonajat ja kuukauden rajat määräytyvät laitteen aikavyöhykkeen mukaan. Jouluilme näkyy 1.12.–6.1.

## Hintojen päivitys

GitHub Pagesissa sivu hakee arvonlisäverolliset varttihinnat [Sähköttimestä](https://sahkotin.fi/api). Muulla verkkopalvelimella se kokeilee ensin saman palvelimen polkua `/api/prices`, jonka tulee tukea Sähköttimen parametreja ja vastausmuotoa.

Jos haku epäonnistuu tai hintoja puuttuu, sivu kokeilee [Pörssisähkövahdin rajapintaa](https://porssisahkovahti.fi/api). Sivu voi täydentää selaimeen tallennettuja hintoja varalähteen varttihinnoilla. Puuttuva hinta näkyy viivana. Tuntikeskiarvo ja halvin jakso edellyttävät kaikkia jakson vartteja.

Kuukauden keskihinta on kuluvan kuukauden julkaistujen, haettujen varttihintojen painottamaton keskiarvo. Laskenta edellyttää katkeamatonta sarjaa kuukauden alusta vähintään nykyiseen varttiin asti. Mukaan lasketaan myös jo tiedossa olevat tulevat vartit saman kuukauden sisällä.
