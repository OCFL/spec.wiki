OCFL Team will be responsible for creating and maintaining a validator.

## Requirements

 - Levels of validation: ERROR, WARNING, INFO
 - OCFL Spec should define error codes to which validators MUST refer; these error codes will refer to sections in the OCFL Spec.
 - Validators MUST validate OCFL Objects
 - Validators MUST validate OCFL Storage Roots

## Errors
 - E001: Missing OCFL Namaste file
 - E002: Namaste file name does not match OCFL Version
 - E003: OCFL Object Conformance Declaration is not zero size
 - E004: Missing inventory.jsonld in object root
 - E005: Missing inventory.jsonld checksum sidecar file in object root

## Warnings
 - W001:
 - W002: