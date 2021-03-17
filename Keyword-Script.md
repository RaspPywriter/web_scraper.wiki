### Purpose
The purpose of this script is to see how many keywords appear in each description. This returns a printed count. 

### Here is a sample<br>
number = db.jobs.find( {jobDesc : /.*SQL.*/i}).count()<br>
print('SQL Count ' + number)<br>

number = db.jobs.find( {jobDesc : /.*python.*/i}).count()<br>
print('Python Count ' + number)<br>
<br>
This is what the output looks like:<br>

SQL Count 4170<br>
Python Count 2949<br>