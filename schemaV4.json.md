<pre>
{
  "?xml": {
    "@_version": "1.0"
  },
  "classes": {
    "class": [
      {
        "collection": {
          "@_name": "relationships",
          "@_referenced-type": "Relationship"
        },
        "@_name": "Concept",
        "@_is-interface": "true",
        "@_extends": "Annotatable"
      },
      {
        "collection": {
          "@_name": "studies",
          "@_referenced-type": "Study",
          "@_reverse-reference": "dataSources",
          "@_term": "http://semanticscience.org/resource/SIO_001277"
        },
        "@_name": "DataSource",
        "@_is-interface": "true"
      },
      {
        "collection": [
          {
            "@_name": "studies",
            "@_referenced-type": "Study",
            "@_reverse-reference": "dataSets",
            "@_term": "http://semanticscience.org/resource/SIO_001277"
          },
          {
            "@_name": "studyObjects",
            "@_referenced-type": "StudyObject",
            "@_reverse-reference": "dataSets",
            "@_term": "http://semanticscience.org/resource/SIO_001277"
          }
        ],
        "@_name": "DataSet",
        "@_is-interface": "true"
      },
      {
        "attribute": [
          {
            "@_name": "type",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "value",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "source",
            "@_type": "java.lang.String"
          }
        ],
        "@_name": "CVTerm",
        "@_is-interface": "true"
      },
      {
        "attribute": [
          {
            "@_name": "isoAlpha2",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "isoAlpha3",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "name",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "capital",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "continent",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "tld",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "geonameId",
            "@_type": "java.lang.String"
          }
        ],
        "collection": {
          "@_name": "studyCountries",
          "@_referenced-type": "StudyCountry",
          "@_reverse-reference": "country"
        },
        "@_name": "Country",
        "@_is-interface": "true"
      },
      {
        "attribute": [
          {
            "@_name": "title",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "scientificTitle",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "acronym",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "titleLang",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "description",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "planToShareIPD",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "dataSharingStatement",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "startDate",
            "@_type": "java.util.Date"
          },
          {
            "@_name": "endDate",
            "@_type": "java.util.Date"
          },
          {
            "@_name": "type",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "status",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "genderElig",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "plannedEnrolment",
            "@_type": "java.lang.Integer"
          },
          {
            "@_name": "actualEnrolment",
            "@_type": "java.lang.Integer"
          },
          {
            "@_name": "ageGroup",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "minAge",
            "@_type": "java.lang.Float"
          },
          {
            "@_name": "minAgeUnit",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "maxAge",
            "@_type": "java.lang.Float"
          },
          {
            "@_name": "maxAgeUnit",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "iec",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "interventionsDescription",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "primaryOutcome",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "secondaryOutcomes",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "hasResults",
            "@_type": "java.lang.Boolean"
          }
        ],
        "collection": [
          {
            "@_name": "studyCountries",
            "@_referenced-type": "StudyCountry",
            "@_reverse-reference": "study"
          },
          {
            "@_name": "studyFeatures",
            "@_referenced-type": "StudyFeature",
            "@_reverse-reference": "study"
          },
          {
            "@_name": "studyIdentifiers",
            "@_referenced-type": "StudyIdentifier",
            "@_reverse-reference": "study"
          },
          {
            "@_name": "studySites",
            "@_referenced-type": "StudySite",
            "@_reverse-reference": "study"
          },
          {
            "@_name": "resultsSummaries",
            "@_referenced-type": "RegistryResultsSummary",
            "@_reverse-reference": "study"
          },
          {
            "@_name": "protocols",
            "@_referenced-type": "Protocol",
            "@_reverse-reference": "study"
          },
          {
            "@_name": "statisticalAnalysisPlans",
            "@_referenced-type": "StatisticalAnalysisPlan",
            "@_reverse-reference": "study"
          },
          {
            "@_name": "informedConsentForms",
            "@_referenced-type": "InformedConsentForm",
            "@_reverse-reference": "study"
          },
          {
            "@_name": "ethicsApprovalNotifications",
            "@_referenced-type": "EthicsApprovalNotification",
            "@_reverse-reference": "study"
          },
          {
            "@_name": "individualParticipantData",
            "@_referenced-type": "IndividualParticipantData",
            "@_reverse-reference": "study"
          },
          {
            "@_name": "biosamples",
            "@_referenced-type": "Biosample",
            "@_reverse-reference": "studies"
          },
          {
            "@_name": "studyConditions",
            "@_referenced-type": "StudyCondition",
            "@_reverse-reference": "studies"
          },
          {
            "@_name": "interventions",
            "@_referenced-type": "Intervention",
            "@_reverse-reference": "studies"
          },
          {
            "@_name": "organisations",
            "@_referenced-type": "Organisation",
            "@_reverse-reference": "studies"
          },
          {
            "@_name": "people",
            "@_referenced-type": "Person",
            "@_reverse-reference": "studies"
          },
          {
            "@_name": "dataSets",
            "@_referenced-type": "DataSet",
            "@_reverse-reference": "studies"
          },
          {
            "@_name": "dataSources",
            "@_referenced-type": "DataSource",
            "@_reverse-reference": "studies"
          }
        ],
        "@_name": "Study",
        "@_is-interface": "true",
        "@_extends": "Concept"
      },
      {
        "attribute": [
          {
            "@_name": "term",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "meddraCode",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "meshCode",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "meshTreeNumber",
            "@_type": "java.lang.String"
          }
        ],
        "collection": {
          "@_name": "studies",
          "@_referenced-type": "Study",
          "@_reverse-reference": "studyConditions"
        },
        "@_name": "StudyCondition",
        "@_is-interface": "true"
      },
      {
        "attribute": [
          {
            "@_name": "countryName",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "status",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "plannedEnrolment",
            "@_type": "java.lang.Integer"
          },
          {
            "@_name": "compAuthorityDecisionDate",
            "@_type": "java.util.Date"
          },
          {
            "@_name": "ethicsCommitteeDecisionDate",
            "@_type": "java.util.Date"
          }
        ],
        "reference": [
          {
            "@_name": "study",
            "@_referenced-type": "Study",
            "@_reverse-reference": "studyCountries"
          },
          {
            "@_name": "country",
            "@_referenced-type": "Country",
            "@_reverse-reference": "studyCountries"
          }
        ],
        "collection": {
          "@_name": "studySites",
          "@_referenced-type": "StudySite",
          "@_reverse-reference": "studyCountry"
        },
        "@_name": "StudyCountry",
        "@_is-interface": "true"
      },
      {
        "reference": {
          "@_name": "study",
          "@_referenced-type": "Study",
          "@_reverse-reference": "studyFeatures"
        },
        "attribute": [
          {
            "@_name": "type",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "value",
            "@_type": "java.lang.String"
          }
        ],
        "@_name": "StudyFeature",
        "@_is-interface": "true"
      },
      {
        "reference": {
          "@_name": "study",
          "@_referenced-type": "Study",
          "@_reverse-reference": "studyIdentifiers"
        },
        "attribute": [
          {
            "@_name": "value",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "type",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "source",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "sourceRor",
            "@_type": "java.lang.String"
          }
        ],
        "@_name": "StudyIdentifier",
        "@_is-interface": "true"
      },
      {
        "reference": [
          {
            "@_name": "study",
            "@_referenced-type": "Study",
            "@_reverse-reference": "studySites"
          },
          {
            "@_name": "studyCountry",
            "@_referenced-type": "StudyCountry",
            "@_reverse-reference": "studySites"
          }
        ],
        "attribute": [
          {
            "@_name": "facility",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "city",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "countryName",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "status",
            "@_type": "java.lang.String"
          }
        ],
        "collection": {
          "@_name": "contacts",
          "@_referenced-type": "Person",
          "@_reverse-reference": "sites"
        },
        "@_name": "StudySite",
        "@_is-interface": "true"
      },
      {
        "attribute": [
          {
            "@_name": "type",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "name",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "meshCode",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "meshTreeNumber",
            "@_type": "java.lang.String"
          }
        ],
        "collection": {
          "@_name": "studies",
          "@_referenced-type": "Study",
          "@_reverse-reference": "interventions"
        },
        "@_name": "Intervention",
        "@_is-interface": "true"
      },
      {
        "attribute": [
          {
            "@_name": "doi",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "langCode",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "accessType",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "accessUrl",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "dateCreated",
            "@_type": "java.util.Date"
          },
          {
            "@_name": "datePublished",
            "@_type": "java.util.Date"
          },
          {
            "@_name": "dateUpdated",
            "@_type": "java.util.Date"
          },
          {
            "@_name": "publicationYear",
            "@_type": "java.lang.Integer"
          }
        ],
        "reference": {
          "@_name": "managingOrg",
          "@_referenced-type": "Organisation",
          "@_reverse-reference": "objects"
        },
        "collection": {
          "@_name": "dataSets",
          "@_referenced-type": "DataSet",
          "@_reverse-reference": "studyObjects"
        },
        "@_name": "StudyObject",
        "@_is-interface": "true",
        "@_extends": "Concept"
      },
      {
        "reference": {
          "@_name": "study",
          "@_referenced-type": "Study",
          "@_reverse-reference": "resultsSummaries"
        },
        "@_name": "RegistryResultsSummary",
        "@_is-interface": "true",
        "@_extends": "StudyObject"
      },
      {
        "attribute": [
          {
            "@_name": "title",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "protocolSponsorId",
            "@_type": "java.lang.String"
          }
        ],
        "reference": {
          "@_name": "study",
          "@_referenced-type": "Study",
          "@_reverse-reference": "protocols"
        },
        "@_name": "Protocol",
        "@_is-interface": "true",
        "@_extends": "StudyObject"
      },
      {
        "attribute": {
          "@_name": "title",
          "@_type": "java.lang.String"
        },
        "reference": {
          "@_name": "study",
          "@_referenced-type": "Study",
          "@_reverse-reference": "statisticalAnalysisPlans"
        },
        "@_name": "StatisticalAnalysisPlan",
        "@_is-interface": "true",
        "@_extends": "StudyObject"
      },
      {
        "attribute": {
          "@_name": "title",
          "@_type": "java.lang.String"
        },
        "reference": {
          "@_name": "study",
          "@_referenced-type": "Study",
          "@_reverse-reference": "informedConsentForms"
        },
        "@_name": "InformedConsentForm",
        "@_is-interface": "true",
        "@_extends": "StudyObject"
      },
      {
        "reference": {
          "@_name": "study",
          "@_referenced-type": "Study",
          "@_reverse-reference": "ethicsApprovalNotifications"
        },
        "@_name": "EthicsApprovalNotification",
        "@_is-interface": "true",
        "@_extends": "StudyObject"
      },
      {
        "attribute": [
          {
            "@_name": "restrictCommercial",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "restrictGeo",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "restrictResearchType",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "consentDetails",
            "@_type": "java.lang.String"
          }
        ],
        "reference": {
          "@_name": "study",
          "@_referenced-type": "Study",
          "@_reverse-reference": "individualParticipantData"
        },
        "@_name": "IndividualParticipantData",
        "@_is-interface": "true",
        "@_extends": "StudyObject"
      },
      {
        "attribute": [
          {
            "@_name": "title",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "description",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "materialTypes",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "restrictCommercial",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "restrictGeo",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "restrictResearchTypeNonGenetic",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "restrictResearchTypeGenetic",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "geneticUseAllowed",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "consentDetails",
            "@_type": "java.lang.String"
          }
        ],
        "collection": {
          "@_name": "studies",
          "@_referenced-type": "Study",
          "@_reverse-reference": "biosamples"
        },
        "@_name": "Biosample",
        "@_is-interface": "true",
        "@_extends": "StudyObject"
      },
      {
        "attribute": [
          {
            "@_name": "contribType",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "fullName",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "email",
            "@_type": "java.lang.String"
          }
        ],
        "collection": [
          {
            "@_name": "studies",
            "@_referenced-type": "Study",
            "@_reverse-reference": "people"
          },
          {
            "@_name": "affiliations",
            "@_referenced-type": "Organisation",
            "@_reverse-reference": "people"
          },
          {
            "@_name": "sites",
            "@_referenced-type": "StudySite",
            "@_reverse-reference": "contacts"
          }
        ],
        "@_name": "Person",
        "@_is-interface": "true"
      },
      {
        "attribute": [
          {
            "@_name": "contribType",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "type",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "name",
            "@_type": "java.lang.String"
          },
          {
            "@_name": "ror",
            "@_type": "java.lang.String"
          }
        ],
        "collection": [
          {
            "@_name": "studies",
            "@_referenced-type": "Study",
            "@_reverse-reference": "organisations"
          },
          {
            "@_name": "objects",
            "@_referenced-type": "StudyObject",
            "@_reverse-reference": "managingOrg"
          },
          {
            "@_name": "people",
            "@_referenced-type": "Person",
            "@_reverse-reference": "affiliations"
          }
        ],
        "@_name": "Organisation",
        "@_is-interface": "true"
      },
      {
        "attribute": {
          "@_name": "type",
          "@_type": "java.lang.String"
        },
        "reference": [
          {
            "@_name": "subject",
            "@_referenced-type": "Concept"
          },
          {
            "@_name": "relation",
            "@_referenced-type": "Concept"
          }
        ],
        "@_name": "Relationship",
        "@_is-interface": "true"
      }
    ]
  }
}

</pre>




[mdr_schema.json](https://github.com/user-attachments/files/31688402/mdr_schema.json)
