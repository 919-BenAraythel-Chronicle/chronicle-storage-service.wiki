2/16/2021:  
* Cleaned up code files of unused code, imports, and comments.  

2/15/2021:  
* Refactored overall code to follow better and cleaner coding practices.  
* Fixed Services to check if Media Object is public.  
  
2/14/2021:  
* Fixed Controller and Remaining Test Classes.  
  
2/12/2021:  
* Moved Hardcoded SQL prepopulation logic from direct code application to data.sql  
* Added Logic for checking if User is Admin  

Modified NoteService:  
* Pass User object along to verify User role   
* Added update method for editing a note  
* Refactored delete method to override existing note with an empty one.  

Modified VideoService:  
* Pass User object along to verify User role   
* Added update method for editing a video  
* Refactored delete method to override existing video with an empty one.  
* Removed whitelist methods.  
* Updated Tests with updated current code.  
* Refactored User in Note table from String to User Object.  
* Refactored User in Video table from String to User Object.  
  
* Removed Video Whitelist Junction Table.
* Removed Note Whitelist Junction Table:  
* Modified whitelist table to be a OneToMany relationship of whitelist to list of users.  
  
2/11/2021:

Modified VideoController:  
*  Added PutMapping for Updating the Whitelist.  

Modified NoteController:  
* Added PutMapping for Updating the Whitelist.  
* Refactored NoteService to not need the field Optional.  
* Refactored VideoService to not need the field Optional.  
* Refactored TagRepo  
* Added getVideoTagByValue Query  
* Added getNoteTagByValue Query  
* Added @ToString.Exclude to field tags in Class Note to avoid ToString bidirectional looping.  
* Added @ToString.Exclude to field Video in Class Note to avoid ToString bidirectional looping.  

Refactored table User:  
* Added field role as String  
* Added field email as String  

2/10/2021:  

Modified NoteRepo:  
* Added addUser  
* Added getUsers  

Modified VideoRepo:  
* Added addUser  
* Added getUsers  

* Created AuthenticationInterceptor  
* Added Logging  
* Handles Admin Authorization by intercepting the HTTP request prior to reaching the endpoint.  

2/9/2021:  
* Created FirebaseController Class.  
* Retrieves all User from the Firebase   

2/8/2021:  
* Created VideoWhitelistRepo Interface.  

Created VideoWhitelistService:  
* Added basic Constructor to refer to VideoWhitelistRepo  
* Added method addUserToWhitelist  
* Created NoteWhitelistRepo Interface.  

Created NoteWhitelistService:  
* Added basic Constructor to refer to VideoWhitelistRepo  
* Added method addUserToWhitelist  
  
2/7/2021:  
* Added h2 console to application.properties  
  
2/6/2021:  

Restored the User Table:  
* Created the Column user_id  
* Removed the admin boolean column  
* Removed previous Whitelist Junction Table.  

Added new Video Whitelist Junction Table:  
* Set the name to video_whitelist  
* Set the table to ManytoMany  
* Table will fetch on request (FetchType.LAZY)  
* Joins the video_id with the user_id.  

Added new Note Whitelist Junction Table:  
* Set the name to note_whitelist  
* Set the table to ManytoMany  
* Table will fetch on request (FetchType.LAZY)  
* Joins the note_id with the user_id.  
  
2/5/2021:  
* Enabled settings to set user access to Admin.  

Refactored User POJO:  
* Added String name  
* Added String email  

2/4/2021:  
* Patched the current bugs from refactoring the POJOs.  
* Converted the Project from a WAR file to a JAR file.  
* Removed the User Table, but maintained the User Class  
* Refactored code and removed files related to User Data and Storage i.e UserRepo.java and UserService  

2/3/2021:  

Refactored Tag Table:  
* Changed String name to String type.  

Refactored User Table:   
* Removed String username.  
* Added boolean admin.  

Refactored Note Table:  
* Added int whitelist_id.  
* Added NOT NULL constraints to all fields except description.  
Refactored Video Table:   

* Added int whitelist_id.   
* Added NOT NULL constraints to all fields except description.  

Added Entry Table:  
* Created Primary Key entry_id  
* Created Foreign Key user_id  

Added Whitelist Junction Table:  
* Created Composite Primary Key with whitelist_id and entry_id  



