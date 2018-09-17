OCFL Team will be responsible for creating and maintaining a validator.

## Requirements

 - Levels of validation: ERROR, WARNING, INFO
 - OCFL Spec should define error codes to which validators MUST refer; these error codes will refer to sections in the OCFL Spec.
 - Validators MUST validate OCFL Objects
 - Validators MUST validate OCFL Storage Roots

## Errors

| Code | Reason | Spec Reference
| --- | --- | --- |
| E001 | Missing OCFL Namaste file |
| E002 | Namaste file name does not match Inventory OCFL Version |
| E003 | Missing inventory.jsonld in object root |
| E004 | Missing inventory.jsonld digest sidecar file in object root |
| E005 | Version directory name is not an integer or does not start with a leading zero. |
| E007 | Missing version directory for $VERSION |
| E008 | Missing entry in inventory for $VERSION directory |
| E009 | Digest sidecar $FILE algorithm does not match $DIGEST |
| E010 | Inventory $FILE is not valid JSON-LD |
| E011 | Inventory $FILE does not validate against OCFL inventory schema |
| E012 | Digest for $FILE does not match contents |
| E013 | $FILE in manifest does not exist |
| E014 | Digest in $VERSION state does not exist in inventory manifest |
| E015 | Missing 'id' for OCFL Inventory $FILE |
| E016 | Missing '@context' for OCFL Inventory $FILE |
| E017 | Missing 'manifest' for OCFL Inventory $FILE |
| E018 | Missing 'versions' for OCFL Inventory $FILE |
| E019 | Missing 'message' in $VERSION for OCFL Inventory $FILE |
| E020 | Missing 'client' in $VERSION for OCFL Inventory $FILE |
| E021 | Missing 'user' in $VERSION for OCFL Inventory $FILE |
| E022 | Missing 'created' in $VERSION for OCFL Inventory $FILE |
| E024 | Missing 'type' in $VERSION for OCFL Inventory $FILE |
| E025 | Missing 'head' for OCFL Inventory $FILE |
| E026 | Missing OCFL Storage Root Namaste File |

## Warnings

| Code | Reason | Spec Reference
| --- | --- | --- |
| W005 | Missing inventory.jsonld in $VERSION directory |
| W006 | Missing inventory.jsonld digest sidecar file in $VERSION directory |
| W007 | Storage Root should have a copy of the OCFL Specification |