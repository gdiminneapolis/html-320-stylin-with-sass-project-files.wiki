The process for working on the exercises is basically the same and
goes like this:

1. shut down the `watcher` (Control-C in the command line)
1. save all your current work in your editor and close the files
2. add all changes to the local repository

        git add --all -v

3. commit those changes to the repository

        git commit -m 'end of exercise'

4. push up the current branch

        git push -u origin HEAD

5. fetch the current state of the remote repository

        git fetch

5. check out the next exercise from the remote, substituting the
   exercise number for `NN` in the command. (e.g. "03" for exercise 3)

        git checkout -b ex.NN.start origin/ex.NN.start

6. checkout a new local branch to work in, saving the state of the
   start of the exercise

        git checkout -b ex.NN.work

   Now you can safely work on the exercise without changing your starting
   point. If at any point you want to start over, you can abandon this
   work branch, checkout the start branch and create a new work branch.

7. start up the watcher again

        npm start
