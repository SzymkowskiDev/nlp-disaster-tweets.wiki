![preprocessing (vectorization)](https://github.com/SzymkowskiDev/nlp-disaster-tweets/blob/master/assets/preprocessing%20(vectorization).PNG)

# Introduction
When performing NLP classyfication we have at our disposal text data. The problem is that a Machine Learning model cannot make use of data that is not numerical.

Therefore, we need to convert text data into numerical form. This is accomplished with _Text Vectorization_.

Examples of text vectorization methods are:
* count vectorization
* term frequency–inverse document frequency (tf-idf)

# Count Vectorization
We will transform text docs to matrix of token counts with `CountVectorizer` from scikit-learn module.

To understand what `CountVectorizer()` does, let's imagine that we have the following set of 3 text documents, that we wish to preprocess into numeric form:
1. Domestic cat is of genus Felis.
2. Dog is of genus canis.
3. Ferret is a domestic animal too.

The number of unique words appearing in the above pool of text is 12:

(domestic, cat, is, of, genus, felis, dog, canis, ferret, a, animal, too)

We then construct a table with counts of appearences of each of this words for each of our text document:

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/szymk/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/szymk/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<body link="#0563C1" vlink="#954F72">



  | domestic | cat | is | of | genus | felis | dog | canis | ferret | a | animal | too
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
1 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0
2 | 0 | 0 | 1 | 1 | 1 | 0 | 1 | 1 | 0 | 0 | 0 | 0
3 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 1



</body>

</html>

And so the vectorized from of sentence "Domestic cat is of genus Felis." is 
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/szymk/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/szymk/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{text-align:center;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">



1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --




</body>

</html>

 

# tf-idf