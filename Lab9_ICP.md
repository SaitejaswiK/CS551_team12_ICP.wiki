_Student Name : Sai Tejaswi Koppuravuri_

_Class ID: 30_

_Partner name: Lakshmana kumar Mettu_

_Class ID : 35_

**Objective :**


 To create a collection in mlab, insert a document to database and perform searching using the mobile number

**Procedure :**

* First signup for mlab @ https://mlab.com. Create a new database (in this case) of type AWS - sandbox free version

* Then register the database name and submit the order to create database.

* Now, create a new collection in the mlab management portal. In the management portal, find the collections tab and click on add collection. Add a name to it and click on create.

* Next we create a user for DB by clicking on Users tab -> add database user.

* Create a DB username and password to access it from the URL.

* Now let us perform basic insertion into document and then searching for the content in it.

* We can add a new doc from the portal and insert the content to it from the mlab online editor or we insert data into the created document.

* After the document is created an id is generated automatically for each doc in mlab.

* The code snippet for inserting the data into document is given below

`var insertDocument = function(db, callback) {`
    `db.collection('ase_lab9').insertOne( {`
        `"fname" : "sai",`
        `"lname" : "tejaswi",`
        `"address":{`
            `"city":"Kansas City",`
            `"state":"MO"`
        `},`
        `"education" : {`
            `"university":"UMKC",`
            `"degree":"Master of Science",`
            `"major":"Computer Science"`
        `},`
        `"mail":"sk6zb@mail.umkc.edu"`
    `}, function(err, result) {`
        `assert.equal(err, null);`
        `console.log("Inserted a document into the ase_lab9 collection.");`
        `callback();`
    `});`

* after we insert it, click on the document in the mlab to verify the data

![](https://github.com/SaitejaswiK/CS551_team12_ICP/blob/master/Lab9/Documentation/Screen%20Shot%202018-10-21%20at%209.55.38%20PM.png)

* By this we complete the insertion. Now proceed by searching the content from the document.

![](https://github.com/SaitejaswiK/CS551_team12_ICP/blob/master/Lab9/Documentation/Screen%20Shot%202018-10-21%20at%209.55.03%20PM.png)

**Output screenshots**

![](https://github.com/SaitejaswiK/CS551_team12_ICP/blob/master/Lab9/Documentation/Screen%20Shot%202018-10-21%20at%209.56.18%20PM.png)


![](https://github.com/SaitejaswiK/CS551_team12_ICP/blob/master/Lab9/Documentation/Screen%20Shot%202018-10-21%20at%209.57.10%20PM.png)
![](https://github.com/SaitejaswiK/CS551_team12_ICP/blob/master/Lab9/Documentation/Screen%20Shot%202018-10-21%20at%209.54.48%20PM.png)

[Video Link](https://github.com/SaitejaswiK/CS551_team12_ICP/blob/master/Lab9/Documentation/ice_video_20181021-204914.mp4)