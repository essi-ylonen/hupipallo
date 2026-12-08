# Hupipallo – GitHub Pages -demo

Responsiivinen nelisivuinen Bootstrap-sivusto opetuskäyttöön.

## Tiedostot

- `index.html` – etusivu
- `tapahtumakalenteri.html` – tapahtumataulukko
- `kuvagalleria.html` – responsiivinen kuvagalleria
- `yhteystiedot.html` – yhteystiedot ja demolomake
- `style.css` – yhteiset omat tyylit
- `images/` – paikalliset SVG-demokuvat

## Sivuston avaaminen VS Codessa

1. Avaa tämä kansio VS Codessa (**File > Open Folder**).
2. Avaa `index.html`.
3. Avaa sivu selaimeen esimerkiksi Live Server -laajennuksella tai kaksoisnapsauttamalla tiedostoa.

## Julkaiseminen GitHub Pagesiin GitHub Desktopilla

1. Valitse GitHub Desktopissa **File > Add local repository** ja tämä projektikansio.
2. Jos kansio ei vielä ole Git-repositorio, valitse **create a repository**.
3. Kirjoita commit-viesti, esimerkiksi `Ensimmäinen versio`, ja valitse **Commit to main**.
4. Valitse **Publish repository**. Poista *Keep this code private* käytöstä, jos käytät ilmaista GitHub Pagesia julkisessa repositoriossa.
5. Avaa repositorio GitHubissa ja valitse **Settings > Pages**.
6. Valitse **Build and deployment > Deploy from a branch**.
7. Valitse branchiksi `main`, kansioksi `/(root)` ja paina **Save**.
8. Odota hetki. Sivuston osoite on yleensä `https://KÄYTTÄJÄNIMI.github.io/REPOSITORIO/`.

## Opetusvinkit

- Muuta ensin otsikkoa tai korostusväriä `style.css`-tiedostossa.
- Tee muutos, tallenna, commitoi ja paina GitHub Desktopissa **Push origin**.
- Päivitä julkaistu GitHub Pages -sivu ja havainnollista, miten uusi commit päivittyy verkkoon.
- Lomake on tarkoituksella vain käyttöliittymädemo: staattinen GitHub Pages ei käsittele lomaketietoja ilman erillistä palvelua.

Sivustossa käytetään nykyistä vakaata Bootstrap 5.3.9 -versiota CDN:n kautta. 
