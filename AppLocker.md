_Some of the instructions have been copied from the instructors document_
1. Make a new OU named AppLocker
1. Make a new GPO named AppLocker
1. Edit the new GPO.
1. Go to “Computer Configuration” → Policies → Windows Settings → Security Settings → Application Control Policies → Applocker
1. On the Publisher page, set Putty.exe in the Downloads folder as the Reference.
1. Make Internet Explorer an exception

**Deliverable 1:**

![deliverable 1](https://github.com/user-attachments/assets/5b95f70e-b025-487f-bbf1-bc5dc6c516b4)

1. Go back to AppLocker in the left pane, then on the right make sure you “Configure Rule Enforcement”.
1.Before moving to the service and the client side testing, save all your policy edits and exit Group Policy Editor.
1. In Group Policy Manager, make sure to enforce this GPO on the OU, and that it is linked to the OU that we created for this domain.
1. While on the DC use the services to search and find the Application Identity and start it, as seen below.
1. On your Windows client - log in as your normal user.  Open services.msc as administrator and start the Application Identity service

Deliverable 2:

![deliverable2](https://github.com/user-attachments/assets/5e4f1409-815d-41ff-a861-859dc31371bf)

1. Go to group policy management
1. Add a new rule following similar steps as above with exception of going to the place above with the exception of choosing path instead of publisher
1. Choose your path that you want to block

![path](https://github.com/user-attachments/assets/0b7a5c36-b08b-4cef-a4af-c85fb711c33f)

![pathed](https://github.com/user-attachments/assets/0d64a7d8-c6f4-478e-baba-13f84dc557b4)

Deliverable 3:

![blocked path](https://github.com/user-attachments/assets/62a45f03-82fe-46cd-9e7f-3e582cb92957)

Deliverable 4: Couldn't get the hash to work. I suspect i may have set it up wrong but I am 99% sure I did it right

![deliverable 2](https://github.com/user-attachments/assets/12fb11aa-8a64-472c-94c3-a94afef041b1)


* Reflection: The main problem I had was trying to get putty on my AD machine. As it wasn't already installed. Once I got that it was pretty smooth sailing.