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

```
#tehtävä 1
kieli = input("Mikä kieltä puhut?")
if kieli == "suomi":
    print("Hei!")
elif kieli == "ruotsi":
    print("Hejsan!")
elif kieli == "englanti":
    print("Hello")
else :
    print("Kieltä ei tunnistettu.")

#tehtävä 2
ikä = int(input("Minä vuonna olet syntynyt?"))
nykyinenvuosi = 2024
ikä = nykyinenvuosi - ikä
if ikä > 18:
    print("Olet täysi-ikäinen.")
elif ikä == 18:
    print("Olet juuri täyttänyt 18 vuotta.")
else :
    print("Olet alaikäinen.")

#tehtävä 3
pisteet = int(input("Kuinka paljon sait pisteitä?"))
if pisteet >= 86 and pisteet <= 100:
    vastaus = "Kiitettävä"
elif pisteet >= 71 and pisteet <= 85:
    vastaus = "Hyvä"
elif pisteet >= 50 and pisteet <= 70:
    vastaus = "Tyydyttävä"
elif pisteet <= 50:
    vastaus = "Hylätty"
print("Arvosanasi on " + vastaus)

#Tehtävä 4
numero = 0
if numero > 0:
    print("Luku on positiivinen.")
elif numero < 0:
    print("Luku on negatiivinen.")
elif numero ==0:
    print("Luku on nolla.")

#Tehtävä 5
    summa = float(input("Paljonko ostokset maksavat?"))
if summa < 100:
    alennus_prosentti = 0.0
elif summa > 100 and summa < 199:
    alennus_prosentti = 0.10
elif summa >200 and summa < 299:
    alennus_prosentti = 0.15
elif summa > 300:
    alennus_prosentti = 0.20
alennus_prosentti = summa * alennus_prosentti
summa2 = summa - alennus_prosentti
print("Ostokset ovat yli" + " " + str(summa) + " joten saat alennusta " + str(alennus_prosentti) + "." + " Uusi summa on " + str(summa2) + ".")

#Tehtävä 6
käyttäjätunnus = input("Käyttäjätunnus: ")
if käyttäjätunnus == ("opiskelija"):
    onko_kelvollinen = True
else:
    onko_kelvollinen = False
salasana =input("Salasana: ")
if salasana == ("Password123!"):
    kelvollinen_salasana = True
else:
    kelvollinen_salasana = False
if onko_kelvollinen == True and kelvollinen_salasana == True:
    print("Pääsy sallittu.")
elif onko_kelvollinen == True and kelvollinen_salasana == False:
    print("Syötit käyttäjätunnuksen oikein mutta salasana meni väärin.")
elif onko_kelvollinen == False and kelvollinen_salasana == False and onko_kelvollinen == False and kelvollinen_salasana == True:
    print("Käytäjätunnus väärin.")

#Tehtävä 7
```


![image](https://github.com/user-attachments/assets/71eed049-59f9-481b-8d5a-7d232192a921)