# Blog AIXP

Český blog na [aixp.cz/blog](https://aixp.cz/blog/) používá Jekyll a [Mediumish](https://github.com/codebygina/mediumish-theme-jekyll/tree/6ba0f486aab8a53486bb9fa7c5722b61f7d8e069). Šablonu jsme přizpůsobili pro češtinu a pro vizuální styl AIXP. Licence převzaté šablony a Bootstrapu jsou v `LICENSE.txt` a `LICENSE-bootstrap.txt`.

GitHub Pages sestavuje kořen větve `main`. Projektová stránka dědí doménu `aixp.cz` z webu organizace a používá `baseurl: /blog`.

Články jsou v `_posts/` jako `RRRR-MM-DD-slug.md`. Titulní obrázky patří do `assets/images/<slug>/`. Příspěvek nastavuje `title`, `author`, `description`, `image`, `image_alt` a případně `image_credit`. `featured: true` označí příspěvek pro zvýrazněnou kartu na titulce. Pokud jich je více, zobrazí se jako zvýrazněný nejnovější z nich.

Denní souhrn označte v hlavičce článku pomocí `tags: ["Denní přehled"]`. Stránka `/blog/denni-souhrny/` vybírá články podle tohoto tagu.

Lokální náhled na `/blog/` spustíte pomocí `bundle install` a `bundle exec jekyll serve`.
