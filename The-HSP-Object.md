# The HSP Object

The high-scoring segment pair (HSP) object is shown below with default values:

```javascript

function HSP() {
  this.bit_score        = 0.0;
  this.centroid         = { };
  this.centroid.query   = 0;
  this.centroid.subject = 0;
  this.changed          = true;
  this.characters       = 0;
  this.diagonal         = 0;
  this.expect           = 10.0;
  this.extended         = false;
  this.gapped_alignment = false;
  this.gaps             = 0;
  this.identity         = 0;
  this.keep             = true;
  this.nat_score        = 0.0;
  this.p_value          = 1.0;
  this.percent_gaps     = 0.0;
  this.percent_identity = 0.0;
  this.query_end        = 0;
  this.query_start      = 0;
  this.score            = 0;
  this.subject_end      = 0;
  this.subject_start    = 0;
}

````

**Object Elements**

`bit_score`



The overall raw score of the HSP expressed in bits.

`centroid`



The central tendency of an HSP, expressed as a pair of indices (one for the query segment and one for the subject segment). These value can be calculated several different ways, including (but not limited to) the indices of the characters midway along the length of the query and subject sequences within the HSP range (standard method); the index positions within the HSP range for which half of the score of the HSP lies to either side (exonerate method); or the indices of the central characters within the highest scoring eleven-character word hit within the HSP (X-drop method). The `calculate_hsp_centroids` function takes a "method" argument that lets the user pick the method for calculation.

`centroid.query`



The centroid index of the query segment.

`centroid.subject`



The centroid index of the subject segment.

`changed`



A Boolean indicating if this HSP has been altered in any way since the last time its statistics were calculated.

`characters`



The number of characters in the query sequence within the range of the HSP.

`diagonal`



A number indicating the specific "diagonal" that the HSP lies on. In this case, the "diagonal" is the diagonal path of a real or hypothetical dynamic programing matrix, and can be calculated as `query_start` - `subject_start`.

`expect`



The overall expect (E-value) of the HSP.

`extended`



A Boolean indicating if the length of the HSP has been extend by one of the HSP extension functions.

`gapped_alignment`



A Boolean indicating if this HSP is the result of an alignment that allows gaps.

`gaps`



The total number of gap characters in the query sequence.

`identity`



The number of characters in the query sequence that aligned to identical characters in the subject sequence, within the range of the HSP.

`keep`



A Boolean meant for internal use. This value is set to true by default, but will be set to false if the HSP has been flagged for removal by a filtering function. By definition, this element should always be set to true for any HSP returned to the user.

`nat_score`



The overall raw score of the HSP expressed in nats.

`p_value`



The p-value of the HSP.

`percent_gaps`



(gaps / characters) X 100

`percent_identity`



(identity / characters) X 100

`query_end`



The ending character number in the query sequence of the HSP.

`query_start`



The starting character number in the query sequence of the HSP.

`score`



The overall raw score of the HSP.

`subject_end`



The ending character number in the subject sequence of the HSP.

`subject_start`



The starting character number in the subject sequence of the HSP.

