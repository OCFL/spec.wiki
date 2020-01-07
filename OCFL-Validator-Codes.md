OCFL Team will be responsible for creating and maintaining a validator.

## Requirements

 - Levels of validation: ERROR, WARNING, INFO. The ERROR level corresponds with MUST in the specification, the WARNING level corresponds with SHOULD in the specification, and the INFO level is validator implementation specific.
 - OCFL Spec should define error codes to which validators MUST refer; these error codes will refer to sections in the OCFL Spec.
 - Validators MUST validate OCFL Objects
 - Validators MUST validate OCFL Storage Roots

## Errors (corresponding with MUST in specification)

| Code | Reason | Spec Reference
| --- | --- | --- |
| E0XX | OCFL Object Root must contain only specified files/directories |/
| E001 | Missing OCFL Object NamAsTe file |/
| E002 | OCFL Object NamAsTe file name does not match Inventory OCFL Version | [3.2](https://ocfl.io/draft/spec/#object-conformance-declaration) 
| E003 | OCFL Object NamAsTe file contents do not match file name | [3.2](https://ocfl.io/draft/spec/#object-conformance-declaration)
| E004 | Version directories are not sequentially named | 3.1
| E0XX | Version directories are do not start with '1' |/
| E005 | Version directory $DIR is not an integer or does not start with a leading zero. |/
| E0XX | Version directories starting with a leading zero are not all the same length. |/
| E0XX | Version directories do not use the same naming convention: non-padded or zero-padded. |/
| E006 | Version directory $DIR does not contain a `content` directory, and no alternative is supplied in the inventory. |/
| E0XX | Version directory $DIR does not match value supplied in the inventory. |/
| E010 | Version directory $DIR contains directories other than designated `content` directory | 3.1
| E011 | Version directory $DIR contains files other than an inventory and inventory digest |3.1
| E012 | Version directory $DIR does not contain the `content` directory specified in the inventory |3.1
| E013 | Expected version directory $DIR missing from directory list $DIRS |3.1
| E100 | OCFL Object root contains noncompliant directories: $DIRECTORIES | 3.1
| E101 | OCFL Object root contains noncompliant files: $FILES | 3.1
| E102 | OCFL Object root does not contain required file: $FILE | 3.1
| E0XX | Content directory value changes across inventory files |/
| E0XX | File $FILE in directory $DIR does not have an entry in the manifest for $INVENTORY |/
| E0XX | Empty directory in version directory $DIR |/
| E0XX | Digest algorithm is not one of the allowed values (sha512 or sha256) |/
| E0XX | Fixity algorithm is not one of the allowed values (controlled or extension) |/
| E0XX | Fixity algorithm not base16 encoded |/
| E0XX | Missing inventory.json $File |/
| E0XX | Missing inventory sidecar $FILE |/
| E0XX | Inventory sidecar $FILE extension does not match the digest algorithm |/
| E0XX | Malformed inventory sidecar $FILE | /
| E0XX | Inventory sidecar digest does not match $INVENTORY |/
| E0XX | Backslash used as path separator in $INVENTORY |/
| E0XX | Missing version directory for $VERSION |/
| E0XX | Missing entry in inventory for $VERSION directory |/
| E0XX | Inventory $INVENTORY is not well-formed JSON |/
| E0XX | Inventory $INVENTORY exists in highest $VERSION directory but does not match $INVENTORY in Object Root |/
| E0XX | $FILE in manifest does not exist |
| E0XX | Digest for $FILE does not match contents |
| E0XX | Digest in $VERSION state does not exist in inventory manifest |/
| E0XX | Missing 'id' for OCFL Inventory $FILE |/
| E0XX | Missing 'manifest' for OCFL Inventory $FILE |/
| E0XX | Missing 'versions' for OCFL Inventory $FILE |/
| E0XX | Missing 'message' in $VERSION for OCFL Inventory $FILE (should) |/
| E0XX | Missing 'client' in $VERSION for OCFL Inventory $FILE | awoods: where is this in the spec?
| E0XX | Missing 'user' in $VERSION for OCFL Inventory $FILE (should) |/
| E0XX | Missing 'created' in $VERSION for OCFL Inventory $FILE |/
| E0XX | Missing 'digestAlgorithm' for OCFL Inventory $FILE |/
| E0XX | Missing 'head' for OCFL Inventory $FILE |/
| E0XX | Missing 'type' for OCFL Inventory $FILE |/
| E0XX | 'id' in OCFL Inventory $FILE not unique |/
| E0XX | 'type' in OCFL Inventory $FILE contains value other than 'https://ocfl.io/1.0/spec/#inventory' |/
| E0XX | 'digestAlgorithm' in OCFL Inventory $FILE contains value other than sha512 and sha256 |/
| E0XX | 'head' in OCFL Inventory $FILE contains value other than the highest version |/
| E0XX | Content path in 'manifest' block OCFL Inventory $FILE not relative to the OCFL Object Root |/
| E0XX | 'fixity' block OCFL Inventory $FILE exists, but not one of the allowed values (controlled or extension) |/
| E0XX | 'fixity' block OCFL Inventory $FILE exists, but with invalid structure |/
| E0XX | Content directory value contains a forward slash in $INVENTORY |
| E0XX | Symbolic link used |/
| | Storage Roots |
| E0XX | Empty directory $DIR within OCFL Storage Root |/
| E0XX | Directory $DIR is not an OCFL Object or intermediate directory |/
| E0XX | Missing OCFL Storage Root Namaste File |/
| E0XX | OCFL Storage Root Namaste File contains invalid content |/
| E0XX | 'ocfl_layout.json' exists, but missing 'key' |/
| E0XX | 'ocfl_layout.json' exists, but missing 'description' |/
| E0XX | 'ocfl_layout.json' exists, but with value 'key' not found in "extensions" |/
| E911 | An unknown error has occurred. |/

## Warnings  (corresponding with SHOULD in specification)

| Code | Reason | Spec Reference
| --- | --- | --- |
| W005 | Missing inventory.json in $VERSION directory |
| W006 | Missing inventory.json digest sidecar file in $VERSION directory |
| W007 | Storage Root should have a copy of the OCFL Specification |
| WXXX | Mixed-case digests in $INVENTORY |