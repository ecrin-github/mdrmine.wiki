crMDR is built on the [InterMine](http://intermine.org/) package and makes use of the comprehensive set of web services that InterMine provides.

For a quick overview on InterMine web services please check the [InterMine documentation](http://intermine.org/im-docs/docs/web-services/index) and [tutorials](https://github.com/intermine/intermine-ws-python-docs/)

As a starting point we have prepared a form that you could use to query the repository: you can see it here

https://crmdr.ecrin.org/mdrmine/templates/cond_consentform

and access directly its result with the link below, for example looking for only pediatric studies, first 10 records in tabular format 
 
https://crmdr.ecrin.org/mdrmine/service/template/results?name=cond_consentform&constraint1=StudyCondition.studies.ageGroup&op1=eq&value1=Pediatric&format=tab&size=10

or for example the ones with a condition containing the word 'heart', all the records in json format

https://crmdr.ecrin.org/mdrmine/service/template/results?name=cond_consentform&constraint1=StudyCondition.term&op1=CONTAINS&value1=heart&format=json

you can modify the actual query (add/drop columns, change conditions, ordering etc) by viewing in the UI the results in their table and using the various buttons provided. 

One gives you also the code necessary to produce the same result, as an example here the [python code](https://github.com/user-attachments/files/32850682/query.py) for the last query.

_**Note**: in order to use most web services you need to obtain a token, and for doing so you should create an account in the application.___




