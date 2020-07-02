# Overview

The `alignment.js` file is designed to be implemented as a JavaScript web worker and contains the data objects and functions necessary to perform bioinformatics alignment-based operations, such as global, local, and semiglobal alignments, as well as various types of BLAST searches.  The objects and functions in this file are divided into three general categories as follows:





1. Objects and functions associated with the management of multithreading.  These include the `onmessage` function, and the `Alignment` constructor along with its two primary methods `add_job` and `create_worker`.



2. Functions associated with single-thread tasks.  These can be further divided into (a) primary functions associated with the analysis of protein or nucleotide sequences, and (b) secondary supporting functions that provide mathematical and string manipulation capabilities.



3. Functions associated with multi-threaded tasks (and which usually consist of series of calls to single-thread tasks.



Both, multithread functions and single-thread primary functions are expected to take the following three arguments:





1. `query`: This argument represents the protein or nucleotide sequence that is being investigated.  Traditionally, this sequence will correspond to the i index (rows) of a scoring or dynamic programming matrix.



2. `subject`: This argument represents a single protein or nucleotide sequence object, or an array of protein or nucleotide sequences objects.  The "subject" contains the sequence (or sequences) that the query is being search against or aligned against, and traditionally this will correspond to the j index (columns) of a scoring or dynamic programming matrix. For single-thread primary functions, the subject should consist of a single object with the proper character sequence stored in the "sequence" element.  For multi-thread functions, the subject should consist of an array of objects, each with its own sequence element.  For these functions, actions applied to each element of the subject array will be passed to separate threads.



3. `options`: This argument represents an object of Booleans, integers, and floating-point values intended to control the operation of the function.





Functions may also take a `workerNumber` argument.  This argument is used internally to manage multithreading, and should not be passed to the function by the user.

