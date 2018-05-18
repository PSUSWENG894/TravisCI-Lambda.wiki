# Week 1
## Use Cases  
**Use Case:** Developer checks status of his/her last build  
**Actor:** Developer  
**Basic Flow:**  
Bob the developer has committed his code to GitHub. TravisCI should have started building the application. Bob wants to check the status of the build. The Bob says “Alexa, what is the status of my last build?”. Alexa reports the status of the active user.  
**Alternative Flow:**  
A new developer Jessica oversaw how to use the Alexa CI helper. She has never added her user to Alexa CI. She wants to set up her Alexa for use for the day. She tries to set up Alexa with herself as the active user by saying “Alexa, set current user to Jessica”. Alexa replies that "Jessica is an unknown user."

**Use Case:** Developer rebuilds his/her last build  
**Actor:** Developer  
**Basic Flow:**   
Bob the developer committed his code to GitHub. He checked Alexa CI and found his build failed. He wants to try and rebuild. Bob says “Alexa, build my last build”. Alexa restarts the last build.  
**Alternative Flow:**  
Bob the developer committed his code to git only locally. He forgot to commit to GitHub. He overheard someone say the last build failed, and thinking its his, wants to rebuild. Bob says “Alexa, build my last build”. Alexa reports that no previous build exists.  
  
**Use Case:** Admin rebuilds last build  
**Actor:** Admin  
**Basic Flow:**  
Andrew the systems administrator noticed one of the developer’s last builds failed. He suspects it was a fluke, and wants to rebuild. He tells Alexa “Alexa, rebuild the last build”. Alexa rebuilds the last build in the system.  
**Alternative Flow:**  
Bob the developer noticed one of his fellow developer’s last builds failed. He suspects it was a fluke, and wants to rebuild. He tells Alexa “Alexa, rebuild the last build”. Alexa rebuilds Bob’s last build (instead of his fellow developers”.  
  
**Use Case:** Developer checks test results of his/her last build  
**Actor:** Developer  
**Basic Flow:**  
Bob the developer committed to GitHub, and wants to check if all the tests passed. He tells Alexa “Alexa, check my last test results”. Alexa reports how many tests passed and how many tests failed.  
**Alternative Flow:**  
Bob the developer never committed to GitHub. He tells Alexa “Alexa, check my last test results”. Alexa reports how many tests passed and how many tests failed.  
  
**Use Case:** Admin releases to staging  
**Actor:** Admin  
**Basic Flow:**  
The development team decides they are ready to stage their latest code for showing to stakeholders. Andrew the systems administrator tells Alexa “Alexa, release to staging”. Alexa deploys the application to the staging server.  
**Alternative Flow:**  
The development team decides they are ready to stage their latest code for showing to stakeholders. Andrew the systems administrator tells Alexa “Alexa, release to staging”. The automated tests for the last build failed. Alexa reports to the system administrator that a release cannot happen.  
  
**Use Case:** Admin releases to production  
**Actor:** Admin  
**Basic Flow:**  
The development team decides they are ready to stage their latest code for showing to stakeholders. Andrew the systems administrator tells Alexa “Alexa, release to production”. Alexa deploys the application to the production server.  
**Alternative Flow:**  
The development team decides they are ready to stage their latest code for showing to stakeholders. Andrew the systems administrator tells Alexa “Alexa, release to production”. The automated tests for the last build failed. Alexa reports to the system administrator that a release cannot happen.  
  
**Use Case:** Admin roles back to commit [tag]  
**Actor:** Admin  
**Basic Flow:**  
The last push to staging went badly. A tester found a bad bug. Andrew the system administrator wants to roll back to the last commit, which they’ve tagged as clean. He tells Alexa “Alexa, role back to last clean”. Alexa builds and deploys the commit with tag clean.  
**Alternative Flow:**  
  
**Use Case:** Admin check last build of branch [branch]  
**Actor:** Admin  
**Basic Flow:**  
Andrew the system administrator wants to check the status of the last build on a specific branch named database. He tells Alexa “Alexa, check the last build on branch database”. Alexa reports back whether the build is pending, successful, or failed.  
**Alternative Flow:**  
Andrew the system administrator wants to check the status of the last build on a specific branch named database. He messes up and tells Alexa “Alexa, check the last build on branch mysql”. Alexa replies “mysql branch does not exist”.  
  
**Use Case:** Admin cancels build  
**Actor:** Admin  
**Basic Flow:**  
Andrew the system administrator notices that a build is taking a long time. He suspects a bug is making tests slow. To cancel the build, he says “Alexa, cancel the current build”. Alexa cancels the build.  
**Alternative Flow:**  
Andrew the system administrator notices that a build is taking a long time. He suspects a bug is making tests slow. Just as he is about to cancel, the build finishes without him noticing. To cancel the build, he says “Alexa, cancel the current build”. Alexa replies that the build finished at 3:46 pm.  
  
**Use Case:** Admin sets active repository  
**Actor:** Admin  
**Basic Flow:**  
Andrew the system administrator wants to release code for a different repository. Andrew says “Alexa, set active repository to capstone”. Alexa sets the active repository in TravisCI.  
**Alternative Flow:**  
Andrew the system administrator wants to release code for a different repository. Andrew misspeaks and says says “Alexa, set active repository to caprock”. Alexa replies that that repository does not exist.  
**Alternative Flow:**  
Andrew the system administrator wants to release code for a different repository. Andrew forgets that he already activated the other repository when he says “Alexa, set active repository to capstone”. Alexa replies that that repository is already active.  
  
**Use Case:** Admin lists repositories  
**Actor:** Admin  
**Basic Flow:**  
Andrew the system administrator wants to know all the repositories linked to TravisCI. He says “Alexa, list all repositories”. Alexa lists all the repositories.  
**Alternative Flow:**  
  
**Use Case:** Admin lists active repository  
**Actor:** Admin  
**Basic Flow:**  
Andrew the system administrator wants to know what the active repository is before running a build. He says “Alexa, which repository is active?”. Alexa replies that capstone is active.  
**Alternative Flow:**  
  
**Use Case:** (Web-app) User enters username and message to forum  
**Actor:** User  
**Basic Flow:**  
Craig the customer comes across a conversation on the forums that he would like to contribute to. He enters his user name and his message and submits the message. The message with his username is saved and displayed on the forum page.  
**Alternative Flow:**  
Craig the customer comes across a conversation on the forums that he would like to contribute to. He enters his message but forgets the username and submits the message. The message is not stored. He is informed that username is required.  
  
**Use Case:** (Web-app) User views messages on forum  
**Actor:** User  
**Basic Flow:**  
Craig the customer wants to check out if anyone has replied to his message on the forum. He visits the page and is able to view the messages on the forum.  
**Alternative Flow:**  
  
**Use Case:** (Web-app) User deletes message on forum  
**Actor:** User  
**Basic Flow:**  
Craig the user accidentally listed his password in a message on the forum! He wants to delete the message. He selects the message, deletes it. The message is deleted.  
**Alternative Flow:**  
Craig the user accidentally listed his password in a message on the forum! He wants to delete the message. He selects the incorrect message, and attempts to delete it. The message is not deleted. He is informed that he is not able to delete the message.