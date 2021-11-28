# SEQ_RECORD Methods

---

## Method: alphabet

__Description__

Returns an array of unique characters found in the `sequence` element of the `SEQ_RECORD` object.

For example, if the `sequence` element contains the following string:

"AAACGGGT"

The `.alphabet` method will return the following array:

["A", "C", "G", "T"]

__Syntax__

`.alphabet()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__

|Type  | Description                    |
|------|--------------------------------|
|array |Aan array of unique characters. |

---

## Method: clone

__Description__

Creates and returns a clone of the `SEQ_RECORD` object.  The clone is "by value" and not "by reference" so that later changes to the elements of the returned clone will not affect the original object.

__Syntax__

`.clone()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__

|Type       | Description                        |
|-----------|------------------------------------|
|SEQ_RECORD |A clone of the `SEQ_RECORD` object. |

---

## Method: create_file_name

__Description__

Creates and returns an appropriate default file name that can be used for saving the information contained in the `SEQ_RECORD` object to the disk. This method uses the `.defline` element as the starting point, and then removes any illegal or non-printable characters. The returned file name will have a `.txt` extension if no `format` argument is supplied. 

__Syntax__

`.create_file_name(format)`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|format    |string|A string indicating the intended file format, and used for selecting the correct file extension to add to the created file name. Current options include: `"fasta"` and `"phylip"`. |

__Returns__

|Type  | Description                                              |
|------|----------------------------------------------------------|
|string|A string containing a default file name for the sequence. |

---

## Method: get

__Description__

Returns the value of the indicated element of the `info` object of the parent `SEQ_RECORD` object.  In other words, this method returns specified information about the sequence.

__Syntax__

`.get(parameter)`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|parameter |string|The name of the element of the `info` object, of the parent `SEQ_RECORD` object. |

__Returns__

|Type  | Description                                               |
|------|-----------------------------------------------------------|
|any   |The value (string, number, etc.) of the specified element. |

---

## Method: get_accession

__Description__

Returns the accession associated with the sequence (if any).

__Syntax__

`.get_accession()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__

|Type  | Description            |
|------|------------------------|
|string|The sequence accession. |

---

## Method: get_database

__Description__

Returns the database information associated with the sequence (if any).

__Syntax__

`.get_database()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__
|Type  | Description                                           |
|------|-------------------------------------------------------|
|string|The database information associated with the sequence. |

---

## Method: get_gene_name

__Description__

Returns the gene name associated with the sequence (if any).

__Syntax__

`.get_gene_name()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__

|Type  | Description                                |
|------|--------------------------------------------|
|string|The gene name associated with the sequence. |

---

## Method: get_location

__Description__

Returns the location information associated with the sequence (if any). This information is meant to represent the subcellular, or tissue-level, location where the gene is expressed.

__Syntax__

`.get_location()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__

|Type  | Description                                           |
|------|-------------------------------------------------------|
|string|The location information associated with the sequence. |

---

## Method: get_organism_name

__Description__

Returns the name of the originating organism associated with the sequence (if any).

__Syntax__

`.get_organism_name()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__

|Type  | Description                                                       |
|------|-------------------------------------------------------------------|
|string|The name of the originating organism associated with the sequence. |

---

## Method: get_phylip_accession

__Description__

Returns a 10-character representation of the sequence accession that is compatible with the PHYLIP file format. If the accession is less than 10 characters, the resulting string will be padded at the end with "x" characters.  For example, if the accession is "NC_4567", the returned string will be "NC_4567xxx". If the accession is longer than 10 characters, the returned string will be truncated to 10 characters.  For example, if the accession is "123456789abcdef", the returned string will be "123456789a".

__Syntax__

`.get_phylip_accession()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__

|Type  | Description                                                                                          |
|------|------------------------------------------------------------------------------------------------------|
|string|A 10-character string representation of the accession that is compatible with the PHYLIP file format. |

---

## Method: get_phylip_organism_name

__Description__

Returns a 10-character representation of the abbreviated organism name that is compatible with the PHYLIP file format. If the abbreviated organism name is less than 10 characters, the resulting string will be padded at the end with "x" characters.  For example, if the organism name is "Homo sapiens", the returned string will be "H_sapiensx". If the abbreviated organism name is longer than 10 characters, the returned string will be truncated to 10 characters.  For example, if the organism name is "Chelonoidis abingdonii", the returned string will be "C_abingdon".

__Syntax__

`.get_phylip_organism_name()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__

|Type  | Description                                                                                              |
|------|----------------------------------------------------------------------------------------------------------|
|string|A 10-character string representation of the organism name that is compatible with the PHYLIP file format. |

---

## Method: get_phylip_protein_id

__Description__

Returns a 10-character representation of the protein ID that is compatible with the PHYLIP file format. If the protein ID is less than 10 characters, the resulting string will be padded at the end with "x" characters.  For example, if the protein ID is "XP_4567", the returned string will be "XP_4567xxx". If the protein ID is longer than 10 characters, the returned string will be truncated to 10 characters.  For example, if the protein ID is "XP_456789abcdef", the returned string will be "XP_456789a".

__Syntax__

`.get_phylip_protein_id()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__

|Type  | Description                                                                                           |
|------|-------------------------------------------------------------------------------------------------------|
|string|A 10-character string representation of the protein ID that is compatible with the PHYLIP file format. |

---

## Method: get_protein_name

__Description__

Returns the protein name associated with the sequence (if any).

__Syntax__

`.get_protein_name()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__

|Type  | Description                                   |
|------|-----------------------------------------------|
|string|The protein name associated with the sequence. |

---

## Method: get_sequence_name

__Description__

Returns the sequence name associated with the sequence (if any).

__Syntax__

`.get_sequence_name()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__

|Type  | Description                                    |
|------|------------------------------------------------|
|string|The sequence name associated with the sequence. |

---

## Method: get_sequence_type

__Description__

Returns the sequence type information associated with the sequence (if any). Expected sequence types include the following: "amino acids", "nucleotides", or "unknown".

__Syntax__

`.get_sequence_type()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__

|Type  | Description                   |
|------|-------------------------------|
|string|The sequence type information. |

---

## Method: get_status

__Description__

Returns the sequence type information associated with the sequence status (if any). Expected sequence status values include the following: "hypothetical protein", "low quality", "partial", or "probable".

__Syntax__

`.get_status()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__

|Type  | Description                     |
|------|---------------------------------|
|string|The sequence status information. |

---

## Method: get_unique_words

__Description__

Breaks the sequence into "words" (substrings of a constant length) and returns the resulting **unique** words as an array of strings. Gaps in the sequence (represented as the "-" character) are removed prior to breaking the sequence into substrings. The "sliding window" method is used for determining substrings, where each substring is one character further along the sequence than the previous substring.

For example, if each word is 4 characters in length, and the starting sequence is as follows:

"ACGTACGT"

The returned string will be the following:

["ACGT", "CGTA", "GTAC", "TACG"]

In this example, the substring ("ATCG") is only included once in the returned array. (See the method `get_words` for an example of generating a non-unique array.)

__Syntax__

`.get_unique_words(word_size)`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|word_size |number|The constant word size used for finding substrings. If this parameter is not supplied as an argument, then a length of 1 character is used as the default word size. |

__Returns__

|Type | Description                            |
|-----|----------------------------------------|
|array|An array of unique sequence substrings. |

---

## Method: get_words

__Description__

Breaks the sequence into "words" (substrings of a constant length) and returns the resulting words as an array of strings. Gaps in the sequence (represented as the "-" character) are removed prior to breaking the sequence into substrings. The "sliding window" method is used for determining substrings, where each substring is one character further along the sequence than the previous substring.

For example, if each word is 4 characters in length, and the starting sequence is as follows:

"ACGTACGT"

The returned string will be the following:

["ACGT", "CGTA", "GTAC", "TACG", "ACTG"]

In this example, the substrings "ATCG" is included twice in the array because it appears twice in the sequence. (See the method `get_unique_words` for an example of generating a unique array.)

__Syntax__

`.get_words(word_size)`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|word_size |number|The constant word size used for finding substrings. If this parameter is not supplied as an argument, then a length of 1 character is used as the default word size. |

__Returns__

|Type | Description                     |
|-----|---------------------------------|
|array|An array of sequence substrings. |

---

## Method: longest_gap

__Description__

Returns the length of the longest series of gap characters in the sequence. For example, for the following sequence the longest gap is 5 characters in length:

```"ATCG-ATCG--ATCG-----ATCG"```

__Syntax__

`.longest_gap()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__

|Type  | Description                                                              |
|------|--------------------------------------------------------------------------|
|number|A number representing the length of the longest series of gap characters. |

---

## Method: mask_low_complexity

__Description__

Biological sequences often contain many regions with biased or limited character distributions. For example, when comparing the following two sequences:

Sequence A: "AAAAAAAAAA"

Sequence B: "ACGTACGAGT"

Sequence A represents a lower degree of complexity than Sequence B, as determined by properties such as possessing a smaller alphabet (only the character "A") and having only one possible way of arranging a sequence of 10 characters from that alphabet. As a general principle, low complexity regions tend to contain less biologically functional information than higher complexity regions. Furthermore, due to their high frequency of occurrence, low complexity regions often produce many spurious (false positive) results from sequence search and matching algorithms, such as BLAST. This method finds and masks regions of low complexity in the `sequence` element of the parent SEQ_RECORD object. Soft masking is employed, which means that masked characters are replaced with their lowercase equivalent, making them invisible to case-sensitive algorithms, but leaving them recoverable by conversion back to uppercase. The exact algorithm used for finding and masking low complexity regions depends on the type of sequence contained in the `SEQ_RECORD` object (as identified in the `info.seq_type` element). Amino acid sequences use the SEG algorithm, whereas nucleotide sequences use the SDUST algorithm. For more information regarding each algorithm, see the `seg` and `sdust` methods below. This choice of algorithm based on sequence type is meant to mimic the low complexity masking system used by NCBI BLAST.

__Syntax__

`.mask_low_complexity(options)`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|options   |object|If included, the options object should contain specific elements intended for influencing the behavior of either the `seg` or `sdust` methods.  See the `seg` and `sdust` methods below for more information regarding the possible elements. If no `options` argument is provided, then the algorithm defaults are used for either method. |

__Returns__

|Type  | Description |
|------|-------------|
|None  |None         |

---

## Method: number_of_gaps

__Description__

Returns a number representing the total number of gap characters ("-") found in the `sequence` element of the parent `SEQ_RECORD` object.

__Syntax__

`.number_of_gaps()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__

|Type  | Description |
|------|-------------|
|number|A number representing the total number of gap characters ("-") found in the `sequence` element of the parent `SEQ_RECORD` object. |

---

## Method: save_as_fasta

__Description__

Saves the sequence and associated information as a local FASTA file.

__Syntax__

`.save_as_fasta(options)`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|options   |object|If the `phylip_defline` element of the `options` parameter is set to `true`, then the FASTA file is constructed with a PHYLIP-compatible defline. |

__Returns__

|Type  | Description |
|------|-------------|
|None  |None         |

---

## Method: sdust

__Description__

Finds and masks regions of low complexity found in the `sequence` element of the parent `SEQ_RECORD` object. (For a short discussion of *low complexity*, see the `mask_low_complexity` method above.) The `sdust` method uses soft-masking, which means that masked characters are replaced with their lowercase equivalent, making them invisible to case-sensitive algorithms, but leaving them recoverable by conversion back to uppercase. The `sdust` method is intended for use with nucleotide sequences, but can be used on any type of sequence information. For a complete description of the SDUST algorithm, see the following:

> Morgulis, A., Gertz, E. M., Schäffer, A. A., & Agarwala, R. (2006). [A fast and symmetric DUST implementation to mask low-complexity DNA sequences.](https://pubmed.ncbi.nlm.nih.gov/16796549/) Journal of Computational Biology, 13(5), 1028-1040.

__Syntax__

`.sdust(options)`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|options   |object|The `options` parameter is expected to have, at most, two elements, as follows:<ul><li>`window_length`: A number indicating the length of the "sliding window" used to scan the sequence for low complexity. In short, you can think of this element as the "how big of a region should I check at any given time" option. The default is 64 characters.</li><li>`score_threshold`: Using the scoring scheme employed by the SDUST algorithm, this element is the numerical threshold for categorizing a region as "low complexity." The default value is 2.</li></ul>If this parameter is not supplied, the default values are used. |

__Returns__

|Type  | Description |
|------|-------------|
|None  |None         |

---

## Method: seg

__Description__

Finds and masks regions of low complexity found in the `sequence` element of the parent `SEQ_RECORD` object. (For a short discussion of *low complexity*, see the `mask_low_complexity` method above.) The `seg` method uses soft-masking, which means that masked characters are replaced with their lowercase equivalent, making them invisible to case-sensitive algorithms, but leaving them recoverable by conversion back to uppercase. The `seg` method is intended for use with amino acid sequences, but can be used on any type of sequence information. For a complete description of the SEG algorithm, see the following:

>Wootton, J. C., & Federhen, S. (1993). [Statistics of local complexity in amino acid sequences and sequence databases.](https://www.sciencedirect.com/science/article/abs/pii/009784859385006X) Computers & chemistry, 17(2), 149-163.
>
>Wootton, J. C., & Federhen, S. (1996). [Analysis of compositionally biased regions in sequence databases.](https://www.sciencedirect.com/science/article/abs/pii/S0076687996660352) In Methods in enzymology (Vol. 266, pp. 554-571). Academic Press.

__Syntax__

`.seg(options)`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|options   |object|The `options` parameter is expected to have, at most, five elements, as follows:<ul><li>`alphabet`: The number of possible characters. Default set to 20 for amino acids.</li><li>`k2_1`: Trigger complexity (in bits)</li><li>`k2_2`: Extension complexity (in bits)</li><li>`memory_limit`: Sequences longer than this number will skip calculating P<sub>0</sub> part of the SEG algorithm.  Default set to 500.</li><li>`w`: The trigger window length. Default set to 12.</li></ul>If this parameter is not supplied, the default values are used. |

__Returns__

|Type  | Description |
|------|-------------|
|None  |None         |

---
 ## Method: set
 
 __Description__
 Sets the specified element of `info` to the specified value ('info' is a `SEQ_INFO` object, and an element of the parent `SEQ_RECORD` object. Custom elements can be added to the `SEQ_INFO` object and accessed the `set` and `get` methods.)
 
 __Syntax__
`.set(parameter, value)`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|parameter |string|The name of the intended element within the `info` object. |
|value     |any   |The value to which the intended element within the `info` object should be set. |

__Returns__

|Type  | Description |
|------|-------------|
|None  |None         |

---

## Method: set_accession

__Description__

Sets the `accession` element of the `info` object to the specified value.  The `defline` element of `SEQ_RECORD` is automatically rebuilt using the new information during the call to this method.

__Syntax__

`.set_accession(value)`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|value     |string|A string containing the new accession for the sequence. |

__Returns__

|Type  | Description |
|------|-------------|
|None  |None         |

---

## Method: set_database

__Description__

Sets the `database` element of the `info` object to the specified value.  The `defline` element of `SEQ_RECORD` is automatically rebuilt using the new information during the call to this method.

__Syntax__

`.set_database(value)`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|value     |string|A string containing the new database information for the sequence. |

__Returns__

|Type  | Description |
|------|-------------|
|None  |None         |

---

## Method: set_gene_name

__Description__

Sets the `gene` element of the `info` object to the specified value. The `defline` element of `SEQ_RECORD` is automatically rebuilt using the new information during the call to this method.

__Syntax__

`.set_gene_name(value)`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|value     |string|A string containing the new gene name for the sequence. |

__Returns__

|Type  | Description |
|------|-------------|
|None  |None         |

---

## Method: set_location

__Description__

Sets the `location` element of the `info` object to the specified value. This information is meant to represent the subcellular, or tissue-level, location where the gene is expressed. The `defline` element of `SEQ_RECORD` is automatically rebuilt using the new information during the call to this method.

__Syntax__

`.set_location(value)`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|value     |string|A string containing the new location information for the sequence. |

__Returns__

|Type  | Description |
|------|-------------|
|None  |None         |

---
## Method: set_organism_name

__Description__

Sets the `organism` element of the `info` object to the specified value.  The `defline` element of `SEQ_RECORD` is automatically rebuilt using the new information during the call to this method.

__Syntax__

`.set_organism_name(value)`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|value     |string|A string containing the new organism name for the sequence. |

__Returns__

|Type  | Description |
|------|-------------|
|None  |None         |

---
## Method: set_protein_name

__Description__

Sets the `protein` element of the `info` object to the specified value.  The `defline` element of `SEQ_RECORD` is automatically rebuilt using the new information during the call to this method.

__Syntax__

`.set_protein_name(value)`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|value     |string|A string containing the new protein name for the sequence. |

__Returns__

|Type  | Description |
|------|-------------|
|None  |None         |

---
## Method: set_sequence_name

__Description__

Sets the `seq_name` element of the `info` object to the specified value.  The `defline` element of `SEQ_RECORD` is automatically rebuilt using the new information during the call to this method.

__Syntax__

`.set_sequence_name(value)`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|value     |string|A string containing the new sequence name for the sequence. |

__Returns__

|Type  | Description |
|------|-------------|
|None  |None         |

---

## Method: set_sequence_type

__Description__

Sets the `seq_type` element of the `info` object to the specified value.  The `defline` element of `SEQ_RECORD` is automatically rebuilt using the new information during the call to this method. Expected sequence types include the following: "amino acids", "nucleotides", or "unknown".

__Syntax__

`.set_seq_type(value)`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|value     |string|A string containing the new sequence type information for the sequence. |

__Returns__

|Type  | Description |
|------|-------------|
|None  |None         |

---
## Method: set_status

__Description__

Sets the `status` element of the `info` object to the specified value.  The `defline` element of `SEQ_RECORD` is automatically rebuilt using the new information during the call to this method. Expected sequence status values include the following: "hypothetical protein", "low quality", "partial", or "probable".

__Syntax__

`.set_status(value)`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|value     |string|A string containing the new status information for the sequence. |

__Returns__

|Type  | Description |
|------|-------------|
|None  |None         |

---

## Method: to_fasta

__Description__

Returns a string containing a FASTA formatted version of the sequence record.

__Syntax__

`.to_fasta(options)`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|options   |object|If the `phylip_defline` element of the `options` parameter is set to `true`, then the string is constructed with a PHYLIP-compatible defline. |

__Returns__

|Type  | Description                                                          |
|------|----------------------------------------------------------------------|
|string|A string containing a FASTA formatted version of the sequence record. |

---

## Method: to_uppercase

__Description__

Converts the `sequence` element of the parent `SEQ_RECORD` object to an all uppercase string. (Identical to the `unmask` method detailed below.)

__Syntax__

`.to_uppercase()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__

|Type  | Description |
|------|-------------|
|None  |None         |

---

## Method: unmask

__Description__

Converts the `sequence` element of the parent `SEQ_RECORD` object to an all uppercase string. (Identical to the `to_uppercase` method detailed above.) The name of this method is meant to represent the ability to reverse the effect of the `mask_low_complexity`, `sdust`, and `seg` masking methods (detailed above).

__Syntax__

`.unmask()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__

|Type  | Description |
|------|-------------|
|None  |None         |
