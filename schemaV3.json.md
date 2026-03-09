<pre>
{
	"classes": {
		"class": [
			{
				"attribute": {
					"_name": "secondaryIdentifier",
					"_type": "java.lang.String"
				},
				"collection": {
					"_name": "relationships",
					"_referenced-type": "Relationship"
				},
				"_name": "Concept",
				"_is-interface": "true",
				"_extends": "Annotatable"
			},
			{
				"attribute": [
					{
						"_name": "type",
						"_type": "java.lang.String"
					},
					{
						"_name": "value",
						"_type": "java.lang.String"
					},
					{
						"_name": "source",
						"_type": "java.lang.String"
					}
				],
				"_name": "CVTerm",
				"_is-interface": "true",
				"_extends": "Annotatable"
			},
			{
				"attribute": [
					{
						"_name": "isoAlpha2",
						"_type": "java.lang.String"
					},
					{
						"_name": "isoAlpha3",
						"_type": "java.lang.String"
					},
					{
						"_name": "name",
						"_type": "java.lang.String"
					},
					{
						"_name": "capital",
						"_type": "java.lang.String"
					},
					{
						"_name": "continent",
						"_type": "java.lang.String"
					},
					{
						"_name": "tld",
						"_type": "java.lang.String"
					},
					{
						"_name": "geonameId",
						"_type": "java.lang.String"
					}
				],
				"collection": {
					"_name": "studyCountries",
					"_referenced-type": "StudyCountry",
					"_reverse-reference": "country"
				},
				"_name": "Country",
				"_is-interface": "true",
				"_extends": "Annotatable"
			},
			{
				"attribute": [
					{
						"_name": "euctrID",
						"_type": "java.lang.String"
					},
					{
						"_name": "nctID",
						"_type": "java.lang.String"
					},
					{
						"_name": "displayTitle",
						"_type": "java.lang.String"
					},
					{
						"_name": "titleLangCode",
						"_type": "java.lang.String"
					},
					{
						"_name": "description",
						"_type": "java.lang.String"
					},
					{
						"_name": "planToShareIPD",
						"_type": "java.lang.String"
					},
					{
						"_name": "dataSharingStatement",
						"_type": "java.lang.String"
					},
					{
						"_name": "startDate",
						"_type": "java.util.Date"
					},
					{
						"_name": "endDate",
						"_type": "java.util.Date"
					},
					{
						"_name": "type",
						"_type": "java.lang.String"
					},
					{
						"_name": "status",
						"_type": "java.lang.String"
					},
					{
						"_name": "genderElig",
						"_type": "java.lang.String"
					},
					{
						"_name": "plannedEnrolment",
						"_type": "java.lang.Integer"
					},
					{
						"_name": "actualEnrolment",
						"_type": "java.lang.Integer"
					},
					{
						"_name": "minAge",
						"_type": "java.lang.String"
					},
					{
						"_name": "minAgeUnit",
						"_type": "java.lang.String"
					},
					{
						"_name": "maxAge",
						"_type": "java.lang.String"
					},
					{
						"_name": "maxAgeUnit",
						"_type": "java.lang.String"
					},
					{
						"_name": "iec",
						"_type": "java.lang.String"
					},
					{
						"_name": "interventions",
						"_type": "java.lang.String"
					},
					{
						"_name": "primaryOutcome",
						"_type": "java.lang.String"
					},
					{
						"_name": "secondaryOutcomes",
						"_type": "java.lang.String"
					}
				],
				"collection": [
					{
						"_name": "studyConditions",
						"_referenced-type": "StudyCondition",
						"_reverse-reference": "study"
					},
					{
						"_name": "studyCountries",
						"_referenced-type": "StudyCountry",
						"_reverse-reference": "study"
					},
					{
						"_name": "studyFeatures",
						"_referenced-type": "StudyFeature",
						"_reverse-reference": "study"
					},
					{
						"_name": "studyIdentifiers",
						"_referenced-type": "StudyIdentifier",
						"_reverse-reference": "study"
					},
					{
						"_name": "locations",
						"_referenced-type": "Location",
						"_reverse-reference": "study"
					},
					{
						"_name": "relationships",
						"_referenced-type": "Relationship"
					},
					{
						"_name": "studySources",
						"_referenced-type": "StudySource",
						"_reverse-reference": "study"
					},
					{
						"_name": "titles",
						"_referenced-type": "Title",
						"_reverse-reference": "study"
					},
					{
						"_name": "topics",
						"_referenced-type": "Topic",
						"_reverse-reference": "study"
					},
					{
						"_name": "objects",
						"_referenced-type": "StudyObject",
						"_reverse-reference": "linkedStudy"
					},
					{
						"_name": "organisations",
						"_referenced-type": "Organisation",
						"_reverse-reference": "studies"
					},
					{
						"_name": "people",
						"_referenced-type": "Person",
						"_reverse-reference": "studies"
					}
				],
				"_name": "Study",
				"_is-interface": "true",
				"_extends": "Concept"
			},
			{
				"attribute": [
					{
						"_name": "objectId",
						"_type": "java.lang.String"
					},
					{
						"_name": "primaryIdentifierType",
						"_type": "java.lang.String"
					},
					{
						"_name": "displayTitle",
						"_type": "java.lang.String"
					},
					{
						"_name": "doi",
						"_type": "java.lang.String"
					},
					{
						"_name": "type",
						"_type": "java.lang.String"
					},
					{
						"_name": "langCode",
						"_type": "java.lang.String"
					},
					{
						"_name": "accessType",
						"_type": "java.lang.String"
					},
					{
						"_name": "dateCreated",
						"_type": "java.util.Date"
					},
					{
						"_name": "datePublished",
						"_type": "java.util.Date"
					},
					{
						"_name": "dateUpdated",
						"_type": "java.util.Date"
					},
					{
						"_name": "publicationYear",
						"_type": "java.lang.Integer"
					},
					{
						"_name": "details",
						"_type": "java.lang.String"
					},
					{
						"_name": "accessUrl",
						"_type": "java.lang.String"
					},
					{
						"_name": "accessType",
						"_type": "java.lang.String"
					},
					{
						"_name": "urlTargetType",
						"_type": "java.lang.String"
					}
				],
				"reference": [
					{
						"_name": "managingOrg",
						"_referenced-type": "Organisation",
						"_reverse-reference": "objects"
					},
					{
						"_name": "linkedStudy",
						"_referenced-type": "Study",
						"_reverse-reference": "objects"
					}
				],
				"collection": [
					{
						"_name": "biosamples",
						"_referenced-type": "Biosample",
						"_reverse-reference": "studyObject"
					},
					{
						"_name": "datasets",
						"_referenced-type": "IPDDataset",
						"_reverse-reference": "studyObject"
					},
					{
						"_name": "people",
						"_referenced-type": "Person",
						"_reverse-reference": "objects"
					},
					{
						"_name": "titles",
						"_referenced-type": "Title",
						"_reverse-reference": "object"
					},
					{
						"_name": "topics",
						"_referenced-type": "Topic",
						"_reverse-reference": "object"
					}
				],
				"_name": "StudyObject",
				"_is-interface": "true",
				"_extends": "Concept"
			},
			{
				"reference": {
					"_name": "study",
					"_referenced-type": "Study",
					"_reverse-reference": "studySources"
				},
				"attribute": {
					"_name": "name",
					"_type": "java.lang.String"
				},
				"_name": "StudySource",
				"_is-interface": "true"
			},
			{
				"reference": {
					"_name": "study",
					"_referenced-type": "Study",
					"_reverse-reference": "studyConditions"
				},
				"attribute": [
					{
						"_name": "originalValue",
						"_type": "java.lang.String"
					},
					{
						"_name": "originalCTType",
						"_type": "java.lang.String"
					},
					{
						"_name": "originalCTCode",
						"_type": "java.lang.String"
					},
					{
						"_name": "icdCode",
						"_type": "java.lang.String"
					},
					{
						"_name": "icdName",
						"_type": "java.lang.String"
					}
				],
				"_name": "StudyCondition",
				"_is-interface": "true"
			},
			{
				"reference": [
					{
						"_name": "study",
						"_referenced-type": "Study",
						"_reverse-reference": "studyCountries"
					},
					{
						"_name": "country",
						"_referenced-type": "Country",
						"_reverse-reference": "studyCountries"
					}
				],
				"attribute": [
					{
						"_name": "countryName",
						"_type": "java.lang.String"
					},
					{
						"_name": "status",
						"_type": "java.lang.String"
					},
					{
						"_name": "plannedEnrolment",
						"_type": "java.lang.Integer"
					},
					{
						"_name": "compAuthorityDecisionDate",
						"_type": "java.util.Date"
					},
					{
						"_name": "ethicsCommitteeDecisionDate",
						"_type": "java.util.Date"
					}
				],
				"_name": "StudyCountry",
				"_is-interface": "true"
			},
			{
				"reference": {
					"_name": "study",
					"_referenced-type": "Study",
					"_reverse-reference": "studyFeatures"
				},
				"attribute": [
					{
						"_name": "featureType",
						"_type": "java.lang.String"
					},
					{
						"_name": "featureValue",
						"_type": "java.lang.String"
					}
				],
				"_name": "StudyFeature",
				"_is-interface": "true"
			},
			{
				"reference": {
					"_name": "study",
					"_referenced-type": "Study",
					"_reverse-reference": "studyIdentifiers"
				},
				"attribute": [
					{
						"_name": "identifierValue",
						"_type": "java.lang.String"
					},
					{
						"_name": "identifierType",
						"_type": "java.lang.String"
					},
					{
						"_name": "source",
						"_type": "java.lang.String"
					},
					{
						"_name": "sourceRor",
						"_type": "java.lang.String"
					},
					{
						"_name": "identifierDate",
						"_type": "java.util.Date"
					},
					{
						"_name": "identifierLink",
						"_type": "java.lang.String"
					}
				],
				"_name": "StudyIdentifier",
				"_is-interface": "true"
			},
			{
				"reference": {
					"_name": "study",
					"_referenced-type": "Study",
					"_reverse-reference": "locations"
				},
				"attribute": [
					{
						"_name": "facilityOrg",
						"_type": "java.lang.String"
					},
					{
						"_name": "facility",
						"_type": "java.lang.String"
					},
					{
						"_name": "facilityRor",
						"_type": "java.lang.String"
					},
					{
						"_name": "city",
						"_type": "java.lang.String"
					},
					{
						"_name": "cityName",
						"_type": "java.lang.String"
					},
					{
						"_name": "country",
						"_type": "java.lang.String"
					},
					{
						"_name": "countryName",
						"_type": "java.lang.String"
					},
					{
						"_name": "status",
						"_type": "java.lang.String"
					}
				],
				"_name": "Location",
				"_is-interface": "true"
			},
			{
				"attribute": [
					{
						"_name": "contribType",
						"_type": "java.lang.String"
					},
					{
						"_name": "givenName",
						"_type": "java.lang.String"
					},
					{
						"_name": "familyName",
						"_type": "java.lang.String"
					},
					{
						"_name": "fullName",
						"_type": "java.lang.String"
					},
					{
						"_name": "affiliation",
						"_type": "java.lang.String"
					},
					{
						"_name": "orcid",
						"_type": "java.lang.String"
					}
				],
				"collection": [
					{
						"_name": "studies",
						"_referenced-type": "Study",
						"_reverse-reference": "people"
					},
					{
						"_name": "objects",
						"_referenced-type": "StudyObject",
						"_reverse-reference": "people"
					},
					{
						"_name": "affiliations",
						"_referenced-type": "Organisation",
						"_reverse-reference": "people"
					}
				],
				"_name": "Person",
				"_is-interface": "true"
			},
			{
				"attribute": [
					{
						"_name": "contribType",
						"_type": "java.lang.String"
					},
					{
						"_name": "type",
						"_type": "java.lang.String"
					},
					{
						"_name": "name",
						"_type": "java.lang.String"
					},
					{
						"_name": "ror",
						"_type": "java.lang.String"
					}
				],
				"collection": [
					{
						"_name": "studies",
						"_referenced-type": "Study",
						"_reverse-reference": "organisations"
					},
					{
						"_name": "objects",
						"_referenced-type": "StudyObject",
						"_reverse-reference": "managingOrg"
					},
					{
						"_name": "people",
						"_referenced-type": "Person",
						"_reverse-reference": "affiliations"
					}
				],
				"_name": "Organisation",
				"_is-interface": "true"
			},
			{
				"attribute": {
					"_name": "type",
					"_type": "java.lang.String"
				},
				"reference": [
					{
						"_name": "subject",
						"_referenced-type": "Concept"
					},
					{
						"_name": "relation",
						"_referenced-type": "Concept"
					}
				],
				"_name": "Relationship",
				"_is-interface": "true"
			},
			{
				"attribute": [
					{
						"_name": "type",
						"_type": "java.lang.String"
					},
					{
						"_name": "text",
						"_type": "java.lang.String"
					},
					{
						"_name": "langCode",
						"_type": "java.lang.String"
					},
					{
						"_name": "langUsage",
						"_type": "java.lang.String"
					},
					{
						"_name": "isDefault",
						"_type": "java.lang.Boolean"
					},
					{
						"_name": "comments",
						"_type": "java.lang.String"
					}
				],
				"reference": [
					{
						"_name": "study",
						"_referenced-type": "Study",
						"_reverse-reference": "titles"
					},
					{
						"_name": "object",
						"_referenced-type": "StudyObject",
						"_reverse-reference": "titles"
					}
				],
				"_name": "Title",
				"_is-interface": "true"
			},
			{
				"attribute": [
					{
						"_name": "type",
						"_type": "java.lang.String"
					},
					{
						"_name": "value",
						"_type": "java.lang.String"
					},
					{
						"_name": "ctType",
						"_type": "java.lang.String"
					},
					{
						"_name": "ctCode",
						"_type": "java.lang.String"
					},
					{
						"_name": "meshCode",
						"_type": "java.lang.String"
					},
					{
						"_name": "meshValue",
						"_type": "java.lang.String"
					}
				],
				"reference": [
					{
						"_name": "study",
						"_referenced-type": "Study",
						"_reverse-reference": "topics"
					},
					{
						"_name": "object",
						"_referenced-type": "StudyObject",
						"_reverse-reference": "topics"
					}
				],
				"_name": "Topic",
				"_is-interface": "true"
			},
			{
				"reference": {
					"_name": "studyObject",
					"_referenced-type": "StudyObject",
					"_reverse-reference": "biosamples"
				},
				"attribute": [
					{
						"_name": "restrictCommercial",
						"_type": "java.lang.String"
					},
					{
						"_name": "restrictGeo",
						"_type": "java.lang.String"
					},
					{
						"_name": "restrictResearchTypeNonGenetic",
						"_type": "java.lang.String"
					},
					{
						"_name": "restrictResearchTypeGenetic",
						"_type": "java.lang.String"
					},
					{
						"_name": "geneticUseAllowed",
						"_type": "java.lang.String"
					},
					{
						"_name": "consentDetails",
						"_type": "java.lang.String"
					}
				],
				"_name": "Biosample",
				"_is-interface": "true"
			},
			{
				"reference": {
					"_name": "studyObject",
					"_referenced-type": "StudyObject",
					"_reverse-reference": "datasets"
				},
				"attribute": [
					{
						"_name": "restrictCommercial",
						"_type": "java.lang.String"
					},
					{
						"_name": "restrictGeo",
						"_type": "java.lang.String"
					},
					{
						"_name": "restrictResearchType",
						"_type": "java.lang.String"
					},
					{
						"_name": "consentDetails",
						"_type": "java.lang.String"
					}
				],
				"_name": "IPDDataset",
				"_is-interface": "true"
			}
		]
	}
}

</pre>


[schemaV3.json](https://github.com/user-attachments/files/25841689/schemaV3.json)
