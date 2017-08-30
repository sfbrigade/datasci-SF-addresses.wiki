# The Street Synonyms of San Francisco 
7/11/17 DRAFT
Allan Kessler

A street in San Francisco may have many names.  A text label on a map references a street. The text of the label on several maps of the City may differ depending on the letter cases, abbreviations, and whether the type of street is included. The several text strings are synonyms for that map street reference.  We could gather all the text strings for a given street from several maps and display them on one map to illustrate the variability of labels for streets.
  
The City has a standard street name for use in its Enterprise Address System, EAS.  This standard will be our primary text string.  All other text strings will reference the EAS string. 

## Text String Conventions

For this discussion about streets, we will use upper case for data fields and enclose data values with apostrophes.   For the full text string and its components:

        STREET is the full text string to identify a street:  ‘Mission Bay Boulevard North’
        STREETNAME is the English word(s) name: ‘Mission Bay’
        STREETTYPE is a street classification type: ‘Boulevard’
        STREETSUFFIX is a suffix usually used for a direction: ‘North’
        STREETPREFIX is a prefix: ‘North 15th Avenue’    
        STREETLOCALE is a locale within the City and is used to clarify when there are two identical strings:   ‘6th Street’ and ‘6th (Treasure Island) Street’.  

The full text string, STREET, is comprised of one or more of the components.  A plus sign is used here to specify the concatenation of text strings.   STREETNAME + STREETTYPE + STREETSUFFIX for the above example, is ‘Mission Bay Boulevard North’.

## Naming Schemes

Many kinds of naming schemes are found for STREET.   These schemes include:

1. Format of the characters:  All upper case:  ‘TREAT AVENUE’, or mixed ‘Treat Avenue’.  The EAS standard is all upper case letters.
       
2.  Consistent use of full word or abbreviations:  STREETTYPE spelled out as ‘Avenue’ ,  or abbreviated as ‘AVE’,  or ‘AV’.  A scheme may require a specified abbreviation, e.g. ‘AVE’ and not allow ‘AV’ or ‘Av’.  The EAS standard for STREETNAME that includes a number less than 10 is to require a leading zero, e.g. ’05 AVE’.    STREETNAMES with numbers in San Francisco, in most cases do not spell out numbers, e.g.  ‘Second Street’ is not used for ‘2nd Street’.

3.  Consistent component concatenation:  a scheme requires STREETNAME + STREETYPE, e.g. ‘Point Lobos Avenue’, or a scheme may only have STREETNAME, e.g. ‘Point Lobos’. 

The US Postal Service, the US Census, Google Maps, etc., have rules to maintain scheme consistency.   Some have a precise set of STREETTYPE allowed abbreviations. Others have specified use of the STREETSUFFIX and STREETPREFIX.  These rules will be researched and documented for San Francisco.                   

## Synonym Relationships

A synonym is a word or expression accepted as another name for something. 

The relationship between the EAS primary name and the street grid reference is presumably one- to- one.  (Need to examine special name uses for a segment of a multi-segment street)

Historic name synonyms are related to an EAS STREET, e.g. ‘ARMY ST’ is now ‘CESAR CHAVEZ ST’.

“Abbreviated” street synonyms employ  fewer than all the components, e.g.  ‘ALABAMA’ is an abbreviated street synonym related to ‘ALABAMA ST’.  ‘Alabama’ is abbreviated for ‘Alabama Street’ 
 
We want to know when synonyms have an unambiguous one- to- one relationship.   ‘ALABAMA’ is unambiguously related to ‘ALABAMA ST’ because ‘ST’ is the only STREETTYPE associated with the STREETNAME ‘ALABAMA’.  The hypothetical STREETNAME ‘06TH’ is not unambiguously related to ’06TH ST’ because there is also a ’06TH AVE’. 

For unambiguous one-to-one relationships a simple relational logic applies.  ‘Alabama Street’ is unambiguously related to ‘ALABAMA ST’; therefore ‘Alabama’ is also unambiguously related to ‘ALABAMA ST’. 

Street synonyms may be ambiguous with regard to one context and be unambiguous with regard to another.    With regard to the entire City, ‘06TH’ is ambiguous. With regard to Treasure Island, ’06 TH’ is unambiguously related to ’06TH ST’.  In the Western “Avenues” of the Sunset and Richmond, ‘06TH’, is unambiguously ’06TH AVE’.    While a high probability of use of ’06TH AV’ will refer to the Western Avenues, there is also a ’06TH AVE’ in Hunter’s Point.
 
## Component Combinations

Consequently, there is a logic of content combinations for the components.   Certain STREETNAME + STREETTYPE strings are found in the data.   ‘ALABAMA’ can only be concatenated with ‘ST’.    ‘06TH’ can only be concatenated with ‘ST’ or ‘AVE’.    For ’06TH AVE’ to be unambiguous, the STREET LOCALE must be included ‘06 TH (HUNTER’S POINT) AVE’.

By examining all of the STREETNAME strings in the EAS, one can count how many times that string is found.   ‘ALABAMA’ appears once.   ‘O6TH' appears 4 times.

By examining all of the STREETNAME + STREETTYPE concatenations, one with multiple instances reveal which are associated with more than one SUFFIX, .e.g.  ‘Mission Bay Boulevard North’ and  ‘Mission Bay Boulevard South’.

STREETLOCALE introduces some complexity in ways to handle the ambiguity condition.  EAS includes the locale in the STREETNAME, e.g. ’06TH TI’ for Treasure Island.   ’06TH’ would thus not be an abbreviated synonym for that string.  Our stated convention above would use the format (TI) or (TREASURE ISLAND) separate from the STREETNAME.

## Misspellings as Synonyms

Streets recorded in documents and in data sets may have misspellings.  There is no ‘Richard Street’ in San Francisco.  This data value is probably ‘Rickard Street’.    One can create  “misspelling” synonyms based on common errors found in processing these documents and data sets.
