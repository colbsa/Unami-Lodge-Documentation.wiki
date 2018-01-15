***UnamiLodge.org Google Apps User / Group Configuration***

The following guide is intended to serve as basic documentation detailing configuration setup that is specific to UnamiLodge.org’s application(s).  A base familiarity with Google Apps (specifically users and groups) will be necessary to effectively use and understand the information presented herein.


***Overview***

This solution migrates UnamiLodge.org email away from simple forwarders (in which mail sent to a given address is resent to one or more forwarding addresses)  as used in the past.  UnamiLodge.org’s use of simple forwarders falls into two major categories:


     ***One To One Mail Routing***

     Mail received by an alias such as “joe.arrowman@unamilodge.org” is forwarded to another address, for example - “j.arrowman@example.com.”

	
     ***One To Many Mail Routing***

     Mail received by an alias such as “communications@unamilodge.org” is forwarded to several other addresses.


===================

Going forward, the functionality provided by simple forwarders will be replaced by the following solutions.


     ***One To One Mail Routing***

     Every individual who receives UnamiLodge.org email has an associated user account and mailbox.  If a user would like, they may make use of this mailbox.  Otherwise, mail can also be sent to an external (non Google Apps hosted) email address.


     ***One To Many Mail Routing***

     Google Groups replace the one to many email forwarders used in the past.  Though a powerful forum-esque platform, additional features need not be visible to an end user(s) if not desired.  In a group’s simplest implementation, anyone may make a post by sending email to the group’s address.  All members of the group can be notified, and if desired, respond - via email.  Group membership is managed on a per user basis.  This means that actual group members are managed, and not a list of potentially unclear email addresses.
Group membership can be managed from two perspectives.  One can choose to define what group(s) a user is a member is when editing their profile.  Alternatively, members of a group can be specified when editing a group’s settings.



The versatility of groups means that configuration must be set up in a fairly specific manner to achieve the functionality desired in most cases relevant to Unami Lodge.  As such, the following process should be followed to create a new group:	

1) Browse to "Groups" section of Google Apps Admin Console

2) Create New Group.  Assign a group name and matching group email address  (Ex. communications).  Set access level to "Restricted."

3) Select your newly created group, you will be presented with three main options:
- Manage Users
- Access Settings
- Aliases

We will first configure "Access Settings."

4) Select "Access Settings" and navigate to Information -> Advanced: 
Reset group type to "Collaborative Inbox."  "Force reset of permissions and roles" to ensure that group is setup properly.  Once this is complete, we need to make a few additional permissions changes:
Navigate to Permissions -> Posting Permissions:


- Post: Public [IMPORTANT: This is what lets others send emails to the group.]
- Post As The Group: Members [Allows group members reply as the group.]


Navigate to Permissions -> Access Permissions:

- View Topics: Members [All organization members, that is all UnamiLodge.org users, should not be able to view topics in groups to which they do not belong.]
