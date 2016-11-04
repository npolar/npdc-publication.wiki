##Background
The publication database contains metadata about all papers produced by the Norwegian Polar Institute's employees. The employees fill in metadata about their own papers and the database is used when searching for papers and statistics about NPI research production.

##Login
To enter a new publication in the database – or to update/edit a previous entry – start by logging in to 
[Norwegian Polar Institute Publication Database](https://data.npolar.no/publication). The login button is located in the upper right corner (a "user menu"-icon (se picture below). Note - the credentials differ from the NPI network login. If you do not have a data.npolar.no account, please contact the Environmental Data Section. If you know your login name but have forgotten your password, you can use the button "email code" (under the "user menu"-icon). Then you will receive a one-time password as an email. Click on the submitted link to log in. To see if you are really logged in, hover the mouse over the "user menu"-icon (no 2 from top right). If logged in, you will see "<your name> user".

When logged in, select "Publications" in the navigations menu ("cube"-icon, third button from top right). 


[[https://github.com/npolar/npdc-publication/blob/master/docs/img/Login.png | alt="How to login"]]

##Language
We are trying to keep the database in English, but if you want Norwegian texts, you can use "Usermenu" and select "English" at the bottom of the menu. Then you will be able to switch to Norwegian texts.

[[https://github.com/npolar/npdc-publication/blob/master/docs/img/language_detail.png |alt="Change language"]]

##Get started
To enter a new record, choose "New" - the green "+"-icon button to the right (see picture below). 

[[https://github.com/npolar/npdc-publication/blob/master/docs/img/New_small.png |alt="Add new entry"]]

To edit an existing record, start by searching for its title, select the relevant item, and choose "Edit” - the green button to the right with a "pencil"-icon. 

[[https://github.com/npolar/npdc-publication/blob/master/docs/img/Edit_small.png |alt="Edit entry"]]

If you do not see any green buttons to the right at all when you are logged in, you are either not logged in or lack access rights. If so, please contact the Environmental Data Section.

##Tabs
###Title&ID
**DOI:** When you have opened the publication for editing, start by filling in the DOI if applicable. An example of a DOI: "10.1016/j.coldregions.2016.06.006". Some journals write DOIs as "http://dx.doi.org/10.1016/j.coldregions.2016.06.006". If so, please do NOT include the prefix "http://dx.doi.org/" since it is only the resolver web address.

A DOI is a permanent id to a paper, dataset or similar. That means if you have the DOI, you should be able to put "http://dx.doi.org/" in front of it, put it in the browser link search field and receive the paper. F.ex. to search for DOI 10.1016/j.coldregions.2016.06.006 you use link "http://dx.doi.org/10.1016/j.coldregions.2016.06.006" for search.

Fill in DOI and save (green button "disk-icon" to the right, see below). Refresh page and now you should be able to see you title automatically filled in. If you receive an error message or nothing happens, something has gone wrong. If so, contact the Environmental Data Section. If necessary, you may have to fill in the information manually. 

**Title:** Publication title

###Publication details
Usually these are also filled in from the DOI. If not fill in the details. 

**Publication type:** Choose between peer-reviewed, book, editorial, in-book, in-report etc. It is mandatory to provide metadata for all peer-reviewed publications.

**Published:** The date the publication was published in print. If the publication only exist online, use the date it was published online. Use YYYY-MM-DD.

**Journal, name:** Name of journal, alt newspaper, magazine etc.

**NP series:** If the publication is an NP series report, please name the series here.

**Series:** Name of the report series, alt name of the university report for PhD or master thesis.

**Series no:** Add the publication number/ID of the series.

**Volume:** Volume is the year or the number of years the publication has existed.

**Issue:** Usually the number of the journal for that year.

**Article no:** Some papers use article no instead of page numbers, especially if it is only a web publication.

**Supplement:** Some journals

**Total number of pages:** Some journals only use the number of pages to refer to a publication, rather than the actual page number.

**OR from page to page:** Add start page in one line and another for the ending page. You can add more elements by clicking on the blue "+"-button. Alternatively, you may minimize or delete an entry by clicking on the "three lines" icon to the right (see picture below).

[[https://github.com/npolar/npdc-publication/blob/master/docs/img/Save_delete_expand_small.png |alt="expand, contract, remove elements"]]

**issn:** Add ISSN number if the publication has one.

**isbn:** If it is a book/booklet, the publcation most likely has a ISBN number.

###People
Fill in names of all authors.

For NPI staff, use: id: "npolar.no" email: <your e-mail name and @npolar.no>, f.ex. siri.uldal@npolar.no Remember that you have only one e-mail address option - it is the same as your login name. If you use another version, the publication will not show on your employee-page under "npolar.no" 

###Organisations
if you want your paper to be visible at the "http://www.npolar.no/no/publikasjoner/" (alt "http://www.npolar.no/en/publications/") you need to fill in NPI as an organisation: id: npolar.no name: Norsk Polarinstitutt (alt Norwegian Polar Institute) roles: originator 

###Summaries
abstract: The scientific abstract - usually cut & paste from the paper abstract (if not filled in automatically through the DOI). overview for non-scientists: This is the Norwegian summary to be submitted to the Ministry of Climate and Environment amongst others. They are selected by the section leaders and quality control is done by SMIR. To be filled in later if it has not been checked internally. 

###Metadata
NPI topics: tags to categorize the paper on NPIs home pages. tags: Free-text tags to make it easier to find the paper during search. NP research station: Fill in name of the research station if your paper is affiliated with any. draft: Set to "yes" the entry is only visible on the NPI Intranet, if "no" it will be visible on your employee page and NPI publication search. 

###Links
rel: affiliations with the paper. F.ex. related dataset, project etc. href: The link itself, f.ex. link to a project, https://data.npolar.no/project/207f3a4c-0757-473b-8bf9-b4f738798425 hreflang: Usually en (English) or no (Norwegian) title: The link title f.ex the project or dataset name. type: use "text/html" or leave blank. 

###Files
Upload files related, usually the publication itself, usually in pdf format. Please upload the paper if it lacks a DOI nor is already uploaded in Brage.

NOTE: For all projects, publications and datasets: The parameter "Draft" (Tab "metadata") should be set to "yes" if you do not want the information to be visible on the Internet. 

##Contact
Contact Environmental Data Section if you have problems or need help.
