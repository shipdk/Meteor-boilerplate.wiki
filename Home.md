Welcome to the Meteor-boilerplate wiki!

### Folder structure

```
client/                 # Client folder
    compatibility/      # Libraries which create a global variable
    lib/                # Libraries which create a global variable
    pages/              # Meant for a complete page view (*)
    templates/          # Meant for templates, such as header, lists and more(*)
    organism/           # Meant for organism, such as form and more(*)
    molecule/	        # Contains all molecule(*)
    atoms/              # Contains all atoms(*)

collections/            # Collection files for each Meteor.Collection(*)
private/                # Private files
public/                 # Public files
server/                 # Server folder
    lib/                # Server side library folder
    publications/       # Collection publications(*)
```
(*) = the command line tool creates files in these folders

