# Welcome to the html-320-stylin-with-sass-project-files wiki!

The wiki holds the instructions for working with the project files.

## Structure of Exercises

Each exercise is on two branches:

* ex-NN-start - starting point for project
* ex-NN-finish - "a" finishing point (you may decide to do something different!)

The instructions for each exercise are in the README.md file for that
branch.

## Working on the class files

Open the project **folder** in your code editor. How this is done
depends upon which editor you are using, but they can all do it. It's
important you work from the *folder* instead of using Explorer or
Finder to open individual files because it's too easy to lose track of
where the files are in your system.

See
[Opening a project in your editor](https://github.com/gdiminneapolis/gdi-starting-up/blob/master/opening-projects-in-your-editor.md)
for more information on this.

## The Class Exercises

Each of the exercises we'll be working on is a separate git branch.
At the start of each exercise, you will
check out the branch to start working on the exercise.

The exercise branches are labeled `ex.01` through `ex.11` (subject to change!)
You can see the branches on the remote `origin` with the command:

```bash
git branch -r
```

There will likely be other branches listed, you can safely ignore
them. We're only interested in the exercise branches.

In each exercise branch, there is a corresponding file called
`exercise-XX-short-desc.md` (where `XX` corresponds to the exercise number,
e.g. `exercise-01-new-sass-folder.md` for excerise 1). These are the instructions for
the exercise.

## Starting the First Exercise

To check out the first exercise branch, enter the command:

```bash
git checkout -b ex.01 origin/ex.01
```

Run the `npm install` command, and then `npm start`. You can leave it
running while you work on the exercise. (As mentioned above, keep the
browser tools open on the window the `npm start` command opens up.)

Open `exercise-01.md` in your editor for the instructions for the
first exercise.

## Working on the Exercises

After you've finished an exercise and are ready to move onto the next,
follow the procedure in [Process for Working on Exercises](Process-For-Working-On-Exercises).
