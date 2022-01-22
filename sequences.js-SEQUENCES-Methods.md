# SEQUENCES Methods

---

## Method: add

__Description__

Adds a new sequence record to the parent object. More specifically, this method appends a `SEQ_RECORD` object onto the `cargo` array element of the parent object.

__Syntax__

`.add(record)`

__Parameters__

|Parameter |Type      | Description |
|----------|----------|-------------|
|Record    |SEQ_RECORD|A sequence record (`SEQ_RECORD` object) to be added to the `cargo` array element. |

__Returns__

|Type  | Description |
|------|-------------|
|None  |None         |

---

## Method: clear

__Description__

Sets the `cargo` element of the parent object to an empty array.

__Syntax__

`.clear()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__

|Type  | Description |
|------|-------------|
|None  |None         |

---

## Method: clone

__Description__

Creates and returns a clone of the parent object.  The clone is "by value" and not "by reference" so that later changes to the elements of the returned clone will not affect the original object.

__Syntax__

`.clone()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__

|Type | Description                                  |
|-----|----------------------------------------------|
|SEQUENCES|A clone of the parent `SEQUENCES` object. |

---

## Method: clone_cargo

__Description__

Creates and returns a clone of the `cargo` array (the array of `SEQ_RECORD` objects).  The clone is "by value" and not "by reference" so that later changes to the elements of the returned clone will not affect the original object.

__Syntax__

`.clone_cargo()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__

|Type | Description                  |
|-----|------------------------------|
|array|A clone of the `cargo` array. |

---

## Method: create_file_name

__Description__

Creates and returns an appropriate default file name that can be used for saving the information contained in the parent object to the disk. This method uses the organism name as the starting point (the organism name found most frequently among the sequence records), and then removes any illegal or non-printable characters. If the most frequent organism name cannot be determined, then the word "sequences" will be used as the file name. The returned file name will have a `.txt` extension if no `format` argument is supplied.

__Syntax__

`.create_file_name(format)`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|format    |string|A string indicating the intended file format, and used for selecting the correct file extension to add to the created file name. Current options are as follows: `"fasta"`. |

__Returns__

|Type  | Description                                               |
|------|-----------------------------------------------------------|
|string|A string containing a default file name for the sequences. |

---

## Method: delete_by

__Description__

Deletes sequence records from the parent object based on the supplied arguments. This methd examines each sequence record (`SEQ_RECORD` object in the `cargo` element of the parent object) and deletes any sequence record where `.info[parameter] === filter`.

__Syntax__

`.delete_by(parameter, filter)`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|parameter |string|The name of the element within the `SEQ_INFO` object of each sequence record (`SEQ_RECORD` object) that is to be tested. |
|filter    |string, number, or array |If _filter_ is either a string or a number, then the method deletes any sequence record (`SEQ_RECORD` object in the `cargo` element) where `.info[parameter] === filter`. If _filter_ is an array, then the method iteratively calls itself using each element of the array as the argument for the _filter_ parameter. |

__Returns__

|Type  | Description |
|------|-------------|
|None  |None         |

---

## Method: delete_by_accession

__Description__

Deletes any sequence record (`SEQ_RECORD` object in the `cargo` element of the parent object) where the accession is equal to the _filter_ parameter.

__Syntax__

`.delete_by_accession(filter)`

__Parameters__

|Parameter |Type  | Description                                                          |
|----------|------|----------------------------------------------------------------------|
|filter    |string|The accession to be tested against for deletion of a sequence record. |

__Returns__

|Type  | Description |
|------|-------------|
|None  |None         |

---

## Method: delete_by_database

__Description__

Deletes any sequence record (`SEQ_RECORD` object in the `cargo` element of the parent object) where the database information is equal to the _filter_ parameter.

__Syntax__

`.delete_by_database(filter)`

__Parameters__

|Parameter |Type  | Description                                                                     |
|----------|------|---------------------------------------------------------------------------------|
|filter    |string|The database information to be tested against for deletion of a sequence record. |

__Returns__

|Type  | Description |
|------|-------------|
|None  |None         |

---

## Method: delete_by_exception

__Description__

Deletes any sequence record (`SEQ_RECORD` object in the `cargo` element of the parent object) where the exception information is equal to the _filter_ parameter. Note: `exception` is an optional (not always present) element of the `SEQ_INFO` object.  It is included only if an "exception" parameter is present in the defline of an NCBI-style FASTA file when the sequence information is loaded using the `load_fasta_file` method.

__Syntax__

`.delete_by_exception(filter)`

__Parameters__

|Parameter |Type  | Description                                                          |
|----------|------|----------------------------------------------------------------------------------|
|filter    |string|The exception information to be tested against for deletion of a sequence record. |

__Returns__

|Type  | Description |
|------|-------------|
|None  |None         |

---

## Method: delete_by_gene_name

__Description__

Deletes any sequence record (`SEQ_RECORD` object in the `cargo` element of the parent object) where the gene name is equal to the _filter_ parameter.

__Syntax__

`.delete_by_gene_name(filter)`

__Parameters__

|Parameter |Type  | Description                                                          |
|----------|------|----------------------------------------------------------------------|
|filter    |string|The gene name to be tested against for deletion of a sequence record. |

__Returns__

|Type  | Description |
|------|-------------|
|None  |None         |

---

## Method: delete_by_location

__Description__

Deletes any sequence record (`SEQ_RECORD` object in the `cargo` element of the parent object) where the location information is equal to the _filter_ parameter. The location information is meant to represent the subcellular, or tissue-level, location where the gene is expressed.

__Syntax__

`.delete_by_location(filter)`

__Parameters__

|Parameter |Type  | Description                                                                     |
|----------|------|---------------------------------------------------------------------------------|
|filter    |string|The location information to be tested against for deletion of a sequence record. |

__Returns__

|Type  | Description |
|------|-------------|
|None  |None         |

---

## Method: delete_by_organism_name

__Description__

Deletes any sequence record (`SEQ_RECORD` object in the `cargo` element of the parent object) where the organism name is equal to the _filter_ parameter.

__Syntax__

`.delete_by_organism_name(filter)`

__Parameters__

|Parameter |Type  | Description                                                          |
|----------|------|----------------------------------------------------------------------|
|filter    |string|The organism name to be tested against for deletion of a sequence record. |

__Returns__

|Type  | Description |
|------|-------------|
|None  |None         |

---

## Method: delete_by_protein_id

__Description__

Deletes any sequence record (`SEQ_RECORD` object in the `cargo` element of the parent object) where the protein ID is equal to the _filter_ parameter.

__Syntax__

`.delete_by_protein_id(filter)`

__Parameters__

|Parameter |Type  | Description                                                           |
|----------|------|-----------------------------------------------------------------------|
|filter    |string|The protein ID to be tested against for deletion of a sequence record. |

__Returns__

|Type  | Description |
|------|-------------|
|None  |None         |

---

## Method: delete_by_protein_name

__Description__

Deletes any sequence record (`SEQ_RECORD` object in the `cargo` element of the parent object) where the protein name is equal to the _filter_ parameter.

__Syntax__

`.delete_by_protein_name(filter)`

__Parameters__

|Parameter |Type  | Description                                                           |
|----------|------|-----------------------------------------------------------------------|
|filter    |string|The protein name to be tested against for deletion of a sequence record. |

__Returns__

|Type  | Description |
|------|-------------|
|None  |None         |

---

## Method: delete_by_pseudogene

__Description__

Deletes any sequence record (`SEQ_RECORD` object in the `cargo` element of the parent object) where the pseudogene or pseudo elements are equal to the _filter_ parameter. Note: `pseudogene` and `pseudo` are optional (not always present) elements of the `SEQ_INFO` object.  These are included only if the "pseudogene" or "pseudo" parameters are present in the defline of an NCBI-style FASTA file when the sequence information is loaded using the `load_fasta_file` method.

__Syntax__

`.delete_by_pseudogene(filter)`

__Parameters__

|Parameter |Type  | Description                                                                                              |
|----------|------|----------------------------------------------------------------------------------------------------------|
|filter    |string|The value of the `pseudogene` or `pseudo` element to be tested against for deletion of a sequence record. |

__Returns__

|Type  | Description |
|------|-------------|
|None  |None         |

---

## Method: delete_by_sequence_name

__Description__

Deletes any sequence record (`SEQ_RECORD` object in the `cargo` element of the parent object) where the sequence name is equal to the _filter_ parameter.

__Syntax__

`.delete_by_sequence_name(filter)`

__Parameters__

|Parameter |Type  | Description                                                          |
|----------|------|----------------------------------------------------------------------|
|filter    |string|The sequence name to be tested against for deletion of a sequence record. |

__Returns__

|Type  | Description |
|------|-------------|
|None  |None         |

---

## Method: delete_by_sequence_type

__Description__

Deletes any sequence record (`SEQ_RECORD` object in the `cargo` element of the parent object) where the sequence type is equal to the _filter_ parameter. Expected sequence types include the following: "amino acids", "nucleotides", or "unknown".

__Syntax__

`.delete_by_sequence_type(filter)`

__Parameters__

|Parameter |Type  | Description                                                          |
|----------|------|----------------------------------------------------------------------|
|filter    |string|The sequence type to be tested against for deletion of a sequence record. |

__Returns__

|Type  | Description |
|------|-------------|
|None  |None         |

---

## Method: delete_by_status

__Description__

Deletes any sequence record (`SEQ_RECORD` object in the `cargo` element of the parent object) where the status is equal to the _filter_ parameter. Expected sequence status values include the following: "hypothetical protein", "low quality", "partial", or "probable".

__Syntax__

`.delete_by_status(filter)`

__Parameters__

|Parameter |Type  | Description                                                          |
|----------|------|----------------------------------------------------------------------|
|filter    |string|The status to be tested against for deletion of a sequence record. |

__Returns__

|Type  | Description |
|------|-------------|
|None  |None         |

---

## Method: filter_by

__Description__

Returns a new `SEQUENCES` object containing clones of selected `SEQ_RECORD` objects.  The `SEQ_RECORD` objects are selected if (1) their `SEQ_INFO` element contains the element specified by __parameter__, and (2) that element is equal to __filter__.

In other words, a `SEQ_RECORD` element is selected if:

`.info[parameter] === filter`

Cloning of the `SEQ_RECORD` objects is by value; not by reference.

__Syntax__

`.filter_by(parameter, filter)`

__Parameters__

|Parameter |Type  | Description                                                          |
|----------|------|----------------------------------------------------------------------|
|parameter |string|The name of the element to be searched as a criterion for returning a filtered set of sequences.  Specifically, __parameter__ should be the name of an element of the `SEQ_INFO` object. |
|filter    |string|The value to be tested against for returning a filtered set of sequences.    |

__Returns__

|Type     | Description |
|---------|-------------|
|SEQUENCES|A new `SEQUENCES` object containing clones of the `SEQ_RECORD` objects selected by the filtering process. |

---

## Method: filter_by_accession

__Description__

Returns a new `SEQUENCES` object containing clones of selected `SEQ_RECORD` objects.  The `SEQ_RECORD` objects are selected if their associated accession is equal to the supplies `filter` argument.

__Syntax__

`.filter_by_accession(filter)`

__Parameters__

|Parameter |Type  | Description                                                                  |
|----------|------|------------------------------------------------------------------------------|
|filter    |string|The accession to be tested against for returning a filtered set of sequences. |

__Returns__

|Type     | Description |
|---------|-------------|
|SEQUENCES|A new `SEQUENCES` object containing clones of the `SEQ_RECORD` objects selected by the filtering process. |

---

## Method: filter_by_database

__Description__

Returns a new `SEQUENCES` object containing clones of selected `SEQ_RECORD` objects.  The `SEQ_RECORD` objects are selected if their associated database value is equal to the supplies `filter` argument.

__Syntax__

`.filter_by_database(filter)`

__Parameters__

|Parameter |Type  | Description                                                                       |
|----------|------|-----------------------------------------------------------------------------------|
|filter    |string|The database value to be tested against for returning a filtered set of sequences. |

__Returns__

|Type     | Description |
|---------|-------------|
|SEQUENCES|A new `SEQUENCES` object containing clones of the `SEQ_RECORD` objects selected by the filtering process. |

---

## Method: filter_by_exception

__Description__

Returns a new `SEQUENCES` object containing clones of selected `SEQ_RECORD` objects.  The `SEQ_RECORD` objects are selected if their associated exception value is equal to the supplies `filter` argument. Note: `exception` is an optional (not always present) element of the `SEQ_INFO` object.  It is included only if an "exception" parameter is present in the defline of an NCBI-style FASTA file when the sequence information is loaded using the `load_fasta_file` method.

__Syntax__

`.filter_by_exception(filter)`

__Parameters__

|Parameter |Type  | Description                                                                       |
|----------|------|-----------------------------------------------------------------------------------|
|filter    |string|The exception value to be tested against for returning a filtered set of sequences. |

__Returns__

|Type     | Description |
|---------|-------------|
|SEQUENCES|A new `SEQUENCES` object containing clones of the `SEQ_RECORD` objects selected by the filtering process. |

---

## Method: filter_by_location

__Description__

Returns a new `SEQUENCES` object containing clones of selected `SEQ_RECORD` objects.  The `SEQ_RECORD` objects are selected if their associated location value is equal to the supplies `filter` argument.

__Syntax__

`.filter_by_location(filter)`

__Parameters__

|Parameter |Type  | Description                                                                       |
|----------|------|-----------------------------------------------------------------------------------|
|filter    |string|The location value to be tested against for returning a filtered set of sequences. |

__Returns__

|Type     | Description |
|---------|-------------|
|SEQUENCES|A new `SEQUENCES` object containing clones of the `SEQ_RECORD` objects selected by the filtering process. |

---

## Method: filter_by_gene_name

__Description__

Returns a new `SEQUENCES` object containing clones of selected `SEQ_RECORD` objects.  The `SEQ_RECORD` objects are selected if their associated gene name is equal to the supplies `filter` argument.

__Syntax__

`.filter_by_gene_name(filter)`

__Parameters__

|Parameter |Type  | Description                                                                  |
|----------|------|------------------------------------------------------------------------------|
|filter    |string|The gene name to be tested against for returning a filtered set of sequences. |

__Returns__

|Type     | Description |
|---------|-------------|
|SEQUENCES|A new `SEQUENCES` object containing clones of the `SEQ_RECORD` objects selected by the filtering process. |

---

## Method: filter_by_organism_name

__Description__

Returns a new `SEQUENCES` object containing clones of selected `SEQ_RECORD` objects.  The `SEQ_RECORD` objects are selected if their associated organism name is equal to the supplies `filter` argument.

__Syntax__

`.filter_by_organism_name(filter)`

__Parameters__

|Parameter |Type  | Description                                                                      |
|----------|------|----------------------------------------------------------------------------------|
|filter    |string|The organism name to be tested against for returning a filtered set of sequences. |

__Returns__

|Type     | Description |
|---------|-------------|
|SEQUENCES|A new `SEQUENCES` object containing clones of the `SEQ_RECORD` objects selected by the filtering process. |

---

## Method: filter_by_protein_id

__Description__

Returns a new `SEQUENCES` object containing clones of selected `SEQ_RECORD` objects.  The `SEQ_RECORD` objects are selected if their associated protein ID is equal to the supplies `filter` argument.

__Syntax__

`.filter_by_protein_id(filter)`

__Parameters__

|Parameter |Type  | Description                                                                   |
|----------|------|-------------------------------------------------------------------------------|
|filter    |string|The protein ID to be tested against for returning a filtered set of sequences. |

__Returns__

|Type     | Description |
|---------|-------------|
|SEQUENCES|A new `SEQUENCES` object containing clones of the `SEQ_RECORD` objects selected by the filtering process. |

---

## Method: filter_by_protein_name

__Description__

Returns a new `SEQUENCES` object containing clones of selected `SEQ_RECORD` objects.  The `SEQ_RECORD` objects are selected if their associated protein name is equal to the supplies `filter` argument.

__Syntax__

`.filter_by_protein_name(filter)`

__Parameters__

|Parameter |Type  | Description                                                                     |
|----------|------|---------------------------------------------------------------------------------|
|filter    |string|The protein name to be tested against for returning a filtered set of sequences. |

__Returns__

|Type     | Description |
|---------|-------------|
|SEQUENCES|A new `SEQUENCES` object containing clones of the `SEQ_RECORD` objects selected by the filtering process. |

---

## Method: filter_by_pseudogene

__Description__

Returns a new `SEQUENCES` object containing clones of selected `SEQ_RECORD` objects.  The `SEQ_RECORD` objects are selected if their associated pseudogene is equal to the supplies `filter` argument. Note: `pseudogene` and `pseudo` are optional (not always present) elements of the `SEQ_INFO` object.  These are included only if the "pseudogene" or "pseudo" parameters are present in the defline of an NCBI-style FASTA file when the sequence information is loaded using the `load_fasta_file` method.

__Syntax__

`.filter_by_pseudogene(filter)`

__Parameters__

|Parameter |Type  | Description                                                                   |
|----------|------|-------------------------------------------------------------------------------|
|filter    |string|The pseudogene to be tested against for returning a filtered set of sequences. |

__Returns__

|Type     | Description |
|---------|-------------|
|SEQUENCES|A new `SEQUENCES` object containing clones of the `SEQ_RECORD` objects selected by the filtering process. |

---

## Method: filter_by_sequence_name

__Description__

Returns a new `SEQUENCES` object containing clones of selected `SEQ_RECORD` objects.  The `SEQ_RECORD` objects are selected if their associated sequence name is equal to the supplies `filter` argument.

__Syntax__

`.filter_by_sequence_name(filter)`

__Parameters__

|Parameter |Type  | Description                                                                      |
|----------|------|----------------------------------------------------------------------------------|
|filter    |string|The sequence name to be tested against for returning a filtered set of sequences. |

__Returns__

|Type     | Description |
|---------|-------------|
|SEQUENCES|A new `SEQUENCES` object containing clones of the `SEQ_RECORD` objects selected by the filtering process. |

---

## Method: filter_by_sequence_type

__Description__

Returns a new `SEQUENCES` object containing clones of selected `SEQ_RECORD` objects.  The `SEQ_RECORD` objects are selected if their associated sequence type is equal to the supplies `filter` argument.

__Syntax__

`.filter_by_sequence_type(filter)`

__Parameters__

|Parameter |Type  | Description                                                                      |
|----------|------|----------------------------------------------------------------------------------|
|filter    |string|The sequence type to be tested against for returning a filtered set of sequences. |

__Returns__

|Type     | Description |
|---------|-------------|
|SEQUENCES|A new `SEQUENCES` object containing clones of the `SEQ_RECORD` objects selected by the filtering process. |

---

## Method: filter_by_status

__Description__

Returns a new `SEQUENCES` object containing clones of selected `SEQ_RECORD` objects.  The `SEQ_RECORD` objects are selected if their associated status is equal to the supplies `filter` argument.

__Syntax__

`.filter_by_status(filter)`

__Parameters__

|Parameter |Type  | Description                                                               |
|----------|------|---------------------------------------------------------------------------|
|filter    |string|The status to be tested against for returning a filtered set of sequences. |

__Returns__

|Type     | Description |
|---------|-------------|
|SEQUENCES|A new `SEQUENCES` object containing clones of the `SEQ_RECORD` objects selected by the filtering process. |

---

## Method: get_consensus

__Description__

Returns the value of the specified `SEQ_INFO` element that appears within the parent object with the greatest frequency. For example, if the parent `SEQUENCES` object contains 5 sequences, three of which have a `SEQ_INFO.organism` element with the value "unknown", and two of which have a `SEQ_INFO.organism` element with the value "Homo sapiens", calling `.get_consensus("organism")` will return "unknown" since this value appears most often.

__Syntax__

`.get_consensus(parameter)`

__Parameters__

|Parameter |Type  | Description                                       |
|----------|------|---------------------------------------------------|
|parameter |string|The name of the `SEQ_INFO` element to be queried.  |

__Returns__

|Type     | Description                                                                                              |
|---------|----------------------------------------------------------------------------------------------------------|
|string   |The specified `SEQ_INFO` element value that appears within the parent object with the greatest frequency. |

---

## Method: get_consensus_accession

__Description__

Returns the value of `SEQ_INFO.accession` that appears within the parent object with the greatest frequency. (See the `.get_consensus` method above for more details.)

__Syntax__

`.get_consensus_accession()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__

|Type     | Description                                                                                      |
|---------|--------------------------------------------------------------------------------------------------|
|string   |The `SEQ_INFO.accession` value that appears within the parent object with the greatest frequency. |

---

## Method: get_consensus_database

__Description__

Returns the value of `SEQ_INFO.database` that appears within the parent object with the greatest frequency. (See the `.get_consensus` method above for more details.)

__Syntax__

`.get_consensus_database()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__

|Type     | Description                                                                                     |
|---------|-------------------------------------------------------------------------------------------------|
|string   |The `SEQ_INFO.database` value that appears within the parent object with the greatest frequency. |

---

## Method: get_consensus_exception

__Description__

Returns the value of `SEQ_INFO.exception` that appears within the parent object with the greatest frequency. (See the `.get_consensus` method above for more details.)

__Syntax__

`.get_consensus_exception()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__

|Type     | Description                                                                                      |
|---------|--------------------------------------------------------------------------------------------------|
|string   |The `SEQ_INFO.exception` value that appears within the parent object with the greatest frequency. |

---

## Method: get_consensus_location

__Description__

Returns the value of `SEQ_INFO.location` that appears within the parent object with the greatest frequency. (See the `.get_consensus` method above for more details.)

__Syntax__

`.get_consensus_location()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__

|Type     | Description                                                                                     |
|---------|-------------------------------------------------------------------------------------------------|
|string   |The `SEQ_INFO.location` value that appears within the parent object with the greatest frequency. |

---

## Method: get_consensus_gene_name

__Description__

Returns the value of `SEQ_INFO.gene` that appears within the parent object with the greatest frequency. (See the `.get_consensus` method above for more details.)

__Syntax__

`.get_consensus_gene_name()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__

|Type     | Description                                                                                 |
|---------|---------------------------------------------------------------------------------------------|
|string   |The `SEQ_INFO.gene` value that appears within the parent object with the greatest frequency. |

---

## Method: get_consensus_organism_name

__Description__

Returns the value of `SEQ_INFO.organism` that appears within the parent object with the greatest frequency. (See the `.get_consensus` method above for more details.)

__Syntax__

`.get_consensus_organism_name()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__

|Type     | Description                                                                                     |
|---------|-------------------------------------------------------------------------------------------------|
|string   |The `SEQ_INFO.organism` value that appears within the parent object with the greatest frequency. |

---

## Method: get_consensus_protein_id

__Description__

Returns the value of `SEQ_INFO.protein_id` that appears within the parent object with the greatest frequency. (See the `.get_consensus` method above for more details.)

__Syntax__

`.get_consensus_protein_id()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__

|Type     | Description                                                                                       |
|---------|---------------------------------------------------------------------------------------------------|
|string   |The `SEQ_INFO.protein_id` value that appears within the parent object with the greatest frequency. |

---

## Method: get_consensus_protein_name

__Description__

Returns the value of `SEQ_INFO.protein` that appears within the parent object with the greatest frequency. (See the `.get_consensus` method above for more details.)

__Syntax__

`.get_consensus_protein_name()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__

|Type     | Description                                                                                    |
|---------|------------------------------------------------------------------------------------------------|
|string   |The `SEQ_INFO.protein` value that appears within the parent object with the greatest frequency. |

---

## Method: get_consensus_sequence_name

__Description__

Returns the value of `SEQ_INFO.seq_name` that appears within the parent object with the greatest frequency. (See the `.get_consensus` method above for more details.)

__Syntax__

`.get_consensus_sequence_name()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__

|Type     | Description                                                                                     |
|---------|-------------------------------------------------------------------------------------------------|
|string   |The `SEQ_INFO.seq_name` value that appears within the parent object with the greatest frequency. |

---

## Method: get_consensus_sequence_type

__Description__

Returns the value of `SEQ_INFO.seq_type` that appears within the parent object with the greatest frequency. (See the `.get_consensus` method above for more details.)

__Syntax__

`.get_consensus_sequence_type()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__

|Type     | Description                                                                                     |
|---------|-------------------------------------------------------------------------------------------------|
|string   |The `SEQ_INFO.seq_type` value that appears within the parent object with the greatest frequency. |

---

## Method: get_consensus_status

__Description__

Returns the value of `SEQ_INFO.status` that appears within the parent object with the greatest frequency. (See the `.get_consensus` method above for more details.)

__Syntax__

`.get_consensus_status()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__

|Type     | Description                                                                                   |
|---------|-----------------------------------------------------------------------------------------------|
|string   |The `SEQ_INFO.status` value that appears within the parent object with the greatest frequency. |

---

## Method: get_number_of_records

__Description__

Returns the number of `SEQ_RECORD` objects that appear within the parent object. The returned value is equivalent to `this.cargo.length`.

__Syntax__

`.get_number_of_records()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__

|Type     | Description                                                             |
|---------|-------------------------------------------------------------------------|
|number   |The number of `SEQ_RECORD` objects that appear within the parent object. |

---

## Method: get_number_sequence_type

__Description__

Returns a string indicating the types of sequences found within the parent object.

__Syntax__

`.get_sequence_type()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__

|Type     | Description                                                             |
|---------|-------------------------------------------------------------------------|
|string   |The method returns either "amino acids", "nucleotides", "mixed" (if more than one type of sequence is found), or "unknown". |

---
