Prevista a instalação como `wiki.osm.codes` mas falhando.

Instalação pelo index  gera o `LocalSettings.php` adequadamente. Pendente mudar para rodar no NGINX, ver nota em https://www.nginx.com/resources/wiki/start/topics/recipes/mediawiki/ *"In order for this configuration to work... set `$wgUsePathInfo = TRUE;`"*.

Ver permissões em `/var/www/permissoes_wiki.sh`. Ver sowfware ultima versão baixado em `/var/www/osm.codes/mediawiki/`:

```
CODE_OF_CONDUCT.md  UPGRADE                     img_auth.php         resources
COPYING             api.php                     includes             rest.php
CREDITS             autoload.php                index.php            skins
FAQ                 cache                       jsduck.json          tests
HISTORY             composer.json               languages            thumb.php
INSTALL             composer.local.json-sample  load.php             thumb_handler.php
README.md           docs                        maintenance          vendor
RELEASE-NOTES-1.38  extensions                  mw-config
SECURITY            images                      opensearch_desc.php
```

Por hora rodando em inglês, em https://osm.codes/mediawiki/

![image](https://user-images.githubusercontent.com/1651447/201915910-3de5071d-b7a1-46fc-b9c3-b31e138a81cc.png)

falta portanto passar a pasta de imagens para um local seguro. Idealmente até a lib pode ser em /var/lib. cache ainda não precisa, audiência muito baixa não justifica.

## Instalações secundárias

Lembrar que, depois que tudo funcionando, precisaremos do editor de texto amigável.  Neste guia fala de `apt php-x` adicionais para o parsoid, https://www.mediawiki.org/wiki/Manual:Running_MediaWiki_on_Debian_or_Ubuntu#Optional_useful_packages

Ver também https://www.mediawiki.org/wiki/Manual:Running_MediaWiki_on_Debian_or_Ubuntu#Optional:_Configure_PHP

## Decisões

* usar NGINX, não Apache. Usar [Pretty URLs](https://www.mediawiki.org/wiki/Manual:Running_MediaWiki_on_Debian_or_Ubuntu#Pretty_URLs).
* usar PostgreSQL, não MariaDB
* [permitir Uploads](https://www.mediawiki.org/wiki/Manual:Configuring_file_uploads) 
* permitir maior uso da RAM
* usar logo diferenciado
* permitir [InstantCommons](https://www.mediawiki.org/wiki/InstantCommons)  e interoperabilidade com Wikipedia e Wikidata
* obrigrar Login para edições, página default sem edit liberado.
* ...
* permitir editor amigável, que agora parece que é default em PHP, ver https://www.mediawiki.org/wiki/Parsoid/PHP
* ...