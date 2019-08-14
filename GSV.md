GSV - Satellites in view

Satellite information about elevation, azimuth and CNR

GPGSV is used for GPS satellites, 
BDGSV is used for Beidou satellites,
GLGSV is used for GLOSNASS satellites 

https://www.cypress.bc.ca/documents/Report_Messages/CTM200/msg_127_GLGSV.html

$GPGSV,3,1,10,01,50,304,26,03,24,245,16,08,56,204,28,10,21,059,20*77
$GPGSV,3,2,10,11,61,296,29,18,76,325,19,22,46,251,20,27,25,169,19*7E
$GPGSV,3,3,10,28,16,307,20,32,49,078,30*73

$GSV,2,1,08,01,40,083,46,02,17,308,41,12,07,344,39,14,22,228,45*75

    2            Number of sentences for full data
    1            sentence 1 of 2 
    08           Number of satellites in view
    01           Satellite PRN number
    40           Elevation, degrees
    083          Azimuth, degrees
    46           Signal strength - higher is better

<repeat for up to 4 satellites per sentence>

There may be up to three GSV sentences in a data packet
