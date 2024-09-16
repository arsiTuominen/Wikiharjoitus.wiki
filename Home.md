# Markdown-kieli
**Markdown** on sivunkuvauskieli, jolla tuotetaan erilaisia dokumentteja. Useimmat nykyaikaiset Web-palvelimet tukevat **html**:n lisäksi myös `.md`-tiedostoja.

## Koodikatkelmat
Koodikatkelmille eli snippeteille on oma merkintä, jota ei löydy painikkeista. Se tehdään kolmella `-merkillä.

```python

```
## Taulukot
Taulukot luodaan pystyviivojen `|` ja tavuviivojen `-` avulla. Seuraavassa esimerkissä on kolme sarakkeen taulukko:

| Englanti | Suomi | Käyttötarkoitus |
|---|---|---|
Shift | Vaihto | Iso kirjain tai näppäinhatun ylempi merkki
Backspace | Askelpalautin | poistaa kirjaimen kursorin vasemmalta puolelta 
Delete | Korjausnäppäin | Poistaa kirjaimen kursorin oikealta puolelta
Space(bar) | Välilyönti | Tyhjä väli tai pelkkä aksenttimerkki
Tabulator (tab) | Sarkausnäppäin (sarkain) | Tyhjää, esim 4 väliä
Tilde | Tilde, nasaali, liudentuma | `~`-merkki 
Upper mark | Hattu | `^`-merkki
Back tick | Accent grav | `-merkki Markdown: koodin alku ja loppu
Tick | Accent equ | `´`-merkki
Slash | Kauttaviiva |  `/`-merkki
Back slash | Kenoviiva | `\`-merkki

### Harjoit1
Selvitä, minkä nimisiä ovat erilaiset sulkeet (bracket) ja tee niistä taulukko, johon tulee 3 saraketta: Nimi suomeksi ,Nimi englanniksi ja Symboli sekä näppäinkomento. Näppäinkomennot koodina (harmaalla pohjalla).

| Suomi | Englanti | Symboli sekä näppäinkomento |
|---|---|---|
Kaarisulkeet | Arch brackets | `()` `VAIHTO` + `8` ja `VAIHTO` + `9`
Hakasulkeet | Square brackets | `[]` `ALT GR`+ `8` ja `ALT GR` + `9`
Aaltosulkeet | Braces | `{}` `ALT GR` + `7` ja `ALT GR` + `0`
Kulmasulkeet | Angle brackets | `〈 〉` `<>` `<` ja `VAIHTO` + `<`

> :warning: Githubin markdown ei tue ylä ja alaindesksejä normaalilla tavalla, vaan joudumme käyttämään **html**-tageja niiden tekemiseen.

## Ala- ja yläindeksit
Indeksiin tulevat kirjaimet ja numerot vaativat html-tagien käyttämistä. Yläindeksi (superscript) saadaan aikaseksi `<sup> indeksi </sup>`avulla. Alaindeksi (subscritp) taas tehdään `<sub> indeksi </sub>` merkinäll'.

Esimerkiksi neliömetri on m<sup>2</sup> tai veden kemiallinen kaava H<sub>2</sub>0