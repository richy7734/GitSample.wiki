Welcome to the Git Basics wiki!

# Initializing Git Local and Remote repository.

  ## Step 1 - Creating remote repository.
    * Create a new repository from your GitHub or BitBucket ID.
    * Give name and description(optional) to your repository.
    * Select the repository type i.e., private or public based on your requirement. Basically you can select Public since 
      it's free.
    * Then select "Initialize this repository with a README".

  ## Step 2 - Configuring Git on your system.
    * Configure git with your username.
             `git config --global user.name = "<Your_username>"`

    * Configure git with your email ID registered with your GitHub ID.
             `git config --global user.email = "<E-mail_ID>"`

    * Password will be asked when you push or pull for first time after configuration.

  ## Step 3 - Initializing the local repository.
    * Create a new folder for the repository and navigate git shell or git bash or any git console you have to the folder.
    * Or if you already have a project folder you just need to navigate the git console to the exciting folder.
    * Initialize the repository.
              `git init`

    * Initialize remote repository for the local repository.
              `git remote add <Name_of_remote_repository or origin> <URL_of_remote_repository>`

    * If you are initializing the local repository for the first time you have to sync the remote repository with the 
      local repository.
              `git pull <origin> <branch>`

      Initially branch is set to master. And origin is the name of the remote repository. If the local and remote 
      repository doesn't match you can rebase(--rebase) the branch.
              `git pull --rebase <origin> <branch>`

  ## Step 4 - Pushing the local repository to the remote.
    * First we have to add the files in the local repository to the git working set.
              `git add <file_name>`  or  `git add <folder_name/ >`

      If you want to add all the files and folders.
              `git add . `

    * Now commit the changes to the working set to push it to the remote repository.
              `git commit -m "Any_comment_for_the_commit" `

    * Finally push the working set to the remote repository.
              `git push <origin> <branch>`


