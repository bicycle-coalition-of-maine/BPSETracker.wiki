_Requests for tweaks received by email from Erik on 2/5/2020 10:29 PM, and responded to by John on 2/6 4:25 PM:_

* Regarding the "choose your org from the list" step of the request process (screen image below):
Is "--New Organization--" highlighted by default when the page first loads? If so then add instructions like "you may search by typing the name of your organization"

> It is, and I will. 

* I'm worried that if someone goes through the list before realizing they actually are a new org then they will have a hard time finding and choosing "new organization" (in case they missed that it was at the very top of the list). Your thoughts?

> Would [it] be better to omit the "-- New Organization --" entry in the list, and instead put an option button underneath (or above, or both) that says something like "This is our first request"?
 
* What happens if someone chooses "New Org" because they are unaware of a previous event / entered some identifying information slightly differently? Will the system create a duplicate or be intelligent enough to catch on?

> No, I'm not attempting to do any "fuzzy matching" for organizations. Maybe that can be added in the future. For now, I'm supposing that you'll probably recollect whether an organization already exists or not, or maybe at some point you'll notice the duplication. I could help you realize that by noting in the notification email whether it's supposedly a new org or not. (I can do the same for the person too.) If it happens, I can write a custom SQL script to merge them back together again. If it happens often enough, I could probably even generalize it and make it into a "Merge duplicates" function you can run from the Actions menu.

* After "Please enter or confirm..." add supporting instruction "these fields will autocomplete if you chose an existing organization from the list above"
* Make the "will this event take place at this address?" a required field and make it a "yes" or "no" selection so that users must check one of the checkboxes. 
* Make the font bold, maybe larger too, for the primary instructions on this page "Please choose from the..." and "Please enter or confirm...". Also clearly mark these as step 1 and step 2 - just with a "1)" and "2)" or similar - in order to help draw people's eyes and create a process.

> Will do.