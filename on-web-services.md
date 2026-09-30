crMDR is built on the InterMine package and makes use of the comprehensive set of web services that InterMine provides.

For a quick overview please check the [InterMine documentation](http://intermine.org/im-docs/docs/web-services/index)

we have prepared a form that you could use to query the repository, and you can see here
https://crmdr.ecrin.org/mdrmine/templates/cond_consentform

and access directly here, for example looking for only pediatric studies, first 10 records in tabular format 
 
https://crmdr.ecrin.org/mdrmine/service/template/results?name=cond_consentform&constraint1=StudyCondition.studies.ageGroup&op1=eq&value1=Pediatric&format=tab&size=10

or for example the ones with a condition containing the word 'heart', all the records in json format

https://crmdr.ecrin.org/mdrmine/service/template/results?name=cond_consentform&constraint1=StudyCondition.term&op1=CONTAINS&value1=heart&format=json

you can modify the actual query (add/drop columns, change conditions, ordering etc) by viewing in the UI the results in their table and using the various buttons provided. One gives you also the code necessary to produce the same result, as an example here the python code for the last query
[query.py](https://github.com/user-attachments/files/32850682/query.py)


