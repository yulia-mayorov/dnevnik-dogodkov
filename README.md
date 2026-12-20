# Dnevnik dogodkov – vaja A: Beri, zaženi, spremeni

Repozitorij za vajo A pri predmetu **Spletno programiranje (SP)**, Alma Mater Europaea, 2026/27. Aplikacija je ista kot v predavanjih, le da so v `script.js` **tri napake**.

Vse delate v brskalniku: na GitHubu (spletni vmesnik) in v DevTools (F12). Ničesar ni treba nameščati.

## 1. Pripravite svojo kopijo

1. Prijavite se v GitHub in zgoraj desno kliknite **Fork** > **Create fork**. Repozitorij je zdaj na vašem računu.
2. V svojem repozitoriju: **Settings > Pages**, Source: *Deploy from a branch*, Branch: `main`, mapa `/ (root)`, **Save**.
3. Po minuti ali dveh je aplikacija na naslovu `https://<vaše-uporabniško-ime>.github.io/dnevnik-dogodkov/`. Odprite jo v Chromu in pritisnite F12.

Datoteko urejate tako, da jo na GitHubu odprete in kliknete ikono svinčnika. Ko končate, spodaj napišete sporočilo in kliknete **Commit changes**. Vsak commit je ena shranjena sprememba. Objavljena stran se posodobi v minuti ali dveh.

## 2. Najdite in popravite tri napake

| Napaka | Kaj opazite |
| --- | --- |
| 1 | Seznam se ne prikaže, v Console je rdeče sporočilo. |
| 2 | Dodate dogodek in osvežite stran (F5): dogodka ni več, v Console je napaka. Poglejte tudi Application > Local storage. |
| 3 | Dogodki niso urejeni po datumu, čeprav bi morali biti. |

Vsako napako popravite v **svojem commitu**. Sporočilo pove, kaj ste popravili, na primer »Popravi selektor seznama«.

Pomagajo vam: sporočilo v Console (klik na ime datoteke in vrstico), prelomna točka v Sources, Application > Local storage in komentarji v kodi. AI smete uporabiti, vendar morate vsak popravek razumeti in razložiti.

## 3. Dodajte polje »lokacija«

Dogodek naj ima poleg naziva in datuma tudi lokacijo (na primer »Maribor« ali »spletno«):

- polje z oznako `label` v obrazcu (`index.html`),
- lokacija se shrani skupaj z dogodkom (`script.js`),
- lokacija se izpiše v seznamu.

Preverite: dodate dogodek z lokacijo, osvežite stran, lokacija ostane.

## 4. Zapišite, kaj ste naredili

Tukaj v README (ikona svinčnika) izpolnite tabelo:

| Napaka | Vzrok | Popravek | Kako sem preverila1. Проверка отображения списка (Napaka 1)
Нажми F12 на клавиатуре.

Перейди во вкладку Console.

Добавь событие через форму на сайте.

Убедись, что событие появилось в списке, счётчик Dogodki увеличился и в консоли нет красных ошибок, связанных с приложением.

Если всё работает, первая ошибка исправлена. |
| --- | --- | --- | --- |
| 1. Seznam se ne prikaže, v konzoli je napaka. | Napačen selektor `.seznam`, saj ima element v HTML-ju ID in ne razreda. | `.seznam` sem zamenjala z `#seznam`. | Preverila sem, ali se seznam dogodkov pravilno prikaže in ali v konzoli ni več napake. |
| 2. Po osvežitvi strani (F5) dogodek izgine. | Podatki so bili shranjeni v localStorage brez pretvorbe v JSON. | Uporabila sem `JSON.stringify(dogodki)`. | Dodala sem dogodek, osvežila stran in preverila, ali je dogodek ostal shranjen. Preverila sem tudi Application > Local Storage |
| 3. Dogodki niso urejeni po datumu. | Dogodki so bili razvrščeni po nazivu namesto po datumu. | `a.naziv` in `b.naziv` sem zamenjala z `a.datum` in `b.datum`. | Dodala sem dogodke z različnimi datumi in preverila, ali so razvrščeni od najzgodnejšega do najpoznejšega.  |

## Dnevnik rabe AI

- Datum: 18. 12. 2026 in 20. 12. 2026
- Orodje: ChatGPT-6.2
- Povzetek poziva: ChatGPT sem prosila za pomoč pri iskanju napak v kodi, razumevanju njihovih vzrokov in pravilnem odpravljanju napak. Uporabila sem ga tudi za prevajanje v slovenščino ter preverjanje slovnične pravilnosti in ustrezne zgradbe stavkov.
- Kaj sem prevzela: Predlagane popravke vseh treh napak, razlage njihovih vzrokov in jezikovne popravke dokumentacije.
- Kako sem preverila: Dodala sem dogodke in preverila njihov prikaz, konzolo brskalnika, shranjevanje podatkov v Local Storage, ohranitev dogodkov po osvežitvi strani (F5) in pravilno razvrščanje dogodkov po datumu.

## 5. Oddaja

V Moodle (naloga »Vaja A«) do **23:59 na dan vaje** oddate povezavo do svojega repozitorija (`https://github.com/<vaše-uporabniško-ime>/dnevnik-dogodkov`). Upošteva se tudi prepozna oddaja. Oddana vaja prinese +0,25 k končni oceni.

Kdor GitHuba res ne more uporabljati, odda ZIP s popravljenimi datotekami in izpolnjeno tabelo.

## Licenca

MIT – glejte `LICENSE`.
