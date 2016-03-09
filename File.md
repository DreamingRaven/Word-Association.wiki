#ADT Specification "File"
---

F - an ADT representing the set of Files, {([C],[C])}

C - the set of English characters used in the files, {values of c where c is A-Z and a-z and 0-9 and . and ,}

##Operations
---
create(regenG): bob -> F

create(c): bob -> F

create(): bob -> F

destroy: F -> bob

init: F -> F'

readFile: FxFile -> F'

writeFile: F -> File

getConcept([c]): F -> [c]x[c]x[c]

setConcept([c]): [c]x[c]x[c] -> F