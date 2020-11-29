|**Product Backlog**||
|--|--|
|Description|Form the initial partial user stories into a backlog of the product's requirements. For each user story, complete its rationale, its estimated size in story points, and risk level (i.e., low, medium, or high). These requirements will likely evolve and should be maintained up-to-date throughout the project. Make sure they are numbered for easy reference.|
|Story Points|5|
|Risk Level|Medium|
|Rationale|Allows the group to divide the work into sprints and create a coherent plan and timeline for the application.|

|**User Interface Mockups and Storyboard Sequences**||
|--|--|
|Description|Diagram the layout of your main user interface and major dialogs, with comments describing the important elements. Also, diagram storyboard sequences of using your application, with transitions between different states of the user interface, caused by the user manipulating the controls or providing input. Within the diagrams, reference the relevant requirements. Convincingly show all the requirements are covered.<br><br>Team Members:Anthony, Luke, Kevin|
|Story Points|8|
|Risk Level|Medium|
|Rationale|Gives both the group and the TA's a general idea of what the UI of the application to looks like. Also shows that the requirements for the project are covered.|

|**UML Diagram**||
|--|--|
|Description|Document your initial object-oriented analysis using a UML class diagram (or diagrams), focusing on the most important anticipated classes, interfaces, and relationships. Add notes if the purpose of a class, interface, or relationship is likely not clear to an outsider. The diagram(s) will likely evolve.<br><br>Team members: Joshua, Charlie, Tina|
|Story Points|8|
|Risk Level|Medium|
|Rationale|Shows a model of the software and provides a blueprint and describes the boundary, structure, and the behavior of the system and the objects within it.|

|**US 01.01.01**||
|--|--|
|Description|As an owner, I want to add a book in my books, each denoted with a clear, suitable description (at least title, author, and ISBN).<br><br>|
|Story Points|2|
|Risk Level|Low|
|Rationale|Allow the owner to add detailed descriptions of their real-world book into their digital app library|

|**US 01.02.01**||
|--|--|
|Description|As an owner, I want the book description by scanning it off the book (at least the ISBN).<br>Will require Camera X and ML vision library integrations.<br>|
|Story Points|13|
|Risk Level|High|
|Rationale|Allow the user to quickly obtain a description of the book using the camera on a real-world book|

|**US 01.03.01**||
|--|--|
|Description|As an owner or borrower, I want a book to have a status to be one of: available, requested, accepted, or borrowed.|
|Story Points|2|
|Risk Level|Low|
|Rationale|To describe the status of the book to determine whether a book is available to other users|

|**US 01.04.01**||
|--|--|
|Description|As an owner, I want to view a list of all my books, and their descriptions, statuses, and current borrowers.<br><br>|
|Story Points|3|
|Risk Level|Medium|
|Rationale|Allow a complete overview of the book's statuses and details to the user|

|**US 01.05.01**||
|--|--|
|Description|As an owner, I want to view a list of all my books, filtered by status.<br><br>|
|Story Points|3|
|Risk Level|Low|
|Rationale|Provide a functional overview of books that are available or not available to be borrowed from the users library|

|**US 01.06.01**||
|--|--|
|Description|As an owner, I want to view and edit a book description in my books.<br><br>|
|Story Points|2|
|Risk Level|Medium|
|Rationale|Allow the user to make changes or view their owned book descriptions|

|**US 01.07.01**||
|--|--|
|Description|As an owner, I want to delete a book in my books.<br>Working the team member on US 01.06.01 to add the delete button in the edit Fragment.<br>|
|Story Points|1|
|Risk Level|Medium|
|Rationale|Allow the user to remove a book and its details from their digital app library|

|**US 02.01.01**||
|--|--|
|Description|As an owner or borrower, I want a profile with a unique username and my contact information.<br>User should see a log in screen upon loading the app. User can log in or sign up.<br>Logging in:<br>Load the app with the stored profile. Gets from databaseSigning up:Create a unique profile. Stores information in database.Loads app up with stored profile.This user story does not including profile editing or viewing.<br>|
|Story Points|8|
|Risk Level|High|
|Rationale|Provide the user with a unique profile that identifies them from other users and obtain a personal library in which the user may add their own books. Additionally, provides the user a way to contact other users|

|**US 02.03.01**||
|--|--|
|Description|As an owner or borrower, I want to retrieve and show the profile of a presented username.<br>Button to bring up a search bar, search bar presents auto-filled suggestions based on what's being typed. User has to select from that list of available usernames (or type it all in). Profile is presented with that information.<br>|
|Story Points|5|
|Risk Level|Medium|
|Rationale|Allow the user to search for a particular user to request a book from or view their contact information|

|**US 02.02.01**||
|--|--|
|Description|As an owner or borrower, I want to edit the contact information in my profile.<br>Button to bring up a search bar, search bar presents auto-filled suggestions based on what's being typed. User has to select from that list of available usernames (or type it all in). Profile is presented with that information.<br>|
|Story Points|5|
|Risk Level|Medium|
|Rationale|Allow the user to search for a particular user to request a book from or view their contact information|

|**US 02.03.01**||
|--|--|
|Description|As an owner or borrower, I want to retrieve and show the profile of a presented username.<br>Button to bring up a search bar, search bar presents auto-filled suggestions based on what's being typed. User has to select from that list of available usernames (or type it all in). Profile is presented with that information.<br>|
|Story Points|5|
|Risk Level|Medium|
|Rationale|Allow the user to search for a particular user to request a book from or view their contact information|

|**US 04.01.01**||
|--|--|
|Description|As a borrower, I want to request a book that is not currently accepted or borrowed.<br>Implementation details are up to you.&nbsp;<br>|
|Story Points|3|
|Risk Level|High|
|Rationale|Allow users to request available books from others|

|**US 04.02.01**||
|--|--|
|Description|As a borrower, I want to view a list of books I have requested, each book with its description, owner username, and status.<br>Separate list, populated by books you have requested.<br>|
|Story Points|3|
|Risk Level|Medium|
|Rationale|Provide an overview of the books currently borrowed by the user and their descriptions|

|**US 04.03.01**||
|--|--|
|Description|As an owner, I want to be notified of a request.<br>Owner gets a notification of a request. Push notification.<br>|
|Story Points|5|
|Risk Level|High|
|Rationale|Notify the user of a requested status change of a book and may prompt a response from the user|

|**US 04.04.01**||
|--|--|
|Description|As an owner, I want to view all the requests on one of my books.<br>When viewing the books we want to see the requests on one of the books. Mostly UI changes. Potentially a visual change based on the previous story.<br>|
|Story Points|5|
|Risk Level|High|
|Rationale|Allow the user to view the number of requests for a particular owned book in their library|

|**US 07.01.01**||
|--|--|
|Description|As a borrower, I want to hand over a book I borrowed by scanning the book ISBN code to denote the book as available.|
|Story Points|0|
|Risk Level|High|
|Rationale|Allows the borrower to update the status of their borrowed book as available using the camera on a real-world book copy, and removing it from their borrowed book list.|

|**US 05.01.01**||
|--|--|
|Description|As an owner, I want to accept a request on one of my books. (Any other requests on the book are declined.)<br>Accepted request changes from requested to accepted. All other requests are removed. Adding functionality to the requested views from US 04.04.01.<br>|
|Story Points|3|
|Risk Level|High|
|Rationale|Allow the user to choose only one request to accept while declining others, update the status of their book and loan the book to the user with the accepted request.|

|**US 07.02.01**||
|--|--|
|Description|As an owner, I want to receive a returned book by scanning the book ISBN code to confirm I have it available.|
|Story Points|0|
|Risk Level|High|
|Rationale|Allow the user to quickly update the status of their owned book from their personal digital library as available using the camera on a real-world book copy|

|**US 05.02.01**||
|--|--|
|Description|As an owner, I want to decline a request on one of my books.<br>Doing exactly what the US 05.01.01 does, but only for one book.<br>|
|Story Points|2|
|Risk Level|Low|
|Rationale|Allow the user to decide which request on their book to decline |

|**US 05.03.01**||
|--|--|
|Description|As a borrower, I want to be notified of an accepted request.<br>Same as 04.03.01 except the other way around. See code for that one. Leads into 05.04.01.<br>|
|Story Points|5|
|Risk Level|High|
|Rationale|Notify the user of an accepted request status change of a book and may prompt a response from the user|

|**US 03.01.01**||
|--|--|
|Description|As a borrower, I want to specify a keyword, and search for all books that are not currently accepted or borrowed whose description contains the keyword.<br>On a borrowing section of the app, a user can view all books filtered by the keyword that the fill the requirements above.<br>|
|Story Points|3|
|Risk Level|Medium|
|Rationale|Allows the user to search for certain books that are available, based on keywords. This will make it easier for borrowers to find the books that they wish to read.|

|**US 05.04.01**||
|--|--|
|Description|As a borrower, I want to view a list of books I have requested that are accepted, each book with its description, and owner username.<br><br>See US 05.03.01 for the event.<br>|
|Story Points|5|
|Risk Level|High|
|Rationale|Provide the user with an overview of their requested and accepted books with descriptions|

|**US 03.02.01**||
|--|--|
|Description|As a borrower, I want search results to show each book with its description, owner username, and status.<br>|
|Story Points|3|
|Risk Level|High|
|Rationale|Allow the user to search for a particular book and view a list of results based on the users search prompt|

|**US 08.01.01**||
|--|--|
|Description|As an owner, I want to optionally attach a photograph to a book of mine.<br><br>|
|Story Points|8|
|Risk Level|Low|
|Rationale|Allows the user to provide a visual representation of their owned book for other users or themselves to view|

|**US 06.01.01**||
|--|--|
|Description|As an owner, I want to hand over a book by scanning the book ISBN code and denoting the book as borrowed.<br><br>Using previously done architecture =&gt; Look in database for ISBN of the owner's book and change status to borrowed.<br>|
|Story Points|2|
|Risk Level|High|
|Rationale|Allows the user to rent out one of their books by scanning the barcode with the camera, which does not change the status of the book until the borrower receives it.|

|**US 06.02.01**||
|--|--|
|Description|As a borrower, I want to receive an accepted book by scanning the book ISBN code to confirm I have borrowed it.<br><br>Essentially using the same code as US 06.01.01.<br>ASK PI what this means. When does it move from accepted to borrowed? This story or 06.01.01.&nbsp;<br>Risk Level =&nbsp;|
|Story Points|0|
|Risk Level|High|
|Rationale|Allows a borrower to confirm that he/she has received the book by scanning the barcode with the camera, which change the status of the book to borrowed.|

|**US 06.03.01**||
|--|--|
|Description|As a borrower, I want to view a list of books I am borrowing, each book with its description and owner username.<br><br>|
|Story Points|3|
|Risk Level|Medium|
|Rationale|Provides the user with an overview of the books they have borrowed and allows them to keep track of their borrowed books.|

|**US 08.02.01**||
|--|--|
|Description|As an owner, I want to delete any attached photograph for a book of mine.<br><br>|
|Story Points|2|
|Risk Level|Low|
|Rationale|Allow the user to use a new photograph of their book. Perhaps he/she is dissatisfied with the current picture or has taken a better one|

|**US 08.03.01**||
|--|--|
|Description|As an owner or borrower, I want to view any attached photograph for a book.<br><br>|
|Story Points|2|
|Risk Level|High|
|Rationale|Provides a visual representation of a book the user may wish to borrow. Allows them to check if the book is the one they wanted and check for any possible damage to the book.|

|**US 09.01.01**||
|--|--|
|Description|As an owner, I want to specify a geo location on a map of where to receive a book when I accept a request on the book.<br><br>|
|Story Points|13|
|Risk Level|High|
|Rationale|Allows the user to set a place where he/she and the borrower can meet up to exchange a requested book with a visual representation of the location.|

|**US 09.02.01**||
|--|--|
|Description|As a borrower, I want to view the geo location of where to receive a book I will be borrowing.<br><br>|
|Story Points|8|
|Risk Level|High|
|Rationale|Allows the borrower to see where he/she can go to pick up his/her requested book with a visual representation of the location.|

