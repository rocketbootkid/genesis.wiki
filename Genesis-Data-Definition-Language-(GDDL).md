Genesis uses its own Data Definition Language for defining the structure and type of data to be generated.

An example of the GDDL is as follows;

[N:t],[N:f],[N:s],[A:N S|T|R|P],[D:y/m/d],[D:H:M:S],[T:01??-???-????],[T:07???-??????]

This command is parsed as follows;
* Each element within [] indicates a column of data, so this command will generate 8 columns.
* The first letter within [] indicates the type of data to be generated; e.g. N = Name, A = Address, etc.
* The letters after the colon indicate the structure of the data; e.g. for Names, f = Forename, s = Surname, etc.
* Any other character that doesn't correspond to a data definition term will be retained; e.g. spaces, hyphens, etc.

So, the above GDDL will generate data with;
* A Title column (t)
* A Forename column (f)
* A Surname column (s)
* An Address column with Street (S), Town (T), Region (R) and Postcode (P) components, with a pipe to force line breaks
* A Date column, with Year (y), Month (m), and Day (d) components, delimited by forwards slashes
* A Time column, with Hour (H), Minutes (M), Seconds (S) components, delimited by colons
* A Telephone column that will generate landline-style numbers beginning 01, with hyphen delimiters
* A Telephone column that will generate mobile-style numbers beginning 07, with hyphen delimiters