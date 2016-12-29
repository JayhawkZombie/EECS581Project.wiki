When encoding and decoding our assets, we must know the file format exactly.  Listed here will be the file formats for versions of our cooking formats.  

On this page, the number of bytes used to store information will be contained between \[\]  
[D] means "dependent", such as strings, whose length depends on the length encoded right before the start of the string.  

Sections (not actually encoded in the file, it is just to show where custom class data can be inserted) are denoted on new lines (no new lines are actually present in the file) and the class using that section inside \<\>  


V0.1 (incomplete - in progress):  
Extension: .sfasset  
Order of data:  

\<**BaseEngineInterface**\>\[4 - length of ID string\]\[D - ItemID string\]
