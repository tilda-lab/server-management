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

#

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

Muutokset tallentuivat onnistuneesti GitHubin repositorioon.

<img width="2564" height="470" alt="2026-12-08 at 22 31 42" src="https://github.com/user-attachments/assets/e29394fc-44f2-45c2-b1aa-0bf0100222a9" />

#

c) Doh! Tee tyhmä muutos gittiin, älä tee commit:tia. Tuhoa huonot muutokset ‘git reset --hard’.

Muokkasin README-tiedostoa lisäämällä tekstin "OH NO, this is a big mistake to edit this file" Tämän jälkeen tarkistin repositorion tilan git status-komennolla ja lisäksi poistin tehdyt muutokset käyttämällä `git reset --hard`

```Bash
nano README.md
cat README.md
git status
git diff # muutokset viimeisimmän commitin jälkeen
git reset --hard
```

<img width="999" height="443" alt="2026-12-08 at 22 38 14" src="https://github.com/user-attachments/assets/c9ff8823-484b-433e-898f-dcb54be64bfe" />

<img width="1007" height="228" alt="2026-12-08 at 22 39 19" src="https://github.com/user-attachments/assets/1911f1b5-a278-4749-9236-dceb29689fa4" />

#

d) Tukki. Gitin loki ja käyttäjätiedot.

Tarkastelin repositorion commit-historiaa komennoilla `git log` ja `git log --oneline`.Lokista näkee commitien tunnisteet, tekijätiedot, päivämäärät ja commit viestit. 

Kokeilin myös komentoa `git show`. Tämä näyttää tiedostoista poistetut ja lisätyt rivit.

Tarkistin Gitin käyttäjätiedot `git config user.name` ja `git config user.mail` Tiedoissa näkyi henkilökohtainen sähköpostiosoitteeni ja vaihdoin sen tilalle GitHubin yksityisen no-reply-osoitteen komennolla git config --global user.email "no-reply-sähköpostiosoite".

<img width="1156" height="345" alt="2026-12-09 at 8 13 56" src="https://github.com/user-attachments/assets/b4d37a54-22be-4616-a48e-7270c42e60a6" />

<img width="1243" height="64" alt="2026-12-09 at 8 21 03" src="https://github.com/user-attachments/assets/4ccaaffe-78e6-4c6d-8c6b-2f0e3583fdc4" />

Tarkistin asetukset muutoksen jäkeen. Uusi asetus vaikuttaa tuleviin committeihin, mutta ei muuta jo aiemmin tehtyjen committien tekijätietoja.

#

e) Gitanbile. Ansible-projektin lisääminen versionhallintaan

2026-12-09 start 08:40 / MacBook Pro (Apple M3 Pro) / macOS Tahoe version 26.6.1

Lisäsin Ansible-projektin Git-versionhallintaa valmistella git-repositorion ja lisäämällä koko projektin uuteen repositorioon.

```Bash
git init
git add --all
git status
```

<img width="1207" height="381" alt="2026-12-09 at 8 44 50" src="https://github.com/user-attachments/assets/018dc792-399b-4e17-99d9-c326a016730b" />


Seuraavksi tein projektiin pienen muutoksen poistamalla curl-paketin. Tämän jälkeen ajoin Ansible-playbookin ja tarkistin toimivuuden. Lopuksi tallensin muutokset Git-varastoon `git commit` komennolla.

<img width="1290" height="255" alt="2026-12-09 at 8 57 16" src="https://github.com/user-attachments/assets/8ef17da1-e265-469f-9d0c-c4b53347b72f" />



#

Tehtävissä käytin OpenAI:n ChatGPT-tekoälyä teknisten käsitteiden selventämiseen. Lisäksi käytin tekoälyä kielenhuoltoon. Työn toteutus, komentojen suorittaminen ja tulosten todentaminen on tehty itse.

#

Lähteet:

Git User Manual. Luettavissa: https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F Luettu 8.12.












