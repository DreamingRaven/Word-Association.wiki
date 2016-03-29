# Word-Association : Wiki : Home

## Introduction:
---
Brief in progress wiki of our, 'free (word) association', AI/ algorithm.

## Database:
---
Every appendix has its own formatting, the individual formats for the appendixes can be found below. They originated from the UoSF in the sources below:

* [A Appendix](https://github.com/DreamingRaven/Word-Association/wiki/A%20Appendix) Cue, Target, norm, related information.
* [B Appendix](https://github.com/DreamingRaven/Word-Association/wiki/B%20Appendix)   Differentley formated version of above.
* [C Appendix](https://github.com/DreamingRaven/Word-Association/wiki/C%20Appendix)   Matrix version with back and forwards asc.
* [D Appendix](https://github.com/DreamingRaven/Word-Association/wiki/D%20Appendix)   Idiosyncratic relations (hot, cold).
* [E Appendix](https://github.com/DreamingRaven/Word-Association/wiki/E%20Appendix)   Accessibility index (how easily a word is asc).
* [F Appendix](https://github.com/DreamingRaven/Word-Association/wiki/F%20Appendix)   Rhyme, fragment cues (BALL, BA-- , -ALL).

Our derived appendix (below), concatenating the most relevant information from the appendixes above, containing the new learnt words, gained over time.
 
 * [G Appendix](https://github.com/DreamingRaven/Word-Association/wiki/G%20Appendix) Derived appendix.

We read these files through our File class. File has two pieces of data:

* `Char* m_fN;`

** Character pointer member_fileName.

`#include <vector> // header so vectors can be used`

* `std::vector< std::vector<std::string> > m_fD;`

** vector of type ( vector of type (std::string) ) called member_fileData. Creating a dynamic jagged array for passing our file data,.

we chose these two data types as abstracting files we required only these two pieces of information. The name of the file (or directory) and the data which is stored within it. We could then pass this data to our "Concept" class through calls to specific cues. 

## Class Structure:
---

[File.h](https://github.com/DreamingRaven/Word-Association/wiki/File), our class for dealing with file data reading and writing.

[Concept.h](https://github.com/DreamingRaven/Word-Association/wiki/Concept), our class for dealing with concepts, where they are digested and warped from persona class.

[Persona.h](https://github.com/DreamingRaven/Word-Association/wiki/Persona), our class dealing with choosing and warping of concepts to suit persona's.


## UI:
---
Login Page -- The user will be able to log in using their own personal information, this includes name age and gender and also their occupation. This information will then be passed to the main UI for the game to allow both the user and AI so see who they are playing against.

Main UI for Game -- The second main page follows from the login page, which contains all the games functions, such as the list of words that both the player and AI has previously used, aswell as a timer for the length of the game, and also a counter which tracks how many words have been used within the current game.

## Sources:
---
Nelson, D. L., McEvoy, C. L., and Schreiber, T. A. (1998) 
The University of South Florida word association, rhyme, and word   
fragment norms. Accessed from http://w3.usf.edu/FreeAssociation/ 
[2016/03/01].