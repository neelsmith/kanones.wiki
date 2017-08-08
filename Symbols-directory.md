
The symbols recognized by the FST are defined by the files in the `symbols` directory.  

They are not well enough organized to be used exclusively.

- `alphabet.fst`:  maps categories of letters onto ascii characters, including named letters that are recognized by some portions of the parsing logic for particular treatment.  This file *must* be included in the project-specific data set, and is automatically added here by the build process.
- `markup.fst`:  special symbols for separating stem from inflectional component in the morphological database, and marking the begnning and ends of URN values in the data.
- `morphsymbols.fst`:  defines symbols for analytical values (such as "gender", "case" and "number" for nouns).
- `phonology.fst`:  defines all legal symbols in the FST other than the morphological categories defined in `stemtypes.fst`
- `stemtypes.fst`: defines symbols in the FST for morphological categories for stems.
