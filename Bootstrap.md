# How We're Using Bootstrap
Bootstrap is a CSS, HTML, and JS framework that helps in developing responsive web applications. To install, go to http://getbootstrap.com/.

All we needed before adding sorting for tables to get Bootstrap working on our site were the following files, with the following locations in the file structure:
   > /373-idb/static/css/bootstrap.min.css  
   > /373-idb/static/css/bootstrap-theme.min.css  
   > /373-idb/static/js/bootstrap.min.js  
   > /373-idb/static/js/jquery-2.1.3.min.js
    
The first file, bootstrap.min.css, was modified to change the margin-left values for the entire site. This keeps most of the text from pressing up against the edges of our pages, which looks sloppy and unappealing. Bootstrap does not come with everything we needed for styling though, so there exists an option to add a custom CSS file. In this project, the custom file is called styles.css. There are a lot of template examples and documentation online for Bootstrap. Good websites to start with are at http://www.w3schools.com/bootstrap/ or http://getbootstrap.com/getting-started/.

Bootstrap also has styling and scripts for DataTable. DataTable allows the pages to be sortable and adds paging. To get this working, we had to add the files:
   > /373-idb/static/css/dataTables.bootstrap.css  
   > /373-idb/static/js/jquery.dataTables.min.js  
   > /373-idb/static/js/dataTables.bootstrap.js  
   > /373-idb/static/js/script.js

The first three files were available online, while script.js is a custom jquery function to allow the DataTable to know the id for the table that needs to be sorted.

The jquery function is called whenever the document is ready. It converts any table with the attribute #sortableTable to a datatable. DataTable converts the table so that it is sortable, and by default it adds a search bar at the top. We decided to remove that searchbar with the attribute "bFilter": false to not distract from the third phase of the project, which involves adding search capability to the entire site. 
     

