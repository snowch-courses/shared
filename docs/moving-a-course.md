# Moving a course

One course at a time. The second course starts when the first is live and the owner has tried it on a phone.

## Before

1. Read the course as a learner, on a phone's width, with sound. Write down what is weak.
2. [Which organisation](which-organisation.md)? Stop here if it is a lab.
3. Do the check in [Licences and sources](licences-and-sources.md).

## The move

1. **A new repository with a clean first commit.** The old history would become public with the repository. Keep the old repository private and unchanged as a reference. Give the new repository a different name: a Claude session cannot hold two repositories with the same name, and the work needs both.
2. Take in the player at a named commit. Move only the content: text, questions, sources, pictures and sound.
3. Replace the fixed addresses. The first two courses have the address of their series page in the template.
4. Fix what step 1 of "Before" found, in small pull requests. A larger rewrite is a task of its own.
5. Run the tests of [the player](player.md).
6. Ask someone who did not do the work for a review: as a learner, and against the [course guide](course-guide.md).

## Going live

1. The owner says yes to this course.
2. Merge. The site builds from `main`.
3. Open the live site, not only the build. Save the course, end the connection, and open a chapter.
4. Add the course to the home page of `snowch-courses`.

## Old addresses

Look first whether the old site is live. If it is, leave a page there that names the new address. GitHub does not send visitors on by itself. Answers saved in a browser at the old address do not move, so the page says so, and offers to save them as a file if the course can.

On GitHub's free plan, an organisation publishes a site only from a public repository.
