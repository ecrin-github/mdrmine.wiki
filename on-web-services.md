crMDR is built on the [InterMine](http://intermine.org/) package and makes use of the comprehensive set of web services that InterMine provides.

For a quick overview on InterMine web services please check the [InterMine documentation](http://intermine.org/im-docs/docs/web-services/index) and [tutorials](https://github.com/intermine/intermine-ws-python-docs/)

As a starting point we have prepared a form that you could use to query the repository: you can see it here

https://crmdr.ecrin.org/mdrmine/templates/cond_consentform

and access directly its result with the link below, for example looking for only pediatric studies, first 10 records in tabular format 
 
https://crmdr.ecrin.org/mdrmine/service/template/results?name=cond_consentform&constraint1=StudyCondition.studies.ageGroup&op1=eq&value1=Pediatric&format=tab&size=10

or for example the ones with a condition containing the word 'heart', all the records in json format

https://crmdr.ecrin.org/mdrmine/service/template/results?name=cond_consentform&constraint1=StudyCondition.term&op1=CONTAINS&value1=heart&format=json

you can modify the actual query (add/drop columns, change conditions, ordering etc) by viewing in the UI the results in their table and using the various buttons provided. 

One gives you also the code necessary to produce the same result, as an example here is the python code for the last query:
```python
#!/usr/bin/env python

# This is an automatically generated script to run your query
# to use it you will require the intermine python client.
# To install the client, run the following command from a terminal:
#
#     sudo easy_install intermine
#
# For further documentation you can visit:
#     http://intermine.readthedocs.org/en/latest/web-services/

# The line below will be needed if you are running this script with python 2.
# Python 3 will ignore it.
from __future__ import print_function

# The following two lines will be needed in every python script:
from intermine.webservice import Service
service = Service("https://crmdr.ecrin.org/mdrmine/service", token="your_token")

# Get a new query on the class (table) you will be querying:
query = service.new_query("StudyCondition")

# The view specifies the output columns
query.add_view(
    "term", "studies.primaryIdentifier", "studies.scientificTitle",
    "studies.informedConsentForms.accessUrl",
    "studies.informedConsentForms.datePublished",
    "studies.informedConsentForms.title", "studies.ageGroup"
)

# You can edit the constraint values below
query.add_constraint("term", "CONTAINS", "heart", code="A")

# Uncomment and edit the code below to specify your own custom logic:
# query.set_logic("A")

for row in query.rows():
    print(row["term"], row["studies.primaryIdentifier"], row["studies.scientificTitle"], \
        row["studies.informedConsentForms.accessUrl"], \
        row["studies.informedConsentForms.datePublished"], \
        row["studies.informedConsentForms.title"], row["studies.ageGroup"])
```

_**Note**: in order to use most web services you need to obtain a token, and for doing so you should create an account in the application.___




