site:https://www.schneier.com/blog/archives/2016/08/friday_squid_bl_541.html  
username:(user id on site)  
commentid:(number here representing which comment it was in order of appearance)  
approxtime:(optional in case the name is being spammed)

@ Dirk

"If my understanding of @Thoth's proposed Github solution is correct, there's no need to put any signatures in the actual posts."

I must have missed that post. The idea is similar to my scheme in that it externalizes it and creates a record. Clever to use Github given it already has key capabilities for this. I agree with the practical issues you brought up. If GitHub has an API, a program could run on a dedicated machine that periodically checks the signatures against a whitelist of users, does some validation on the content, and automatically accepts the requests without the participation of the admin (eg Thoth). The admin would just have to handle registration for the public keys and keep a dedicated server going for the checks/accepts. 

Usability and participation remain problems. Github is really weird compared to non-DVCS's. Lots of FOSS people get it but others would take training. Not as easy as a plain HTML site with a log whose entries are tied to specific hyperlinks with page numbers or the hash symbol.

@ Thoth

"Please use your own Github repo if you are doing Github forum sigs. It's difficult to maintain branches and a security and trust risk. I am not accepting pull request in that repo."

Scratch that. I'm guessing you meant each person do their own Github account with their own stuff posted. Makes more sense. Do you have a link to what that looks like in terms of a comment so I can assess usability on reader's side?

signature:(Big-ass signature here that's always the last thing in the page. Cosmetic choice to let them see the the comment as soon as possible. Many people might be too lazy to read past a page of GPG.)