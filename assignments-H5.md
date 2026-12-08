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

#











