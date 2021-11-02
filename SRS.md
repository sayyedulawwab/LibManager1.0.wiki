SOFTWARE REQUIREMENTS SPECIFICATION
OF
A LIBRARY MANAGEMENT SYSTEM
LibManager 1.0TM
Presented By,
United Crewmates
Name ID Section
Afifa Ibnat 18511056 B
Kazi Shahriar 18511073 B
Mahdi Hasan Labib 18511076 B
Mayesha Bintha Mizan 18511080 B
Md. Faiyaz Shahriar 18511081 B
Mohd. Sayyedul Quddus 18511095 BPage 2 of 14
Table of Contents
1. Introduction ................................................................................................... 3
1.1 Purpose……………………………………………………………3
1.2 Intended Audience……………………………………………….. 3
1.3 Scopes……………………………………………………………. 4
1.4 References………………………………………………………...4
2. Overall Description ........................................................................................ 5
2.1 Product Perspective……………………………………………… 5
2.2 Product Functions………………………………………………... 5
2.3 User Characteristics……………………………………………… 8
2.4 Constraints……………………………………………………….. 9
2.5 Assumptions and Dependencies…………………………………. 9
3. System Features………………………………………………………….... 9
4. External Interface Requirements................................................................ 11
4.1 User Interfaces…………………………………………………… 11
4.2 Software Interfaces………………………………………………. 12
4.3 Communications Interfaces……………………………………… 12
5. Other Non-Functional Requirements…………………………………... 13
5.1 Performance Requirements……………………………………….13
5.2 Security Requirements…………………………………………… 13
5.3 Software System Attributes……………………………………… 14Page 3 of 14
1. Introduction:
The software LibManager 1.0TM is to be developed for automation of a library
management. Normally library managements are conducted in manual ways to
fulfill all the functionalities of a library. Through LibManager 1.0TM, customers
interact with a user-friendly interface that enable them to enter in their library
account and do all the functions of the library easily in public space.
1.1 Purpose:
This is the Software Requirements Specification (SRS) for the Library
Management System. The purpose of this document is to convey information
about the application's requirements, both functional and nonfunctional, to the
reader. This document provides:
(a) A description of the environment in which the application is expected to
operate.
(b) A definition of the application's capabilities.
(c) A specification of the application's functional and nonfunctional
requirements.
1.2 Intended Audience:
The document is intended to serve several groups of audiences:
• Developers for the purposes of maintenance and new releases of the
software.
• Management of the library.
• Documentation writers.
• Testers / Clients.Page 4 of 14
1.3 Scopes:
The purpose of this software development project is to create a new application
called: LibManager 1.0TM. The client for this project wishes to enter the PCbased internet environment. The Library Management System will be PC-based
with internet, allowing library users to search for books, seminars and library staff
members to manage the book inventory and user database. The application will
provide the following capabilities:
• The application will be access via internet on a PC at any place.
• Library staff will be able to manage library user accounts including
remove, change and add.
• Library staff will be able to manage the book inventory database including
remove, change and add.
• The application will generate reports for administrative purposes.
• The application will provide search function on books based on ISBN,
subject, title or author.
The project's client has determined that this application will provide the following
benefits:
• Provide additional flexibility and convenience to the library users.
• Provide better reliability and security of the library information.
• Provide a more productive environment for the library staff member.
• Reduce the cost of the library operations.
• The availability of information at any time in any place.
1.4 References:
[1] https://preplibs.wordpress.com/library-management-systems/
[2] https://repository.sustech.edu
[3] https://academia.edu/library-management-system/Page 5 of 14
2. Overall Description:
2.1 Product Perspective:
LibManager 1.0TM is used for Library Manager, Librarian, and Library User.
The system is self-contained. However, it is possible to exchange data with other
system through external interface if required.
• The LibManager 1.0TM is a single functional unit consisting of various
sub-components.
• This software allows the user to access their library accounts remotely.
• This software also allows the perform various other functions apart from
just accessing his library account such as search books, read books, buy
books etc.
• The LibManager 1.0TM communicates with the library’s central server
and access all the information about the users.
2.2 Product Functions:
The major functions that LibManager 1.0TM performs are described as follows:
• Language Selection: After the user has logged in, the display provides
him with a list of languages from which he can select any one to interact
with the software throughout that session. After the language selection the
user is prompted with an option that whether he wants the selected
language to be fixed for future use so that he is not offered with the
language selection menu in future. User also has the freedom to switch to
a different language mentioned in the list in between that session.Page 6 of 14
• Administrative Interface: Administrative interfaces will assist Library
Staff in building/maintaining collections and controlling access to them.
Because of the complexity of the data model, Library Staff will need to be
able to edit multiple records simultaneously and create links between them.
Administrative MUST be able to have multiple records open for editing
Administrator MUST be able to create links (references) between records
without needing to type in record identifiers. Additionally, data represented
in the administrative interface may be in a different state than that stored
in the repository. For example, after a record has been edited, but before it
has been “saved” into the repository two versions of the record exist. The
interface should clearly indicate the state of the locally edited record
relative to the version stored in the repository. All editors MUST clearly
indicate the state of the edited record (new, saved and modified/not yet
saved).
• Account Maintenance: The system will display the user account
information including user ID, last and first name, and user position,
privilege. It will use a graphic user interface which allows librarians to
choose actions including removing, changing and adding user account and
account information. The various functions that a user can perform with
his account are as follows:
✓ Account Type: The user will have an account type as like Standard,
Premium etc. which will determine the user what kind of facility he will
get and what he can do in the software. The administrator can change
or add account type.
✓ Logging: Within the system, logging will be used to provide a trail of
transactions that have taken place. This might either be for developer
debugging purposes, administrative checks on usage, or research on the
usability of interfaces.Page 7 of 14
✓ Book download: A user can download e-book; the system will show
all the e-book information and check user including:
o The first and last name of the user
o The library card number
o The library card expiring date
o To check valid user or not
o Check e-book information
o The ISBN of the book
o The title of the book
o Location (URL)
• Search Book Record: The system will display a list of books which are
matching the search criteria sorted by book titles including:
o The category
o The ISBN
o The title
o The author
When required by users, the system will display the information about a
book including:
o The category
o The title
o The ISBN
o The publisher
o The brief description of the book.Page 8 of 14
• Data Entry: The system will allow a user to enter his/her data via a
keyboard. It will allow the user to enter the library card number and ISBN
both by typing or scanning. It will allow the user to enter book borrowing,
recalling data as frequently as required. It will also allow the user to add or
change information in an account including last name, first name, user ID,
user position, user privilege. Lastly it will allow the user to delete an entire
account.
• Report Generation: The system will have a report feature that will allow
the user to generate a report showing the information of a patron. It will
have a report feature that will allow the user to generate a report showing
the information of book purchase information in a period including the
book titles, category, the author, the publisher, the price. It also shall give
statistic data about the total number of books purchased; the money paid
by category. It will be generating those reports to the display, a file or a
printer which is linked to the system.
2.3 User Characteristics:
There are different kind of users that will be interacting with the system. The
intended user of the software are as follows:
• User A: A Library Manager. This user has good understanding to library
operations. He is responsible for all the library operations. He handles
library staff managing. He has average technical proficiency.
• User B: A Librarian. This user has good understanding to library
operations. He is responsible for library operations. He has an average
technical proficiency. He uses the user interface with less input steps.
• User C: A student or faculty. They tend to find books in their specification
and download material. They will not have any formal training to use the
system. They have a lot of exposure to windows type applications.Page 9 of 14
2.4 Constraints:
This system is Web based, there will be a need to provide PC Server hardware
connected to the internet. LibManager 1.0TM System can potentially have more
than hundreds of users. It is unrealistic to provide training for everyone.
Therefore, the system should be designed for easy to use, providing help
instructions, and appropriate error messages for invalid user inputs. Security is
important to library operation. Library user can use the LibManager 1.0TM only
for searching book records. User should never be able to break into the system
and to perform any modification. Reliability is vital to library operation. The
system should not have any unscheduled down time during library operation
hours. Any down time in operation hours has significant impact to the operation
and cause inconvenience to everyone in library.
2.5 Assumptions and Dependencies:
The following is a list of assumptions and dependencies that would affect the
software requirements if they turned out to be false:
• Users have basic understanding to PC and Windows and internet.
• There is a method to convert all book records and library user records from
the existing system into the LibManager 1.0TM.
It is furthermore assumed that the scope of the package will increase considerably
in the future.
3. System Features:
(i) Managing Account Remotely:
The system is designed to provide a user-friendly interface in which a user can
manage their accounts. As this is web-based system so anyone can manage their
account remotely.Page 10 of 14
(ii) Searching Books:
The system is designed to facilitate the user with the feature of searching books.
User can easily search books byo The category
o The ISBN
o The title
o The author
(iii) Purchasing Books:
This feature enables the chance to purchase books from the library without any
aid of human librarian. User can easily order books remotely and get home
delivery within time. This is so much time convenient and easy.
(iv) Updating Info:
The system is designed to allow the user to add or change information in an
account including last name, first name, user ID, user position, user privilege. It
will also allow the user to delete an entire account. Moreover, librarian can add
or update information about books such as entry a new book or updating the price
of the book or updating the description of the book.
(v) Download Books:
This feature allows a user to download e-book; the system will show all the
e-book information and check user including:
o The first and last name of the user
o The library card number
o The library card expiring date
o To check valid user or not
o Check e-book information
o The ISBN of the book
o The title of the book
o Location (URL)Page 11 of 14
(vi) Report Generation:
Report Generation feature allows the user to generate a report showing the
information of book purchase information in a period including the book titles,
category, the author, the publisher, the price. This feature also gives statistic data
about the total number of books purchased; the money paid by category.
4. External Interface Requirements:
4.1 User Interface Requirements:
The interface provided to the user should be a very user-friendly one and it should
provide an optional interactive help for each of the service listed. The interface
provided is a menu driven one and the following screens will be provided:
• A login screen is provided in the beginning for entering the required
username/pin no. and account number.
• An unsuccessful login leads to a reattempt (maximum three) screen for
again entering the same information. The successful login leads to a screen
displaying a list of supported languages from which a user can select one.
• In case of administrator, a screen will be shown having options to reboot
system, shut down system, block system.
• After the login, a screen with several options is then shown to the user. It
contains all the options along with their brief description to enable the user
to understand their functioning and select the proper option.
• A screen will be provided for the user to perform various purchases by his
account.Page 12 of 14
4.2 Software Interface Requirements:
To perform various functions, this software needs to interact with various other
software. So, there are certain software interface requirements that need to be
fulfilled which are listed as follows:
• The transaction management software used to manage the transaction and
keep track of resources shall be BMS version 2.0.
• The card management software used to verify pin no and login shall be
CMS version 3.0.
• Yamaha codecs 367/98 for active speakers.
• The database used to keep record of user accounts shall be
Oracleversion7.0.
4.3 Communication Interface Requirements:
The machine needs to communicate with the main branch for each session for
various functions such as login verification, account access etc. so the following
are the various communication interface requirements that are needed to be
fulfilled in order to run the software successfully:
• The communication protocol used shall be TCP/IP.
• Protocol used for data transfer shall be File Transfer Protocol (FTP).Page 13 of 14
5.Other Nonfunctional Requirements:
5.1 Performance Requirements:
The following list provides a summary of the performance requirements for the
software:
• The system shall provide customers approximately 24-hour service.
• The pin number verification time must not exceed 0.3 sec. under normal
server workload and 0.5 sec. under peak server workload.
• One searching operation should not exceed 3 sec under normal server and
5 sec under peak server workload.
• Report generation time must not exceed 3 sec. under normal server and
peak server workload.
The primary objective is to produce quality software. As the quality of a piece of
software is difficult to measure quantitatively, the following guidelines will be
used when judging the quality of the software:
• Consistency – All code will be consistent with respect to the style. (This is
implied when adhering to the standard).
• Test cases – All functionality will be thoroughly tested.
5.2 Security Requirements:
The system should have the below mentioned securities:
• The account management system shall only be used by managers or users
with defined privileges.
• The Patron information report shall be generated by users who have
librarian account.
• The book purchase report shall only be generated by managers or users
with defined privileges.
• Database update data shall be committed to the database only after the
managers have approved.Page 14 of 14
5.3 Software System Attributes:
• Reliability:
✓ The system shall be recovered within 10 minutes if it is down.
✓ The system shall be recovered without intervention at user terminal if it
is down.
✓ The system shall show appropriate messages at terminal when system
is down.
✓ The system shall have 99% reliability during library operating hours.
✓ Scheduled down time after library operating hours shall not be more
than 1 hour per day.
✓ The system shall generate error messages when the user attempts to
enter invalid data.
• Extensibility
✓ System must be able to extend to store and deliver new content media
types.
✓ System must be able to extend to support synchronization of content
media based on shared work/item structure.
✓ System MUST be able to extend to include music thesaurus in later
versions.
✓ System MUST be able to extend support to MMTT components built
in later versions.
✓ System MUST be able to extend to support data sharing between
records.
✓ System MUST be able to extend to support more sophisticated
bookmaking including additional context (e.g. size and configuration of
viewer) and book marking of other record types.