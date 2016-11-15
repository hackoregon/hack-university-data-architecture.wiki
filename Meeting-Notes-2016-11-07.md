# Alien Formats (Ward Cunningham: alien.fed.wiki)

People try to put data into data sets with some sort of structure, but they don't always succeed.  By the time you get it, it's not always clear what the intention was.

Start beneath the intended semantics

- lines of csv
- objects of json (arbitrarily nested)
- tokens of markup

Find and tally the expected elements

- fields of csv
- nesting of json
- usage of markup

Investigate everything unexpected

- unexpected fields
- improper nesting
- bazaar use of markup


Wanted to talk about three different things I've done:

1. Everyday things I do that I'm surprised others don't do
2. System for crawling through 20MM webpages quickly (scary for people that don't like regular expressions)
3. Stuff I'm currently doing for New Relic (lots of sources of truth, none of them match)

## Command Line

Are disk blocks missing?

```sh
ls -l unknown
wc -c unknown
```

Are there lines?  What kind of lines?

```sh
od -c unknown | less
```

Are there multi-byte characters?

```sh
wc -c unknown
wc -m unknown
```

Does file recognize it?

```sh
file unknown
```

Do any strings look familiar?

```sh
strings unknown
```

Where there are duplicates, count them

```sh
cat unknown | sort | uniq -c | sort -n
```

Where things appear in spurts, plot them

```sh
cat /var/log/httpd/access_log |\
    perl -e '
        while () {
            for(1..100) {
                print "\" if (<> =~ /googlebot/)
            } print "\n"
        }' | \
    less
```

Extract bits from json with jq.

    cat unknown | jq '.'
    cat unknown | jq '.journal'
    cat unknown | jq '.journal[1]'
    cat unknown | jq '.journal[] | .type'

Open this file with Graphviz.

    digraph {
        1 -> 2 -> 3 -> 4;
        1 -> 3;
        2 -> 4;
    }

Make a cycle by adding an edge.

    4 -> 1;

## Parsing

(lots of code; hopefully to be documented at alien.fed.wiki)

## Exploratory parsing

The previous section had to do with breadth-first parsing; here we talk more about depth-first.

How we match

- strings with wildcards: regex
- standard nesting: csv, json, yaml, xml
- strings, wildcards, nesting: grammars

How we parse with grammars

- scanner makes tokens/parser matches tokens; no longer necessary
- parser matches characters

### Wikipedia markup

rules of wikipedia xml punctuation

- `ch` = `!'<'.`
- `sp` = `[ \t]*`
- `eol` = `('\r'?'\n')|(&'<')`
- `!` and `&` are "look aheads"

rules of wikipedia xml tags

- `page-tag` = `'<page>'<<(specific-tag | !'</page>'.)*>>'</page>'`
- `specific-tag` = `title-tag|text-tag`
- `title-tag` = `'<title>'<<ch+>>'</title>'`
- `text-tag` = `'<text xml:space=\"preserve\">'<<wikitext>>'</text>'('\r'?'\n')|(&'<')`

rules of wikipedia markup

- `wikitext` = `(heading|paragraph|line|other-text)*`
- `heading` = `'==''='*(!'='!eol.)+'='*eol`
- `paragraph` = `'\r'?'\n'`
- `line` = `line=sp phrase eol`
- `other-text` = `<<(!'<'!eol.)+>>`

## Exploratory modeling

How we traverse relations

- adjacency: `text[i+1]`
- recognized hierarchy: `<<other-text>>`
- semantic relationships: db queries

Neo4j was in the news for its use in unravelling the Panama Papers data exploration, by far the largest data leak (about an order of magnitude)

