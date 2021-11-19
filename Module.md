## Naming the Module
1. Type in NAME = <The name you want the module to be>

## Required Imports
1. writing_observer.aggregator
2. writing_observer.writing_analysis

## Define COURSE_AGGREGATORS
The outgoing APIs that send course information to the dashboards. 
1. Sets the sources to the time spent on a task and the reconstruct reducers.
2. Passes each individual student through a cleaner.
3. Returns information to the dashboard of a student that doesn't have any data.
If the student does have data, they shouldn't have the fields that involve reconstruction or
the time spent on the task. 

## Define STUDENT_AGGREGATORS
Processes the incoming information related to the students. 

## Define Reducers
Controls the incoming event APIs. It has the context and function for the APIs to use.

## Define THIRD_PARTY
Contains the required client-side JavaScript downloads
1. Each required JavaScript download requires a url where you can find
and download the required file. Additionally, it needs a unique hash to go with it.

## Define STATIC_FILE_GIT_REPOS
Works to support using static files from the git repo of the module. 
1. Gets a copy of the repository if it is not already on the system.
2. The 'prefix' is where the static files are contained in the repo.
3. Separates which branches are whitelisted (available) or blacklisted (blocked).

## Define COURSE_DASHBOARDS
The dashboards for the different courses the teacher has. This section sends all the information
gathered above for courses to the website to be displayed in the course dashboards UI.

## Define STUDENT_DASHBOARDS
The dashboards for the students in the teacher's courses. Sends all the information gathered from
the above sections about the students to the website to be displayed in the student dashboards UI. 