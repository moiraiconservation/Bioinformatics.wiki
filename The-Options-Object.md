# The Options Object

The `Options` object is one of the three standard arguments that are meant to be passed to all multithread functions and single-thread primary functions of the `Alignment.js` file.  The elements of this object determine the behavior of these functions.  The default values are shown below.
```javascript

function Options() {
  this.score        = { };
  this.search_space = { };
  this.seed         = { };
  this.x_drop       = { };
  this.batch                        = 0;
  this.evaluation_method            = "standard";
  this.expect_threshold_1           = 10.00;
  this.expect_threshold_2           = 0.001;
  this.multithreading               = true;
  this.score.gap_extend             = 1;
  this.score.gap_open               = 11;
  this.score.gapped                 = false;
  this.score.matrix                 = BLOSUM62;
  this.score.rescale_matrix         = false;
  this.search_space.num_characters  = 0;
  this.search_space.num_sequences   = 0;
  this.seed.exact_match             = false;
  this.seed.filter_low_complexity   = true;
  this.seed.max_number              = 10000;
  this.seed.score_threshold         = 11;
  this.seed.word_size               = 4;
  this.single_hit_algorithm         = false;
  this.two_hit_window_size          = 40;
  this.x_drop.X1                    = 7;
  this.x_drop.X2                    = 15;
  this.x_drop.X2_trigger            = 22;
}
````

**Object Elements**

`batch`


Used to pass multithreading information to functions.  This value is not intended to be set by the user.

`evaluation_method`


A string that contains the name of the HSP evaluation method to be used.  Options include "standard" and "genblasta."


`expect_threshold_1`


The expect (E-value) threshold for keeping high-scoring segment pairs after performing the ungapped X-drop algorithm during a BLAST search.


`expect_threshold_2`


The expect (E-value) threshold for keeping high-scoring segment pairs.
Equivalent to the `-e` command line option for NCBI BLAST.


`multithreading`


A Boolean value indicating if multithreading will be used.

`score.gap_extend`


The affine gap extension penalty.
Equivalent to the `-E` command line option for NCBI BLAST.


`score.gap_open`


The affine gap opening penalty.  (Also called the gap existence penalty.)
Equivalent to the `-G` command line option for NCBI BLAST.


`score.gapped`


A Boolean value indicating if gaps are allowed within either an alignment or an HSP.
Equivalent to the `-g` command line option for NCBI BLAST.


`score.matrix`


A 2-dimensional scoring matrix (e.g., PAM120 or BLOSUM62).
Equivalent to the `-M` command line option for NCBI BLAST.


`score.rescaled_matrix`


A Boolean value indicating if scoring matrix rescaling should be attempted based on the composition of the query and subject sequences.

`search_space.num_characters`


The total number of sequence characters among all the entries in a subject database.  This value is used to calculate the adjusted search space (m'n').

`search_space.num_sequences`


The total number of entries in the subject database.  This value is used to calculate the adjusted search space (m'n').

`seed.exact_match`


A Boolean indicating if only exact word matches between the query and subject sequences should be considered as hits.  If this option is set to true, then the word_score_threshold option will be ignored and all exact word matches will be considered.

`seed.filter_low_complexity`


A Boolean that indicates if low-complexity filtering should be applied.
Equivalent to the `-F` command line option for NCBI BLAST.


`seed.max_number`


The maximum number of seeds allowed between two sequences.  This option is provided as a safeguard to prevent extreme lengths of operation time when aligning two sequences, however by default this value is set very high (100 000).

`seed.score_threshold`


The lowest allowed score for registering a match between words.  Also called the neighborhood word threshold score.
Equivalent to the `-f` command line option for NCBI BLAST.


`seed.word_size`


The length in characters of the words to match between the query and subject sequences.
Equivalent to the `-W` command line option for NCBI BLAST.


`single_hit_algorithm`


A Boolean that indicates if the original single-hit BLAST algorithm should be used.  If set to false, then the two-hit algorithm will be employed.
Equivalent to the `-P` command line option for NCBI BLAST.


`two_hit_window_size`


The window size used by the two-hit BLAST algorithm.  High-scoring segment pairs on the same diagonal must be within this window from each other to be extended.  By default, this value is set to the standard BLAST value of 40 characters.
Equivalent to the `-A` command line option for NCBI BLAST.


`x_drop.X1`


When using the ungapped local alignment X-drop algorithm, this is the amount that a score is allowed to drop below the maximum observed score.  This value is in bits.
Equivalent to the `-y` command line option for NCBI BLAST.


`x_drop.X2`


When using the gapped local alignment X-drop algorithm, this is the amount that a score is allowed to drop below the maximum observed score is allowed to drop below the maximum observed score (within an antiparallel of a dynamic programming matrix).  Any scores that drop below this amount will not be recorded. This score is given in bits.
Equivalent to the `-X` command line option for NCBI BLAST.


`x_drop.X2_trigger`


When score.gapped is set to true, then an HSP must have a score above this trigger value (in bits) before it will be evaluated by the gapped x-drop algorithm (the `Alignment.x_drop_extend` function).
Equivalent to the `-N` command line option for PSI-BLAST.

