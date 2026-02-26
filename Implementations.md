_Please open an [issue in the spec](https://github.com/OCFL/spec/issues) if there is anything on this list that should be updated_

# Systems Implementing OCFL

   - [KA3](https://ka3.uni-koeln.de/) Audio-Visual Archive hosted at University of Cologne, see documentation of [File System Structure](https://ka3.uni-koeln.de/doc/fileSystemStructure)
   - [UTS eResearch Repository](https://eresearch.uts.edu.au/) Repository development at University of Technology Sydney, using OCFL as part of the [Arkisto platform](https://arkisto-platform.github.io/) for research data preservation
   - [Fedora (version 6.0 and above)](https://github.com/fcrepo/fcrepo), see documentation of [Fedora OCFL Object Structure](https://wiki.lyrasis.org/display/FEDORA6x/Fedora+OCFL+Object+Structure) and see [Fedora Implementations](https://fedorarepository.org/fedora-users/) (all sites using Fedora 6.0 and above are using OCFL)
   - [InvenioRDM](https://inveniosoftware.org/products/rdm/) is completing OCFL implementation (https://inveniosoftware.org/products/rdm/roadmap/)
      - Development [notes](https://codimd.data-futures.org/s/KoHeqGpe0#)
   - [University of Wisconsin - Madison](https://digital.library.wisc.edu) is working on implementing a digital preservation system based on OCFL
   - [Harvard University](https://preservation.library.harvard.edu/digital-preservation-repository) has implemented a preservation system that relies on an OCFL, S3-based storage layer 
   - [The National Archives]( https://www.nationalarchives.gov.uk/), UK have implemented OCFL as vendor-neutral a [custodial copy repository](https://zenodo.org/records/13647420). It is implemented in Scala and all code is available on [github](https://github.com/nationalarchives/dr2-custodial-copy)

# Code Libraries, Validators, and Other Tools

## Production
   - [OCFL-Java](https://github.com/UW-Madison-Library/ocfl-java) (Java, Peter Winckles)
     - Used by UW Madison, Fedora, and Harvard 
   - [OCFL Core](https://github.com/inveniosoftware/ocflcore) (Python, CERN/Data Futures) [OCFL Core Docs](https://ocflcore.readthedocs.io/en/latest/)
     - Used by InvenioRDM


## Other
   - [OCFL Java HTTP](https://github.com/Brown-University-Library/ocfl-java-http) HTTP over an OCFL repository (Java, Ben Cail)
   - [rocfl](https://github.com/pwinckles/rocfl/) (Rust, Peter Winckles)
   - [ocfl-js](https://github.com/Language-Research-Technology/ocfl-js) (Javascript, Univ of Queensland)
   - [oni-express](https://github.com/UTS-eResearch/oni-express) (A Solr-backed search for an OCFL repository containing RO-Crate datasets)
   - [OCFL](https://github.com/birkland/ocfl) (Go, Aaron Birkland)
   - [ocfl-go](https://github.com/srerickson/ocfl-go) (Go, Seth Erickson, University of California, Santa Barbara)
     - [ocfl-tools](https://github.com/srerickson/ocfl-tools) command line tools
   - [OCFL implementation in Python](https://github.com/zimeon/ocfl-py) (Python, Simeon Warner)
   - [OCFL HTTP service](https://github.com/bcail/ocfl-http) over an OCFL repository (Clojure, Ben Cail)
   - [ocfl-validate](https://github.com/zimeon/ocfl-py/blob/master/ocfl-validate.py) (Python, Simeon Warner)
   - [gocfl](https://github.com/je4/gocfl) (Go, Jürgen Enge)

## Deprecated
   - [OCFL-js](https://github.com/uts-eresearch/ocfl-js) (Javascript, Mike Lynch)
   - [ocfl-js](https://github.com/CoEDL/ocfl-js) (Javascript, Marco La Rosa)


 


