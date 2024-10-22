Hi, Spicy.

This repo is just a clean copy, save for a couple of comments on the readme.md and whatnot. They don't matter.

Anyways, the point of this in particular is to convey how to upload files to the GitHub since it is kind of a pain.

***
# Starting and uploading files to a Repository and Connecting your Android Studio to the Shared Repository

My first suggestion is opening a new repository in the organization, if there is not already a repository for the files in question. As of this point in time, this is the only repository open so you _should_ open a new repository.

Once the repository has been created, you're going to want to ensure you're in the actual repository page and can see the little green button that says <"CODE"> and the gray button that says "Add file"

Click add file and select upload files.

**BE SURE THAT YOU KNOW THE LOCATION OF YOUR PROJECT FOLDER**

Open the file explorer and drag your files from the window into the file upload box on GitHub. **You can only upload 100 files at a time, so I suggest doing a couple folders at a time** like TeamCode and .gradle, and then FTCRobotController and libs, etc. etc. Every couple folders, be sure to click commit changes at the bottom of the screen, and repeat the previous steps. It's annoying but it's so far been the most efficient way I've found to get files to upload.

Once your files are uploaded, go back to the screen with the green and gray button and click the green button. There will be a little box with "clone" written on it. Copy the link and then open Android Studio.

In Android Studio, if a project opens automatically, go the taskbar at the top and click Close Project.

After closing the project, another box will appear, and you will have the option to Get From VCS. Click that option and then paste in the link. You may or may not have to sign into GitHub at this point, and you'll want to make sure you are after this point in the main Android Studio project or you won't be able to push changes to the public repository.

The project should open and work as expected with minimal changes.

**IF YOU ARE NOT SIGNED INTO YOUR ANDROID STUDIO WITH GITHUB**, go to the toolbar/taskbar and go the Git dropdown, and you should be able to hover over or select Git or GitHub and sign in.


***
# Committing/Pushing Your Changes To The Shared Repository

When you make changes, Android Studio saves them locally without actually updating the online repository. I'd recommend doing the work you intended to and not updating the online repository until you are sure what you're working on works or is at a point that someone else can continue the work.

Once you've reached a point where you'd like to share your changes with the group, go to the toolbar/taskbar and select Git. Then, select commit or push. If you select commit, all of the changes to the project you've made will show up on your screen, as well as options to Commit and Commit and Push.

_Commit_ basically means you want your changes to stick. Kind of like a save.
_Push_ means I want to "push" this out to everyone. It's kind of like a share.

By committing and pushing your changes, you save and share your file changes to the shared repository.


***
# Updating Your Repository After Someone Pushes New Changes

Programmer let you know they've updated your repo of interest? Great! Be sure to update the repository in your Android Studio with the following:

Go the taskbar/toolbar, select Git, and then hit Update Project. It'll do everything you need and give you the latest version of the repository.
**IF YOU HAVE CHANGES THAT ARE NOT IN THE MOST RECENT VERSION OF THE REPOSITORY, SAVE THEM IN A SEPARATE LOCATION (like a notepad) AS UPDATING THE REPOSITORY MAY DELETE YOUR CHANGES.**

You can also just upload/edit your file into the repository of interest, commit the change, and update that afterwards.

Do this when big changes happen or to make sure everyone has more or less the same code to avoid Issues.


***
That should be all the necessary information to start/edit/update your repositories here on the shared organization repository. Reach out if you have questions.
 

