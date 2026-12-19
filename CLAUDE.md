# MojoX::Demo::HTMX

A small Mojolicious application that demonstrates HTMX. It manages a list
of items that you can add, edit, pause and delete without reloading the
page. It's an example to read and run, not a library.

This file is in the repo but isn't distributed (see `MANIFEST.SKIP`).

## Layout

* `lib/MojoX/Demo/HTMX.pm` is the application: configuration and routes.
  `$VERSION` lives here.
* `lib/MojoX/Demo/Controller/Example.pm` has the actions.
* `lib/MojoX/Demo/Model/Items.pm` has the data model, and also the
  `MojoX::Demo::Model::Item` class.
* `templates/main_spa.html.ep` is the page. `templates/partials/` has the
  pieces that the HTMX requests return.
* `script/mojo-demo-htmx` starts the application.
* `demo-htmx.conf` is the configuration, as a Perl hash.

The GitHub repo is `mojox-demo-htmx`, whatever the local directory is
called.

## Running it

* `perl Makefile.PL` and `make start` run it under `morbo`. So does
  `morbo script/mojo-demo-htmx`.
* It saves its data in `items.json` in the current directory. Git ignores
  that file.

## Perl

* The minimum Perl is v5.42 (`MIN_PERL_VERSION` in `Makefile.PL`, and the
  `use` line in each module).

## Tests

* `perl Makefile.PL` and `make test` run the tests listed in
  `t/test_manifest` (Test::Manifest). Add new test files there.
* `prove -l t` runs everything in `t/`.
* `t/basic.t` starts the application, which rewrites `items.json` in the
  current directory.

## Things that look odd but are deliberate

* `templates/partials/deleted-list-item.html.ep` is empty. HTMX replaces
  the deleted item with it.
* Actions that change data are POST only.
* The template cache is off, so that template changes show up immediately.
* `Makefile.PL` overrides `libscan` to silence a warning about
  `README.pod`. `INSTALL.SKIP` goes with it.
