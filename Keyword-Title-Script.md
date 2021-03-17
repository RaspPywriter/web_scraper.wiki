### Purpose<br>
This script groups the search by job title for jobs that have SQL in the description, and then returns the count for each job title. <br>

print('SQL')
results =  db.jobs.aggregate( {     $match : {jobDesc : /.*sql.*/i}     },     {"$group" : { _id:"$jobTitle", total : { $sum : 1 } } } )<br>
while ( results.hasNext() ) {<br>
   printjson(results.next() );<br>
}<br>
<br>
print('Python')<br>
results =  db.jobs.aggregate( {     $match : {jobDesc : /.*python.*/i}     },     {"$group" : { _id:"$jobTitle", total : { $sum : 1 } } } )<br>
while ( results.hasNext() ) {<br>
   printjson(results.next() );<br>
}<br>