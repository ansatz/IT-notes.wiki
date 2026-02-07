# jrnl.sh          2026-02-07
## usage
jrnlalias // greps alias with jrnl

$ jrnl --ls
.. Journals defined in config (/Users/gobindsingh/.config/jrnl/jrnl.yaml)
..  * default       -> /Users/gobindsingh/.local/share/jrnl/journal.txt
..  * journal-diary -> /Users/gobindsingh/.local/share/jrnl/journal-diary.txt
..  * science       -> /Users/gobindsingh/.local/share/jrnl/science.txt

1.  default doesnt use a template
jrnl title. body
2. journal-diary (includes sleep)
jlog ; entry 
jlog1 ; last entry  
jlogs # ; last N entries  
jsleep ; sleep-routine
3. science journal has 3 templates
jpass[1 2 3]    ; 3 types of templates 
jpapers         ; view all papers - titles of papers 
jfind           ; -contains [search] 
jshow           ; show by title

-- general usage --
jrnl -starred   ; display favorite(starred)
timestamp (default is curr)
    at 6am
    yesterday
    last monday
    sunday at noon
    2 march 2012
    7 apr
    5/20/1998 at 23:42
    2020-05-22T15:55-04:00


-- delete   ; interactive ask one-by-one
-contains   ; select by text
-- help     ; shows help





- "notes on jrnl.sh"

## filter prepend with '-'
-on [today|yesterday]
-to  "tail"
-n # "since"
-from -to "from until"

## functions
jrnl --list
jrnl --edit

?? send to html

## config
.local/share/jrnl/templates
.config/jrnl/jrnl.yaml

$ cat ~/.config/jrnl/jrnl.yaml
<details>
    <summary> jrnl.yaml  </summary>
    .. colorsn
    ..   body: none
    ..   date: black
    ..   tags: yellow
    ..   title: cyan
    .. default_hour: 9
    .. default_minute: 0
    .. editor: vim
    .. encrypt: false
    .. highlight: true
    .. indent_character: '|'
    .. journals:
    ..   default:
    ..     journal: /Users/gobindsingh/.local/share/jrnl/journal.txt
    ..   journal-diary:
    ..     editor: 'vim" linewrap: 79 tagsymbols: '
    ..     journal: /Users/gobindsingh/.local/share/jrnl/journal-diary.txt
    ..     template: /Users/gobindsingh/.local/share/jrnl/templates/log-diary.md
    ..   science:
    ..     journal: /Users/gobindsingh/.local/share/jrnl/science.txt
    .. linewrap: 79
    .. tagsymbols: '#@'
    .. template: false
    .. timeformat: '%F %r'
    .. version: v4.2.1

</details>`

jfind='jrnl science @paper --short -contains'
jlog='jrnl journal-diary --template log-diary.md'
jlog1='jrnl journal-diary -n 1'
jlogs='jrnl journal-diary -n'
jls='jrnl --list'
jpapers='jrnl science @paper --short'
jpass1='jrnl science --template science-pass1.md'
jpass2='jrnl science --template science-pass2.md'
jpass3='jrnl science --template science-pass3.md'
jrnlalias='alias | grep jrnl'
jsleep='jrnl journal-diary --template sleep-log.md'
jtag='jrnl --short'
jtags='jrnl --tags'


