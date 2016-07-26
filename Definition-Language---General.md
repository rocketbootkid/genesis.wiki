# Genesis - Definition Language

Define columns in CSV format: [column1 definition],[column2 definition], .... [columnN definition]

Each [columnN definition] will consist of two parts;
1. a code that indicates the type of data to be generated
2. a set of definitions that define the structure of the data to be generated

e.g. [N:f f f s-s]
* N indicates a Name
* : is the delimiter
* f indicates a forename
*   indicates a space between the forename(s)
* s indicates a surname
* - indicates a hyphen character between the surnames
