![Datoso](https://github.com/laromicas/datoso/blob/master/bearlogo.png?raw=true)

# Datoso Seed WHDLoad

[Datoso](https://github.com/laromicas/datoso) is a Python command line tool that downloads DAT files and organizes
them into a [ROMVault](https://www.romvault.com/)-compatible DatRoot.
This seed adds the WHDLoad DATs for the Commodore Amiga.

> **Work in progress:** 1.3.0 is on PyPI, but there will be no new releases until it is finished. Its source has not
> been updated since 2008, and `datoso import` can't recognize its DATs yet.

## What it fetches

The ClrMamePro DATs published at [armaxweb.free.fr](http://armaxweb.free.fr/) (Demos, Games, Games New, Games Old and
Magazines), processed into `Computer/Commodore/Amiga/WHDLoad/<set>`.

## Installation

Requires Python 3.11+. Use pip (a virtual environment is recommended):

```bash
pip install datoso-seed-whdload
```

## Usage

```bash
datoso whdload --fetch --process   # or -f -p
datoso whdload -h                  # every option
```

See [Datoso](https://github.com/laromicas/datoso) for configuration and the other commands.

## TODO

- A real `rules.py` rule (`author "ARMAX"`, names `Commodore Amiga - WHDLoad - <set>`)
- A maintained source
- Tests

## Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.
Please make sure to update tests as appropriate.

## License

[MIT](https://choosealicense.com/licenses/mit/)
