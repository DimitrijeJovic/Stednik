# Štednik

Android aplikacija za poređenje cena u prodavnicama i apotekama u Srbiji. Pokazuje gde je proizvod najjeftiniji, kolika je cena po kilogramu ili litru i u kojoj prodavnici se cela lista za kupovinu najmanje plaća. Posebni odeljci prikazuju cene tehnike u četiri prodavnice, zvanične cene goriva i pumpe u blizini.

<p>
  <img src="docs/pocetna.png" width="24%" alt="Početna strana sa izdvojenim akcijama" />
  <img src="docs/pretraga.png" width="24%" alt="Pretraga jogurta sa cenama i jediničnim cenama" />
  <img src="docs/proizvod.png" width="24%" alt="Proizvod sa cenama po prodavnicama" />
  <img src="docs/korpa.png" width="24%" alt="Pametna korpa sa najjeftinijom prodavnicom i podelom na dve" />
</p>

## Mogućnosti

- **Poređenje cena.** Oko 131.000 proizvoda iz 53 prodavnice i mreže apoteka BENU (stanje 25.12.2026), sa jediničnom cenom i trajanjem akcije.
- **Pretraga.** Radi sa kvačicama i bez njih, po nazivu, brendu ili bar-kodu.
- **Skener bar-koda.** Kamera pronalazi proizvod i njegove cene.
- **Pametna korpa.** Računa najjeftiniju prodavnicu za celu listu i isplativost kupovine u dve prodavnice.
- **Deljenje korpe.** Lista sa cenama i ukupnim iznosom šalje se kao tekst preko bilo koje aplikacije za poruke.
- **Praćenje cene.** Obaveštenje stiže kada praćeni proizvod pojeftini.
- **Rad bez interneta.** Katalog se čuva na telefonu i osvežava kada postoji veza.
- **Moji marketi.** Cene, akcije i korpa računaju se samo za izabrane prodavnice.

## Tehnika i deljenje korpe

<p>
  <img src="docs/tehnika.png" width="24%" alt="Grupe tehnike sa brojem artikala" />
  <img src="docs/tehnika-telefoni.png" width="24%" alt="Mobilni telefoni sa najnižom cenom i brojem prodavnica" />
  <img src="docs/tehnika-artikal.png" width="24%" alt="Telefon sa cenama i stanjem po prodavnicama" />
  <img src="docs/deljenje-korpe.png" width="24%" alt="Pregled teksta pre deljenja Pametne korpe" />
</p>

- **Tehnika.** Oko 50.000 artikala iz prodavnica Konovo, Tehnomedia, Big Bang i GameS (stanje 25.12.2026), od telefona i računara do bele tehnike.
- **Isti model, različite prodavnice.** Artikli se povezuju samo po bar-kodu ili po brendu i šifri modela, nikada po sličnom nazivu. Za sada je tako povezano oko 4.400 artikala.
- **Filteri i praćenje.** Izbor prodavnica, raspona cena, sniženja i artikala na stanju, uz obaveštenje kada praćeni artikal pojeftini.

## Gorivo i apoteke

<p>
  <img src="docs/gorivo.png" width="24%" alt="Zvanične cene goriva i najbliže pumpe sa udaljenošću" />
  <img src="docs/apoteke.png" width="24%" alt="Izbor prodavnica sa prekidačem za apoteke" />
</p>

- **Cene goriva.** Najviše dozvoljene cene evro dizela i benzina BMB 95 za tekuću sedmicu, sa periodom važenja i cenama iz prethodnih sedmica.
- **Pumpe.** Pretraga 1.514 pumpi po mestu, mreži ili ulici, uz filtere za rad 00-24, TNG i CNG. Uz dozvolu za lokaciju prikazuju se najbliže. Lokacija se koristi samo na telefonu i nigde se ne šalje. Navigacija se otvara u Google mapama.
- **Apoteke.** Mreža BENU je zasebna grupa koja se jednim dodirom uključuje u poređenje ili isključuje iz njega.

## Tri stila izgleda

<p>
  <img src="docs/stil-klasicni.png" width="24%" alt="Klasični stil u tamnoj temi" />
  <img src="docs/stil-liquid-glass.png" width="24%" alt="Stil Liquid Glass u tamnoj temi" />
  <img src="docs/stil-racun.png" width="24%" alt="Stil Račun u svetloj temi" />
</p>

Klasični, Liquid Glass i Račun menjaju izgled cele aplikacije. Svaki ima svetlu i tamnu temu.

## Podaci i licence

- **Cene u prodavnicama i apotekama** su iz cenovnika koje trgovci objavljuju na [Portalu otvorenih podataka](https://data.gov.rs), pod [uslovima za korišćenje otvorenih podataka](https://data.gov.rs/sr/terms/). Izvor svake cene je trgovac naveden uz nju. Preuzimaju se na svaka četiri sata, a vreme poslednje obrade prikazano je u aplikaciji.
- **Cene tehnike** su sa javnih sajtova i cenovnika navedenih prodavnica i prikupljaju se jednom dnevno. Deo ponude osvežava se na dva dana, a uz svaku cenu stoji datum provere. Umesto fotografija prodavnica prikazuju se ikonice kategorija.
- **Cene goriva i spisak pumpi** objavljuje [Ministarstvo unutrašnje i spoljne trgovine](https://must.gov.rs). Spisak je prečišćen od očigledno pogrešnih koordinata i vlasnika.
- **Izmene podataka:** cenovnici se prevode u zajednički oblik, isti proizvodi se povezuju po bar-kodu, nazivi i kategorije se ujednačavaju, a jedinične cene se računaju.
- **Povezivanje fotografija** koristi [Open Food Facts](https://world.openfoodfacts.org) i srodne baze (Open Database License). Fotografije su pod licencom CC BY-SA 3.0.

Podaci su bez garancije tačnosti. Važi cena u prodavnici, apoteci ili na pumpi. Štednik nije povezan sa trgovcima, apotekama i pumpama čije podatke prikazuje.

Ovaj repozitorijum sadrži samo prikaz i opis aplikacije.
