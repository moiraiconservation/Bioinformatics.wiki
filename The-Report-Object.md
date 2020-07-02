# The Report Object

Both multithread functions and single-thread primary functions are expected to return an array consisting of one or more report objects.  The default values are shown below:
```javascript

function Report(batch) {
  if (typeof(batch) === 'undefined') { batch = 1; }
  this.batch            = batch;
  this.bit_score        = 0.0;
  this.characters       = 0;
  this.data             = undefined;
  this.expect           = 10.0;
  this.hsp              = [];
  this.hsp_gaps         = 0;
  this.identity         = 0;
  this.nat_score        = 0.0;
  this.p_value          = 1.0;
  this.percent_identity = 0.0;
  this.query            = "";
  this.query_coverage   = 0;
  this.query_length     = 0;
  this.score            = 0;
  this.significant      = false;
  this.subject          = "";
  this.threshold        = 0.05;
}
````

**Object Elements**

`batch`


An element used to keep track of objects during multithreading.

`bit_score`


The overall raw score or sum score of an alignment expressed in bits.

`characters`


The number of total query characters among the HSPs, excluding gaps.

`data`


The associated subject object.  Including the data element allows for the possibility of passing additional user-defined data in with the subject array argument and having that data returned by the function.

`expect`


The overall expect (E-value) of an alignment.

`hsp`


An array containing high-scoring segment pair (HSP) objects associated with this alignment.

`hsp_gaps`


The number of gaps in the query sequence between high-scoring segment pairs.  This statistic is used in calculating some versions of a sum score.

`identity`


The number of characters in the HSPs that aligned to identical characters in the subject sequence.

`nat_score`


The overall raw score or sum score of an alignment expressed in nats.

`p_value`


The p-value of an alignment.

`percent_identity`


Calculated as `identity` / `characters` x 100.

`query`


The query sequence.


`query_coverage`


The number of query characters among the HSPs, excluding gaps, divided by the total characters within the query sequence.
Calculated as `characters` / `query_length` X 100.


`query_length`


The total number of characters within the query sequence.

`score`


The overall raw score or sum score of an alignment.

`significant`


A Boolean indicating if the alignment is statistically significant (i.e., the p-value is below the threshold).

`subject`


The subject sequence.

`threshold`


The p-value significance threshold used for determining the statistical significance of an alignment.  This may vary based on the method of multiple significance testing correction used.

