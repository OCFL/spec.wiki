OCFL Team will be responsible for creating and maintaining a validator.

## Requirements

 - Levels of validation: ERROR, WARNING, INFO. The ERROR level corresponds with MUST in the specification, the WARNING level corresponds with SHOULD in the specification, and the INFO level is validator implementation specific.
 - OCFL Spec should define error codes to which validators MUST refer; these error codes will refer to sections in the OCFL Spec.
 - Validators MUST validate OCFL Objects
 - Validators MUST validate OCFL Storage Roots

## Errors (corresponding with MUST in specification)

| Code | Reason | Spec Reference
| --- | --- | --- |
| E001 | Missing OCFL NamAsTe file |
| E002 | NamAsTe file name does not match Inventory OCFL Version |
| E003 | NamAsTe file contents do not match file name |
| E004 | Version directories are not sequentially named |
| E005 | Version directory $DIR is not an integer or does not start with a leading zero. |
| E006 | Version directory does not contain a `content` directory, and no alternative is supplied in the inventory. |
| E0XX | Content directory value contains a forward slash |
| E0XX | Version directory $DIR contains files other than an inventory and inventory digest |
| E0XX | Content directory value changes across inventory files |
| E0XX | File $FILE in directory $DIR does not have an entry in the inventory manifest |
| E0XX | Empty directory in $DIR |
| E0XX | Digest algorithm is not one of the allowed values (sha512 or sha256) |
| E0XX | Backslash used as path separator |
| E0XX | Missing version directory for $VERSION |
| E0XX | Missing entry in inventory for $VERSION directory |
| E0XX | Version directory $DIR does not have a content sub-directory and files are present |
| E0XX | Inventory $FILE is not valid JSON |
| E0XX | Digest for $FILE does not match contents |
| E0XX | $FILE in manifest does not exist |
| E0XX | Digest in $VERSION state does not exist in inventory manifest |
| E0XX | Missing 'id' for OCFL Inventory $FILE |
| E0XX | Missing 'manifest' for OCFL Inventory $FILE |
| E0XX | Missing 'versions' for OCFL Inventory $FILE |
| E0XX | Missing 'message' in $VERSION for OCFL Inventory $FILE |
| E0XX | Missing 'client' in $VERSION for OCFL Inventory $FILE |
| E0XX | Missing 'user' in $VERSION for OCFL Inventory $FILE |
| E0XX | Missing 'created' in $VERSION for OCFL Inventory $FILE |
| E0XX | Missing 'head' for OCFL Inventory $FILE |
| E0XX | Missing 'type' for OCFL Inventory $FILE |
| E0XX | Inventory sidecar $FILE does not match the digest algorithm |
| E0XX | Malformed inventory sidecar $FILE |
| E0XX | Inventory sidecar digest $FILE does not match inventory.json |
| E0XX | Empty directory $DIR within OCFL Storage Root |
| E0XX | Directory $DIR is not an OCFL Object or intermediate directory |
| E0XX | Missing OCFL Storage Root Namaste File |

## Warnings  (corresponding with SHOULD in specification)

| Code | Reason | Spec Reference
| --- | --- | --- |
| W005 | Missing inventory.json in $VERSION directory |
| W006 | Missing inventory.json digest sidecar file in $VERSION directory |
| W007 | Storage Root should have a copy of the OCFL Specification |
| WXXX | Mixed-case digests in $INVENTORY |