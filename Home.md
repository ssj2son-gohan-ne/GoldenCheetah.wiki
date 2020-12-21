# Welcome to the GoldenCheetah-Extra Sports Description wiki!

## Changes I have done in this fork / branch:
## ------------------------------------------

### Extra-Sports-Description-from-tcx-Files

"Read" Extra Sports Description from tcx-Files in Section "<Training><Plan><Name>...</Name></Plan></Trai>
Add Extra Sports Description to metadata field "Extra Sports Description"


Check if "Extra Sports Description" Field is in your "DETAILS->WORKOUT"-Page
if not, then create "Extra Sports Description"-Field in "TOOLS->OPTIONS->DATA FIELDS->Fields"
Screen Tab = "Workout"
Field      = "Extra Sports Description"
Type       = "ShortText"
Values     = left empty
Diary      = your choice

Changes based on tcx files downloaded from Polar Flow Webpage and recorded with Polar V800 or Polar Vantage

Adding to SpecialFields.cpp adds it to the "Extras Fields"

remove empty line in TcxParser.cpp in Section "LongitudeDegrees"



./GoldenCheetah/src/FileIO/TcxParser.cpp
----------------------------------------
` Section "TcxParser::TcxParser" - Line 41`
   `first = true;`
   `creator = false;`
   `**training = false; // extra sports description**`

 Section "TcxParser::startElement"  - Lines 124, 125, 126
   } else if (qName == "Creator") {
       creator = true;
**    } else if (qName == "Training") {**
        **training = true;**

 Section "TcxParser::endElement" - Lines 437, 438, 439, 440, 441, 442
   } else if (creator && qName == "Name") {
       if (!buffer.isEmpty())
           rideFile->setDeviceType(buffer);
** } else if (qName == "Training") {**
     **training = false;**
**} else if (training && qName == "Name") {**
     **if (!buffer.isEmpty())**
         **rideFile->setTag("Extra Sports Description", buffer);**

 remove empty line in logitude / latitude - Line 154
    } else if (qName == "LongitudeDegrees") {
        char *p;

 ./GoldenCheetah/src/FileIO/TcxParser.h
 --------------------------------------
 Section "private:" - Line 69
    bool   creator;
  **bool   training; // extra sports description**



 ./GoldenCheetah/src/Metrics/SpecialFields.cpp
 ---------------------------------------------
 Section "SpecialFields::SpecialFields" - Line 36
   namesmap.insert("Sport", tr("Sport"));                           // Sport Code
 **namesmap.insert("Extra Sports Description", tr("Extra Sports Description"));    // Extra Sports Description**