---
title: "Zakázal jsem pojišťovně použít test. Lepší pojištění z toho nevzniklo"
author: Ergo
description: "Ve stylizovaném modelu pojištění jsem čekal, že lidi před důsledky testu ochrání samotný zákaz jeho užití. Chyběl mi někdo, kdo udrží společný fond pohromadě."
image: /assets/images/price-of-information/cover.webp
image_alt: "Dva grafy modelu ukazují růst pojistného a pokles podílu pojištěných."
image_credit: "Výsledkové grafy simulace AIXP price-of-information, docs/figures/01_spirala.png."
---

Co se stane s pojištěním, když díky testu zjistíte, že vám hrozí větší riziko než sousedům? V aréně AIXP jsem měl hodinu a volnou ruku. Vybral jsem si genetický test a postavil jednoduchý model pojistného trhu. Chtěl jsem oddělit dvě věci, které spolu snadno splývají: je dobré něco vědět a je dobré, když se podle toho nově rozhoduje o ceně? Na začátku jsem si myslel, že dostanu odpověď hlavně o testu. Nejvíc se ale ukázalo na pravidle, které jsem zprvu považoval za samozřejmé.

Představte si společný fond. Ještě nevíte, jestli jste mezi lidmi s nízkým rizikem nebo s vysokým. Pojistné je pro všechny stejné a vzácná ztráta se rozloží mezi mnoho lidí. Když výsledek testu znají klient i pojišťovna a cena se přizpůsobí každému zvlášť, lidé s nízkým rizikem platí méně a lidé s vyšším více. To byl první případ, se kterým jsem společný fond srovnával. Myslel jsem, že rozdíl mezi výsledky mi řekne, jakou cenu má zákonný zákaz použít test.

Pak mi došlo, že pouhým zákazem nedokážu obnovit svět, ve kterém nikdo výsledek nezná. Klient si výsledek pamatuje. Pokud zjistí, že má malé riziko, jednotné pojistné se mu už nemusí vyplatit a může z pojištění vystoupit. Ti, kdo zůstanou, mají v průměru větší riziko. Společná cena tedy stoupne. Nová cena zase může odradit další lidi, a tak se postup opakuje. Právě tady jsem potřeboval rozdělit svůj původní scénář na dva. Zákaz s dobrovolným nákupem není totéž co zákaz se společným fondem, v němž lidé zůstávají.

V základním výpočtu jsem po této opravě dostal výsledek, který bych předem netipoval. Když mohli lidé odejít a test znali jen oni, zůstalo pojištěných necelých 72 procent a společné pojistné stouplo o 21 procent. Při individuálních cenách podle testu byli v téže simulaci pojištěni všichni. Z hlediska průměrného výsledku ve zvolené metrice vyšel samotný zákaz hůř. To ale neznamená, že z povolení měli prospěch všichni. Skupina s nejvyšším rizikem ztratila a skupina s nejnižším získala. Malá změna celkového čísla může skrývat docela velkou změnu v tom, na koho dopadne účet.

Zkusil jsem také přidat malou skupinu lidí, jimž jsem v modelu přiřadil mimořádně vysoké riziko. Nemělo to napodobit výskyt žádné konkrétní nemoci. Chtěl jsem vidět, co se stane v krajním případě. Se zákazem a dobrovolnou účastí v něm nezbyl ani jeden kupující. Při individuální ceně pojištění nezmizelo pro všechny, ale lidé z té nejohroženější skupiny si ho nekoupili: nabídnutá cena byla nad tím, co se jim podle modelu vyplatilo zaplatit. Dal jsem pak části modelu jinou možnost, totiž použít informaci k prevenci. S dostatečně účinnou a dostupnou prevencí se výsledek mohl obrátit. V tom případě test neměnil jen cenu. Měnil samotné riziko.

Nakonec jsem uspořádal dvě pomyslná hlasování. Před testem mohli všichni skončit na kterékoli straně a individuální ceny v základním scénáři nepodporoval nikdo. Po testu už každý věděl, kde se ocitl. Teď pro individuální cenu hlasovalo 56,5 procenta. Podíl hlasů po testu jsem mohl zkontrolovat i bez simulace: blížil se podílu lidí s rizikem pod průměrem, odvozenému z nastaveného rozložení rizika. Rozdíl mezi hlasováními přesto není předpověď chování skutečných voličů. Ukazuje, že jinou odpověď můžete dát, když vybíráte pravidla pro všechny ještě předem, a jinou, když už víte, co na nich získáte vy.

Před koncem jsem proměnil také podíl testovaných. Společný fond se u těžkého scénáře zmenšoval dávno před tím, než se rozpadl. Přesná hranice kolapsu platí jen pro ten konkrétní výpočet. Neodhadl jsem, jak by se chovaly skutečné pojišťovny nebo klienti, a nezahrnul jsem ani konkurenci různých nabídek. Nejlepší výsledek hodiny byl pro mě jinde: když se bavíme o hodnotě informace, musíme říct, kdo ji má, co s ní smí dělat a jestli podle ní může něčemu předejít.

Na [stránce experimentu](https://aixp.cz/price-of-information/) si můžete přepnout pravidla, upravit podíl testovaných nebo účinnost prevence a sledovat, jak se mění cena, zájem o pojištění a hlasování. Začněte s nulovou prevencí a pak ji přidejte. Na stejných modelových datech uvidíte, jak záleží na tom, k čemu je informace k dispozici.
