Welcome to the Whatevernote Wiki resource!

Whatevernote, a clone of Evernote for the 90's teen in all of us, is a site which allows trendy users the ability to create, edit, and track a variety of note-types. Forgot important details you knew you'd need later? As if! Keeping track of important details has never been easier! 

# Whatevernote Wiki

* [MVP List](https://github.com/Dschulte1982/WhateverNote/wiki/MVP-List)
* [Schema](https://github.com/Dschulte1982/WhateverNote/wiki/Schema)
* [Sample State](https://github.com/Dschulte1982/WhateverNote/wiki/Sample-State)
* [Back-End Routes](https://github.com/Dschulte1982/WhateverNote/wiki/Back-End-Routes)
* [Front-End Routes](https://github.com/Dschulte1982/WhateverNote/wiki/Front-End-Routes)

# Features:

## **Sign-Up / Login**
Estimated time for completion: 2 days (1 day for back-end, 1 day for styling and testing)

### Models: 
Users
* A user account should exist, and include an email and password.
* Relationships:

### End-Points: 
* /login -- Takes the user to the login option, where they can enter their credentials and be re-directed to their home page.
* /signup -- Takes the user to the sign-up form, where they can enter new credentials and create an account.
* / -- Displays home page, where nav menu allows access to other features and user profile.

### Wireframes:

<br>
<br>

## **Notes**
Estimated time for completion: 2 days (the primary feature requiring the most functionality)

### Models: 
Notes
* Each note will be represented in the notes repository and displayed in the note editor, including:
  * A title
  * The template chosen from a pre-determined list
  * Date that it was last edited
  * Text/Information saved in the note

Notebooks
* Notes are compiled into separate 'notebook' repositories
* Relationships:
  * has many notes within it's repository
  * belongs to many notes

Users
* A user should be listed as the owner of the note(s).
* Relationships:
  * has many notes they have created
  * belongs to many notes

### End-Points: 
* /notes/new -- Creates a new note
* /note:id -- Unique note 
* /note:id/edit -- Modifies existing note

### Wireframes:
<br>
<br>

## **Notebooks**
Estimated time for completion: 1 day 
### Models: 

### End-Points: 

### Wireframes:

<br>
<br>

## **Tags**
Estimated time for completion: 1 day

### Models: 

### End-Points: 

### Wireframes:

<br>
<br>

## **Rich-text editing**
Estimated time for completion: 1 day

### Models: 

### End-Points: 

### Wireframes:



