##Examples##

Contain **no** header line in the file.

Tab `tab` delimited file.

>
rec1Fld1`tab`rec1Fld2`tab`rec1Fld3`LF`<br>
rec2Fld1`tab`rec2Fld2`tab`rec2Fld3`LF`<br>
rec3Fld1`tab`rec3Fld2`tab`rec3Fld3`LF`
>>
    CREATE VIRTUAL TABLE myVirtualTable USING textfilereader.so (
          'path/to/your/file_*.txt'
          ,field1 TERMINATED BY '\t'
          ,field2 TERMINATED BY '\t'
          ,field3 TERMINATED BY '\n'
    );

Pipe `|` delimited file.

>
rec1Fld1`|`rec1Fld2`|`rec1Fld3`LF`<br>
rec2Fld1`|`rec2Fld2`|`rec2Fld3`LF`<br>
rec3Fld1`|`rec3Fld2`|`rec3Fld3`LF`
>>
    CREATE VIRTUAL TABLE myVirtualTable USING textfilereader.so (
          'path/to/your/file_*.txt'
          ,field1 TERMINATED BY '|'
          ,field2 TERMINATED BY '|'
          ,field3 TERMINATED BY '\n'
    ); 

Space-Pipe-Space `space``|``space` delimited file.

>
rec1Fld1`space``|``space`rec1Fld2`space``|``space`rec1Fld3`LF`<br>
rec2Fld1`space``|``space`rec2Fld2`space``|``space`rec2Fld3`LF`<br>
rec3Fld1`space``|``space`rec3Fld2`space``|``space`rec3Fld3`LF`
>>
    CREATE VIRTUAL TABLE myVirtualTable USING textfilereader.so (
          'path/to/your/file_*.txt'
          ,field1 TERMINATED BY ' | '
          ,field2 TERMINATED BY ' | '
          ,field3 TERMINATED BY '\n'
    ); 

Space `space` delimited file.  Space is defined as the `space` or `tab` character.

>
rec1Fld1`tab``space`rec1Fld2`tab``space`rec1Fld3`tab`rec1Fld4`space`rec1Fld5`LF`<br>
rec2Fld1`space``tab`rec2Fld2`space``tab`rec2Fld3`tab`rec2Fld4`space`rec2Fld5`LF`<br>
rec3Fld1`tab``space`rec3Fld2`tab``space`rec3Fld3`tab`rec3Fld4`space`rec3Fld5`LF`
>>
    CREATE VIRTUAL TABLE myVirtualTable USING textfilereader.so (
          'path/to/your/file_*.txt'
          ,field1 TERMINATED BY SPACES
          ,field2 TERMINATED BY SPACES
          ,field3 TERMINATED BY '\n'
    ); 
    or
    CREATE VIRTUAL TABLE myVirtualTable USING textfilereader.so (
          'path/to/your/file_*.txt'
          ,field1
          ,field2
          ,field3
    );

The above examples will default the data type to TEXT since no data type definition was provided. The following example illustrate finer control at the field level.

Tab `tab` delimited file with  different data types.

>
rec1Fld1Txt`tab`123`tab`12.3`LF`<br>
rec2Fld1Txt`tab`456`tab`45.6`LF`<br>
rec3Fld1Txt`tab`789`tab`78.9`LF`
>>
    CREATE VIRTUAL TABLE myVirtualTable USING textfilereader.so (
          'path/to/your/file_*.txt'
          ,field1 TEXT
          ,field2 INT
          ,field3 FLOAT
    );

Mix delimited file.

>
rec1Fld1`tab``space`rec1Fld2`space``|``space`rec1Fld3`tab`rec1Fld4`space``::`rec1Fld5`LF`<br>
rec2Fld1`space``tab`rec2Fld2`space``|``space`rec2Fld3`tab`rec2Fld4`space``::`rec2Fld5`LF`<br>
rec3Fld1`tab``space`rec3Fld2`space``|``space`rec3Fld3`tab`rec3Fld4`space``::`rec3Fld5`LF`
>>
    CREATE VIRTUAL TABLE myVirtualTable USING textfilereader.so (
          'path/to/your/file_*.txt'
          ,field1 TERMINATED BY SPACES
          ,field2 TERMINATED BY ' | '
          ,field3 TERMINATED BY '\t'
          ,field4 TERMINATED BY ' ::'
          ,field5 TERMINATED BY '\n'
    ); 

Mix delimited and data type file..

>
rec1Fld1`tab``space`123`space``|``space`12.3`tab`321`space``::``tab`rec1Fld5`LF`<br>
rec2Fld1`space``tab`456`space``|``space`45.6`tab`654`space``::``tab`rec2Fld5`LF`<br>
rec3Fld1`tab``space`789`space``|``space`78.9`tab`987`space``::``tab`rec3Fld5`LF`
>>
    CREATE VIRTUAL TABLE myVirtualTable USING textfilereader.so (
          'path/to/your/file_*.txt'
          ,field1 TEXT  TERMINATED BY SPACES
          ,field2 INT   TERMINATED BY ' | '
          ,field3 FLOAT TERMINATED BY '\t'
          ,field4 INT   TERMINATED BY ' ::\t'
          ,field5       TERMINATED BY '\n'
    ); 

Data value translation.  SQLite support the concept of "type affinity" which is documented here <http://www.sqlite.org/datatype3.html#affinity>

>
rec1Fld1`tab``space`123`tab``space`12.3`LF`<br>
rec2Fld1`space``tab`NA`space``tab`NA`LF`<br>
rec3Fld1`tab``space`-1`tab``space`NA`LF`
>>
    CREATE VIRTUAL TABLE myVirtualTable USING textfilereader.so (
          'path/to/your/file_*.txt'
          ,field1 TEXT
          ,field2 INT   CONVERT 'NA' TO '0' CONVERT '-1' TO '0'
          ,field3 FLOAT CONVERT 'NA' TO '0'
    ); 

Contain **a** header line in the file.

1. Tab `tab` delimitered file.
2. Pipe `|` delimitered file.
3. Space-Pipe-Space `space``|``space` delimitered file.
4. Space `space` delimitered file.  Space is defined as the `space` or `tab` character.
 