#Feature Overview
The website currently does not provide a way to communicate information between users within the system. Given the nature of product, there are multiple usecases where users will have to pass messages back and forth in the natural workflow of inventory management.

Implementation of this feature should be performed in multiple phases starting from the basics with a focus on highest priority requirements at hand. There is significant potential to keep expanding and adding more functionality over time.

#Requirements
##1. Ability to send output displayed by print preview to another user. 

### _Status: To be implemented_

### Feature
Current process used is to manually copy/paste the table into an email and send it to the user externally (inefficient and annoying). 

### Suggested Solution
A possible solution is to add an 'email' button to automate the manual emailing process. We don't want to pursue this route though since it would require dependency on an external email account and doesn't offer opportunity to expand on the functionality.

Instead we want a simple drop down menu on the print preview page where you can choose another user and click 'send'. There should be some kind of notifications page where the receiver can check and display the message (i.e. the print preview output in this particular usecase).

### Solution Implementation details
- A new notifications page is to be implemented. The user will view received messages here. Implementation methodology up to developer.
- At the database level, one or two tables will have to be added to contain details of the message received. An example of the tables and their columns required:

**"Messages" table**

    id   timestamp   sender   receiver   message
- **id:** INT [auto-increment, primary key]
- **timestamp:** DATETIME or TIMESTAMP [non-null]. Either type might be acceptable -- DATETIME is human readable and TIMESTAMP is unix time (i.e. number of seconds from 01 Jan 1970). Might want to consider timezone handling as well:  http://dev.mysql.com/doc/refman/5.7/en/datetime.html
- **sender:** Username of message sender referencing 'username' in User table. VARCHAR(45) [non-null, foreign key -- consider cascading options, delete message on username deletion?]
- **receiver:** Username of message receiver referencing 'username' in User table. VARCHAR(45) [non-null, foreign key -- consider cascading options, delete message on username deletion?]
- **message:** This will be the tricky part. Do we try to make this generic or make it very specific just for the print preview output at the start? For starters it might be good to make this generic and able to store anything. Perhaps use TEXT type [non-null]:  http://dev.mysql.com/doc/refman/5.7/en/blob.html

If for some reason another table is need just to store the message (maybe split up the message somehow or add more details about it?) then 'message' column would become 'message_id', a foreign key referencing the row in the other table containing the actual message. Maybe a better option is store pure html as the message which can be displayed.


##2. Add notes and/or checkbox option to print preview messages

### _Status: To be implemented_

### Feature
The specific requirements of this feature are not set in stone. The idea is that when the receiver gets the print preview output table from the sender, he can add his own notes to each table row or have a checkbox to tick off things. After making the changes, the receiver will send the messages back to the original sender with added details.

### Suggested Solution
This is a tricky feature. The core problem being do we design the message system specifically for tossing around print preview output between users, or do we try to make this generic so other types of messages can also be handled in the same messaging system. My idea is that if we can store html code as the 'message', then the code can be modified to add checkboxes or notes section etc depending on the functionality required. The same basic message table can then be used as a framework to handle all kinds of different notifications.

### Solution implementation details
The implementation details have mostly been described in the previous section. I also suggest doing a quick search online to get other ideas for creating messaging/notification functionality within a website system.