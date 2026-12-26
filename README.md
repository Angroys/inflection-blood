# inflection-blood: a port of the Python library inflection in Blood

inflection-blood is an independent port of part of the Python library [inflection](https://github.com/jpvanhal/inflection) 0.6.1 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: plurals, CamelCase, snake_case, titles and slugs, as in Ruby on Rails. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/text.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

All functions of the library

**Limits:** ASCII text without line breaks, except in `parameterize` and `transliterate`, which use Python's own `unicodedata` for accents. The separator of `parameterize` is at most one sign.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/inflection-blood.git
cd inflection-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("inflection")
```

## Tests

4 tests in Blood, and 9043 cases with the same result as the original. The port refused 439 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Pluralize 444 words | 8.33 | 1.05 | 7.9 times faster |
| Singularize 444 words | 10.8 | 1.1 | 9.8 times faster |
| Turn 360 names into snake_case | 1.91 | 0.754 | 2.5 times faster |
| Turn 360 names into CamelCase | 0.677 | 0.737 | about the same |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can inflection-blood replace the Python library inflection?

Only for the part it covers: All functions of the library. ASCII text without line breaks, except in `parameterize` and `transliterate`, which use Python's own `unicodedata` for accents. The separator of `parameterize` is at most one sign. For input it does not cover it stops with an error. You build it yourself, and importing inflection still loads the original.

### Is inflection-blood faster than inflection?

In the main task (Pluralize 444 words) this project measured 8.33 ms for the original and 1.05 ms for the Blood version, which is 7.9 times faster. No measured task was slower.

### Does inflection-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
