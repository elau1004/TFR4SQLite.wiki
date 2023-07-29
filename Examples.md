## Basic
Contain **no** header line in the file.
>
A.1) White space delimited file.  White space is defined as the `space` or `tab` character.
>>
rec1Fld1`tab` `space`rec1Fld2`space` `tab`rec1Fld3`LF`<br>
rec2Fld1`space` `tab`rec2Fld2`tab` `space`rec2Fld3`LF`<br>
rec3Fld1`tab` `tab`rec3Fld2`space` `space`rec3Fld3`LF`
>>>
1) Minimum column specification.  Fields are separated by whitespace and record terminated by line feed. All columns are defaulted to `TEXT` data type.
>>>
    CREATE VIRTUAL TABLE myVirtualTable USING tfr.dll (
          'path/to/your/file_*.txt'
          ,field1
          ,field2
          ,field3
    );
>>>
>
An important SQLite concept called "type affinity" which is documented [[here|http://www.sqlite.org/datatype3.html#affinity]].  Even though the fields are defaulted to `TEXT`, you  can still aggregate the numeric value for the field.  It behave more like a spreadsheet.

2) Field delimiters are specified for formality.
>>>
    CREATE VIRTUAL TABLE myVirtualTable USING tfr.dll (
          'path/to/your/file_*.txt'
          ,field1 TERMINATED BY SPACES
          ,field2 TERMINATED BY SPACES
          ,field3 TERMINATED BY '\n'
    ); 
>>>
3) Field data type are specified for formality.  **You should be explicit to convey your intention.**
>>>
    CREATE VIRTUAL TABLE myVirtualTable USING tfr.dll (
          'path/to/your/file_*.txt'
          ,field1 TEXT
          ,field2 INT
          ,field3 REAL
    ); 
>>>
4) Both field delimiter and data type are specified for formality.
>>>
    CREATE VIRTUAL TABLE myVirtualTable USING tfr.dll (
          'path/to/your/file_*.txt'
          ,field1 TEXT TERMINATED BY SPACES
          ,field2 INT  TERMINATED BY SPACES
          ,field3 REAL TERMINATED BY '\n'
    ); 
>
B.1) Non White space delimited file.  Basic `tab` and line feed `LF` delimiters.
>>
rec1Fld1`tab`rec1Fld2`tab`rec1Fld3`LF`<br>
rec2Fld1`tab`rec2Fld2`tab`rec2Fld3`LF`<br>
rec3Fld1`tab`rec3Fld2`tab`rec3Fld3`LF`
>>>
    CREATE VIRTUAL TABLE myVirtualTable USING tfr.dll (
          'path/to/your/file_*.txt'
          ,field1 TERMINATED BY '\t'
          ,field2 TERMINATED BY '\t'
          ,field3 TERMINATED BY '\n'
    );
>
B.2) Non White space delimited file.  Pipe `|` delimiter.
>>
rec1Fld1`|`rec1Fld2`|`rec1Fld3`LF`<br>
rec2Fld1`|`rec2Fld2`|`rec2Fld3`LF`<br>
rec3Fld1`|`rec3Fld2`|`rec3Fld3`LF`
>>>
    CREATE VIRTUAL TABLE myVirtualTable USING tfr.dll (
          'path/to/your/file_*.txt'
          ,field1 TERMINATED BY '|'
          ,field2 TERMINATED BY '|'
          ,field3 TERMINATED BY '\n'
    ); 
>
B.3) Non White space delimited file.  Space-Pipe-Space `space` `|` `space` delimiter.
>>
rec1Fld1`space` `|` `space`rec1Fld2`space` `|` `space`rec1Fld3`LF`<br>
rec2Fld1`space` `|` `space`rec2Fld2`space` `|` `space`rec2Fld3`LF`<br>
rec3Fld1`space` `|` `space`rec3Fld2`space` `|` `space`rec3Fld3`LF`
>>>
    CREATE VIRTUAL TABLE myVirtualTable USING tfr.dll (
          'path/to/your/file_*.txt'
          ,field1 TERMINATED BY ' | '
          ,field2 TERMINATED BY ' | '
          ,field3 TERMINATED BY '\n'
    ); 
>
C.1) Mix delimiters.
>>
rec1Fld1`tab` `space`rec1Fld2`space` `|` `space`rec1Fld3`tab`rec1Fld4`space` `::`rec1Fld5`LF`<br>
rec2Fld1`space` `tab`rec2Fld2`space` `|` `space`rec2Fld3`tab`rec2Fld4`space` `::`rec2Fld5`LF`<br>
rec3Fld1`tab` `space`rec3Fld2`space` `|` `space`rec3Fld3`tab`rec3Fld4`space` `::`rec3Fld5`LF`
>>>
    CREATE VIRTUAL TABLE myVirtualTable USING tfr.dll (
          'path/to/your/file_*.txt'
          ,field1 TERMINATED BY SPACES
          ,field2 TERMINATED BY ' | '
          ,field3 TERMINATED BY '\t'
          ,field4 TERMINATED BY ' ::'
          ,field5 TERMINATED BY '\n'
    ); 
>
C.2) Mix delimiters and data types.
>>
rec1Fld1`tab` `space`123`space` `|` `space`12.3`tab`321`space` `::` `tab`rec1Fld5`LF`<br>
rec2Fld1`space` `tab`456`space` `|` `space`45.6`tab`654`space` `::` `tab`rec2Fld5`LF`<br>
rec3Fld1`tab` `space`789`space` `|` `space`78.9`tab`987`space` `::` `tab`rec3Fld5`LF`
>>>
    CREATE VIRTUAL TABLE myVirtualTable USING tfr.dll (
          'path/to/your/file_*.txt'
          ,field1 TEXT  TERMINATED BY SPACES
          ,field2 INT   TERMINATED BY ' | '
          ,field3 REAL  TERMINATED BY '\t'
          ,field4 INT   TERMINATED BY ' ::\t'
          ,field5       TERMINATED BY '\n'
    ); 
>
D) Value conversion.
>>
rec1Fld1`tab` `space`123`tab` `space`12.3`LF`<br>
rec2Fld1`space` `tab`NA`space` `tab`NA`LF`<br>
rec3Fld1`tab` `space`-1`tab` `space`NULL`LF`
>>
1) Single value conversion
>>
    CREATE VIRTUAL TABLE myVirtualTable USING tfr.dll (
          'path/to/your/file_*.txt'
          ,field1 TEXT
          ,field2 INT   CONVERT 'NA' TO '0'
          ,field3 REAL  CONVERT 'NA' TO '0'
    ); 
>>
2) Multi-value conversion.
>>
    CREATE VIRTUAL TABLE myVirtualTable USING tfr.dll (
          'path/to/your/file_*.txt'
          ,field1 TEXT
          ,field2 INT   CONVERT 'NA' TO '0' CONVERT '-1' TO '0'
          ,field3 REAL  CONVERT 'NA' TO '0' CONVERT 'NULL' TO NULL
    ); 
E) Value decoding.  Percent and Entity decoding.
>>
rec1Fld1`tab`%7CE%3D%7B%5B`tab`&amp;nbsp; &amp;quot; &amp;apos; &amp;amp; &amp;lt; &amp;gt;`LF`<br>
>>
    CREATE VIRTUAL TABLE myVirtualTable USING tfr.dll (
          'path/to/your/file_*.txt'
          ,field1 TEXT
          ,field2 TEXT  ENCODING PERCENT
          ,field3 TEXT  ENCODING ENTITY
    ); 

##Intermediate##
Contain **no** header line in the file.
>
E.1) Fixed position record.
>>
ab_123_e_4.5`LF`<br>
gh_678_k_9.0`LF`
>>
    CREATE VIRTUAL TABLE myVirtualTable USING tfr.dll (
          'path/to/your/file_*.txt'
          ,field1 TEXT  POSITION(1:3)
          ,field2 INT   POSITION(4:6)
          ,field3 REAL  POSITION(10:12)
    ); 


## Advance
Contain **no** header line in the file.
>>
rec1Fld1`tab`&lt;rec1`tab`Fld3&gt;`tab`"rec1`tab`Fld3"`LF`<br>
rec2Fld1`tab`&lt;rec2`tab`Fld3&gt;`tab`"rec2`tab`Fld3"`LF`<br>
>>
F.1) Data enclosed and contain field delimiter that is not intended to be interpreted as a field delimiter.
>>
    CREATE VIRTUAL TABLE myVirtualTable USING tfr.dll (
          'path/to/your/file_*.txt'
          ,field1 TEXT
          ,field2 TEXT  ENCLOSED BY '<' AND '>'
          ,field3 TEXT  ENCLOSED BY '"'
    ); 
>>
F.2) Ignore fields in the file.  These fields will not be available to be queried implicit or explicit.
>>
    CREATE VIRTUAL TABLE myVirtualTable USING tfr.dll (
          'path/to/your/file_*.txt'
          ,field1 TEXT
          ,field2 TEXT  IGNORE
          ,field3 TEXT  ENCLOSED BY '"'
    ); 
>>
F.3) Hide fields in the file.  These fields will not be available to be queried implicit but is available explicitly.
>>
    CREATE VIRTUAL TABLE myVirtualTable USING tfr.dll (
          'path/to/your/file_*.txt'
          ,field1 TEXT
          ,field2 TEXT  HIDDEN
          ,field3 TEXT  ENCLOSED BY '"'
    ); 

Omit beginning lines in the file.
>
G.1) Skip 2 header lines.
>>
~~HDR1Col1`tab`HDR1Col2`tab`HDR1Col3`LF`~~<br>
~~HDR2Col1`tab`HDR2Col2`tab`HDR2Col3`LF`~~<br>
rec1Col1`tab`rec1Col2`tab`rec1Col3`LF`<br>
rec2Col1`tab`rec2Col2`tab`rec2Col3`LF`<br>
rec3Col1`tab`rec3Col2`tab`rec3Col3`LF`
>>
Each file contain 2 header lines that need to be skipped.
>>
    CREATE VIRTUAL TABLE myVirtualTable USING tfr.dll (
          'path/to/your/file_*.txt'  HEADER 2 PERFILE
          ,field1
          ,field2
          ,field3
    ); 
>>
The first file contain 2 header lines that need to be skipped for the entire data set.
>>
    CREATE VIRTUAL TABLE myVirtualTable USING tfr.dll (
          'path/to/your/file_*.txt'  HEADER 2 DATASET
          ,field1
          ,field2
          ,field3
    ); 
>
G.2) Skip 2 data lines.
>>
~~rec1Col1`tab`rec1Col2`tab`rec1Col3`LF`~~<br>
~~rec2Col1`tab`rec2Col2`tab`rec2Col3`LF`~~<br>
rec3Col1`tab`rec3Col2`tab`rec3Col3`LF`
>>
Each file contain 2 data lines that need to be skipped.
>>
    CREATE VIRTUAL TABLE myVirtualTable USING tfr.dll (
          'path/to/your/file_*.txt'  SKIP 2 PERFILE
          ,field1
          ,field2
          ,field3
    ); 
>>
The first file contain 2 data lines that need to be skipped for the entire data set.
>>
    CREATE VIRTUAL TABLE myVirtualTable USING tfr.dll (
          'path/to/your/file_*.txt'  SKIP 2 DATASET
          ,field1
          ,field2
          ,field3
    ); 
>
G.3) Skiiping combination.  Headers are skipped first before data records.
>>
The entire data set contain 1 header line and 2 data lines to be skipped.
>>>
**~~FILE1HDR1COL1`tab`FILE1HDR1COL2`tab`FILE1HDR1COL3`LF`~~**<br>
~~file1rec1Col1`tab`file1rec1Col2`tab`file1rec1Col3`LF`~~<br>
>>>
~~file2rec1Col1`tab`file2rec1Col2`tab`file2rec1Col3`LF`~~<br>
file2rec2Col1`tab`file2rec2Col2`tab`file2rec2Col3`LF`<br>
file2rec3Col1`tab`file2rec3Col2`tab`file2rec3Col3`LF`
>>
    CREATE VIRTUAL TABLE myVirtualTable USING tfr.dll (
          'path/to/your/file_*.txt'  HEADER 1 DATASET SKIP 2 DATASET
          ,field1
          ,field2
          ,field3
    ); 
>
>>
The entire data set contain 1 header line and each file contain 2 data lines to be skipped.
>>>
**~~FILE1HDR1COL1`tab`FILE1HDR1COL2`tab`FILE1HDR1COL3`LF`~~**<br>
~~file1rec1Col1`tab`file1rec1Col2`tab`file1rec1Col3`LF`~~<br>
>>>
~~file2rec1Col1`tab`file2rec1Col2`tab`file2rec1Col3`LF`~~<br>
~~file2rec2Col1`tab`file2rec2Col2`tab`file2rec2Col3`LF`~~<br>
file2rec3Col1`tab`file2rec3Col2`tab`file2rec3Col3`LF`
>>
    CREATE VIRTUAL TABLE myVirtualTable USING tfr.dll (
          'path/to/your/file_*.txt'  HEADER 1 DATASET SKIP 2 PERFILE
          ,field1
          ,field2
          ,field3
    ); 
>
>>
Each file contain 1 header line and 2 data lines to be skipped.
>>>
**~~FILE1HDR1COL1`tab`FILE1HDR1COL2`tab`FILE1HDR1COL3`LF`~~**<br>
~~file1rec1Col1`tab`file1rec1Col2`tab`file1rec1Col3`LF`~~<br>
>>>
**~~FILE2HDR1COL1`tab`FILE2HDR1COL2`tab`FILE2HDR1COL3`LF`~~**<br>
~~file2rec1Col1`tab`file2rec1Col2`tab`file2rec1Col3`LF`~~<br>
~~file2rec2Col1`tab`file2rec2Col2`tab`file2rec2Col3`LF`~~<br>
file2rec3Col1`tab`file2rec3Col2`tab`file2rec3Col3`LF`
>>
    CREATE VIRTUAL TABLE myVirtualTable USING tfr.dll (
          'path/to/your/file_*.txt'  HEADER 1 PERFILE SKIP 2 PERFILE
          ,field1
          ,field2
          ,field3
    ); 
>
>>
Each file contain 1 header line and 2 data lines to be skipped for the entire dataset.
>>>
**~~FILE1HDR1COL1`tab`FILE1HDR1COL2`tab`FILE1HDR1COL3`LF`~~**<br>
~~file1rec1Col1`tab`file1rec1Col2`tab`file1rec1Col3`LF`~~<br>
>>>
**~~FILE2HDR1COL1`tab`FILE2HDR1COL2`tab`FILE2HDR1COL3`LF`~~**<br>
~~file2rec1Col1`tab`file2rec1Col2`tab`file2rec1Col3`LF`~~<br>
file2rec2Col1`tab`file2rec2Col2`tab`file2rec2Col3`LF`<br>
file2rec3Col1`tab`file2rec3Col2`tab`file2rec3Col3`LF`
>>
    CREATE VIRTUAL TABLE myVirtualTable USING tfr.dll (
          'path/to/your/file_*.txt'  HEADER 1 PERFILE SKIP 2 DATASET
          ,field1
          ,field2
          ,field3
    ); 
>

## Extreme
This is not available yet but stated here as my priority to work on this as time permits
>
Reading URL with its query string.
>
H.1) Query string are key/value pair separated by the ampersand character.  Key/Value pairs are optional and may not exist.  There is **no** guarantee of positional ordering.
>>>
`http://www.walmart.com/store/finder?location=oakland&distance=50`<br>
`https://www.walmart.com/reviews/seller/10?offerId=58C97E79DBD7419D`<br>
`http://www.walmart.com/search/?query=roland%20jupiter&cat_id=1094765`<br>
`http://www.walmart.com/browse/health/diet-nutrition/976760_1005859/?cat_id=976760_1005859&facet=form:Bars%7C%7Cbrand:ZonePerfect`<br>

