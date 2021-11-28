# Sequences.js

## Overview

`Sequences.js` is a software library for loading, storing, manipulating, and saving biological sequence information, such as DNA sequences, RNA sequences, and protein sequences.  The `SEQUENCES` object is the primary object of the `sequences.js` library. Every `SEQUENCES` object is designed to hold multiple individual biological sequences, with the sequences stored in an array of `SEQ_RECORD` objects.

`SEQUENCES` objects consist of an element named `cargo`, which is the array of `SEQ_RECORD` objects.  Each `SEQ_RECORD` object then contains the following: (1) A string element named `defline` that provides information regarding a specific sequence (a definition line) and is equivalent to a *defline* from a FASTA file; (2) a string element named `sequence` that contains the biological sequence; and (3) a `SEQ_INFO` object that contains additional information related to the sequence.

Functions for loading, saving, searching, and manipulating biological sequence data are provided as methods of these objects.

___

## SEQ_INFO Object

__Description__\
The `SEQ_RECORD` object is meant as a standardized holder of common additional information associated with biological sequences. This object is one of the three standard elements found within a `SEQUENCES` object.  Furthermore, when sequence data is loaded into a `SEQUENCES` object, the loading functions are able to automatically populate many of the `SEQ_INFO` elements.

__Elements__
|Element      |Type   |Default    | Description                                             |
|-------------|-------|-----------|---------------------------------------------------------|
|accession    |string |           |An unique identifier given to the sequence.              |
|concatenated |array  |           |An array of strings, for representing multiline deflines.|
|database     |string |"Local"    | The name of the source database for the sequence.       |
|gene         |string |           |The gene name for the sequence.                          |
|isoform      |string |           |The isoform designation for the sequence.                |
|location     |string |           |The organ or subcellular location of the sequence.       |
|organism     |string |           |The source organism for the sequence.                    |
|protein      |string |           |The protein name of the sequence.                        |
|seq_name     |string |           |The name of the sequence.                                |
|seq_type     |string | "unknown" |The alphabet type of sequence (e.g., amino acids).       |
|status       |string |           |The sequence status (e.g., partial).                     |


__Element Declarations__
``` JavaScript
this.accession = '';
this.concatenated = [];
this.database = 'Local';
this.gene = '';
this.isoform = '';
this.location = '';
this.organism = '';
this.protein = '';
this.seq_name = '';
this.seq_type = 'unknown';
this.status = '';
```

__Methods__\
None.

___

## SEQ_RECORD Object

__Description__\
The `SEQ_RECORD` object is designed to hold a single biological sequence, along with any additional associated information.

__Elements__
|Element      |Type     |Default    | Description                           |
|-------------|---------|-----------|---------------------------------------|
|sequence     |string   |           |The biological sequence.               |
|defline      |string   |           |A one-line description of the sequence. This description may also contain information such as an accession or ID code, a gene and/or protein name, the originating organism, etc.  Multiple descriptions can be concatenated into one string by prefixing each new description with the characters `^A`.|
|info         |SEQ_INFO |           |Additional information associated with the biological sequence.|

__Element Declarations__
``` JavaScript
this.defline = '';
this.sequence = '';
this.info = new SEQ_INFO();
```

__Methods__\
[See SEQ_RECORD Methods page.](Sequences.js-SEQ_RECORD-Methods)


___

## SEQUENCES Object

__Description__\
The `SEQUENCES' object can hold one or more biological sequences.  Each sequence is stored in a `SEQ_RECORD` object, and placed in an array named `cargo`.  The `SEQUENCES` object also provides methods for loading, saving, searching, and manipulating sequences.

__Elements__
|Element|Type |Default|Description                     |
|-------|-----|-------|--------------------------------|
|cargo  |array|       |An array of SEQ_RECORD objects. |

__Element Declarations__
``` JavaScript
this.cargo = [];
```

__Methods__\
[See SEQUENCES Methods page.](sequences.js-SEQUENCES-Methods)
