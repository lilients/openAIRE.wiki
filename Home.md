OpenAIRE stores research outputs. 
There is a OJS plugin ([german description](https://pkp.sfu.ca/wiki/index.php?title=OpenAIREPlugIn_Doku)) to get data from OJS to OpenAIRE.

## Requirements

OpenAIRE's content acquisition policy from January 2014: https://www.openaire.eu/openaire-s-content-acquisition-policy

 * open access research outputs
 * funding information (if available)
 * non-open access material only with OpenAIRE funding information
 * follow guidelines (https://guidelines.openaire.eu/en/latest/)
 * metadata about research datasets (OAI‐Set “openaire_data”), only with project identifier, link to publication and persistent identifier

## Features

Obligatory features

 * check for OA 
 * follow guidelines (datacite format, rename set to openaire)
 * make project id optional

Optional features

* add version number to metadata (https://guidelines.openaire.eu/en/latest/data/field_version.html)
* add alternative identifiers (dc:relation)
* add relations to other publications (dc:relation)
* add option to enter persistent identifiers to research datasets (dc:relation)
* add option to enter funding info (project identifier)

Nice to have

* register journal with OpenAIRE (automatically || semi automatically)