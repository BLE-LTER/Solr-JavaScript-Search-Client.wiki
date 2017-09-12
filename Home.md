Welcome to the Solr-JavaScript-Search-Client wiki!

# Querying Specific Fields

Instead of searching all fields, specific fields can be specified in the query, e.g.,  
https://arcticdata.io/metacat/d1/mn/v2/query/solr/?q=id:*knb-lter-bnz*+AND+title:*permafrost*&fl=title,id

# Working Around Special Characters

C:N ratio stands for carbon-to-nitrogen ratio and is a common ecological parameter. The colon is a reserved in Lucene, so for the query to work, you either have to escape the colon or use the eDixMax parser.  You can escape special characters by enclosing the search term in quotes or inserting a backslash before the special character.  [This page lists the Lucene special characters.](https://lucene.apache.org/core/2_9_4/queryparsersyntax.html#Escaping%20Special%20Characters)

# Assumptions

For the LTER Core Area drop down to produce results, data publishers must include the appropriate keyword within the keywords section of the EML submitted with their dataset to the archive.