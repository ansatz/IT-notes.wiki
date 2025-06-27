//jrnl\

jrnl is portable, searchable, and makes it easy to write down your thoughts; reflect in 3 months, identify where time is spent, see your accomplishments.

jrnl adds entries (current or past), edit, filter, tag, complex searches, star for fast lookup, and export.

 
~/.jrnl_config


// entry\
-- add item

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

// tags\
-- add tag to entry\
`jrnl​​ ​​last​​ ​​Tuesday​​ ​​at​​ ​​4pm:​​ ​​Deployed​​ ​​the​​ ​​@awesomeco​​ ​​app​​ ​​to​​ ​​production`\
-- view all entries with tag
`“jrnl​​ ​​-until​​ ​​today​​ ​​@awesomeco​`

// config\
```
“{​   ​"default_hour"​: 9,​   ​"linewrap"​: 79,​   ​"encrypt"​: ​false​,​   ​"default_minute"​: 0,​   ​"tagsymbols"​: ​"@"​,​   ​"editor"​: ​"nano"​,​   ​"timeformat"​: ​"%Y-%m-%d %H:%M"​,​   ​"highlight"​: ​true​,​   ​"journals"​: {​     ​"default"​: ​"~/Dropbox/journal/work.txt"​,​     ​"diary"​: ​"~/Dropbox/journal/diary.txt"​​   }​ }
That”
```
