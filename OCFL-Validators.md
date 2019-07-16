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
| E003 | NamAsTe file contents do no match file name |
| E004 | Version directories are not sequentially named |
| E005 | Version directory $DIR is not an integer or does not start with a leading zero. |
| E007 | Missing version directory for $VERSION |
| E008 | Missing entry in inventory for $VERSION directory |
| E009 | Version directory $DIR does not have a content sub-directory and files are present |
| E010 | Invalid content in version directory $DIR |
| E011 | A file in $DIR is not referenced in the manifest section of the inventory |
| E012 | Empty directory $PATH is not allowed in version directory $DIR |
| E013 | Digest algorithm $DIGEST is not one of the allowed values |
|  | Inventory $FILE is not valid JSON |
|  | Inventory $FILE does not validate against OCFL inventory schema |
|  | Digest for $FILE does not match contents |
|  | $FILE in manifest does not exist |
|  | Digest in $VERSION state does not exist in inventory manifest |
|  | Missing 'id' for OCFL Inventory $FILE |
|  | |
|  | Missing 'manifest' for OCFL Inventory $FILE |
|  | Missing 'versions' for OCFL Inventory $FILE |
|  | Missing 'message' in $VERSION for OCFL Inventory $FILE |
|  | Missing 'client' in $VERSION for OCFL Inventory $FILE |
|  | Missing 'user' in $VERSION for OCFL Inventory $FILE |
|  | Missing 'created' in $VERSION for OCFL Inventory $FILE |
|  | Missing 'type' in $VERSION for OCFL Inventory $FILE |
|  | Missing 'head' for OCFL Inventory $FILE |
|  | Missing OCFL Storage Root Namaste File |

## Warnings  (corresponding with SHOULD in specification)

| Code | Reason | Spec Reference
| --- | --- | --- |
| W005 | Missing inventory.json in $VERSION directory |
| W006 | Missing inventory.json digest sidecar file in $VERSION directory |
| W007 | Storage Root should have a copy of the OCFL Specification |
| WXXX | Mixed-case digests in $INVENTORY |