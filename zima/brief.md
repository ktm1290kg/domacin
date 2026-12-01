# Zima 2026/27: test četiri artikla (Domaćin)

Odluka (1. 12. 2026): testiramo 1, 2, 5, 6. Oglasi idu na KP i svaki oglas ima link ka strani sa UTM oznakom, da merimo.
Stari test (9 strana, nov. 2026): PostHog je zabeležio ukupno 8 poseta i 0 klikova. Oglasi nisu vodili na strane.

## Brief artikala (korak 0 iz Predator Lab nabavke)

| # | Artikal | Varijanta za SKU | Napon | Ključno (★) | Uporedna cena u regionu (izvor) |
|---|---|---|---|---|---|
| 1 | Električna punilica za kobasice | vertikalna, inox, 10 L (i 15 L za poređenje) | 220 V, EU utikač | zapremina, broj nastavaka (16/22/32/38 mm), motor W, nožna pedala | nema cene za Srbiju; ručna 10 L u DE 273 € (wasserman.eu) |
| 2 | Električna mašina za mlevenje mesa | br. 22 ili 32, profesionalna (ne kućna) | 220 V | kg/h, W, inox glava, rikverc | kućne br. 22: Gorenje MG 2202 XE od 11.290 din, Porkert 22 12.199 din (eponuda) → kućni segment je pretrpan, ciljamo samo profesionalnu |
| 5 | Dizel grejač | 5–8 kW, kućište sve-u-jednom | 12 V + 220 V | snaga, rezervoar L, daljinski/app, potrošnja L/h | 5–8 kW 12/220 V: 109,99 € u Litvaniji (mastercity.lt) |
| 6 | Hidraulični cepač drva | vertikalni ili horizontalni, 8 t, monofazni | 230 V (ne 400 V) | sila t, dužina cepanice cm, motor W | Scheppach HL810 8 t: 514,99 € (merkur.si); Garden Master 14 t: 159.989 din (eKupi) |

Prazno = pitati. Prodajne cene u Srbiji još nisu određene; određuju se posle provere marže (korak 0b: prag 30 % neto).

## UTM za KP oglase
`https://ktm1290kg.github.io/domacin/<slug>/?utm_source=kp&utm_medium=oglas&utm_campaign=zima26&utm_content=<slug>`
lab.js već čita utm_* i šalje ih uz narudžbinu i u PostHog.
