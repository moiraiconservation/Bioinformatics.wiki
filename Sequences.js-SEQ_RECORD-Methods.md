# SEQ_RECORD Methods

---

## Method: alphabet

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

## Method: clone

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

## Method: create_file_name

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

## Method: get_phylip_accession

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

## Method: get_phylip_organism_name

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

## Method: get_phylip_protein_id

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

## Method: get_words

### Description
Breaks the sequence into "words" (substrings of a constant length) and returns the resulting words as an array of strings. Gaps in the sequence (represented as the "-" character) are removed prior to breaking the sequence into substrings. The "sliding window" method is used for determining substrings, where each substring is one character further along the sequence than the previous substring. For example, if each word is 4 characters in length, and the starting sequence is "ACGTACGT", then the returned string will be ["ACGT", "CGTA", "GTAC", "TACG", "ACTG"].  In this example, the substrings "ATCG" is included twice in the array because it appears twice in the sequence. (See the method `get_unique_words` for an example of generating a unique array.)

### Syntax
`.get_words(word_size)`

### Parameters

|Parameter |Type  | Description |
|----------|------|-------------|
|word_size |number|The constant word size used for finding substrings. If this parameter is not supplied as an argument, then a length of 1 character is used as the default word size. |

### Returns
Returns an array of sequence substrings.

---

## Method: get_unique_words

### Description
Breaks the sequence into "words" (substrings of a constant length) and returns the resulting **unique** words as an array of strings. Gaps in the sequence (represented as the "-" character) are removed prior to breaking the sequence into substrings. The "sliding window" method is used for determining substrings, where each substring is one character further along the sequence than the previous substring. For example, if each word is 4 characters in length, and the starting sequence is "ACGTACGT", then the returned string will be ["ACGT", "CGTA", "GTAC", "TACG"].  In this example, the substring ("ATCG") is only included once in the returned array. (See the method `get_words` for an example of generating a non-unique array.)

### Syntax
`.get_unique_words(word_size)`

### Parameters

|Parameter |Type  | Description |
|----------|------|-------------|
|word_size |number|The constant word size used for finding substrings. If this parameter is not supplied as an argument, then a length of 1 character is used as the default word size. |

### Returns
Returns a unique array of sequence substrings.

---

## Method: longest_gap

### Description
Returns the length of the longest series of gap characters in the sequence. For example, for the following sequence the longest gap is 5 characters in length:

`"ATCG-ATCG--ATCG-----ATCG"`

### Syntax
`.longest_gap()`

### Parameters

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

### Returns
Returns a number representing the length of the longest series of gap characters.

---

## Method: mask_low_complexity

### Description
Biological sequences often contain many regions with biased or limited character distributions. For example, when comparing the following two sequences:

Sequence A: `AAAAAAAAAA`

Sequence B: `ACGTACGAGT`

Sequence A represents a lower degree of complexity than Sequence B, as determined by properties such as possessing a smaller alphabet (only the character "A") and having only one possible way of arranging a sequence of 10 characters from that alphabet. As a general principle, low complexity regions tend to contain less biologically functional information than higher complexity regions. Furthermore, due to their high frequency of occurrence, low complexity regions often produce many spurious (false positive) results from sequence search and matching algorithms, such as BLAST. This method finds and masks regions of low complexity in the `sequence` element of the parent SEQ_RECORD object. Soft masking is employed, which means that masked characters are replaced with their lowercase equivalent, making them invisible to case-sensitive algorithms, but leaving them recoverable by conversion back to uppercase. The exact algorithm used for finding and masking low complexity regions depends on the type of sequence contained in the `SEQ_RECORD` object (as identified in the `info.seq_type` element). Amino acid sequences use the SEG algorithm, whereas nucleotide sequences use the SDUST algorithm. For more information regarding each algorithm, see the `seg` and `sdust` methods below. This choice of algorithm based on sequence type is meant to mimic the low complexity masking system used by NCBI BLAST.

### Syntax
`.mask_low_complexity(options)`

### Parameters

|Parameter |Type  | Description |
|----------|------|-------------|
|options   |object|If included, the options object should contain specific elements intended for influencing the behavior of either the `seg` or `sdust` methods.  See the `seg` and `sdust` methods below for more information regarding the possible elements. If no `options` argument is provided, then the algorithm defaults are used for either method. |

### Returns
None.  This method alters the `sequence` element of the parent `SEQ_RECORD` object.

---

