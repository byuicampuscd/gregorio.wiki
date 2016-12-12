Here is the list of dates that are most commonly changed.  All require start, due, and end dates.

1. Dates for modules/submodules.
2. Content Pages
3. Assignments
4. Quizzes
5. Submission Views
6. Discussions (Includes Lock dates)

Included are emails from the course support coordinator and original programmer for the program.

[Original Program Tool](https://github.com/CourseImprovement/DueDateAdjustment)

## From Course Support Coordinator

Modules/Submodules
Content Pages
Assignments
Quizzes
submissions views
Discussions
 
Most items in a course have multiple date options. For example a Module or a content page can have a start date, a due date, and an end date. We would want to be able to edit them all.  Also keep in mind that for Assignments, Quizzes and Discussions there are options to set dates both within these tools and on corresponding content items. And typically the tools provide additional options not available on the content items.  We would want and need to be able to adjust all settings and options in either place for any of these items.
 
These items also have date options, though they tend to be used less often in online courses:
 
Checklist items
Release Conditions
Calendar Events
Intelligent Agents
Surveys
Grade Items/Categories
Announcements (though normally reference courses don’t have announcements in place before a semester begins)
 
I think the only date we don’t need to access (and shouldn’t be accessible to most users) are the course offering start and end dates.

## Original Programmer

I look for:
1.       Content item start dates
a.       https://github.com/CourseImprovement/DueDateAdjustment/blob/master/src/topic.js#L330
2.       Content item end dates
3.       Discussion Start and end dates (but not lock dates)
4.       Module start and end dates
 
I believe those were the ones.