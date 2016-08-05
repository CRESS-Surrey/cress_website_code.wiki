# Setting up your account for the first time

- Some of the accounts were migrated from the old Joomla site, and some of them were manually created. Depending on that, your username might have the format [FirstLetterFirstName][FullLastName] or your previous one. You should have received an e-mail with the full list of usernames/e-mails via the CRESS list. Please use any of those credentials to login into the site. If you cannot find yours, ping me at drozas@surrey.ac.uk

- Click on "Click here to login as staff" on the right bottom corner, and then on the "Request new password tab"; or visit http://cress.soc.surrey.ac.uk/web/user/password

![Login](http://s30.postimg.org/xen4giykx/login.png)

![](http://s10.postimg.org/w27t8hdq1/reset_pass.png)

- You will receive an e-mail with the instructions to reset the password. This includes a temporal link, which will redirect you to your profile, in order to choose a new password.

# Logging into the site and editing your profile

- Click on "Click here to login as staff" on the right bottom corner or visit http://cress.soc.surrey.ac.uk/web/user/

![Login](http://s30.postimg.org/xen4giykx/login.png)

- Once you are logged into the site, you can visit and edit your profile at any point by visiting http://cress.soc.surrey.ac.uk/web/user or clicking on the right upper corner: "Hello johndoe"



- By clicking on the "edit" tab, you can modify your profile at any point. This information is the one that will appear in several sections of the "People" section (e.g.: http://cress.soc.surrey.ac.uk/web/people , http://cress.soc.surrey.ac.uk/web/people/researchers , etc.). Those user profiles with "ongoing" status appear listed in both pages, while those with the status "Associated" are displayed in the "Researchers involved in Associated CRESS projects" list at http://cress.soc.surrey.ac.uk/web/people/researchers 

![](http://s3.postimg.org/ycbjch4gz/profile2.png)

# Creating contents

The new site allows you to create different types of contents. In the upper left corner, you will find a link to the different contents you can create

![](http://s29.postimg.org/m9qkt7umf/add_contents.png)

For each of them, the general rule is that all those fields with a red asterisk are mandatory, and otherwise they are not. Specific instructions are given for some of the fields (e.g. maximum file size when you are uploading a PDF).

![Example of the creation of a presentation](http://s10.postimg.org/bot7oqj9l/presentation_creation.png)


You can create the following contents:

- Books: These are the contents displayed at http://cress.soc.surrey.ac.uk/web/publications/books Depending on the fields you decide to add, more or less information will be displayed in that page. E.g. if you add a link in the "Chapter Sample Link" field, this will generate a link in the "Download sample chapters" section automatically, including the authors.
- Events: These are the contents displayed in the mini calendar block in the homepage, and at http://cress.soc.surrey.ac.uk/web/events (e.g. CRESS seminars).
- Gallery: These are collections of pictures, displayed at http://cress.soc.surrey.ac.uk/web/gallery-collections/galleries (e.g. pictures from a conference).
- Links: These are the links to other groups and organisations listed at http://cress.soc.surrey.ac.uk/web/links/simulation-centres
- Presentations: These are the slides displayed at http://cress.soc.surrey.ac.uk/web/publications/presentations They are grouped by category (e.g. year, event, etc.). If you cannot find a suitable category, please contact an admin to create a taxonomy term for you.
- Project: These are the projects listed at http://cress.soc.surrey.ac.uk/web/projects and http://cress.soc.surrey.ac.uk/web/projects/completed-projects, depending on the field "status". They are presented in an HTML list, in which the [teaser](https://github.com/CRESS-Surrey/cress_website_code/wiki/Staff-manual#how-can-i-set-the-teaser) tag is used to separate the summary of the full content.
- Wiki page: These are simple pages, editable by all the members. This is the type used for instance for the list of publications (http://cress.soc.surrey.ac.uk/web/publications/papers).

Automatic revisions are created for each type of content, and they can be reverted to a previous state by an administrator at any point.

If you have any questions/problems/suggestions, you can contact me at drozas@surrey.ac.uk

# FAQ

## How can I set the teaser?

If you are using the WYSIWYG editor, click on the following button:
![Teaser button](http://s12.postimg.org/fp3uw04jh/teaser_button.png)

If you prefer to edit the HTML code directly, you will need to add the following line:
`<!--break-->`

## How can I change between different text formats?

The text fields of certain content types (e.g. the "body" field of an event http://cress.soc.surrey.ac.uk/web/node/add/event) support several text formats ("Filtered HTML", "WYSIWYG Filter", "Full HTML", etc.). You can change between all of them (e.g. to use the WYSIWYG editor) by clicking on the selector, as depicted in the figure below:

![Selecting a text format](http://s30.postimg.org/cnqmhmfip/text_format.png)


## How can I add/remove a project to/from the homepage?

You will need to mark/unmark this project as highlighted, which requires administration permissions. You can do it while viewing or editing the node. You can also do it while viewing the list of projects as well. In any case, select "Add/remove from highlight projects queue"

![](https://cloud.githubusercontent.com/assets/1962473/14606204/098903a4-0574-11e6-8473-110d19c62433.png)

The project will be added in the top of the queue. As an administrator, you can sort out the queue in any order you wish at http://cress.soc.surrey.ac.uk/web/admin/structure/nodequeue/2/view/2

## How can I create a page including files?

You can create a wiki page. It includes a field to upload files (currently the following formats are allowed - txt, pdf, odp, nlogo, odt):
![](https://cloud.githubusercontent.com/assets/1962473/17442448/19ddb354-5b36-11e6-98b6-3f6f2d90b3ad.png)

You can use that link (right click on the file) to include it in a text or image in the WYSIWYG editor to link it: 
![](https://cloud.githubusercontent.com/assets/1962473/17442450/1e4eb974-5b36-11e6-8f06-9bb98c279b02.png)