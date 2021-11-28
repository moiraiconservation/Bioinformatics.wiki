# SEQUENCES Methods

---

## Method: add

__Description__\
Adds a new sequence record to the parent object. More specifically, this method appends a `SEQ_RECORD` object onto the `cargo` array element of the parent object.

__Syntax__\
`.add(record)`

__Parameters__

|Parameter |Type      | Description |
|----------|----------|-------------|
|Record    |SEQ_RECORD|A sequence record (`SEQ_RECORD` object) to be added to the `cargo` array element. |

__Returns__\
None.

---

## Method: clear

__Description__\
Sets the `cargo` element of the parent object to an empty array.

__Syntax__\
`.clear()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__\
None.

---

## Method: clone

__Description__\
Creates and returns a clone of the `cargo` array (the array of `SEQ_RECORD` objects).  The clone is "by value" and not "by reference" so that later changes to the elements of the returned clone will not affect the original object.

__Syntax__\
`.clone()`

__Parameters__

|Parameter |Type  | Description |
|----------|------|-------------|
|None      |None  |None         |

__Returns__\
Returns a clone of the `cargo` array.

