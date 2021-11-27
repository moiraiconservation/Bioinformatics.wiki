# SEQ_RECORD Methods

---

## alphabet

### Description
Returns an array of unique characters found in the `sequence` element of the `SEQ_RECORD` object. For example, if the `sequence` element contains the following string: "AAACGGGT" then the `.alphabet` method will return the following array: ["A", "C", "G", "T"].

### Syntax
`.alphabet()`

### Parameters

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

### Returns
Returns an array of unique characters.

---

## clone

### Description
Creates and returns a clone of the `SEQ_RECORD` object.  The clone is "by value" and not "by reference" so that later changes to the elements of the returned clone will not affect the original object.

### Syntax
`.clone()`

### Parameters

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

### Returns
Returns a clone of the `SEQ_RECORD` object.

---

## create_file_name

### Description
Creates and returns an appropriate default file name that can be used for saving the information contained in the `SEQ_RECORD` object to the disk. This method uses the `.defline` element as the starting point, and then removes any illegal or non-printable characters. The returned file name will have a `.txt` extension if no `format` argument is supplied. 

### Syntax
`.create_file_name(format)`

### Parameters

|Parameter |Type  | Description |
|----------|------|-------------|
|format    |string|A string indicating the intended file format, and used for selecting the correct file extension to add to the created file name. Current options include: `"fasta"` and `"phylip"`. |

### Returns
Returns a string containing a default file name for the sequence.

---

## get_phylip_accession

### Description
Returns a 10-character representation of the sequence accession that is compatible with the PHYLIP file format. If the accession is less than 10 characters, the resulting string will be padded at the end with "x" characters.  For example, if the accession is "NC_4567", the returned string will be "NC_4567xxx". If the accession is longer than 10 characters, the returned string will be truncated to 10 characters.  For example, if the accession is "123456789abcdef", the returned string will be "123456789a".

### Syntax
`.get_phylip_accession()`

### Parameters

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

### Returns
Returns a 10-character string representation of the accession that is compatible with the PHYLIP file format.

---

## get_phylip_organism_name

### Description
Returns a 10-character representation of the abbreviated organism name that is compatible with the PHYLIP file format. If the abbreviated organism name is less than 10 characters, the resulting string will be padded at the end with "x" characters.  For example, if the organism name is "Homo sapiens", the returned string will be "H_sapiensx". If the abbreviated organism name is longer than 10 characters, the returned string will be truncated to 10 characters.  For example, if the organism name is "Chelonoidis abingdonii", the returned string will be "C_abingdon".

### Syntax
`.get_phylip_organism_name()`

### Parameters

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

### Returns
Returns a 10-character string representation of the organism name that is compatible with the PHYLIP file format.

---

## get_phylip_protein_id

### Description
Returns a 10-character representation of the protein ID that is compatible with the PHYLIP file format. If the protein ID is less than 10 characters, the resulting string will be padded at the end with "x" characters.  For example, if the protein ID is "XP_4567", the returned string will be "XP_4567xxx". If the protein ID is longer than 10 characters, the returned string will be truncated to 10 characters.  For example, if the protein ID is "XP_456789abcdef", the returned string will be "XP_456789a".

### Syntax
`.get_phylip_protein_id()`

### Parameters

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

### Returns
Returns a 10-character string representation of the protein ID that is compatible with the PHYLIP file format.

---

