x) Lue ja tiivistä. 

Chacon and Straub 2014: Pro Git, 2ed: 1.3 Getting Started - What is Git?
- Git on hajautettu versionhallintajärjestelmä (distributed version control system)
- Se mahdollistaa projektien hallinnan sekä muutosten seuraamisen
- Toimii paikallisesti omalla koneella, commit tallentaa projektin sen hetkisen tilan ja komento push siirtää muutokset etävarastoon

#

x) Gitin käyttö on lähinnä 'git add --all && git commit; git pull && git push'. Selitä tuon komennon jokainen osa. Käytä apuna itse valitsemiasi lähteitä ja viittaa niihin.

`git add --all`

 - Lisää kaikki muutokset sekä poistettujen toedostojen tiedot staging-alueelle ja valmistelee muutokset committia varten

`git commit`

- Tallentaa muutokset git-repositorioon ja luo uuden version projektista
- Commitille annetaan yleensä kuvaava lisäteksti `git commit -m "Update README"`

`git pull`

- Hakee muutokset etävarastosta ja yhdistää ne paikalliseen repositorioon
- Jos paikalliset ja etävaraston muutokset ovat ristiriidassa, voi syntyä ristiriita merge confict

`git push`

- siirtää paikalliset commitit etävarastoon esimerkiksi GitHubiin
- Mahdollistaa muutosten jakamisen muille projektin jäsenille

`&&` tarkoittaa että seuraava komento suoritetaan vain jos edellinen onnistui

`;`tarkoittaa että seuraava komento suoritetaan tuloksesta riippumatta

Lähteet:

https://git-scm.com/docs/git-add?utm_source=chatgpt.com
https://git-scm.com/docs/git-commit?utm_source=chatgpt.com
https://git-scm.com/docs/git-pull?utm_source=chatgpt.com
https://git-scm.com/docs/git-push.html?utm_source=chatgpt.com

#

a) Online. Uusi varasto GitHubiin.

`21:58` Tein uuden repositorion GitHubiin.

<img width="1862" height="362" alt="2026-12-08 at 21 58 37" src="https://github.com/user-attachments/assets/ad6ff575-4892-4cc6-9f5e-782a0aa30818" />

b) Dolly. Kloonaa edellisessä kohdassa tehty uusi varasto itsellesi, tee muutoksia omalla koneella, puske ne palvelimelle, ja näytä, että ne ilmestyvät weppiliittymään.

`22:13` Kloonasin repositorion omalle koneelle.

 ```Bash
git clone # kloonaa varaston paikalliselle koneelle
git status # tarkistaa repositorion tilan paikallisella koneella
```

<img width="1032" height="139" alt="2026-12-08 at 22 13 18" src="https://github.com/user-attachments/assets/0fded386-001e-4864-87ee-290824916f33" />

`22:23` Lisäsin paikalliseen repositorioon uuden tiedoston.

```Bash
touch sunshine.md # uusi tiedosto
nano sunshine.md # tiedoston muokkaus
cat sunshine.md # tiedoston sisällön tarkistaminen
git status # reposition tilan tarkistaminen
```

<img width="1102" height="288" alt="2026-12-08 at 22 23 07" src="https://github.com/user-attachments/assets/39a8ea4f-ce47-4e0b-9b78-01776870db0a" />

```Bash 
git add .
git commit -m "Added a new file"
git push
```




#

Tehtävissä käytin OpenAI:n ChatGPT-tekoälyä teknisten käsitteiden selventämiseen. Lisäksi käytin tekoälyä kielenhuoltoon. Työn toteutus, komentojen suorittaminen ja tulosten todentaminen on tehty itse.

#

Lähteet:













