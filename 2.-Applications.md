#### [jrnl](https://jrnl.sh/en/stable/)\
[docs](https://jrnl.sh/en/stable/journal-types/) \
[tips tricks](https://jrnl.sh/en/stable/tips-and-tricks/) \


jrnl is portable, searchable, and makes it easy to write down your thoughts; reflect in 3 months, identify where time is spent, see your accomplishments.

jrnl adds entries (current or past), edit, filter, tag, complex searches, star for fast lookup, and export.

 

`$ jrnl --list`\
>>>Journals defined in config (/Users/gobindsingh/.config/jrnl/jrnl.yaml)\
>>> * default -> /Users/gobindsingh/.local/share/jrnl/journal.txt

// entry\
-- add item now
`jrnl​​ ​​This​​ ​​is​​ ​​a​​ ​​short​​ ​​title.​​ ​​This​​ ​​is​​ ​​a​​ ​​note​​ ​​that​​ ​​goes​​ ​​with​​ ​​the​​ ​​journal​​ ​​entry.`\
-- view contents for today\
`​$ ​​jrnl​​ ​​-on​​ ​​today​`\
-- edit entries\
`​$ ​​jrnl​​ ​​-on​​ ​​today​ --edit`\

-- add item last monday\
`$ jrnl​​ ​​last​​ ​​monday​​ ​​at​​ ​​9am:​​ ​​Meeting​​ ​​with​​ ​​the​​ ​​team.`\
-- view\
`jrnl​​ ​​-on​​ ​​"last monday"`
-- view from start to today\
`jrnl​​ ​​-until​​ ​​today​`
-- add yesterday\
`jrnl yesterday: I was walking and I found this big log.`

-- templates
--template TEMPLATE   Path to template file. Can be a local path, absolute
                        path, or a path relative to
                        $XDG_DATA_HOME/jrnl/templates/

// tags\
-- add tag to entry\
`jrnl​​ ​​last​​ ​​Tuesday​​ ​​at​​ ​​4pm:​​ ​​Deployed​​ ​​the​​ ​​@awesomeco​​ ​​app​​ ​​to​​ ​​production`\
-- view all entries with tag
`“jrnl​​ ​​-until​​ ​​today​​ ​​@awesomeco​`\

-- star\
`jrnl *And underneath was a tiny little stick.`

// config\
```
{​   ​"default_hour"​: 9,​   ​"linewrap"​: 79,​   ​"encrypt"​: ​false​,​   ​"default_minute"​: 0,​   ​"tagsymbols"​: ​"@"​,​   ​"editor"​: ​"nano"​,​   ​"timeformat"​: ​"%Y-%m-%d %H:%M"​,​   ​"highlight"​: ​true​,​   ​"journals"​: {​     ​"default"​: ​"~/Dropbox/journal/work.txt"​,​     ​"diary"​: ​"~/Dropbox/journal/diary.txt"​​   }​ }

```

#### Calibre
// edit TOC\
edit-to -> click
..Sigil


// link\
Go To -> copy-url
`calibre calibre 'calibre://view-book/_hex_-43616c696272655f4c696272617279/38/EPUB?open_at=epubcfi(/210/2/4/8/6/4/10/1:0)'`

// copy paste\
options such as with citation 

<!-- #### [tui-todo](https://github.com/martijnspitter/tui-todo) -->


#### [tempesta](https://github.com/x71c9/tempesta)
