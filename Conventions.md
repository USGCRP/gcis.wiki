## ORCiD  

ORCiD (http://orcid.org) offers membership/subscription service that GCIS could use to register ORCiDs for "employees or affiliates". The membership grants the organization the right to:   
* create ORCID records on behalf of employees or affiliates
* integrate authenticated ORCIDs into manuscript submission systems
* integrate authenticated ORCIDs into grant application processes
* ingest ORCID data to maintain internal systems such as institutional repositories
* link ORCID identifiers to other IDs and registry systems  

There are two membership tiers, Basic at $5K/year and Premium at $10K/year or $25K/year. At this point, we would probably be interested in the Basic membership tier. Quoting the website (http://orcid.org/about/membership, retrieved 2013-05-03):  
* Member organizations may access the Member API, which supports authentication and authorization following the OAuth 2 standard
* Member organizations may create ORCID records and deposit data into ORCID on behalf of employees, students, or affiliated individuals (individuals would have control over privacy settings)
* Member organizations may serve as default Trusted Parties or delegated managers for the records they create (individuals may override this setting)
* Individuals may share their non-public ORCID data with their employer or designated ORCID member organizations
* Member organizations may access a biannual data file of ORCID public data
[JIRA task: GCIS-24](https://jira.ucar.edu/browse/GCIS-24)  

## Identifier conventions (ORCiDs and DOIs)    

We use the following conventions for assigning identifiers to items:   
* Articles: DOIs. If the article doesn't have a DOI, we use the title, with hyphens between words, lowercase letters, no numbers.
**Examples:**
   * http://data.globalchange.gov/article/10.1002/aqc.880 # for an article having the doi of [10.1002/aqc.880](http://data.globalchange.gov/article/10.1002/aqc.880)
   * http://data.globalchange.gov/article/resilience-adaptability-and-transformability-in-socialecological-systems # since this article doesn't have a doi, we use the title.
  **Note:** this will be common practice for articles in law journals
* **Reports:** Distributor abbreviation-title (separated out by hyphens)-version if available-years. We aren't consistent with this approach though. If the report has an internal identifier, we use that in-lieu of years. Some examples are as follows:  
  * http://data.globalchange.gov/report/nrc-specialreport-299 # This is a National Research Council Report which has the internal identifier "Special Report 299."
  * http://data.globalchange.gov/report/usfs-pnw-gtr-855 # This is a US Forest Service Report which has the internal identifier PNW-GTR-855 (for "Pacific Northwest Research Station General Technical Report 255)
  * http://data.globalchange.gov/report/ipcc-srex # For the report distributed by the IPCC with the internal identifier "SREX."
  * http://data.globalchange.gov/report/acwi-nationalframework-2013 #This is an ACWI report called "A National Framework for Ground-Water Modeling in the U.S." which was published in 2013.
  * http://data.globalchange.gov/report/nca3 is an exception to this role, as is http://data.globalchange.gov/report/2014car because these are well-known documents, each having a colloquial identifier.  

* **Books:** UUIDs. GCIS will automatically generate one from a blank "identifier" field
* **Webpage:** Same as "Books."
* **Journals, Platforms, Instruments, Instrument Instances:** All generated automatically from importing endnote or from syncing from DAAC APIs
* **People:** No action needed as an identifier is created automatically.
* **Organizations:** Organization name separated by hyphens. To denote divisions or offices within a larger entity, begin with the larger entity. Spell out names of agencies and universities in their entirety.  
  * **Examples:**
     * https://data.globalchange.gov/organization/duke-university-nicholas-school-environment # for "Duke University Nicholas School of the Environment" or "Nicholas School of the Environment at Duke University"
     * http://data.globalchange.gov/organization/us-environmental-protection-agency-office-air-radiation for # "The Office of Air and Radiation in the EPA" or "EPA's Air and Radiation Office"
     * http://data.globalchange.gov/organization/us-forest-service-pacific-northwest-research-station # for "the Pacific Northwest Research Station" or "USFS Pacific Northwest Research Station"
     * http://data.globalchange.gov/organization/national-oceanic-atmospheric-administration #for NOAA  

**General rules for all identifiers**:
* We omit "in," "and," "&", "on," "the," and "of" in identifiers. For non-US organizations however, we retain "de," "en," and other equivalents of the aforementioned terms.
* In-lieu of spaces, we use hyphens. GCIS does not like spaces, capital letters, special characters, or non-US characters. We retain these in the organization "title", however.  

## Identifiers  
### Introduction  
To better provide authoritative, accessible, usable, and timely information, GCIS resources need to be traceable and transparent (ref: IQA).
Assigning citable, unique and persistent identifiers to information held within the GCIS greatly increases the transparency and traceability of that
information as well as addressing a growing trend within the Federal research community: requiring researchers to formally cite the data and
document the processes that led to a given research result (Mayernik, et al., 2012). Two types of persistent identifiers, one for research objects
(eg., reports, publications, datasets) and another for researchers themselves, are discussed below.  

### Persistent Identifiers for Digital Assets   
####Digital Object Identifier (DOI®) System  
**Summary**
A digital object identifier, or DOI, is a unique name assigned to permanently identify an object. A DOI name is used to digitally identify that object
over the Internet in a standardized and interoperable manner. While DOI objects can be physical, digital or abstract entities, GCIS plans to assign
these persistent identifiers to reports and other specific digital assets produced and published by USGCRP. The associated metadata and the
underlying Digital Object Identifier (DOI®) system allow users to transparently locate and track the tagged USGCRP assets.  
**Implementation Plan**  
### Persistent Identifiers for Researchers  
####ORCiD  

# Adding People to GCIS
* id
   * Leave as is, as this is an internal identifier used by GCIS.
* first_name
   * Examples: Jeffrey; C. Ben; Richard A.
   * Basically, we use the first initial and middle name, the first name, or the first name and middle initial
   * Note that some authors publish under variations of the same name depending on the publication.  In that case, we use the following system:
   * If an NCA3 authors, use what is used there
   * else: if Health Assessment author, use what is there
   * else: the most complete formal name used in a GCIS publication
   * Note that we only keep one name in GCIS (i.e., no aliases).  For example, "Robert E. Wolfe" and "Robert Wolfe" cannot both exist in the database and be affiliated with the same article if they refer to the same person.  This too can be changed.
* middle_name
   * currently does not show on html, hence we use the middle name or middle initial in the "first_name" field (UPDATE upon completion of https://github.com/USGCRP/gcis/issues/298)
* last_name
   * The person's last-name, including if it's hyphenated
   * Note that sometimes first and last names may be flipped in publications (common with many non-US author
* orcid
   * The person's ORCiD (see http://orcid.org)
   * If not information is available on the person's ORCiD page to definitvely attribute something to that person, leave the field blank.  This situation occurs very commonly when people do not leave identifying information on their ORCiD pages.  Hence, it is possible that someone else with the same name created that ORCiD.
  * Very often, people will just link their ORCiDs to their ResearcherID pages, which many times is enough to make a definite match with the article author.
  * Enter only the sixteen digit value with hyphens, with nothing else.  Also, refrain from adding other IDs like Scopus since the system will return an error if the value exceeds sixteen digits and doesn't begin with the standard "0000."
* url
   * An "official" URL for that person
   * It could be a page on one's company website.
   * It could provide any sort of information, and can even be an obituary.
   * Could also be a wordpress account if that could be identified as an official page (i.e., created by the author).
   * Could also be accounts on gulfbase.org
   * Note: many add their lab's URL in their ORCiDs.  Normally, we go with the page on the lab's server about the person, not the main page for the lab, but either way works
   * Avoid linking to third-party pages, such as a UN or other entitty's writeup of that person in order to advertise his or her upcoming speech - this occurs quite often.
   * It is advisable to use the most up to date website if possible.  e.g. if someone has a website on one university's server from his/her graduate school days and one from a subsequent research appointment, use that from the research appointment.
   * Think of it this way: if I wanted to advertise my official website next to my e-mail address on a business card, what would I use beside social media websites, researchgate, academia.edu, and linkedin?
   * Update if necessary but don't go out of one's way to locate all not working URLs.


# ORG Conventions   

A frequently discussed question pertains to the level at which we denote organizations. Examples include the level of university departments, research groups, Federal agencies, line offices therein, laboratories, etc. Although we aren't consistent, we try to maintain the following conventions:
* **Universities:** capture departments and colleges if provided
* **Agencies:** Capture offices, major divisions, and laboratories. Examples:
  * http://data-stage.globalchange.gov/organization/us-environmental-protection-agency-office-air-radiation is one of the main divisions of EPA 
  * http://data-stage.globalchange.gov/organization/national-center-environmental-assessment is an entity within the Office of Air and Radiation.
  * However, we don't go more specific with EPA items.
  * We also include affiliations that authors of papers frequently use in their manuscripts even if they don't seem to follow our specific pattern:
    * For NOAA: http://data-stage.globalchange.gov/organization/earth-system-research-laboratory   
      http://data-stage.globalchange.gov/organization/national-oceanic-atmospheric-administration-national-environmental-satellite-data-information-service  
      http://data-stage.globalchange.gov/organization/noaa-national-climatic-data-center  
  * For the US Forest Service, we stop at the level of the research station, not its underlying field station:
     * http://data-stage.globalchange.gov/organization/us-forest-service-northern-research-station
  * For the USDA Agricultural Research System, we include underlying laboratories
  * Due to various complicated reoganizations that could greatly complicate affiliation tracing, we do not get more specific than NASA flight centers. e.g. http://data.globalchange.gov/organization/goddard-space-flight-center and not any "Goddard Space Flight Center Cryospheric Laboratory."  
* This can get complicated though. An affiliation listed as "US Geological Survey, Menlo Park" should be listed in USGS as "US Geological Survey." However, if the affiliation is listed as "US Geological Survey Menlo Park Science Center," the affiliation should be written as
such and then related accordingly within the USGS hierarchy. This pattern holds for other agencies.
* And finally, we may break this pattern and get more specific in order to match datasets with those in data.gov.  

_**The trick? Remember that we are capturing affiliations, not necessarily employers.**_ This comes into play with entities like the EROS Data Center. Papers with authors having that affiliation do not always list whether the person is a USGS employee. As such, we go by whatever is written.  

A good way to study this is to look at the page for an organization such as the http://data.globalchange.gov/organization/us-environmental-protect
ion-agency and look the nature of the orgs listed.   

Also, note the nature of various related organizations, such as those that are "predecessor of," "division of," etc. When entering an org, one should always check to see if one can relate to other orgs, even if that involves creating an intermediate org.   

**Special exceptions:** We don't go further than "Scripps Institute of Oceanography," Also, per a directive from USGCRP leadership, all entities from the "Climate Change Science Program" (CCSP) must also be attributed to the USGCRP and SGCR. Those attributed to USGCRP should also be attributed to the SGCR but not back to the CCSP.  

Also, if an org is a predecessor of another org:  
* Include both in GCIS
* For the predecessor org, leave the "url" blank
* Relate the two as "predecessor of"

**Note:** an org is considered to be the predecessor of another even if the org's name is the only characteristic that changes (i.e., mission etc.
remain the same).  
**Example:** http://data.globalchange.gov/organization/us-climate-change-science-program  

_**Since we tie people and organizations with publications, we use what is mentioned in the publication**_ even if it has changed. For example, we keep "National Climatic Data Center" even though it is now the "National Centers for Environmental Information." Since it was NCDC at the time of the publication, we keep it as such and employ the methodology used above. As such, if a webpage URL is the same as that in a previous publication but now includes the "National Centers for Environmental Information" banner, we use NCDC in-lieu of NCEI if that is what the author would have seen at the time it was cited.  

## ORG Conventions (Continued)

* identifier: see page called Identifier conventions
* name: spell out entire organization name, e.g. "National Oceanic and Atmospheric Administration."  Use official name where at all possible, even where it may differ from the entry in a publication.  e.g.,
* University of Maryland, College Park                             # for the University of Maryland (only if referring to main campus)
* Indiana University Bloomington                                      # for "University of Indiana" or "Indiana University" (for main Bloomington campus only)
* The University of Arizona                                               # for "University of Arizona#" or "Arizona University."
* National Oceanic and Atmospheric Administration# for NOAA
* U.S. Environmental Protection Agency Office of Water  # for EPA Office of Water, EPA's Office of Water, or US EPA Water Office
* organization type:
* "academic" = degree-granting e.g. a university or department
* "research" = non-degree granting research e.g. a university research center, consulting group, etc.
* "city" = self-explanatory, e.g. a municipality's water department
* "commercial" = profit company
* "consortium" - self-explanatory.  Examples include the University Corporation for Atmospheric Research
* "county" - self-explanatory
* "federal" - self-explanatory
* "federal - managed academic" - a Federal program managed by an academic entity.  Many DOE National Laboratories are examples as they are run by the University of California System.
* "federal - managed private" - a Federal office managed by a private company, usually a contractor.  The USGCRP NCO is one-such example, although USGCRP proper is simply "Federal."
* "federal corporation" - don't know
* "Federally funded Research and Development Center" - see https://en.wikipedia.org/wiki/Federally_funded_research_and_development_centers for a good explanation  Note that this term is an official one.
* "foundation" - self-explanatory
* "independent_scholar" = If someone authors a paper on his or her own (i.e., not on behalf of any company), then the org type is "independent_scholar."  E.g. "John Smith," retired from NOAA, would be entered into GCIS as name: John Smith; organization: John Smith, with an organization type independent_scholar
* "intergovernmental" - self-explanatory
* "International" - self-explanatory but not one that is intergovernmental
* "municipal" - we don't use this much, but we could conceivably replace "city" with municipal" with a simple database patch
* "national" - for the equivalent of Federal organizations but for which are outside the US.  Example: "UK Environment Agency" is the British equivalent of our EPA.
* "ngo" - An official non-governmental organization, such as Greenpeace
* "non-profit" - A 501c(3) or other non-profit company, e.g. the American Red Cross
* "private" - somewhat overlaps everything.  The National Academy of Sciences is an example.
* "Professional society/organization" - self-explanatory.  e.g., the American Psychological Association, the American Geophysical Union
* regional - e.g. metropolitan planning districts, transit authorities, utility authorities administered by states, interstate councils.  Examples in GCIS include the Western Governor's Association and the South Florida Water Management District.
* "state" - self explanatory.
* "State/housed within academic" - examples include various state climatologist offices and state geological agencies which often have a strong affiliation with both the state and university.
* "territory" - e.g., American Samoa
* "tribal" - refers to Native American or other indigeneous peoples            

**Important Caveats:**

* Very often, an organization can fall into many of these categories.  One can have international research organizations, etc.  Most universities are also non-profit.  In contrast to the US, many universities and companies worldwide are in effect national.  Free to revise the category list as it was developed organically. 
* GCIS has examples of Canadian provincial organizations, which don't map well into our model.  Suggest adding "provincial" or modifying "state" to read "state or provincial."
* A revisiting of the organizations that fall into each of these categories (a simple SPARQL query will do it) may be wise to ensure consistency.
* "Regional" is used on a sub-national scale.  Otherwise such organizations would be "international."
* This field may be left blank.
* And finally, if in doubt, check the organization's webpage to see how it defines itself,  Wikipedia is also very helpful.
* url = the URL of the agency (see At which level do we denote organizations?).  
* Recall that if the organization name has changed, we leave this field blank.
* Also begin the URL with "http://" or "http://www.", never with just "www."
* Don't forget to relate an org with others, if applicable, using the information in the "related organization" box under the "contributors" tab.

# Adding organizations to GCIS
* identifier: see page called Identifier conventions
* name: spell out entire organization name, e.g. "National Oceanic and Atmospheric Administration."  Use official name where at all possible, even where it may differ from the entry in a publication.  e.g.,
   * University of Maryland, College Park                             # for the University of Maryland (only if referring to main campus)
   * Indiana University Bloomington                                      # for "University of Indiana" or "Indiana University" (for main Bloomington campus only)
   * The University of Arizona                                               # for "University of Arizona#" or "Arizona University."
   * National Oceanic and Atmospheric Administration         # for NOAA
   * U.S. Environmental Protection Agency Office of Water  # for EPA Office of Water, EPA's Office of Water, or US EPA Water Office
   * Stinger Ghaffarian Technologies                                     # for SGT, Inc.
   * Science Systems and Applications, Inc.                          # for SSAI
   * Virginia Polytechnic and State University                         # for Virginia Tech
   * Georgia Institute of Technology                                       # for Georgia Tech
   * University of California, Los Angeles                               # for UCLA, or "University of California Los Angeles"
* organization type:
   * "academic" = degree-granting e.g. a university or department
   * "research" = non-degree granting research e.g. a university research center, consulting group, etc.
   * "city" = self-explanatory, e.g. a municipality's water department
   * "commercial" = profit company
   * "consortium" - self-explanatory.  Examples include the University Corporation for Atmospheric Research
   * "county" - self-explanatory
   * "federal" - self-explanatory
   * "federal - managed academic" - a Federal program managed by an academic entity.  Many DOE National Laboratories are examples as they are run by the University of California System.
   * "federal - managed private" - a Federal office managed by a private company, usually a contractor.  The USGCRP NCO is one-such example, although USGCRP proper is simply "Federal."
   * "federal corporation" - don't know
   * "Federally funded Research and Development Center" - see https://en.wikipedia.org/wiki/Federally_funded_research_and_development_centers for a good explanation  Note that this term is an official one.
   * "foundation" - self-explanatory
   * "independent_scholar" = If someone authors a paper on his or her own (i.e., not on behalf of any company), then the org type is "independent_scholar."  E.g. "John Smith," retired from NOAA, would be entered into GCIS as name: John Smith; organization: John Smith, with an organization type independent_scholar
   * "intergovernmental" - self-explanatory
   * "International" - self-explanatory but not one that is intergovernmental. Please refer [#459](https://github.com/USGCRP/gcis/issues/459) to categorize international organizations.
   * "municipal" - we don't use this much, but we could conceivably replace "city" with municipal" with a simple database patch
   * "national" - for the equivalent of Federal organizations but for which are outside the US.  Example: "UK Environment Agency" is the British equivalent of our EPA.
   * "ngo" - An official non-governmental organization, such as Greenpeace
   * "non-profit" - A 501c(3) or other non-profit company, e.g. the American Red Cross
   * "private" - somewhat overlaps everything.  The National Academy of Sciences is an example.
   * "Professional society/organization" - self-explanatory.  e.g., the American Psychological Association, the American Geophysical Union
   * regional - e.g. metropolitan planning districts, transit authorities, utility authorities administered by states, interstate councils.  Examples in GCIS include the Western Governor's Association and the South Florida Water Management District.
   * "state" - self explanatory.
   * "State/housed within academic" - examples include various state climatologist offices and state geological agencies which often have a strong affiliation with both the state and university.
   * "territory" - e.g., American Samoa
   * "tribal" - refers to Native American or other indigeneous peoples

Important Caveats:
   * Very often, an organization can fall into many of these categories.  One can have international research organizations, etc.  Most universities are also non-profit.  In contrast to the US, many universities and companies worldwide are in effect national.  Free to revise the category list as it was developed organically. 
   * GCIS has examples of Canadian provincial organizations, which don't map well into our model.  Suggest adding "provincial" or modifying "state" to read "state or provincial."
   * A revisiting of the organizations that fall into each of these categories (a simple SPARQL query will do it) may be wise to ensure consistency.
   * "Regional" is used on a sub-national scale.  Otherwise such organizations would be "international."
   * This field may be left blank.
   * And finally, if in doubt, check the organization's webpage to see how it defines itself,  Wikipedia is also very helpful.
   * url = the URL of the agency (see At which level do we denote organizations?).  
   * Recall that if the organization name has changed, we leave this field blank.
   * Also begin the URL with "http://" or "http://www.", never with just "www."
   * Don't forget to relate an org with others, if applicable, using the information in the "related organization" box under the "contributors" tab.

# At which level do we denote organizations? 

A frequently discussed question pertains to the level at which we denote organizations.  Examples include the level of university departments, research groups, Federal agencies, line offices therein, laboratories, etc.  Although we aren't consistent, we try to maintain the following conventions:
* Universities: capture departments and colleges if provided   Go back later and relate departments and colleges if that relationship can be made within GCIS.  In that case, relate: department->college->university; otherwise just relate department->university.
* Agencies: Capture offices, major divisions, and laboratories.  Examples:
* http://data-stage.globalchange.gov/organization/us-environmental-protection-agency-office-air-radiation is one of the main divisions of EPA
* http://data-stage.globalchange.gov/organization/national-center-environmental-assessment is an entity within the Office of Air and Radiation.
* We also include affiliations that authors of papers frequently use in their manuscripts even if they don't seem to follow our specific pattern:
* For NOAA: http://data-stage.globalchange.gov/organization/earth-system-research-laboratory
*                   http://data-stage.globalchange.gov/organization/national-oceanic-atmospheric-administration-national-environmental-satellite-data-information-service
*                   http://data-stage.globalchange.gov/organization/noaa-national-climatic-data-center
* For the US Forest Service, we stop at the level of the research station, not its underlying field station:
* http://data-stage.globalchange.gov/organization/us-forest-service-northern-research-station
* For the USDA Agricultural Research Service, we include underlying laboratories and units and relate to their overlying area offices.  Use the information on the top of the lab/unit's webpage to identify this relationship.
* Due to various complicated reoganizations that could greatly complicate affiliation tracing, we do not get more specific than NASA flight centers.  e.g. http://data.globalchange.gov/organization/goddard-space-flight-center and not any "Goddard Space Flight Center Cryospheric Laboratory."
* This can get complicated though.  An affiliation listed as "US Geological Survey, Menlo Park" should be listed in USGS as "US Geological Survey."  However, if the affiliation is listed as "US Geological Survey Menlo Park Science Center," the affiliation should be written as such and then related accordingly within the USGS hierarchy.  This pattern holds for other agencies.  If a USGS research station and field station are listed, use only the field station.
* And finally, we may break this pattern and get more specific in order to match datasets with those in data.gov.
_**The trick?  Remember that we are capturing affiliations, not necessarily employers.  **_
This comes into play with entities like the EROS Data Center.  Papers with authors having that affiliation do not always list whether the person is a USGS employee.  As such, we go by whatever is written.
 
A good way to study this is to look at the page for an organization such as the http://data.globalchange.gov/organization/us-environmental-protection-agency and look the nature of the orgs listed.
Also, note the nature of various related organizations, such as those that are "predecessor of," "division of," etc.  When entering an org, one should always check to see if one can relate to other orgs, even if that involves creating an intermediate org.
**Special exceptions: ** _We don't go further than "Scripps Institute of Oceanography,"  Also, per a directive from USGCRP leadership, all entities from the "Climate Change Science Program" (CCSP) must also be attributed to the USGCRP and SGCR.  Those attributed to USGCRP should also be attributed to the SGCR but not back to the CCSP._
_Also, if an org is a predecessor of another org (e.g. simple name changes, reorganizations, etc.)_
_Note: an org is considered to be the predecessor of another even if the org's name is the only characteristic that changes (i.e., mission etc. remain the same)._
 
Include both in GCIS
For the predecessor org, leave the "url" blank
Relate the two as "predecessor of"
If the fundamental relationships of the two orgs to an external body has not changed, maintain that.
Example: University of X at Y changes its name to University of X.  However, it remains a part of the University System of Y.  
* Do: University of X at Y predecessor of University of X; (implies that former univ became latter one)
* University of X at Y branch of University System of Y; (implies former univ part of a univ system)
* University of X branch of University System of Y (implies newer univ part of that same system)
* Clearly this can be extended to offices, etc.  Also as a corollary if in changing names the university changed systems, we'd clearly adjust the relationship accordingly.  **Wikipedia can be a huge help here.**
 
**_Since we tie people and organizations with publications,_** we use what is mentioned in the publication even if the affiliation has since changed.  For example, we keep "National Climatic Data Center" even though it is now the "National Centers for Environmental Information."  Since it was NCDC at the time of the publication, we keep it as such and employ the methodology used above.  As such, if a webpage URL is the same as that in a previous publication but now includes the "National Centers for Environmental Information" banner, we use NCDC in-lieu of NCEI if that is what the author would have seen at the time it was cited.   
One last thing - if am organization relationship changes, do not revise.  Simply update with the new relationship, keeping the older one.

## Examples of orgs that may be called differently in the literature than in how they appear in GCIS.  The following is a non-exhaustive list.
* University of Stockholm is in GCIS as Stockholm University.
* UPMC 6 is in GCIS as Universite de Pierre et Marie Curie
* Cornell University Experiment Station at Geneva, or Geneva Experiment Station is in GCIS as New York State Agricultural Experiment Station