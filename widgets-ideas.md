# What widgets could be implemented in searx?

**feel free to update the list!**

my idea is implementing a widget system to parse search strings and display special results if possible.
They would run while every search-query, and check if the query is as formated to do 
subsequent calculations. furthermore, a widget can be forced like any other engine or language. My Idea is using: `[widget name] searchstring` to force a widget.

### geodata parser

* `15°15.52'N 45°12.13'E`
* `+12.548621 -5.144825`
* `12.548621 N 5.144825 W`
* `JN67VU`
* `AL45dw89ab18ad`

parse geodata strings and display converted results + map as widget

**Idea**: rewrite [PHP-GeoPositionClass](https://github.com/pointhi/PHP-GeoPositionClass) to python, to become a powerful geodata parser, which can also work with 'not full correct' strings

### calculator

* `5+6`
* `10*20/5`
* `5*(2-6)`
* `sin 5 * 13`
* `e^(-5)`

parse simple calculations and display result

http://gamma.sympy.org/

http://blog.erezsh.com/how-to-write-a-calculator-in-70-python-lines-by-writing-a-recursive-descent-parser/

### weatherdata

* `weather in london`
* `weather vienna`
* `paris weather`
* ...using locale to understand local words which mean the same as weather

display weatherdata of a specific place

http://openweathermap.org/api

### currency converter

* `12 Euro in USD`
* `15€ to $`
* `what are 10 USD in Euro`

check if anyone would convert one currency into another, and display new currency

http://www.freecurrencyconverterapi.com/

### qr-code generator

* `qr-code of asdf`
* `[qr-code] http://searx.0x2a.tk`

convert a string into a qr-code

https://pypi.python.org/pypi/qrcode

### isbn-parser

* `978-1848549579`
* `[isbn] 1848549571`

parse isbn and display book-result (probably amazon link,...)

### wikipedia-header

if result match good with wikipedia result, display start-text of wikipedia text,....

### games

* `snake`
* `tetris`

if anyone search for a specific game like snake or tetris, the game appear as widget which can be play instant

### calendar

* `12 June`
* `29 Nov. 2015`

* show calender which show the typed date

### chemistry

* `H2O`
* `O2+H2=H2O`

http://www.wolframalpha.com/

### whois 

* `searx.tk`
* `1.1.1.1`

https://en.wikipedia.org/wiki/Whois

https://code.google.com/p/pywhois/
https://pypi.python.org/pypi/ipwhois

### satelite/planets

http://rhodesmill.org/pyephem/index.html