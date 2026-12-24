# Štednik

Android aplikacija za poređenje cena u prodavnicama u Srbiji. Pokazuje gde je proizvod najjeftiniji, kolika je cena po kilogramu ili litru i u kojoj prodavnici se cela lista za kupovinu najmanje plaća.

<p>
  <img src="docs/pocetna.png" width="24%" alt="Početna strana sa izdvojenim akcijama" />
  <img src="docs/pretraga.png" width="24%" alt="Pretraga jogurta sa cenama i jediničnim cenama" />
  <img src="docs/proizvod.png" width="24%" alt="Proizvod sa cenama po prodavnicama" />
  <img src="docs/korpa.png" width="24%" alt="Pametna korpa sa najjeftinijom prodavnicom i podelom na dve" />
</p>

## Mogućnosti

- **Poređenje cena.** Oko 127.000 proizvoda iz 52 prodavnice (stanje 24.12.2026), sa jediničnom cenom i trajanjem akcije.
- **Pretraga.** Radi sa kvačicama i bez njih, po nazivu, brendu ili bar-kodu.
- **Skener bar-koda.** Kamera pronalazi proizvod i njegove cene.
- **Pametna korpa.** Računa najjeftiniju prodavnicu za celu listu i isplativost kupovine u dve prodavnice.
- **Praćenje cene.** Obaveštenje stiže kada praćeni proizvod pojeftini.
- **Rad bez interneta.** Katalog se čuva na telefonu i osvežava kada postoji veza.
- **Svetla i tamna tema.**

## Podaci i licence

- **Cene** su iz cenovnika koje trgovci objavljuju na [Portalu otvorenih podataka](https://data.gov.rs), pod [uslovima za korišćenje otvorenih podataka](https://data.gov.rs/sr/terms/). Izvor svake cene je trgovac naveden uz nju. Preuzimaju se na svaka četiri sata, a vreme poslednje obrade prikazano je u aplikaciji.
- **Izmene podataka:** cenovnici se prevode u zajednički oblik, isti proizvodi se povezuju po bar-kodu, nazivi i kategorije se ujednačavaju, a jedinične cene se računaju.
- **Povezivanje fotografija** koristi [Open Food Facts](https://world.openfoodfacts.org) i srodne baze (Open Database License). Fotografije su pod licencom CC BY-SA 3.0.

Podaci su bez garancije tačnosti. Važi cena u prodavnici. Štednik nije povezan sa trgovcima čije cene prikazuje.

Ovaj repozitorijum sadrži samo prikaz i opis aplikacije.
