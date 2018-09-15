**Class ID: 30**

**Name: Sai Tejaswi Koppuravuri**

**Partner Class ID: 35**

**Name: Lakshmana Kumar Mettu**

***


**Objective:**

The main aim of this tutorial is to develop Android Application using Android Studio using API.This app should have a login page, on successful login it must take the user to the translator page.

**What is Android Application?**

Android is an open source and Linux-based Operating System for mobile devices such as smartphones and tablet computers. Android was developed by the **Open Handset Alliance**, led by Google, and other companies. It offers a unified approach to development of applications for mobile devices and these applications should be able to run on different devices.

![](https://github.com/SaitejaswiK/CS551_team12_ICP/blob/master/Lab4/Documentation/android.jpg)

**Software used:**

Android Studio

**App Description:**

This is an android application which contains the user login and logout which redirects to the login page. This also contains the translator page where the input is taken in English language, the text to be converted. Once the user gives the word to be translated, choose the language to be transformed and then click the translate button. The user also has the logout button which redirects to the login page. 

**Code snippets:** 

The required features are explained below along with the code snippets.

**Login Page along with its validation:**

` public void checkCredentials(View v)`
    `{`
        `Log.d("Hi..","Hello");`
        `EditText usernameCtrl = (EditText)findViewById(R.id.txt_uname);`
        `EditText passwordCtrl = (EditText) findViewById(R.id.txt_Pwd);`
        `TextView errorText = (TextView)findViewById(R.id.lbl_Error);`
        `String userName = usernameCtrl.getText().toString();`
        `String password = passwordCtrl.getText().toString();`

The above code validates the credentials given int the fields username and password. R is a Class in android that are having the id’s of all the view’s. findViewById is a method that finds the view from the layout resource file that are attached with current Activity. 


        `if(!userName.isEmpty() && !password.isEmpty()) {`
            `if(userName.equals("Tejaswi") && password.equals("Hellouser")) {`
                `validationFlag = true;`

            `}`
        `}`

 The above code checks whether the given fields are not empty and once the credentials matches with the given username and password the user login is successful.
 
        `if(!validationFlag)`
        `{`
            `errorText.setVisibility(View.VISIBLE);`
        `}`
        `else`
        `{`
            `Intent redirect = new Intent(LoginActivity.this, TranslateActivity.class);`
            `startActivity(redirect);`
        `}`

Once if the credentials are given wrong the error message is displayed. Once the user logins he reaches to the translate page.


**Translate page along with its validation:**

 `public void translateText(View v) {`
        `Map m1 = new HashMap<String,String>();`
        `m1.put("English","en");m1.put("Spanish","es");`
        `m1.put("Italian","it");m1.put("Chinese","zh");`
        `m1.put("Telugu","te");m1.put("Hindi","hi");`

 The above code shows the hash map for the languages i.e.,the language to be selected. As the languages must have some id's and those should be unique which indeed needed a key-value pair. So, Hash-maps store the data in the form of key-value pairs.
      
       ` Spinner _input = (Spinner) findViewById(R.id.spinner_2);`
        `Spinner _output = (Spinner) findViewById(R.id.spinner_3);`
        `String Lan_in = _input.getSelectedItem().toString();`
        `Lan_in = (String) m1.get(Lan_in);`
        `String Lan_out = _output.getSelectedItem().toString();`
        `Lan_out = (String) m1.get(Lan_out);`

Spinners provide a quick way to select one value from a set. In the default state, a spinner shows its currently selected value. Touching the spinner displays a drop-down menu with all other available values, from which the user can select a new one. So, in-order to create a drop-down menu for selecting input and output languages spinners are created.


**Screenshots:**

The login page:

![](https://github.com/SaitejaswiK/CS551_team12_ICP/blob/SaitejaswiK-Images/Lab4/Documentation/Screenshot_2018-09-14-16-25-58-118_tutorial.cs5551.com.translateapp.png)

If the user gives any wrong information it shows error message as such:

![](https://github.com/SaitejaswiK/CS551_team12_ICP/blob/SaitejaswiK-Images/Lab4/Documentation/Screenshot_2018-09-14-16-26-21-342_tutorial.cs5551.com.translateapp.png)

Once the user successfully logged in, the translator page is as shown:

![](https://github.com/SaitejaswiK/CS551_team12_ICP/blob/SaitejaswiK-Images/Lab4/Documentation/Screenshot_2018-09-14-16-27-34-777_tutorial.cs5551.com.translateapp.png)

Once all the fields are given the output is as follows:

![](https://github.com/SaitejaswiK/CS551_team12_ICP/blob/SaitejaswiK-Images/Lab4/Documentation/Screenshot_2018-09-14-16-28-33-562_tutorial.cs5551.com.translateapp.png)

![](https://github.com/SaitejaswiK/CS551_team12_ICP/blob/SaitejaswiK-Images/Lab4/Documentation/Screenshot_2018-09-14-16-28-57-182_tutorial.cs5551.com.translateapp.png)

**References:**

https://medium.com/@hannaholukoye/adding-an-icon-on-a-spinner-on-android-e99c7bc6c180

https://developer.android.com/guide/topics/ui/controls/spinner

 [Video URL](https://github.com/SaitejaswiK/CS551_team12_ICP/blob/master/Lab4/Documentation/IMG_3618.MOV.mp4)