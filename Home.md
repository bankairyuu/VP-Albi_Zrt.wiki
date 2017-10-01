# Főbb modulok, célok:
- CRUD Feladatok menedzselésére
- - Takarítás hozzárendelése személyhez
- - - Szemét kezelés
- - - Közös helységek kezelése
- - - Mosogatás
- - Bevásárlási feladat/kérés hozzárendelése személyhez
- - Ütemezett közös takarítások
- CRUD Személyek menedzselésére
- CRUD Költségek menedzselésére
- - Albérleti díj felvitele és listázása
- - Közös kiadások díjainak CRUD
- - Rezsi díjak CRUD
- Facebook bejegyzés
- Köremail (?)

***********************************************************

## Költségek tulajdonságai:
Ki tartozik kinek, mennyivel
- kirótt költség
- megosztott költség

- albérleti szint (Ha fizettél valamit, akkor az a következő albérleti tartozásodból arányosan levonódik, másoknál megjelenik)
- személyek közötti szint (akik között kiíródik, azok között eloszlik)

## Feladatok tulajdonságai
Megadott személy megadott személy(ek)nek ticketet hoz létre, mely rendelkezik névvel, leírással, határidővel, lehetőséggel, hogy a kiíró személy is részt vesz, melyet a feladatot végrehajtó személyek először is elfogadnak/feltételesen elfogadnak (+megjegyzés)/visszautasítanak (+megjegyzés), majd a feladat elvégzése után a bennefoglalt személyek késznek jelölik.
A rendszer által automatikusan, időközönkét generált ticketek open issueként jelennek meg, vagyis aki jelentkezik rá, ahhoz assignolódik automatikusan.

## Személyek tulajdonságai
- Személy neve
- Személy telefonszáma
- Személy bankszámlaszáma
- Személy user/password
- Személy e-mail
- Személy nickname