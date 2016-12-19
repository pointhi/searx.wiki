Question: How to detect questions, and how to answer them.

**feel free to improve that idea**

## General problems

* detection of important parts inside query
  * question indicator (how much, where, what)
  * important words (equation, location, physical object)
  * space != word separating (New York, fuel station)
  * detect split words (```from```, ```are in```) which seperating 

* if the system become more intelligent, it requires more power/time
  * limit to specific subset of qestions, type how questions are detected, only english?
  * question inicator (if the word ```qr``` or ```qr-code``` isn't in the query, nothing in this way is required)

* spell-correction
  * don't be limited by simple spelling errors

## Databases

### Freebase.com

http://www.freebase.com

https://www.freebase.com/query

### wikidata.org

www.wikidata.org

https://tools.wmflabs.org/autolist/autolist1.html?

### Openstreetmap.org

www.openstreetmap.org

http://overpass-turbo.eu

## Litarature

### Courses

https://www.youtube.com/watch?v=DAHZPL6voc4

### Existing Frameworks, Systems

#### Chat80 (natural language system base in the domain of world geography)

http://www.nltk.org/howto/chat80.html

https://web.archive.org/web/20081208003157/http://acl.ldc.upenn.edu/J/J82/J82-3002.pdf

http://www.nltk.org/_modules/nltk/sem/chat80.html

#### rasa NLU

https://github.com/golastmile/rasa_nlu

#### NLmaps

https://github.com/carhaas/overpass-nlmaps

http://nlmaps.cl.uni-heidelberg.de/

#### AIML (Artificial Intelligence Markup Language)

http://www.alicebot.org/aiml.html

http://pyaiml.sourceforge.net/

https://stackoverflow.com/questions/15996951/aiml-for-intelligent-answering-engine

#### NLTK (Natural Language Toolkit)

http://www.nltk.org/

http://www.nltk.org/api/nltk.sem.html#module-nltk.sem

#### NLPY (Natural Language Processing on Python)

https://pypi.python.org/pypi/nlpy/0.0.1

http://nlpy.org/

#### quepy (A framework to convert natural language to database queries.)

https://pypi.python.org/pypi/quepy/0.2

http://quepy.readthedocs.org/en/latest/tutorial.html

http://quepy.machinalis.com/

#### MontyLingua (A Free, Commonsense-Enriched Natural Language Understander for English)

https://pypi.python.org/pypi/MontyLingua/2.1

https://en.wikipedia.org/wiki/MontyLingua

#### ProjetPP (Question answering framework)

http://projetpp.github.io/

https://github.com/ProjetPP

#### PYKE (knowledge-based inference engine)

http://pyke.sourceforge.net/index.html

#### spaCy : Industrial-strength NLP

http://honnibal.github.io/spaCy/

https://news.ycombinator.com/item?id=8942783

#### Other

https://github.com/bwbaugh/causeofwhy

http://www.qanus.com/

http://rtw.ml.cmu.edu/rtw/

http://text-processing.com/

http://sourceforge.net/projects/openephyra/

### Wikipedia

https://en.wikipedia.org/wiki/Natural_language_user_interface

https://en.wikipedia.org/wiki/Question_answering

https://en.wikipedia.org/wiki/Named-entity_recognition

https://en.wikipedia.org/wiki/Knowledge_base

https://en.wikipedia.org/wiki/Information_retrieval

https://en.wikipedia.org/wiki/Information_extraction

https://en.wikipedia.org/wiki/Discourse_analysis

https://en.wikipedia.org/wiki/Document_classification

https://en.wikipedia.org/wiki/Text_linguistics

https://en.wikipedia.org/wiki/Semantics

https://en.wikipedia.org/wiki/Morphology_%28linguistics%29



## Example-Questions

### How much fuel stations are in New York?

other example-questions:

* ```Berlin```
* ```what is the distance between New York and Vienna```
* ```where is the next fuel-station```

Ideas, problems:

* Answer can be provided by OverpassApi (Like wizzard inside [overpass turbo](http://overpass-turbo.eu/)
* Detection of Physical objects (```fuel station```) and locations (```New York```)

### What is the differential equation of 5x² + 10x+5 = 12 ?

other example-questions:

* ```5x + 10 = 12```
* ```please solve 15x + 1 = x*5```

Ideas, problems:

* Answer can be provided by sympy
* Detection of Math Equations (```5x² + 10x+5 = 12```)
* Detection of what math solving is wanted (```differential equation```)