## Table of Content
1. [Installing Writing Observer on Mac](#installing_writing_observer)
    1. [Using Mac](#installing_writing_observer_on_mac)
    2. [Using Windows](#installing_writing_observer_on_windows)
    3. [Potential Errors](#installing_writing_observer_potential_errors)
2. [Some paragraph](#paragraph1)
    1. [Sub paragraph](#subparagraph1)
3. [Another paragraph](#paragraph2)


## Installing Writing Observer <a name="installing_writing_observer"></a>
### Using Mac <a name="installing_writing_observer_on_mac"></a>

Create a virtual environment

```
mkvirtualenv learning_observer
```

_If you are unable to get **mkvirtualenv** to work, you can use any alternative option to create/activate a new virtual environment for the dependencies to be installed_

```
pip install -r requirements.txt
cd learning_observer
python setup.py develop
```

Create **creds.yaml** configuration file from **creds.yaml.example** and move it to ArgLab_writing_observer/learning_observer/
python learning_observer

In the **creds.yaml**, do the following
* Comment out the **auth.google_auth** section if you are not using Google Auth
* Update **aio.session_secret** to another random key
* Update **kvs** config to the below

```
kvs:
    type: redis_ephemeral
    expiry: 6000
```

Create course_lists and course_rosters folders inside static_data

```
Mkdir ArgLab_writing_observer/learning_observer/learning_observer/static_data/course_lists/
Mkdir ArgLab_writing_observer/learning_observer/learning_observer/static_data/course_rosters/
```

Use this script to create a course list or course roster **ArgLab_writing_observer/learning_observer/learning_observer/static_data/make_google_classroom_test_courses.py**

Or move **courses.json.template** to **course_lists** and rename it to **courselist-pwd-{username}.json** where _{username}_ is your username for Learning Observer

Create a **password** using the **passwd.lo** file
```
python util/lo_passwd.py --username johndamilola --password TrwDcFurInKVCkh8VR2csQ --filename passwd.lo
```

Install all the other AWE components using the Github Readme

### Using Windows <a name="installing_writing_observer_on_windows"></a>
[TODO]

### **Potential errors:** <a name="installing_writing_observer_potential_errors"></a>

```
LookupError: 
**********************************************************************
  Resource wordnet not found.
  Please use the NLTK Downloader to obtain the resource:

  >>> import nltk
  >>> nltk.download('wordnet')
  
  For more information see: https://www.nltk.org/data.html

  Attempted to load corpora/wordnet.zip/wordnet/
**********************************************************************
```
**Fix:** Run python and run the python code above

```
✘ Please load the Coreferee models for language 'en' with the command
'python -m coreferee install en'.
```
**Fix:** Run the command above

```
Traceback (most recent call last):
  File "/Users/johndamilola/Documents/Projects/NCSU/ArgLab/docs_testing/ArgLab_writing_observer/learning_observer/util/lo_passwd.py", line 178, in <module>
    user_data = prompt_for_user_data()
  File "/Users/johndamilola/Documents/Projects/NCSU/ArgLab/docs_testing/ArgLab_writing_observer/learning_observer/util/lo_passwd.py", line 154, in prompt_for_user_data
    ).decode('utf-8')
AttributeError: 'str' object has no attribute 'decode'. Did you mean: 'encode'?
```
**Fix:** uninstall and reinstall py-bcrypt




