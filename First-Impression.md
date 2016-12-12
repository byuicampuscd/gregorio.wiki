## Start

The first proof of concept tool that will probably be the most useful is changing the dates of a reference course export.  The course export will contain all the dates in XML format.  The master branch contains all the experiments for this project.  

I have the master branch running as an electron project.  The electron application accepts a file input.  Typically this file input will be the course export manifest XML file.  The application will grab any data/element that has a "date_end", "date_start", or "date_due" attribute.  The dates will be displayed to the electron application and then there is where you can change the dates.

I have working the XML file writing, I just have not linked the date changing with the XML file writing.

Additional versions may be included into this repository, however please use different branches labeled as what the branch will specify.

## Note

There are some aspects of a course that are not exported.  For example, there are are two settings in the submission views that do not export.  Additionally as of the moment, it looks like the submission view date is not exported as well.

So with this project, tread carefully as to which dates/features are not exported.