# Welcome to the Mojo::Gateway documentation!

Mojo::Gateway is a config-file driven edge proxy for cloud environments.  This wiki is a documentation source and will offer some recipes (WIP) for various usages.

## Config File Documentation

The default config file `gateway.json` is a JSON-based text file with embedded perl.  See this link for more explanation of this format: [JSONConfig Format](https://docs.mojolicious.org/Mojolicious/Plugin/JSONConfig).  Borrowing this format from standard Mojolicious config file formats, allows Mojo::Gateway to allow injection of ENV VAR and other perl expressions to the configuration at app bootstrap.  Other than that its just JSON and follows all requirements of JSON formatted data structures.

You can provide your own config file (name it `private.json` since thats already in the `.gitignore`) at bootstrap with using the Mojolicious `MOJO_CONFIG` ENV VAR set to the name of the config file you want to use (e.g `MOJO_CONFIG=private.json`).  That file would could be injected into the Docker container presumably hosting this service or could simply be included at the root level of the project (e.g. 'private.json' file).

### Top Level Fields

WIP

### Routing Section Fields

WIP

### Cookbook and Recipes

