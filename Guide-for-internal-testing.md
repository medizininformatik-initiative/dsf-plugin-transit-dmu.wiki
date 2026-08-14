# Guide for internal testing


## Editing FHIR-Ressources

For the [MII Process Data Sharing](https://github.com/medizininformatik-initiative/mii-process-data-sharing/releases#release-v1.1.0.0) to accept FHIR-Tasks meant to be send by the HRP and DICs using the DSF-BPE client certificate 
of the local organization, two FHIR-Ressources have to be modified.

The `OrganizationAffiliation` of the lokal organization has to have the roles `DMS` and `DIC`. This will make it possible to send data delivieries using the DSF-BPE client certificate 
of the local organization.

<details>
<summary>Example: OrganizationAffiliation</summary>

<br>
XML:

```diff
<OrganizationAffiliation xmlns="http://hl7.org/fhir">
    <id value="ef35c118-829a-42b3-8a84-f4c261a28a7d"></id>
    <meta>
        <versionId value="3"></versionId>
        <lastUpdated value="2026-08-12T10:25:16.630+02:00"></lastUpdated>
        <profile value="http://dsf.dev/fhir/StructureDefinition/organization-affiliation"></profile>
        <tag>
            <system value="http://dsf.dev/fhir/CodeSystem/read-access-tag"></system>
            <code value="ALL"></code>
        </tag>
    </meta>
    <active value="true"></active>
    <organization>
        <reference value="Organization/e02c49c8-4e55-4859-a8ed-47ace56c0c50"></reference>
        <type value="Organization"></type>
    </organization>
    <participatingOrganization>
        <reference value="Organization/d1910a52-a56e-4809-8f4c-f6520518acb2"></reference>
        <type value="Organization"></type>
    </participatingOrganization>
    <code>
        <coding>
            <system value="http://dsf.dev/fhir/CodeSystem/organization-role"></system>
            <code value="DMS"></code>
        </coding>
+       <coding>
+           <system value="http://dsf.dev/fhir/CodeSystem/organization-role"></system>
+           <code value="DIC"></code>
+       </coding>
    </code>
    <endpoint>
        <reference value="Endpoint/0db10a7d-70f1-4beb-8365-f58ad1388187"></reference>
        <type value="Endpoint"></type>
    </endpoint>
</OrganizationAffiliation>
```

JSON:

```diff
{
  "resourceType": "OrganizationAffiliation",
  "id": "ef35c118-829a-42b3-8a84-f4c261a28a7d",
  "meta": {
    "versionId": "3",
    "lastUpdated": "2026-08-12T10:25:16.630+02:00",
    "profile": [
      "http://dsf.dev/fhir/StructureDefinition/organization-affiliation"
    ],
    "tag": [
      {
        "system": "http://dsf.dev/fhir/CodeSystem/read-access-tag",
        "code": "ALL"
      }
    ]
  },
  "active": true,
  "organization": {
    "reference": "Organization/e02c49c8-4e55-4859-a8ed-47ace56c0c50",
    "type": "Organization"
  },
  "participatingOrganization": {
    "reference": "Organization/d1910a52-a56e-4809-8f4c-f6520518acb2",
    "type": "Organization"
  },
  "code": [
    {
      "coding": [
        {
          "system": "http://dsf.dev/fhir/CodeSystem/organization-role",
          "code": "DMS"
        },
+       {
+         "system": "http://dsf.dev/fhir/CodeSystem/organization-role",
+         "code": "DIC"
+       }
      ]
    }
  ],
  "endpoint": [
    {
      "reference": "Endpoint/0db10a7d-70f1-4beb-8365-f58ad1388187",
      "type": "Endpoint"
    }
  ]
}
```

</details>

The `ActivityDefinition` for the `task-merge-data-sharing` must be modified to have the requester and recipient `LOCAL_ALL`. This will make it possible to send FHIR-Task meant to be sent by the HRP using the DSF-BPE client certificate 
of the local organization.

<details>
<summary>Example: ActivityDefinition</summary>

<br>
This `ActivityDefinition` can be found with the FHIR-Search-Query `GET [FHIR-Base]/ActivityDefinition?url=http://medizininformatik-initiative.de/bpe/Process/mergeDataSharing`.
In the following examples a new requester and recipient node has been added before the original ones

XML:

```diff
<ActivityDefinition xmlns="http://hl7.org/fhir">
    <id value="724ed87a-8075-4529-a185-5757d1920377"></id>
    <meta>
        <versionId value="2"></versionId>
        <lastUpdated value="2026-07-07T14:28:45.059+02:00"></lastUpdated>
        <profile value="http://dsf.dev/fhir/StructureDefinition/activity-definition"></profile>
        <tag>
            <system value="http://dsf.dev/fhir/CodeSystem/read-access-tag"></system>
            <code value="ALL"></code>
        </tag>
    </meta>
    <extension url="http://dsf.dev/fhir/StructureDefinition/extension-process-authorization">
        <extension url="message-name">
            <valueString value="mergeDataSharing"></valueString>
        </extension>
        <extension url="task-profile">
            <valueCanonical value="http://medizininformatik-initiative.de/fhir/StructureDefinition/task-merge-data-sharing|1.1"></valueCanonical>
        </extension>
+       <extension url="requester">
+           <valueCoding>
+               <system value="http://dsf.dev/fhir/CodeSystem/process-authorization"></system>
+               <code value="LOCAL_ALL"></code>
+           </valueCoding>
+       </extension>
        <extension url="requester">
            <valueCoding>
                <extension url="http://dsf.dev/fhir/StructureDefinition/extension-process-authorization-parent-organization-role">
                    <extension url="parent-organization">
                        <valueIdentifier>
                            <system value="http://dsf.dev/sid/organization-identifier"></system>
                            <value value="medizininformatik-initiative.de"></value>
                        </valueIdentifier>
                    </extension>
                    <extension url="organization-role">
                        <valueCoding>
                            <system value="http://dsf.dev/fhir/CodeSystem/organization-role"></system>
                            <code value="HRP"></code>
                        </valueCoding>
                    </extension>
                </extension>
                <system value="http://dsf.dev/fhir/CodeSystem/process-authorization"></system>
                <code value="REMOTE_ROLE"></code>
            </valueCoding>
        </extension>
+       <extension url="recipient">
+           <valueCoding>
+               <system value="http://dsf.dev/fhir/CodeSystem/process-authorization"></system>
+               <code value="LOCAL_ALL"></code>
+           </valueCoding>
+       </extension>
        <extension url="recipient">
            <valueCoding>
                <extension url="http://dsf.dev/fhir/StructureDefinition/extension-process-authorization-parent-organization-role">
                    <extension url="parent-organization">
                        <valueIdentifier>
                            <system value="http://dsf.dev/sid/organization-identifier"></system>
                            <value value="medizininformatik-initiative.de"></value>
                        </valueIdentifier>
                    </extension>
                    <extension url="organization-role">
                        <valueCoding>
                            <system value="http://dsf.dev/fhir/CodeSystem/organization-role"></system>
                            <code value="DMS"></code>
                        </valueCoding>
                    </extension>
                </extension>
                <system value="http://dsf.dev/fhir/CodeSystem/process-authorization"></system>
                <code value="LOCAL_ROLE"></code>
            </valueCoding>
        </extension>
    </extension>
    <extension url="http://dsf.dev/fhir/StructureDefinition/extension-process-authorization">
        <extension url="message-name">
            <valueString value="sendDataSet"></valueString>
        </extension>
        <extension url="task-profile">
            <valueCanonical value="http://medizininformatik-initiative.de/fhir/StructureDefinition/task-send-data-set|1.1"></valueCanonical>
        </extension>
        <extension url="requester">
            <valueCoding>
                <extension url="http://dsf.dev/fhir/StructureDefinition/extension-process-authorization-parent-organization-role">
                    <extension url="parent-organization">
                        <valueIdentifier>
                            <system value="http://dsf.dev/sid/organization-identifier"></system>
                            <value value="medizininformatik-initiative.de"></value>
                        </valueIdentifier>
                    </extension>
                    <extension url="organization-role">
                        <valueCoding>
                            <system value="http://dsf.dev/fhir/CodeSystem/organization-role"></system>
                            <code value="DIC"></code>
                        </valueCoding>
                    </extension>
                </extension>
                <system value="http://dsf.dev/fhir/CodeSystem/process-authorization"></system>
                <code value="LOCAL_ROLE"></code>
            </valueCoding>
        </extension>
        <extension url="requester">
            <valueCoding>
                <extension url="http://dsf.dev/fhir/StructureDefinition/extension-process-authorization-parent-organization-role">
                    <extension url="parent-organization">
                        <valueIdentifier>
                            <system value="http://dsf.dev/sid/organization-identifier"></system>
                            <value value="medizininformatik-initiative.de"></value>
                        </valueIdentifier>
                    </extension>
                    <extension url="organization-role">
                        <valueCoding>
                            <system value="http://dsf.dev/fhir/CodeSystem/organization-role"></system>
                            <code value="DIC"></code>
                        </valueCoding>
                    </extension>
                </extension>
                <system value="http://dsf.dev/fhir/CodeSystem/process-authorization"></system>
                <code value="REMOTE_ROLE"></code>
            </valueCoding>
        </extension>
        <extension url="recipient">
            <valueCoding>
                <extension url="http://dsf.dev/fhir/StructureDefinition/extension-process-authorization-parent-organization-role">
                    <extension url="parent-organization">
                        <valueIdentifier>
                            <system value="http://dsf.dev/sid/organization-identifier"></system>
                            <value value="medizininformatik-initiative.de"></value>
                        </valueIdentifier>
                    </extension>
                    <extension url="organization-role">
                        <valueCoding>
                            <system value="http://dsf.dev/fhir/CodeSystem/organization-role"></system>
                            <code value="DMS"></code>
                        </valueCoding>
                    </extension>
                </extension>
                <system value="http://dsf.dev/fhir/CodeSystem/process-authorization"></system>
                <code value="LOCAL_ROLE"></code>
            </valueCoding>
        </extension>
    </extension>
    <extension url="http://dsf.dev/fhir/StructureDefinition/extension-process-authorization">
        <extension url="message-name">
            <valueString value="consolidateDataSets"></valueString>
        </extension>
        <extension url="task-profile">
            <valueCanonical value="http://medizininformatik-initiative.de/fhir/StructureDefinition/task-consolidate-data-sets|1.1"></valueCanonical>
        </extension>
        <extension url="requester">
            <valueCoding>
                <extension url="http://dsf.dev/fhir/StructureDefinition/extension-process-authorization-parent-organization-role">
                    <extension url="parent-organization">
                        <valueIdentifier>
                            <system value="http://dsf.dev/sid/organization-identifier"></system>
                            <value value="medizininformatik-initiative.de"></value>
                        </valueIdentifier>
                    </extension>
                    <extension url="organization-role">
                        <valueCoding>
                            <system value="http://dsf.dev/fhir/CodeSystem/organization-role"></system>
                            <code value="HRP"></code>
                        </valueCoding>
                    </extension>
                </extension>
                <system value="http://dsf.dev/fhir/CodeSystem/process-authorization"></system>
                <code value="REMOTE_ROLE"></code>
            </valueCoding>
        </extension>
        <extension url="recipient">
            <valueCoding>
                <extension url="http://dsf.dev/fhir/StructureDefinition/extension-process-authorization-parent-organization-role">
                    <extension url="parent-organization">
                        <valueIdentifier>
                            <system value="http://dsf.dev/sid/organization-identifier"></system>
                            <value value="medizininformatik-initiative.de"></value>
                        </valueIdentifier>
                    </extension>
                    <extension url="organization-role">
                        <valueCoding>
                            <system value="http://dsf.dev/fhir/CodeSystem/organization-role"></system>
                            <code value="DMS"></code>
                        </valueCoding>
                    </extension>
                </extension>
                <system value="http://dsf.dev/fhir/CodeSystem/process-authorization"></system>
                <code value="LOCAL_ROLE"></code>
            </valueCoding>
        </extension>
    </extension>
    <url value="http://medizininformatik-initiative.de/bpe/Process/mergeDataSharing"></url>
    <version value="1.1"></version>
    <name value="MergeDataSharing"></name>
    <title value="Merge Data Sharing Process"></title>
    <subtitle value="Merge Data Sharing Process in a DMS requested by a HRP"></subtitle>
    <status value="active"></status>
    <experimental value="false"></experimental>
    <date value="2025-10-10"></date>
    <publisher value="Medizininformatik-Initiative"></publisher>
    <contact>
        <name value="Medizininformatik-Initiative"></name>
        <telecom>
            <system value="email"></system>
            <value value="info@medizininformatik-initiative.de"></value>
        </telecom>
    </contact>
    <description value="Process to merge data received from multiple MDICs belonging to an approved data sharing project"></description>
    <kind value="Task"></kind>
</ActivityDefinition>
```

JSON:

```diff
{
  "resourceType": "ActivityDefinition",
  "id": "724ed87a-8075-4529-a185-5757d1920377",
  "meta": {
    "versionId": "2",
    "lastUpdated": "2026-07-07T14:28:45.059+02:00",
    "profile": [
      "http://dsf.dev/fhir/StructureDefinition/activity-definition"
    ],
    "tag": [
      {
        "system": "http://dsf.dev/fhir/CodeSystem/read-access-tag",
        "code": "ALL"
      }
    ]
  },
  "extension": [
    {
      "url": "http://dsf.dev/fhir/StructureDefinition/extension-process-authorization",
      "extension": [
        {
          "url": "message-name",
          "valueString": "mergeDataSharing"
        },
        {
          "url": "task-profile",
          "valueCanonical": "http://medizininformatik-initiative.de/fhir/StructureDefinition/task-merge-data-sharing|1.1"
        },
+       {
+         "url": "requester",
+         "valueCoding": {
+           "system": "http://dsf.dev/fhir/CodeSystem/process-authorization",
+           "code": "LOCAL_ALL"
+         }
+       },
        {
          "url": "requester",
          "valueCoding": {
            "extension": [
              {
                "url": "http://dsf.dev/fhir/StructureDefinition/extension-process-authorization-parent-organization-role",
                "extension": [
                  {
                    "url": "parent-organization",
                    "valueIdentifier": {
                      "system": "http://dsf.dev/sid/organization-identifier",
                      "value": "medizininformatik-initiative.de"
                    }
                  },
                  {
                    "url": "organization-role",
                    "valueCoding": {
                      "system": "http://dsf.dev/fhir/CodeSystem/organization-role",
                      "code": "HRP"
                    }
                  }
                ]
              }
            ],
            "system": "http://dsf.dev/fhir/CodeSystem/process-authorization",
            "code": "REMOTE_ROLE"
          }
        },
+       {
+         "url": "recipient",
+         "valueCoding": {
+           "system": "http://dsf.dev/fhir/CodeSystem/process-authorization",
+           "code": "LOCAL_ALL"
+         }
+       },
        {
          "url": "recipient",
          "valueCoding": {
            "extension": [
              {
                "url": "http://dsf.dev/fhir/StructureDefinition/extension-process-authorization-parent-organization-role",
                "extension": [
                  {
                    "url": "parent-organization",
                    "valueIdentifier": {
                      "system": "http://dsf.dev/sid/organization-identifier",
                      "value": "medizininformatik-initiative.de"
                    }
                  },
                  {
                    "url": "organization-role",
                    "valueCoding": {
                      "system": "http://dsf.dev/fhir/CodeSystem/organization-role",
                      "code": "DMS"
                    }
                  }
                ]
              }
            ],
            "system": "http://dsf.dev/fhir/CodeSystem/process-authorization",
            "code": "LOCAL_ROLE"
          }
        }
      ]
    },
    {
      "url": "http://dsf.dev/fhir/StructureDefinition/extension-process-authorization",
      "extension": [
        {
          "url": "message-name",
          "valueString": "sendDataSet"
        },
        {
          "url": "task-profile",
          "valueCanonical": "http://medizininformatik-initiative.de/fhir/StructureDefinition/task-send-data-set|1.1"
        },
        {
          "url": "requester",
          "valueCoding": {
            "extension": [
              {
                "url": "http://dsf.dev/fhir/StructureDefinition/extension-process-authorization-parent-organization-role",
                "extension": [
                  {
                    "url": "parent-organization",
                    "valueIdentifier": {
                      "system": "http://dsf.dev/sid/organization-identifier",
                      "value": "medizininformatik-initiative.de"
                    }
                  },
                  {
                    "url": "organization-role",
                    "valueCoding": {
                      "system": "http://dsf.dev/fhir/CodeSystem/organization-role",
                      "code": "DIC"
                    }
                  }
                ]
              }
            ],
            "system": "http://dsf.dev/fhir/CodeSystem/process-authorization",
            "code": "LOCAL_ROLE"
          }
        },
        {
          "url": "requester",
          "valueCoding": {
            "extension": [
              {
                "url": "http://dsf.dev/fhir/StructureDefinition/extension-process-authorization-parent-organization-role",
                "extension": [
                  {
                    "url": "parent-organization",
                    "valueIdentifier": {
                      "system": "http://dsf.dev/sid/organization-identifier",
                      "value": "medizininformatik-initiative.de"
                    }
                  },
                  {
                    "url": "organization-role",
                    "valueCoding": {
                      "system": "http://dsf.dev/fhir/CodeSystem/organization-role",
                      "code": "DIC"
                    }
                  }
                ]
              }
            ],
            "system": "http://dsf.dev/fhir/CodeSystem/process-authorization",
            "code": "REMOTE_ROLE"
          }
        },
        {
          "url": "recipient",
          "valueCoding": {
            "extension": [
              {
                "url": "http://dsf.dev/fhir/StructureDefinition/extension-process-authorization-parent-organization-role",
                "extension": [
                  {
                    "url": "parent-organization",
                    "valueIdentifier": {
                      "system": "http://dsf.dev/sid/organization-identifier",
                      "value": "medizininformatik-initiative.de"
                    }
                  },
                  {
                    "url": "organization-role",
                    "valueCoding": {
                      "system": "http://dsf.dev/fhir/CodeSystem/organization-role",
                      "code": "DMS"
                    }
                  }
                ]
              }
            ],
            "system": "http://dsf.dev/fhir/CodeSystem/process-authorization",
            "code": "LOCAL_ROLE"
          }
        }
      ]
    },
    {
      "url": "http://dsf.dev/fhir/StructureDefinition/extension-process-authorization",
      "extension": [
        {
          "url": "message-name",
          "valueString": "consolidateDataSets"
        },
        {
          "url": "task-profile",
          "valueCanonical": "http://medizininformatik-initiative.de/fhir/StructureDefinition/task-consolidate-data-sets|1.1"
        },
        {
          "url": "requester",
          "valueCoding": {
            "extension": [
              {
                "url": "http://dsf.dev/fhir/StructureDefinition/extension-process-authorization-parent-organization-role",
                "extension": [
                  {
                    "url": "parent-organization",
                    "valueIdentifier": {
                      "system": "http://dsf.dev/sid/organization-identifier",
                      "value": "medizininformatik-initiative.de"
                    }
                  },
                  {
                    "url": "organization-role",
                    "valueCoding": {
                      "system": "http://dsf.dev/fhir/CodeSystem/organization-role",
                      "code": "HRP"
                    }
                  }
                ]
              }
            ],
            "system": "http://dsf.dev/fhir/CodeSystem/process-authorization",
            "code": "REMOTE_ROLE"
          }
        },
        {
          "url": "recipient",
          "valueCoding": {
            "extension": [
              {
                "url": "http://dsf.dev/fhir/StructureDefinition/extension-process-authorization-parent-organization-role",
                "extension": [
                  {
                    "url": "parent-organization",
                    "valueIdentifier": {
                      "system": "http://dsf.dev/sid/organization-identifier",
                      "value": "medizininformatik-initiative.de"
                    }
                  },
                  {
                    "url": "organization-role",
                    "valueCoding": {
                      "system": "http://dsf.dev/fhir/CodeSystem/organization-role",
                      "code": "DMS"
                    }
                  }
                ]
              }
            ],
            "system": "http://dsf.dev/fhir/CodeSystem/process-authorization",
            "code": "LOCAL_ROLE"
          }
        }
      ]
    }
  ],
  "url": "http://medizininformatik-initiative.de/bpe/Process/mergeDataSharing",
  "version": "1.1",
  "name": "MergeDataSharing",
  "title": "Merge Data Sharing Process",
  "subtitle": "Merge Data Sharing Process in a DMS requested by a HRP",
  "status": "active",
  "experimental": false,
  "date": "2025-10-10",
  "publisher": "Medizininformatik-Initiative",
  "contact": [
    {
      "name": "Medizininformatik-Initiative",
      "telecom": [
        {
          "system": "email",
          "value": "info@medizininformatik-initiative.de"
        }
      ]
    }
  ],
  "description": "Process to merge data received from multiple MDICs belonging to an approved data sharing project",
  "kind": "Task"
}
```

</details>

## Start Transit-Trigger-Process

For the `dsf-plugin-transit-dmu` to be able to react to FHIR-Tasks and data deliveries send to the `MII Process Data Sharing` the `Transit-Trigger-Process` has to be started once.
This can be done by sending the following DSF FHIR-Task to the DSF-FHIR server.

<details>
<summary>Task: transitTrigger</summary>

<br>
XML:

```
<Task xmlns="http://hl7.org/fhir">
    <id value="8dd5d39c-bf62-4f46-b1b7-d841e888fdbd"></id>
    <meta>
        <versionId value="3"></versionId>
        <lastUpdated value="2026-07-07T15:47:06.788+02:00"></lastUpdated>
        <profile value="http://datamanagementunit.eu/fhir/StructureDefinition/task-start-transit|1.0"></profile>
    </meta>
    <instantiatesCanonical value="http://datamanagementunit.eu/bpe/Process/transitTrigger|1.0"></instantiatesCanonical>
    <status value="completed"></status>
    <intent value="order"></intent>
    <authoredOn value="2025-05-14T10:00:00+01:00"></authoredOn>
    <requester>
        <type value="Organization"></type>
        <identifier>
            <system value="http://dsf.dev/sid/organization-identifier"></system>
            <value value="Test_DMS"></value>
        </identifier>
    </requester>
    <restriction>
        <recipient>
            <type value="Organization"></type>
            <identifier>
                <system value="http://dsf.dev/sid/organization-identifier"></system>
                <value value="Test_DMS"></value>
            </identifier>
        </recipient>
    </restriction>
    <input>
        <type>
            <coding>
                <system value="http://dsf.dev/fhir/CodeSystem/bpmn-message"></system>
                <code value="message-name"></code>
            </coding>
        </type>
        <valueString value="startTransit"></valueString>
    </input>
    <input>
        <type>
            <coding>
                <system value="http://datamanagementunit.eu/fhir/CodeSystem/dmu-tools"></system>
                <code value="timer-interval"></code>
            </coding>
        </type>
        <valueString value="R/PT1M"></valueString>
    </input>
    <input>
        <type>
            <coding>
                <system value="http://dsf.dev/fhir/CodeSystem/bpmn-message"></system>
                <code value="business-key"></code>
            </coding>
        </type>
        <valueString value="7781c620-eac7-4dec-b24b-2257b8bebbe2"></valueString>
    </input>
</Task>
```

JSON:

```
{
  "resourceType": "Task",
  "id": "8dd5d39c-bf62-4f46-b1b7-d841e888fdbd",
  "meta": {
    "versionId": "3",
    "lastUpdated": "2026-07-07T15:47:06.788+02:00",
    "profile": [
      "http://datamanagementunit.eu/fhir/StructureDefinition/task-start-transit|1.0"
    ]
  },
  "instantiatesCanonical": "http://datamanagementunit.eu/bpe/Process/transitTrigger|1.0",
  "status": "completed",
  "intent": "order",
  "authoredOn": "2025-05-14T10:00:00+01:00",
  "requester": {
    "type": "Organization",
    "identifier": {
      "system": "http://dsf.dev/sid/organization-identifier",
      "value": "Test_DMS"
    }
  },
  "restriction": {
    "recipient": [
      {
        "type": "Organization",
        "identifier": {
          "system": "http://dsf.dev/sid/organization-identifier",
          "value": "Test_DMS"
        }
      }
    ]
  },
  "input": [
    {
      "type": {
        "coding": [
          {
            "system": "http://dsf.dev/fhir/CodeSystem/bpmn-message",
            "code": "message-name"
          }
        ]
      },
      "valueString": "startTransit"
    },
    {
      "type": {
        "coding": [
          {
            "system": "http://datamanagementunit.eu/fhir/CodeSystem/dmu-tools",
            "code": "timer-interval"
          }
        ]
      },
      "valueString": "R/PT1M"
    },
    {
      "type": {
        "coding": [
          {
            "system": "http://dsf.dev/fhir/CodeSystem/bpmn-message",
            "code": "business-key"
          }
        ]
      },
      "valueString": "7781c620-eac7-4dec-b24b-2257b8bebbe2"
    }
  ]
}
```

</details>

## Start main Processes

The `dsf-plugin-transit-dmu` will react to new instances of the MII task-merge-data-sharing process.
To start this process. A FHIR-Task has to be send to the DSF-FHIR server.

<details>
<summary>Task: mergeDataSharing</summary>

```
<Task xmlns="http://hl7.org/fhir">
   <meta>
      <profile value="http://medizininformatik-initiative.de/fhir/StructureDefinition/task-merge-data-sharing|1.1"></profile>
   </meta>
   <instantiatesCanonical value="http://medizininformatik-initiative.de/bpe/Process/mergeDataSharing|1.1"></instantiatesCanonical>
   <status value="requested"></status>
   <intent value="order"></intent>
   <authoredOn value="2024-08-01T11:24:11+02:00"></authoredOn>
   <requester>
      <type value="Organization"></type>
      <identifier>
         <system value="http://dsf.dev/sid/organization-identifier"></system>
         <value value="Test_DMS"></value>
      </identifier>
   </requester>
   <restriction>
      <recipient>
         <type value="Organization"></type>
         <identifier>
            <system value="http://dsf.dev/sid/organization-identifier"></system>
            <value value="Test_DMS"></value>
         </identifier>
      </recipient>
   </restriction>
   <input>
      <type>
         <coding>
            <system value="http://dsf.dev/fhir/CodeSystem/bpmn-message"></system>
            <code value="message-name"></code>
         </coding>
      </type>
      <valueString value="mergeDataSharing"></valueString>
   </input>
   <input>
      <type>
         <coding>
            <system value="http://dsf.dev/fhir/CodeSystem/bpmn-message"></system>
            <code value="business-key"></code>
         </coding>
      </type>
      <valueString value="b720773b-24ab-4052-a83e-97c7da548c2d"></valueString>
   </input>
   <input>
      <type>
         <coding>
            <system value="http://medizininformatik-initiative.de/fhir/CodeSystem/data-sharing"></system>
            <code value="project-identifier"></code>
         </coding>
      </type>
      <valueIdentifier>
         <system value="http://medizininformatik-initiative.de/sid/project-identifier"></system>
         <value value="3e5a569e-c1f9-42a8-a989-969696475cdb"></value>
      </valueIdentifier>
   </input>
   <input>
      <type>
         <coding>
            <system value="http://medizininformatik-initiative.de/fhir/CodeSystem/data-sharing"></system>
            <code value="contract-url"></code>
         </coding>
      </type>
      <valueUrl value="http://forschen-fuer-gesundheit.de/contract/test_project"></valueUrl>
   </input>
   <input>
      <type>
         <coding>
            <system value="http://medizininformatik-initiative.de/fhir/CodeSystem/data-sharing"></system>
            <code value="researcher-identifier"></code>
         </coding>
      </type>
      <valueIdentifier>
         <system value="http://medizininformatik-initiative.de/sid/researcher-identifier"></system>
         <value value="Example_Researcher"></value>
      </valueIdentifier>
   </input>
   <input>
      <extension url="http://medizininformatik-initiative.de/fhir/Extension/dic-identifier">
         <valueReference>
            <type value="Organization"></type>
            <identifier>
               <system value="http://dsf.dev/sid/organization-identifier"></system>
               <value value="Test_DMS"></value>
            </identifier>
         </valueReference>
      </extension>
      <type>
         <coding>
            <system value="http://medizininformatik-initiative.de/fhir/CodeSystem/data-sharing"></system>
            <code value="dic-correlation-key"></code>
         </coding>
      </type>
      <valueString value="b2eafcbe-628e-4205-988f-299d6df725cb"></valueString>
   </input>
</Task>
```

</details>

## Check project specific FHIR-Store

After the `dsf-plugin-transit-dmu` has initialized it sends a FHIR-Task to the DSF-FHIR server to start the `dsf-plugin-transit-fhirstorecontroller`.
Depending on the environment used, the FHIR-Stores will be created automatically or need to be manually created.

<details>
<summary>Kubernetes</summary>

<br>
The `dsf-plugin-transit-fhirstorecontroller` will automatically edit Helm charts to create a FHIR-Store.
Once Kubernetes synchronises with these Helm charts, a new pod containing the FHIR-Store should be deployed.

</details>

<details>
<summary>Docker</summary>

<br>
The `dsf-plugin-transit-fhirstorecontroller` will create a `QuestionnaireResponse` for the Questionnaire `http://datamanagementunit.eu/fhir/QuestionnaireResponse/confirm-store-url | 1.0` in the DSF-FHIR server.
A FHIR-Server has to be manually deployed in your testing environment before the `QuestionnaireResponse`can be filled out.
The `QuestionnaireResponse` can to be filled out manually via the DSF User Interface.
To do this, open the DSF User Interface and display the `QuestionnaireResponses` sorted by lastUpdated or open the following URL `[FHIR-Base]/QuestionnaireResponse?_sort=-_lastUpdated`.
Select the right `QuestionnaireResponse` and fill out the field for the project identifier and the FHIR-Store URL. The FHIR-Store URL is the URL of the manually deployed FHIR-Server.

</details>

## Send data delivery

Once a FHIR-Store is deployed. The data delivery can be send to the DSF-FHIR server.
A data delivery is a FHIR-Bundle with two entries. The first entry is a `DocumentReference` containing meta data and the second entry is another bundle containing the actual medical data.

<details>
<summary>Example: data delivery</summary>

```
<Bundle xmlns="http://hl7.org/fhir">
   <type value="transaction"></type>
   <entry>
      <fullUrl value="urn:uuid:98111d2c-38e9-483c-9aa1-cc9ca2f3dd1b"></fullUrl>
      <resource>
         <DocumentReference xmlns="http://hl7.org/fhir">
            <masterIdentifier>
               <system value="http://medizininformatik-initiative.de/sid/project-identifier"></system>
               <value value="3e5a569e-c1f9-42a8-a989-969696475cdb"></value>
            </masterIdentifier>
            <status value="current"></status>
            <docStatus value="final"></docStatus>
            <date value="2022-10-21T10:00:00+01:00"></date>
            <author>
               <type value="Organization"></type>
               <identifier>
                  <system value="http://dsf.dev/sid/organization-identifier"></system>
                  <value value="Test_DMS"></value>
               </identifier>
            </author>
            <content>
               <attachment>
                  <contentType value="application/fhir+xml"></contentType>
                  <url value="urn:uuid:cda7994f-d8df-4bb4-8f0e-a8d30a40ec2b"></url>
               </attachment>
            </content>
         </DocumentReference>
      </resource>
      <request>
         <method value="POST"></method>
         <url value="DocumentReference"></url>
      </request>
   </entry>
   <entry>
      <fullUrl value="urn:uuid:cda7994f-d8df-4bb4-8f0e-a8d30a40ec2b"></fullUrl>
      <resource>
         <Bundle xmlns="http://hl7.org/fhir">
            <type value="transaction"></type>
            <entry>
               <fullUrl value="Condition/ERqI-ycJVCND-uOTpDay-Vmm"></fullUrl>
               <resource>
                  <Condition xmlns="http://hl7.org/fhir">
                     <id value="ERqI-ycJVCND-uOTpDay-Vmm"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-diagnose/StructureDefinition/Diagnose|2024.0.0"></profile>
                     </meta>
                     <clinicalStatus>
                        <coding>
                           <system value="http://terminology.hl7.org/CodeSystem/condition-clinical"></system>
                           <code value="remission"></code>
                        </coding>
                     </clinicalStatus>
                     <code>
                        <coding>
                           <system value="http://fhir.de/CodeSystem/bfarm/icd-10-gm"></system>
                           <version value="2020"></version>
                           <code value="K76"></code>
                           <display value="Sonstige Krankheiten der Leber"></display>
                        </coding>
                        <coding>
                           <system value="http://snomed.info/sct"></system>
                           <code value="235595009"></code>
                           <display value="Gastroösophageale Refluxkrankheit"></display>
                        </coding>
                        <text value="Sonstige Krankheiten der Leber"></text>
                     </code>
                     <subject>
                        <reference value="Patient/Adpq-AYdJUSF-LxusgbM-uGP"></reference>
                     </subject>
                     <encounter>
                        <reference value="Encounter/xGXU-zaToJPY-iEgyJRS-uKp"></reference>
                     </encounter>
                     <onsetPeriod>
                        <start value="2001-03-27T07:26:44+02:00"></start>
                        <end value="2001-03-27T19:59:00+02:00"></end>
                     </onsetPeriod>
                     <recordedDate value="2001-03-27T19:38:28+02:00"></recordedDate>
                  </Condition>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Condition/ERqI-ycJVCND-uOTpDay-Vmm"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Condition/TUbS-CZlPJwC-wflOLxq-xrO"></fullUrl>
               <resource>
                  <Condition xmlns="http://hl7.org/fhir">
                     <id value="TUbS-CZlPJwC-wflOLxq-xrO"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-diagnose/StructureDefinition/Diagnose|2024.0.0"></profile>
                     </meta>
                     <clinicalStatus>
                        <coding>
                           <system value="http://terminology.hl7.org/CodeSystem/condition-clinical"></system>
                           <code value="recurrence"></code>
                        </coding>
                     </clinicalStatus>
                     <code>
                        <coding>
                           <system value="http://fhir.de/CodeSystem/bfarm/icd-10-gm"></system>
                           <version value="2020"></version>
                           <code value="F45"></code>
                           <display value="Somatoforme Störungen"></display>
                        </coding>
                        <coding>
                           <system value="http://snomed.info/sct"></system>
                           <code value="231512007"></code>
                           <display value="Fraktur des Unterschenkels, einschließlich des Sprunggelenks"></display>
                        </coding>
                        <text value="Somatoforme Störungen"></text>
                     </code>
                     <subject>
                        <reference value="Patient/IxmN-RafHdle-WfimaUx-ygr"></reference>
                     </subject>
                     <encounter>
                        <reference value="Encounter/kykm-cxkJbKA-rhskctv-fGT"></reference>
                     </encounter>
                     <onsetPeriod>
                        <start value="2016-02-27T16:03:59+01:00"></start>
                        <end value="2016-03-03T04:00:49+01:00"></end>
                     </onsetPeriod>
                     <recordedDate value="2016-03-01T19:02:46+01:00"></recordedDate>
                  </Condition>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Condition/TUbS-CZlPJwC-wflOLxq-xrO"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Condition/lndg-JJBEXsR-zmdsjqy-WIB"></fullUrl>
               <resource>
                  <Condition xmlns="http://hl7.org/fhir">
                     <id value="lndg-JJBEXsR-zmdsjqy-WIB"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-diagnose/StructureDefinition/Diagnose|2024.0.0"></profile>
                     </meta>
                     <clinicalStatus>
                        <coding>
                           <system value="http://terminology.hl7.org/CodeSystem/condition-clinical"></system>
                           <code value="inactive"></code>
                        </coding>
                     </clinicalStatus>
                     <code>
                        <coding>
                           <system value="http://fhir.de/CodeSystem/bfarm/icd-10-gm"></system>
                           <version value="2020"></version>
                           <code value="S82"></code>
                           <display value="Fraktur des Unterschenkels, einschließlich des Sprunggelenks"></display>
                        </coding>
                        <coding>
                           <system value="http://snomed.info/sct"></system>
                           <code value="428794004"></code>
                           <display value="Fraktur des Unterschenkels, einschließlich des Sprunggelenks"></display>
                        </coding>
                        <text value="Fraktur des Unterschenkels, einschließlich des Sprunggelenks"></text>
                     </code>
                     <subject>
                        <reference value="Patient/CFjJ-KAiQdSV-lznymPV-uZK"></reference>
                     </subject>
                     <encounter>
                        <reference value="Encounter/JBkv-uYSWYpE-HksCcIz-igL"></reference>
                     </encounter>
                     <onsetPeriod>
                        <start value="2013-01-12T20:13:09+01:00"></start>
                        <end value="2013-01-15T05:17:50+01:00"></end>
                     </onsetPeriod>
                     <recordedDate value="2013-01-13T19:40:44+01:00"></recordedDate>
                  </Condition>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Condition/lndg-JJBEXsR-zmdsjqy-WIB"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Condition/Ukae-bjYduFy-UvTJSXi-zNJ"></fullUrl>
               <resource>
                  <Condition xmlns="http://hl7.org/fhir">
                     <id value="Ukae-bjYduFy-UvTJSXi-zNJ"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-diagnose/StructureDefinition/Diagnose|2024.0.0"></profile>
                     </meta>
                     <clinicalStatus>
                        <coding>
                           <system value="http://terminology.hl7.org/CodeSystem/condition-clinical"></system>
                           <code value="relapse"></code>
                        </coding>
                     </clinicalStatus>
                     <code>
                        <coding>
                           <system value="http://fhir.de/CodeSystem/bfarm/icd-10-gm"></system>
                           <version value="2020"></version>
                           <code value="R52"></code>
                           <display value="Schmerz, anderenorts nicht klassifiziert"></display>
                        </coding>
                        <coding>
                           <system value="http://snomed.info/sct"></system>
                           <code value="22253000"></code>
                           <display value="Schmerz, anderenorts nicht klassifiziert"></display>
                        </coding>
                        <text value="Schmerz, anderenorts nicht klassifiziert"></text>
                     </code>
                     <subject>
                        <reference value="Patient/OgVW-Nyqercf-vDrNCbz-xDk"></reference>
                     </subject>
                     <encounter>
                        <reference value="Encounter/DDWR-YIBQHdx-rqHdwOG-OPm"></reference>
                     </encounter>
                     <onsetPeriod>
                        <start value="2012-04-02T17:13:43+02:00"></start>
                        <end value="2012-04-09T06:00:24+02:00"></end>
                     </onsetPeriod>
                     <recordedDate value="2012-04-08T18:56:59+02:00"></recordedDate>
                  </Condition>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Condition/Ukae-bjYduFy-UvTJSXi-zNJ"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Condition/SJzL-gnhHZec-KrJpQzL-Epw"></fullUrl>
               <resource>
                  <Condition xmlns="http://hl7.org/fhir">
                     <id value="SJzL-gnhHZec-KrJpQzL-Epw"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-diagnose/StructureDefinition/Diagnose|2024.0.0"></profile>
                     </meta>
                     <clinicalStatus>
                        <coding>
                           <system value="http://terminology.hl7.org/CodeSystem/condition-clinical"></system>
                           <code value="relapse"></code>
                        </coding>
                     </clinicalStatus>
                     <code>
                        <coding>
                           <system value="http://fhir.de/CodeSystem/bfarm/icd-10-gm"></system>
                           <version value="2020"></version>
                           <code value="S72"></code>
                           <display value="Fraktur des Oberschenkels"></display>
                        </coding>
                        <coding>
                           <system value="http://snomed.info/sct"></system>
                           <code value="20974005"></code>
                           <display value="Fraktur des Oberschenkels"></display>
                        </coding>
                        <text value="Fraktur des Oberschenkels"></text>
                     </code>
                     <subject>
                        <reference value="Patient/UNcm-mXRrJlo-HqRUNSh-pIA"></reference>
                     </subject>
                     <encounter>
                        <reference value="Encounter/AVpn-mCVwxjj-cPpHEFo-UvP"></reference>
                     </encounter>
                     <onsetPeriod>
                        <start value="2025-04-12T12:48:26+02:00"></start>
                        <end value="2025-04-14T08:05:34+02:00"></end>
                     </onsetPeriod>
                     <recordedDate value="2025-04-13T05:38:54+02:00"></recordedDate>
                  </Condition>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Condition/SJzL-gnhHZec-KrJpQzL-Epw"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Condition/donT-arMqVuZ-WjHrDDU-NeZ"></fullUrl>
               <resource>
                  <Condition xmlns="http://hl7.org/fhir">
                     <id value="donT-arMqVuZ-WjHrDDU-NeZ"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-diagnose/StructureDefinition/Diagnose|2024.0.0"></profile>
                     </meta>
                     <clinicalStatus>
                        <coding>
                           <system value="http://terminology.hl7.org/CodeSystem/condition-clinical"></system>
                           <code value="remission"></code>
                        </coding>
                     </clinicalStatus>
                     <code>
                        <coding>
                           <system value="http://fhir.de/CodeSystem/bfarm/icd-10-gm"></system>
                           <version value="2020"></version>
                           <code value="K29"></code>
                           <display value="Gastritis und Duodenitis"></display>
                        </coding>
                        <coding>
                           <system value="http://snomed.info/sct"></system>
                           <code value="235595009"></code>
                           <display value="Gastroösophageale Refluxkrankheit"></display>
                        </coding>
                        <text value="Gastritis und Duodenitis"></text>
                     </code>
                     <subject>
                        <reference value="Patient/kCnC-ZLzpQtx-ktMOLzc-GRt"></reference>
                     </subject>
                     <encounter>
                        <reference value="Encounter/yElH-HJQeRfE-LsUdMet-CSb"></reference>
                     </encounter>
                     <onsetPeriod>
                        <start value="2011-12-23T13:14:56+01:00"></start>
                        <end value="2011-12-26T04:00:53+01:00"></end>
                     </onsetPeriod>
                     <recordedDate value="2011-12-25T12:49:39+01:00"></recordedDate>
                  </Condition>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Condition/donT-arMqVuZ-WjHrDDU-NeZ"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Condition/lQeH-GwKHOVe-DRGYoYu-bGG"></fullUrl>
               <resource>
                  <Condition xmlns="http://hl7.org/fhir">
                     <id value="lQeH-GwKHOVe-DRGYoYu-bGG"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-diagnose/StructureDefinition/Diagnose|2024.0.0"></profile>
                     </meta>
                     <clinicalStatus>
                        <coding>
                           <system value="http://terminology.hl7.org/CodeSystem/condition-clinical"></system>
                           <code value="relapse"></code>
                        </coding>
                     </clinicalStatus>
                     <code>
                        <coding>
                           <system value="http://fhir.de/CodeSystem/bfarm/icd-10-gm"></system>
                           <version value="2020"></version>
                           <code value="R10"></code>
                           <display value="Bauchschmerzen"></display>
                        </coding>
                        <coding>
                           <system value="http://snomed.info/sct"></system>
                           <code value="21522001"></code>
                           <display value="Bauchschmerzen"></display>
                        </coding>
                        <text value="Bauchschmerzen"></text>
                     </code>
                     <subject>
                        <reference value="Patient/Xsmi-msqzXSf-DiuEhRG-AIq"></reference>
                     </subject>
                     <encounter>
                        <reference value="Encounter/hdBd-ZKROWMT-oqenLKE-TLC"></reference>
                     </encounter>
                     <onsetPeriod>
                        <start value="2003-02-19T22:05:47+01:00"></start>
                        <end value="2003-02-24T08:59:57+01:00"></end>
                     </onsetPeriod>
                     <recordedDate value="2003-02-21T09:04:20+01:00"></recordedDate>
                  </Condition>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Condition/lQeH-GwKHOVe-DRGYoYu-bGG"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Condition/GETL-beDyVvG-xGroaUW-fec"></fullUrl>
               <resource>
                  <Condition xmlns="http://hl7.org/fhir">
                     <id value="GETL-beDyVvG-xGroaUW-fec"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-diagnose/StructureDefinition/Diagnose|2024.0.0"></profile>
                     </meta>
                     <clinicalStatus>
                        <coding>
                           <system value="http://terminology.hl7.org/CodeSystem/condition-clinical"></system>
                           <code value="inactive"></code>
                        </coding>
                     </clinicalStatus>
                     <code>
                        <coding>
                           <system value="http://fhir.de/CodeSystem/bfarm/icd-10-gm"></system>
                           <version value="2020"></version>
                           <code value="J45"></code>
                           <display value="Asthma bronchiale"></display>
                        </coding>
                        <coding>
                           <system value="http://snomed.info/sct"></system>
                           <code value="195967001"></code>
                           <display value="Asthma bronchiale"></display>
                        </coding>
                        <text value="Asthma bronchiale"></text>
                     </code>
                     <subject>
                        <reference value="Patient/Dkwd-gpsBNMA-TfaqpbT-oYD"></reference>
                     </subject>
                     <encounter>
                        <reference value="Encounter/LeQO-zBmVHYe-ZUqXTMX-bpz"></reference>
                     </encounter>
                     <onsetPeriod>
                        <start value="1996-04-30T05:10:17+02:00"></start>
                        <end value="1996-04-30T09:47:00+02:00"></end>
                     </onsetPeriod>
                     <recordedDate value="1996-04-30T09:27:48+02:00"></recordedDate>
                  </Condition>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Condition/GETL-beDyVvG-xGroaUW-fec"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Condition/ZmAm-VBdiokr-WwcZqLF-wnq"></fullUrl>
               <resource>
                  <Condition xmlns="http://hl7.org/fhir">
                     <id value="ZmAm-VBdiokr-WwcZqLF-wnq"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-diagnose/StructureDefinition/Diagnose|2024.0.0"></profile>
                     </meta>
                     <clinicalStatus>
                        <coding>
                           <system value="http://terminology.hl7.org/CodeSystem/condition-clinical"></system>
                           <code value="resolved"></code>
                        </coding>
                     </clinicalStatus>
                     <code>
                        <coding>
                           <system value="http://fhir.de/CodeSystem/bfarm/icd-10-gm"></system>
                           <version value="2020"></version>
                           <code value="M54"></code>
                           <display value="Rückenschmerzen"></display>
                        </coding>
                        <coding>
                           <system value="http://snomed.info/sct"></system>
                           <code value="279039007"></code>
                           <display value="Rückenschmerzen"></display>
                        </coding>
                        <text value="Rückenschmerzen"></text>
                     </code>
                     <subject>
                        <reference value="Patient/seML-oBejvTG-QswZWxH-FBk"></reference>
                     </subject>
                     <encounter>
                        <reference value="Encounter/kxqn-PPQRHvX-ThZFhbK-MoY"></reference>
                     </encounter>
                     <onsetPeriod>
                        <start value="2003-11-09T03:45:32+01:00"></start>
                        <end value="2003-11-11T18:33:35+01:00"></end>
                     </onsetPeriod>
                     <recordedDate value="2003-11-10T03:50:48+01:00"></recordedDate>
                  </Condition>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Condition/ZmAm-VBdiokr-WwcZqLF-wnq"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Condition/JzsO-ZGogzLx-ADxzDjJ-ZdL"></fullUrl>
               <resource>
                  <Condition xmlns="http://hl7.org/fhir">
                     <id value="JzsO-ZGogzLx-ADxzDjJ-ZdL"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-diagnose/StructureDefinition/Diagnose|2024.0.0"></profile>
                     </meta>
                     <clinicalStatus>
                        <coding>
                           <system value="http://terminology.hl7.org/CodeSystem/condition-clinical"></system>
                           <code value="remission"></code>
                        </coding>
                     </clinicalStatus>
                     <code>
                        <coding>
                           <system value="http://fhir.de/CodeSystem/bfarm/icd-10-gm"></system>
                           <version value="2020"></version>
                           <code value="J18"></code>
                           <display value="Pneumonie, nicht näher bezeichnet"></display>
                        </coding>
                        <coding>
                           <system value="http://snomed.info/sct"></system>
                           <code value="233604007"></code>
                           <display value="Pneumonie"></display>
                        </coding>
                        <text value="Pneumonie, nicht näher bezeichnet"></text>
                     </code>
                     <subject>
                        <reference value="Patient/DhXP-dvPwcpk-bSSgGye-YHQ"></reference>
                     </subject>
                     <encounter>
                        <reference value="Encounter/UlLv-MnHVmIO-LTnPLVT-VUN"></reference>
                     </encounter>
                     <onsetPeriod>
                        <start value="1982-05-06T13:22:11+02:00"></start>
                        <end value="1982-05-10T09:49:01+02:00"></end>
                     </onsetPeriod>
                     <recordedDate value="1982-05-07T19:46:36+02:00"></recordedDate>
                  </Condition>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Condition/JzsO-ZGogzLx-ADxzDjJ-ZdL"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Encounter/xGXU-zaToJPY-iEgyJRS-uKp"></fullUrl>
               <resource>
                  <Encounter xmlns="http://hl7.org/fhir">
                     <id value="xGXU-zaToJPY-iEgyJRS-uKp"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-fall/StructureDefinition/KontaktGesundheitseinrichtung|2025.0.0"></profile>
                     </meta>
                     <status value="finished"></status>
                     <class>
                        <system value="http://terminology.hl7.org/CodeSystem/v3-ActCode"></system>
                        <code value="IMP"></code>
                        <display value="inpatient encounter"></display>
                     </class>
                     <type>
                        <coding>
                           <system value="http://fhir.de/CodeSystem/Kontaktebene"></system>
                           <code value="abteilungskontakt"></code>
                           <display value="Abteilungskontakt"></display>
                        </coding>
                     </type>
                     <serviceType>
                        <coding>
                           <system value="http://fhir.de/CodeSystem/dkgev/Fachabteilungsschluessel"></system>
                           <code value="0300"></code>
                           <display value="Kardiologie"></display>
                        </coding>
                     </serviceType>
                     <subject>
                        <reference value="Patient/Adpq-AYdJUSF-LxusgbM-uGP"></reference>
                     </subject>
                     <period>
                        <start value="1959-09-02T14:08:02+01:00"></start>
                        <end value="1959-09-08T10:38:08+01:00"></end>
                     </period>
                  </Encounter>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Encounter/xGXU-zaToJPY-iEgyJRS-uKp"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Encounter/kykm-cxkJbKA-rhskctv-fGT"></fullUrl>
               <resource>
                  <Encounter xmlns="http://hl7.org/fhir">
                     <id value="kykm-cxkJbKA-rhskctv-fGT"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-fall/StructureDefinition/KontaktGesundheitseinrichtung|2025.0.0"></profile>
                     </meta>
                     <status value="finished"></status>
                     <class>
                        <system value="http://terminology.hl7.org/CodeSystem/v3-ActCode"></system>
                        <code value="VR"></code>
                        <display value="virtual"></display>
                     </class>
                     <type>
                        <coding>
                           <system value="http://fhir.de/CodeSystem/Kontaktebene"></system>
                           <code value="versorgungsstellenkontakt"></code>
                           <display value="Versorgungsstellenkontakt"></display>
                        </coding>
                     </type>
                     <serviceType>
                        <coding>
                           <system value="http://fhir.de/CodeSystem/dkgev/Fachabteilungsschluessel"></system>
                           <code value="2000"></code>
                           <display value="Thoraxchirurgie"></display>
                        </coding>
                     </serviceType>
                     <subject>
                        <reference value="Patient/IxmN-RafHdle-WfimaUx-ygr"></reference>
                     </subject>
                     <period>
                        <start value="2006-06-30T19:44:37+02:00"></start>
                        <end value="2006-07-03T15:23:12+02:00"></end>
                     </period>
                  </Encounter>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Encounter/kykm-cxkJbKA-rhskctv-fGT"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Encounter/JBkv-uYSWYpE-HksCcIz-igL"></fullUrl>
               <resource>
                  <Encounter xmlns="http://hl7.org/fhir">
                     <id value="JBkv-uYSWYpE-HksCcIz-igL"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-fall/StructureDefinition/KontaktGesundheitseinrichtung|2025.0.0"></profile>
                     </meta>
                     <status value="finished"></status>
                     <class>
                        <system value="http://terminology.hl7.org/CodeSystem/v3-ActCode"></system>
                        <code value="IMP"></code>
                        <display value="inpatient encounter"></display>
                     </class>
                     <type>
                        <coding>
                           <system value="http://fhir.de/CodeSystem/Kontaktebene"></system>
                           <code value="versorgungsstellenkontakt"></code>
                           <display value="Versorgungsstellenkontakt"></display>
                        </coding>
                     </type>
                     <serviceType>
                        <coding>
                           <system value="http://fhir.de/CodeSystem/dkgev/Fachabteilungsschluessel"></system>
                           <code value="0900"></code>
                           <display value="Rheumatologie"></display>
                        </coding>
                     </serviceType>
                     <subject>
                        <reference value="Patient/CFjJ-KAiQdSV-lznymPV-uZK"></reference>
                     </subject>
                     <period>
                        <start value="2011-01-11T23:30:55+01:00"></start>
                        <end value="2011-01-15T00:36:03+01:00"></end>
                     </period>
                  </Encounter>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Encounter/JBkv-uYSWYpE-HksCcIz-igL"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Encounter/DDWR-YIBQHdx-rqHdwOG-OPm"></fullUrl>
               <resource>
                  <Encounter xmlns="http://hl7.org/fhir">
                     <id value="DDWR-YIBQHdx-rqHdwOG-OPm"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-fall/StructureDefinition/KontaktGesundheitseinrichtung|2025.0.0"></profile>
                     </meta>
                     <status value="finished"></status>
                     <class>
                        <system value="http://terminology.hl7.org/CodeSystem/v3-ActCode"></system>
                        <code value="AMB"></code>
                        <display value="ambulatory"></display>
                     </class>
                     <type>
                        <coding>
                           <system value="http://fhir.de/CodeSystem/Kontaktebene"></system>
                           <code value="einrichtungskontakt"></code>
                           <display value="Einrichtungskontakt"></display>
                        </coding>
                     </type>
                     <serviceType>
                        <coding>
                           <system value="http://fhir.de/CodeSystem/dkgev/Fachabteilungsschluessel"></system>
                           <code value="2300"></code>
                           <display value="Orthopädie"></display>
                        </coding>
                     </serviceType>
                     <subject>
                        <reference value="Patient/OgVW-Nyqercf-vDrNCbz-xDk"></reference>
                     </subject>
                     <period>
                        <start value="2013-02-25T13:48:13+01:00"></start>
                        <end value="2013-02-28T02:08:31+01:00"></end>
                     </period>
                     <hospitalization>
                        <admitSource>
                           <coding>
                              <system value="http://fhir.de/CodeSystem/dgkev/Aufnahmeanlass"></system>
                              <code value="N"></code>
                           </coding>
                        </admitSource>
                        <dischargeDisposition>
                           <extension url="http://fhir.de/StructureDefinition/Entlassungsgrund">
                              <extension url="ErsteUndZweiteStelle">
                                 <valueCoding>
                                    <system value="http://fhir.de/CodeSystem/dkgev/EntlassungsgrundErsteUndZweiteStelle"></system>
                                    <code value="15"></code>
                                    <display value="Behandlung gegen ärztlichen Rat beendet, nachstationäre Behandlung vorgesehen"></display>
                                 </valueCoding>
                              </extension>
                              <extension url="DritteStelle">
                                 <valueCoding>
                                    <system value="http://fhir.de/CodeSystem/dkgev/EntlassungsgrundDritteStelle"></system>
                                    <code value="9"></code>
                                    <display value="keine Angabe"></display>
                                 </valueCoding>
                              </extension>
                           </extension>
                        </dischargeDisposition>
                     </hospitalization>
                  </Encounter>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Encounter/DDWR-YIBQHdx-rqHdwOG-OPm"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Encounter/AVpn-mCVwxjj-cPpHEFo-UvP"></fullUrl>
               <resource>
                  <Encounter xmlns="http://hl7.org/fhir">
                     <id value="AVpn-mCVwxjj-cPpHEFo-UvP"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-fall/StructureDefinition/KontaktGesundheitseinrichtung|2025.0.0"></profile>
                     </meta>
                     <status value="finished"></status>
                     <class>
                        <system value="http://terminology.hl7.org/CodeSystem/v3-ActCode"></system>
                        <code value="PRENC"></code>
                        <display value="preadmission"></display>
                     </class>
                     <type>
                        <coding>
                           <system value="http://fhir.de/CodeSystem/Kontaktebene"></system>
                           <code value="abteilungskontakt"></code>
                           <display value="Abteilungskontakt"></display>
                        </coding>
                     </type>
                     <serviceType>
                        <coding>
                           <system value="http://fhir.de/CodeSystem/dkgev/Fachabteilungsschluessel"></system>
                           <code value="2200"></code>
                           <display value="Urologie"></display>
                        </coding>
                     </serviceType>
                     <subject>
                        <reference value="Patient/UNcm-mXRrJlo-HqRUNSh-pIA"></reference>
                     </subject>
                     <period>
                        <start value="2001-06-18T07:45:47+02:00"></start>
                        <end value="2001-06-19T01:02:56+02:00"></end>
                     </period>
                  </Encounter>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Encounter/AVpn-mCVwxjj-cPpHEFo-UvP"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Encounter/yElH-HJQeRfE-LsUdMet-CSb"></fullUrl>
               <resource>
                  <Encounter xmlns="http://hl7.org/fhir">
                     <id value="yElH-HJQeRfE-LsUdMet-CSb"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-fall/StructureDefinition/KontaktGesundheitseinrichtung|2025.0.0"></profile>
                     </meta>
                     <status value="finished"></status>
                     <class>
                        <system value="http://terminology.hl7.org/CodeSystem/v3-ActCode"></system>
                        <code value="AMB"></code>
                        <display value="ambulatory"></display>
                     </class>
                     <type>
                        <coding>
                           <system value="http://fhir.de/CodeSystem/Kontaktebene"></system>
                           <code value="versorgungsstellenkontakt"></code>
                           <display value="Versorgungsstellenkontakt"></display>
                        </coding>
                     </type>
                     <serviceType>
                        <coding>
                           <system value="http://fhir.de/CodeSystem/dkgev/Fachabteilungsschluessel"></system>
                           <code value="2700"></code>
                           <display value="Augenheilkunde"></display>
                        </coding>
                     </serviceType>
                     <subject>
                        <reference value="Patient/kCnC-ZLzpQtx-ktMOLzc-GRt"></reference>
                     </subject>
                     <period>
                        <start value="1981-02-25T18:26:53+01:00"></start>
                        <end value="1981-03-01T21:03:08+01:00"></end>
                     </period>
                  </Encounter>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Encounter/yElH-HJQeRfE-LsUdMet-CSb"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Encounter/hdBd-ZKROWMT-oqenLKE-TLC"></fullUrl>
               <resource>
                  <Encounter xmlns="http://hl7.org/fhir">
                     <id value="hdBd-ZKROWMT-oqenLKE-TLC"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-fall/StructureDefinition/KontaktGesundheitseinrichtung|2025.0.0"></profile>
                     </meta>
                     <status value="finished"></status>
                     <class>
                        <system value="http://terminology.hl7.org/CodeSystem/v3-ActCode"></system>
                        <code value="PRENC"></code>
                        <display value="preadmission"></display>
                     </class>
                     <type>
                        <coding>
                           <system value="http://fhir.de/CodeSystem/Kontaktebene"></system>
                           <code value="versorgungsstellenkontakt"></code>
                           <display value="Versorgungsstellenkontakt"></display>
                        </coding>
                     </type>
                     <serviceType>
                        <coding>
                           <system value="http://fhir.de/CodeSystem/dkgev/Fachabteilungsschluessel"></system>
                           <code value="0500"></code>
                           <display value="Hämatologie und internistische Onkologie"></display>
                        </coding>
                     </serviceType>
                     <subject>
                        <reference value="Patient/Xsmi-msqzXSf-DiuEhRG-AIq"></reference>
                     </subject>
                     <period>
                        <start value="1972-07-22T13:23:28+01:00"></start>
                        <end value="1972-07-27T20:24:18+01:00"></end>
                     </period>
                  </Encounter>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Encounter/hdBd-ZKROWMT-oqenLKE-TLC"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Encounter/LeQO-zBmVHYe-ZUqXTMX-bpz"></fullUrl>
               <resource>
                  <Encounter xmlns="http://hl7.org/fhir">
                     <id value="LeQO-zBmVHYe-ZUqXTMX-bpz"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-fall/StructureDefinition/KontaktGesundheitseinrichtung|2025.0.0"></profile>
                     </meta>
                     <status value="finished"></status>
                     <class>
                        <system value="http://terminology.hl7.org/CodeSystem/v3-ActCode"></system>
                        <code value="AMB"></code>
                        <display value="ambulatory"></display>
                     </class>
                     <type>
                        <coding>
                           <system value="http://fhir.de/CodeSystem/Kontaktebene"></system>
                           <code value="abteilungskontakt"></code>
                           <display value="Abteilungskontakt"></display>
                        </coding>
                     </type>
                     <serviceType>
                        <coding>
                           <system value="http://fhir.de/CodeSystem/dkgev/Fachabteilungsschluessel"></system>
                           <code value="2300"></code>
                           <display value="Orthopädie"></display>
                        </coding>
                     </serviceType>
                     <subject>
                        <reference value="Patient/Dkwd-gpsBNMA-TfaqpbT-oYD"></reference>
                     </subject>
                     <period>
                        <start value="1983-09-28T21:49:14+01:00"></start>
                        <end value="1983-10-05T14:45:53+01:00"></end>
                     </period>
                  </Encounter>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Encounter/LeQO-zBmVHYe-ZUqXTMX-bpz"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Encounter/kxqn-PPQRHvX-ThZFhbK-MoY"></fullUrl>
               <resource>
                  <Encounter xmlns="http://hl7.org/fhir">
                     <id value="kxqn-PPQRHvX-ThZFhbK-MoY"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-fall/StructureDefinition/KontaktGesundheitseinrichtung|2025.0.0"></profile>
                     </meta>
                     <status value="finished"></status>
                     <class>
                        <system value="http://terminology.hl7.org/CodeSystem/v3-ActCode"></system>
                        <code value="VR"></code>
                        <display value="virtual"></display>
                     </class>
                     <type>
                        <coding>
                           <system value="http://fhir.de/CodeSystem/Kontaktebene"></system>
                           <code value="versorgungsstellenkontakt"></code>
                           <display value="Versorgungsstellenkontakt"></display>
                        </coding>
                     </type>
                     <serviceType>
                        <coding>
                           <system value="http://fhir.de/CodeSystem/dkgev/Fachabteilungsschluessel"></system>
                           <code value="1800"></code>
                           <display value="Gefäßchirurgie"></display>
                        </coding>
                     </serviceType>
                     <subject>
                        <reference value="Patient/seML-oBejvTG-QswZWxH-FBk"></reference>
                     </subject>
                     <period>
                        <start value="2016-12-17T12:14:20+01:00"></start>
                        <end value="2016-12-20T13:40:47+01:00"></end>
                     </period>
                  </Encounter>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Encounter/kxqn-PPQRHvX-ThZFhbK-MoY"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Encounter/UlLv-MnHVmIO-LTnPLVT-VUN"></fullUrl>
               <resource>
                  <Encounter xmlns="http://hl7.org/fhir">
                     <id value="UlLv-MnHVmIO-LTnPLVT-VUN"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-fall/StructureDefinition/KontaktGesundheitseinrichtung|2025.0.0"></profile>
                     </meta>
                     <status value="finished"></status>
                     <class>
                        <system value="http://terminology.hl7.org/CodeSystem/v3-ActCode"></system>
                        <code value="AMB"></code>
                        <display value="ambulatory"></display>
                     </class>
                     <type>
                        <coding>
                           <system value="http://fhir.de/CodeSystem/Kontaktebene"></system>
                           <code value="versorgungsstellenkontakt"></code>
                           <display value="Versorgungsstellenkontakt"></display>
                        </coding>
                     </type>
                     <serviceType>
                        <coding>
                           <system value="http://fhir.de/CodeSystem/dkgev/Fachabteilungsschluessel"></system>
                           <code value="2600"></code>
                           <display value="Hals-, Nasen-, Ohrenheilkunde"></display>
                        </coding>
                     </serviceType>
                     <subject>
                        <reference value="Patient/DhXP-dvPwcpk-bSSgGye-YHQ"></reference>
                     </subject>
                     <period>
                        <start value="1981-07-17T04:38:17+02:00"></start>
                        <end value="1981-07-23T15:19:00+02:00"></end>
                     </period>
                  </Encounter>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Encounter/UlLv-MnHVmIO-LTnPLVT-VUN"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Observation/VRPJ-wdrOzkL-fozwBAB-Rfl"></fullUrl>
               <resource>
                  <Observation xmlns="http://hl7.org/fhir">
                     <id value="VRPJ-wdrOzkL-fozwBAB-Rfl"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-person/StructureDefinition/Vitalstatus|2025.0.0"></profile>
                     </meta>
                     <status value="final"></status>
                     <category>
                        <coding>
                           <system value="http://terminology.hl7.org/CodeSystem/observation-category"></system>
                           <code value="survey"></code>
                        </coding>
                     </category>
                     <code>
                        <coding>
                           <system value="http://loinc.org"></system>
                           <code value="67162-8"></code>
                        </coding>
                     </code>
                     <subject>
                        <reference value="Patient/Adpq-AYdJUSF-LxusgbM-uGP"></reference>
                     </subject>
                     <effectiveDateTime value="1956-08-28T09:57:50+01:00"></effectiveDateTime>
                     <valueCodeableConcept>
                        <coding>
                           <system value="https://www.medizininformatik-initiative.de/fhir/core/modul-person/CodeSystem/Vitalstatus"></system>
                           <code value="A"></code>
                        </coding>
                     </valueCodeableConcept>
                  </Observation>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Observation/VRPJ-wdrOzkL-fozwBAB-Rfl"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Observation/jIxj-dUaFwtR-EQjzuEY-fnS"></fullUrl>
               <resource>
                  <Observation xmlns="http://hl7.org/fhir">
                     <id value="jIxj-dUaFwtR-EQjzuEY-fnS"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-person/StructureDefinition/Vitalstatus|2025.0.0"></profile>
                     </meta>
                     <status value="final"></status>
                     <category>
                        <coding>
                           <system value="http://terminology.hl7.org/CodeSystem/observation-category"></system>
                           <code value="survey"></code>
                        </coding>
                     </category>
                     <code>
                        <coding>
                           <system value="http://loinc.org"></system>
                           <code value="67162-8"></code>
                        </coding>
                     </code>
                     <subject>
                        <reference value="Patient/IxmN-RafHdle-WfimaUx-ygr"></reference>
                     </subject>
                     <effectiveDateTime value="2021-02-17T00:32:06+01:00"></effectiveDateTime>
                     <valueCodeableConcept>
                        <coding>
                           <system value="https://www.medizininformatik-initiative.de/fhir/core/modul-person/CodeSystem/Vitalstatus"></system>
                           <code value="B"></code>
                        </coding>
                     </valueCodeableConcept>
                  </Observation>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Observation/jIxj-dUaFwtR-EQjzuEY-fnS"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Observation/FChB-BNximCg-BoWxrHl-nhL"></fullUrl>
               <resource>
                  <Observation xmlns="http://hl7.org/fhir">
                     <id value="FChB-BNximCg-BoWxrHl-nhL"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-person/StructureDefinition/Vitalstatus|2025.0.0"></profile>
                     </meta>
                     <status value="final"></status>
                     <category>
                        <coding>
                           <system value="http://terminology.hl7.org/CodeSystem/observation-category"></system>
                           <code value="survey"></code>
                        </coding>
                     </category>
                     <code>
                        <coding>
                           <system value="http://loinc.org"></system>
                           <code value="67162-8"></code>
                        </coding>
                     </code>
                     <subject>
                        <reference value="Patient/CFjJ-KAiQdSV-lznymPV-uZK"></reference>
                     </subject>
                     <effectiveDateTime value="1990-11-12T18:35:13+01:00"></effectiveDateTime>
                     <valueCodeableConcept>
                        <coding>
                           <system value="https://www.medizininformatik-initiative.de/fhir/core/modul-person/CodeSystem/Vitalstatus"></system>
                           <code value="B"></code>
                        </coding>
                     </valueCodeableConcept>
                  </Observation>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Observation/FChB-BNximCg-BoWxrHl-nhL"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Observation/ZzrI-EEJWqhS-fRBhIkf-RmW"></fullUrl>
               <resource>
                  <Observation xmlns="http://hl7.org/fhir">
                     <id value="ZzrI-EEJWqhS-fRBhIkf-RmW"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-person/StructureDefinition/Vitalstatus|2025.0.0"></profile>
                     </meta>
                     <status value="final"></status>
                     <category>
                        <coding>
                           <system value="http://terminology.hl7.org/CodeSystem/observation-category"></system>
                           <code value="survey"></code>
                        </coding>
                     </category>
                     <code>
                        <coding>
                           <system value="http://loinc.org"></system>
                           <code value="67162-8"></code>
                        </coding>
                     </code>
                     <subject>
                        <reference value="Patient/OgVW-Nyqercf-vDrNCbz-xDk"></reference>
                     </subject>
                     <effectiveDateTime value="2016-08-03T00:51:28+02:00"></effectiveDateTime>
                     <valueCodeableConcept>
                        <coding>
                           <system value="https://www.medizininformatik-initiative.de/fhir/core/modul-person/CodeSystem/Vitalstatus"></system>
                           <code value="N"></code>
                        </coding>
                     </valueCodeableConcept>
                  </Observation>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Observation/ZzrI-EEJWqhS-fRBhIkf-RmW"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Observation/Ahsp-OcHfktY-jNLYYxf-nSe"></fullUrl>
               <resource>
                  <Observation xmlns="http://hl7.org/fhir">
                     <id value="Ahsp-OcHfktY-jNLYYxf-nSe"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-person/StructureDefinition/Vitalstatus|2025.0.0"></profile>
                     </meta>
                     <status value="final"></status>
                     <category>
                        <coding>
                           <system value="http://terminology.hl7.org/CodeSystem/observation-category"></system>
                           <code value="survey"></code>
                        </coding>
                     </category>
                     <code>
                        <coding>
                           <system value="http://loinc.org"></system>
                           <code value="67162-8"></code>
                        </coding>
                     </code>
                     <subject>
                        <reference value="Patient/UNcm-mXRrJlo-HqRUNSh-pIA"></reference>
                     </subject>
                     <effectiveDateTime value="1972-03-25T01:07:07+01:00"></effectiveDateTime>
                     <valueCodeableConcept>
                        <coding>
                           <system value="https://www.medizininformatik-initiative.de/fhir/core/modul-person/CodeSystem/Vitalstatus"></system>
                           <code value="V"></code>
                        </coding>
                     </valueCodeableConcept>
                  </Observation>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Observation/Ahsp-OcHfktY-jNLYYxf-nSe"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Observation/RsHc-sLDuVHN-TUiYFGl-WWd"></fullUrl>
               <resource>
                  <Observation xmlns="http://hl7.org/fhir">
                     <id value="RsHc-sLDuVHN-TUiYFGl-WWd"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-person/StructureDefinition/Vitalstatus|2025.0.0"></profile>
                     </meta>
                     <status value="final"></status>
                     <category>
                        <coding>
                           <system value="http://terminology.hl7.org/CodeSystem/observation-category"></system>
                           <code value="survey"></code>
                        </coding>
                     </category>
                     <code>
                        <coding>
                           <system value="http://loinc.org"></system>
                           <code value="67162-8"></code>
                        </coding>
                     </code>
                     <subject>
                        <reference value="Patient/kCnC-ZLzpQtx-ktMOLzc-GRt"></reference>
                     </subject>
                     <effectiveDateTime value="2007-04-21T13:02:48+02:00"></effectiveDateTime>
                     <valueCodeableConcept>
                        <coding>
                           <system value="https://www.medizininformatik-initiative.de/fhir/core/modul-person/CodeSystem/Vitalstatus"></system>
                           <code value="T"></code>
                        </coding>
                     </valueCodeableConcept>
                  </Observation>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Observation/RsHc-sLDuVHN-TUiYFGl-WWd"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Observation/HzPA-NuJhKsh-MLldVrP-vhG"></fullUrl>
               <resource>
                  <Observation xmlns="http://hl7.org/fhir">
                     <id value="HzPA-NuJhKsh-MLldVrP-vhG"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-person/StructureDefinition/Vitalstatus|2025.0.0"></profile>
                     </meta>
                     <status value="final"></status>
                     <category>
                        <coding>
                           <system value="http://terminology.hl7.org/CodeSystem/observation-category"></system>
                           <code value="survey"></code>
                        </coding>
                     </category>
                     <code>
                        <coding>
                           <system value="http://loinc.org"></system>
                           <code value="67162-8"></code>
                        </coding>
                     </code>
                     <subject>
                        <reference value="Patient/Xsmi-msqzXSf-DiuEhRG-AIq"></reference>
                     </subject>
                     <effectiveDateTime value="1996-05-28T15:43:20+02:00"></effectiveDateTime>
                     <valueCodeableConcept>
                        <coding>
                           <system value="https://www.medizininformatik-initiative.de/fhir/core/modul-person/CodeSystem/Vitalstatus"></system>
                           <code value="T"></code>
                        </coding>
                     </valueCodeableConcept>
                  </Observation>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Observation/HzPA-NuJhKsh-MLldVrP-vhG"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Observation/vdPQ-xmLDSqf-NYlsZzD-rpz"></fullUrl>
               <resource>
                  <Observation xmlns="http://hl7.org/fhir">
                     <id value="vdPQ-xmLDSqf-NYlsZzD-rpz"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-person/StructureDefinition/Vitalstatus|2025.0.0"></profile>
                     </meta>
                     <status value="final"></status>
                     <category>
                        <coding>
                           <system value="http://terminology.hl7.org/CodeSystem/observation-category"></system>
                           <code value="survey"></code>
                        </coding>
                     </category>
                     <code>
                        <coding>
                           <system value="http://loinc.org"></system>
                           <code value="67162-8"></code>
                        </coding>
                     </code>
                     <subject>
                        <reference value="Patient/Dkwd-gpsBNMA-TfaqpbT-oYD"></reference>
                     </subject>
                     <effectiveDateTime value="1978-06-03T11:14:08+01:00"></effectiveDateTime>
                     <valueCodeableConcept>
                        <coding>
                           <system value="https://www.medizininformatik-initiative.de/fhir/core/modul-person/CodeSystem/Vitalstatus"></system>
                           <code value="N"></code>
                        </coding>
                     </valueCodeableConcept>
                  </Observation>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Observation/vdPQ-xmLDSqf-NYlsZzD-rpz"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Observation/irbq-DrjYgbI-vhPMeWd-KGu"></fullUrl>
               <resource>
                  <Observation xmlns="http://hl7.org/fhir">
                     <id value="irbq-DrjYgbI-vhPMeWd-KGu"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-person/StructureDefinition/Vitalstatus|2025.0.0"></profile>
                     </meta>
                     <status value="final"></status>
                     <category>
                        <coding>
                           <system value="http://terminology.hl7.org/CodeSystem/observation-category"></system>
                           <code value="survey"></code>
                        </coding>
                     </category>
                     <code>
                        <coding>
                           <system value="http://loinc.org"></system>
                           <code value="67162-8"></code>
                        </coding>
                     </code>
                     <subject>
                        <reference value="Patient/seML-oBejvTG-QswZWxH-FBk"></reference>
                     </subject>
                     <effectiveDateTime value="2007-08-12T10:49:59+02:00"></effectiveDateTime>
                     <valueCodeableConcept>
                        <coding>
                           <system value="https://www.medizininformatik-initiative.de/fhir/core/modul-person/CodeSystem/Vitalstatus"></system>
                           <code value="L"></code>
                        </coding>
                     </valueCodeableConcept>
                  </Observation>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Observation/irbq-DrjYgbI-vhPMeWd-KGu"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Observation/CTLQ-JMCkhOJ-BIQVhdw-zSw"></fullUrl>
               <resource>
                  <Observation xmlns="http://hl7.org/fhir">
                     <id value="CTLQ-JMCkhOJ-BIQVhdw-zSw"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-person/StructureDefinition/Vitalstatus|2025.0.0"></profile>
                     </meta>
                     <status value="final"></status>
                     <category>
                        <coding>
                           <system value="http://terminology.hl7.org/CodeSystem/observation-category"></system>
                           <code value="survey"></code>
                        </coding>
                     </category>
                     <code>
                        <coding>
                           <system value="http://loinc.org"></system>
                           <code value="67162-8"></code>
                        </coding>
                     </code>
                     <subject>
                        <reference value="Patient/DhXP-dvPwcpk-bSSgGye-YHQ"></reference>
                     </subject>
                     <effectiveDateTime value="1975-09-14T18:18:49+01:00"></effectiveDateTime>
                     <valueCodeableConcept>
                        <coding>
                           <system value="https://www.medizininformatik-initiative.de/fhir/core/modul-person/CodeSystem/Vitalstatus"></system>
                           <code value="N"></code>
                        </coding>
                     </valueCodeableConcept>
                  </Observation>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Observation/CTLQ-JMCkhOJ-BIQVhdw-zSw"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Patient/Adpq-AYdJUSF-LxusgbM-uGP"></fullUrl>
               <resource>
                  <Patient xmlns="http://hl7.org/fhir">
                     <id value="Adpq-AYdJUSF-LxusgbM-uGP"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-person/StructureDefinition/PatientPseudonymisiert"></profile>
                     </meta>
                     <identifier>
                        <value value="Adpq-AYdJUSF-LxusgbM-uGP"></value>
                     </identifier>
                     <name>
                        <use value="official"></use>
                        <family value="Berger"></family>
                        <given value="['Albin', 'Albin', 'Albin']"></given>
                     </name>
                     <gender value="male">
                        <extension url="http://fhir.de/StructureDefinition/gender-amtlich-de">
                           <valueCoding>
                              <system value="http://fhir.de/CodeSystem/gender-amtlich-de"></system>
                              <code value="M"></code>
                              <display value="männlich"></display>
                           </valueCoding>
                        </extension>
                     </gender>
                     <birthDate value="1952-09-07"></birthDate>
                     <address>
                        <type value="both"></type>
                        <line value="Katharine-Sorgatz-Weg 1-6"></line>
                        <city value="Melsungen"></city>
                        <postalCode value="22143"></postalCode>
                        <country value="DE"></country>
                     </address>
                     <managingOrganization>
                        <reference value="Organization/Universitätsklinikum des Saarlandes (Homburg)"></reference>
                     </managingOrganization>
                  </Patient>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Patient/Adpq-AYdJUSF-LxusgbM-uGP"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Patient/IxmN-RafHdle-WfimaUx-ygr"></fullUrl>
               <resource>
                  <Patient xmlns="http://hl7.org/fhir">
                     <id value="IxmN-RafHdle-WfimaUx-ygr"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-person/StructureDefinition/PatientPseudonymisiert"></profile>
                     </meta>
                     <identifier>
                        <value value="IxmN-RafHdle-WfimaUx-ygr"></value>
                     </identifier>
                     <name>
                        <use value="official"></use>
                        <family value="Hornich"></family>
                        <given value="['Angelo', 'Angelo']"></given>
                     </name>
                     <gender value="male">
                        <extension url="http://fhir.de/StructureDefinition/gender-amtlich-de">
                           <valueCoding>
                              <system value="http://fhir.de/CodeSystem/gender-amtlich-de"></system>
                              <code value="M"></code>
                              <display value="männlich"></display>
                           </valueCoding>
                        </extension>
                     </gender>
                     <birthDate value="2002-02-18"></birthDate>
                     <address>
                        <type value="both"></type>
                        <line value="Langestraße 56-78"></line>
                        <city value="Hagenow"></city>
                        <postalCode value="99878"></postalCode>
                        <country value="DE"></country>
                     </address>
                     <managingOrganization>
                        <reference value="Organization/Universitätsklinikum des Saarlandes (Homburg)"></reference>
                     </managingOrganization>
                  </Patient>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Patient/IxmN-RafHdle-WfimaUx-ygr"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Patient/CFjJ-KAiQdSV-lznymPV-uZK"></fullUrl>
               <resource>
                  <Patient xmlns="http://hl7.org/fhir">
                     <id value="CFjJ-KAiQdSV-lznymPV-uZK"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-person/StructureDefinition/PatientPseudonymisiert"></profile>
                     </meta>
                     <identifier>
                        <value value="CFjJ-KAiQdSV-lznymPV-uZK"></value>
                     </identifier>
                     <name>
                        <use value="official"></use>
                        <family value="Bolander"></family>
                        <given value="['Catharina', 'Catharina']"></given>
                     </name>
                     <gender value="female">
                        <extension url="http://fhir.de/StructureDefinition/gender-amtlich-de">
                           <valueCoding>
                              <system value="http://fhir.de/CodeSystem/gender-amtlich-de"></system>
                              <code value="W"></code>
                              <display value="weiblich"></display>
                           </valueCoding>
                        </extension>
                     </gender>
                     <birthDate value="1961-11-27"></birthDate>
                     <address>
                        <type value="both"></type>
                        <line value="Hildburg-Döhn-Weg 73-75"></line>
                        <city value="Hildburghausen"></city>
                        <postalCode value="64800"></postalCode>
                        <country value="DE"></country>
                     </address>
                     <managingOrganization>
                        <reference value="Organization/Universitätsklinikum Erlangen"></reference>
                     </managingOrganization>
                  </Patient>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Patient/CFjJ-KAiQdSV-lznymPV-uZK"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Patient/OgVW-Nyqercf-vDrNCbz-xDk"></fullUrl>
               <resource>
                  <Patient xmlns="http://hl7.org/fhir">
                     <id value="OgVW-Nyqercf-vDrNCbz-xDk"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-person/StructureDefinition/PatientPseudonymisiert"></profile>
                     </meta>
                     <identifier>
                        <value value="OgVW-Nyqercf-vDrNCbz-xDk"></value>
                     </identifier>
                     <name>
                        <use value="official"></use>
                        <family value="Jessel"></family>
                        <given value="['Faruk']"></given>
                     </name>
                     <gender value="male">
                        <extension url="http://fhir.de/StructureDefinition/gender-amtlich-de">
                           <valueCoding>
                              <system value="http://fhir.de/CodeSystem/gender-amtlich-de"></system>
                              <code value="M"></code>
                              <display value="männlich"></display>
                           </valueCoding>
                        </extension>
                     </gender>
                     <birthDate value="2007-08-10"></birthDate>
                     <address>
                        <type value="both"></type>
                        <line value="Patbergallee 8/2"></line>
                        <city value="Sondershausen"></city>
                        <postalCode value="55857"></postalCode>
                        <country value="DE"></country>
                     </address>
                     <managingOrganization>
                        <reference value="Organization/Universitätsklinikum Würzburg"></reference>
                     </managingOrganization>
                  </Patient>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Patient/OgVW-Nyqercf-vDrNCbz-xDk"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Patient/UNcm-mXRrJlo-HqRUNSh-pIA"></fullUrl>
               <resource>
                  <Patient xmlns="http://hl7.org/fhir">
                     <id value="UNcm-mXRrJlo-HqRUNSh-pIA"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-person/StructureDefinition/PatientPseudonymisiert"></profile>
                     </meta>
                     <identifier>
                        <value value="UNcm-mXRrJlo-HqRUNSh-pIA"></value>
                     </identifier>
                     <name>
                        <use value="official"></use>
                        <family value="Müller"></family>
                        <given value="['Henning']"></given>
                     </name>
                     <gender value="male">
                        <extension url="http://fhir.de/StructureDefinition/gender-amtlich-de">
                           <valueCoding>
                              <system value="http://fhir.de/CodeSystem/gender-amtlich-de"></system>
                              <code value="M"></code>
                              <display value="männlich"></display>
                           </valueCoding>
                        </extension>
                     </gender>
                     <birthDate value="1956-09-01"></birthDate>
                     <address>
                        <type value="both"></type>
                        <line value="Junitzallee 1-7"></line>
                        <city value="Backnang"></city>
                        <postalCode value="76959"></postalCode>
                        <country value="DE"></country>
                     </address>
                     <managingOrganization>
                        <reference value="Organization/Universitätsmedizin Göttingen"></reference>
                     </managingOrganization>
                  </Patient>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Patient/UNcm-mXRrJlo-HqRUNSh-pIA"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Patient/kCnC-ZLzpQtx-ktMOLzc-GRt"></fullUrl>
               <resource>
                  <Patient xmlns="http://hl7.org/fhir">
                     <id value="kCnC-ZLzpQtx-ktMOLzc-GRt"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-person/StructureDefinition/PatientPseudonymisiert"></profile>
                     </meta>
                     <identifier>
                        <value value="kCnC-ZLzpQtx-ktMOLzc-GRt"></value>
                     </identifier>
                     <name>
                        <use value="official"></use>
                        <family value="Sölzer"></family>
                        <given value="['Henri']"></given>
                     </name>
                     <gender value="female">
                        <extension url="http://fhir.de/StructureDefinition/gender-amtlich-de">
                           <valueCoding>
                              <system value="http://fhir.de/CodeSystem/gender-amtlich-de"></system>
                              <code value="W"></code>
                              <display value="weiblich"></display>
                           </valueCoding>
                        </extension>
                     </gender>
                     <birthDate value="1974-05-27"></birthDate>
                     <address>
                        <type value="both"></type>
                        <line value="Dana-Haase-Gasse 2-9"></line>
                        <city value="Eilenburg"></city>
                        <postalCode value="32284"></postalCode>
                        <country value="DE"></country>
                     </address>
                     <managingOrganization>
                        <reference value="Organization/Universitätsklinikum Leipzig"></reference>
                     </managingOrganization>
                  </Patient>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Patient/kCnC-ZLzpQtx-ktMOLzc-GRt"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Patient/Xsmi-msqzXSf-DiuEhRG-AIq"></fullUrl>
               <resource>
                  <Patient xmlns="http://hl7.org/fhir">
                     <id value="Xsmi-msqzXSf-DiuEhRG-AIq"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-person/StructureDefinition/PatientPseudonymisiert"></profile>
                     </meta>
                     <identifier>
                        <value value="Xsmi-msqzXSf-DiuEhRG-AIq"></value>
                     </identifier>
                     <name>
                        <use value="official"></use>
                        <family value="Keudel"></family>
                        <given value="['Lieselotte', 'Lieselotte']"></given>
                     </name>
                     <gender value="other">
                        <extension url="http://fhir.de/StructureDefinition/gender-amtlich-de">
                           <valueCoding>
                              <system value="http://fhir.de/CodeSystem/gender-amtlich-de"></system>
                              <code value="D"></code>
                              <display value="divers"></display>
                           </valueCoding>
                        </extension>
                     </gender>
                     <birthDate value="1944-07-22"></birthDate>
                     <address>
                        <type value="both"></type>
                        <line value="Tlustekstraße 72-35"></line>
                        <city value="Gerolzhofen"></city>
                        <postalCode value="73881"></postalCode>
                        <country value="DE"></country>
                     </address>
                     <managingOrganization>
                        <reference value="Organization/Universitätsklinikum Jena"></reference>
                     </managingOrganization>
                  </Patient>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Patient/Xsmi-msqzXSf-DiuEhRG-AIq"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Patient/Dkwd-gpsBNMA-TfaqpbT-oYD"></fullUrl>
               <resource>
                  <Patient xmlns="http://hl7.org/fhir">
                     <id value="Dkwd-gpsBNMA-TfaqpbT-oYD"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-person/StructureDefinition/PatientPseudonymisiert"></profile>
                     </meta>
                     <identifier>
                        <value value="Dkwd-gpsBNMA-TfaqpbT-oYD"></value>
                     </identifier>
                     <name>
                        <use value="official"></use>
                        <family value="Ackermann"></family>
                        <given value="['Marie-Therese', 'Marie-Therese', 'Marie-Therese']"></given>
                     </name>
                     <gender value="female">
                        <extension url="http://fhir.de/StructureDefinition/gender-amtlich-de">
                           <valueCoding>
                              <system value="http://fhir.de/CodeSystem/gender-amtlich-de"></system>
                              <code value="W"></code>
                              <display value="weiblich"></display>
                           </valueCoding>
                        </extension>
                     </gender>
                     <birthDate value="1946-05-16"></birthDate>
                     <address>
                        <type value="both"></type>
                        <line value="Thies-Rohleder-Ring 57/13"></line>
                        <city value="Kulmbach"></city>
                        <postalCode value="42152"></postalCode>
                        <country value="DE"></country>
                     </address>
                     <managingOrganization>
                        <reference value="Organization/Universitätsklinikum Hamburg-Eppendorf"></reference>
                     </managingOrganization>
                  </Patient>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Patient/Dkwd-gpsBNMA-TfaqpbT-oYD"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Patient/seML-oBejvTG-QswZWxH-FBk"></fullUrl>
               <resource>
                  <Patient xmlns="http://hl7.org/fhir">
                     <id value="seML-oBejvTG-QswZWxH-FBk"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-person/StructureDefinition/PatientPseudonymisiert"></profile>
                     </meta>
                     <identifier>
                        <value value="seML-oBejvTG-QswZWxH-FBk"></value>
                     </identifier>
                     <name>
                        <use value="official"></use>
                        <family value="Bärer"></family>
                        <given value="['Marlen', 'Marlen']"></given>
                     </name>
                     <gender value="female">
                        <extension url="http://fhir.de/StructureDefinition/gender-amtlich-de">
                           <valueCoding>
                              <system value="http://fhir.de/CodeSystem/gender-amtlich-de"></system>
                              <code value="W"></code>
                              <display value="weiblich"></display>
                           </valueCoding>
                        </extension>
                     </gender>
                     <birthDate value="2000-03-01"></birthDate>
                     <address>
                        <type value="both"></type>
                        <line value="Reimar-Dippel-Platz 590"></line>
                        <city value="Stuttgart"></city>
                        <postalCode value="98995"></postalCode>
                        <country value="DE"></country>
                     </address>
                     <managingOrganization>
                        <reference value="Organization/Universitätsklinikum Mannheim"></reference>
                     </managingOrganization>
                  </Patient>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Patient/seML-oBejvTG-QswZWxH-FBk"></url>
               </request>
            </entry>
            <entry>
               <fullUrl value="Patient/DhXP-dvPwcpk-bSSgGye-YHQ"></fullUrl>
               <resource>
                  <Patient xmlns="http://hl7.org/fhir">
                     <id value="DhXP-dvPwcpk-bSSgGye-YHQ"></id>
                     <meta>
                        <profile value="https://www.medizininformatik-initiative.de/fhir/core/modul-person/StructureDefinition/PatientPseudonymisiert"></profile>
                     </meta>
                     <identifier>
                        <value value="DhXP-dvPwcpk-bSSgGye-YHQ"></value>
                     </identifier>
                     <name>
                        <use value="official"></use>
                        <family value="Ackermann"></family>
                        <given value="['Sylvester', 'Sylvester']"></given>
                     </name>
                     <gender value="male">
                        <extension url="http://fhir.de/StructureDefinition/gender-amtlich-de">
                           <valueCoding>
                              <system value="http://fhir.de/CodeSystem/gender-amtlich-de"></system>
                              <code value="M"></code>
                              <display value="männlich"></display>
                           </valueCoding>
                        </extension>
                     </gender>
                     <birthDate value="1955-02-18"></birthDate>
                     <address>
                        <type value="both"></type>
                        <line value="Volkmar-Schmidt-Ring 7-8"></line>
                        <city value="Peine"></city>
                        <postalCode value="97871"></postalCode>
                        <country value="DE"></country>
                     </address>
                     <managingOrganization>
                        <reference value="Organization/Universitätsklinikum Tübingen"></reference>
                     </managingOrganization>
                  </Patient>
               </resource>
               <request>
                  <method value="PUT"></method>
                  <url value="Patient/DhXP-dvPwcpk-bSSgGye-YHQ"></url>
               </request>
            </entry>
         </Bundle>
      </resource>
      <request>
         <method value="POST"></method>
         <url value="Bundle"></url>
      </request>
   </entry>
</Bundle>
```

</details>

## End data delivery timeframe

To end the data delivery timeframe a `QuestionnaireResponse` has to be send to the DSF-FHIR server.
This will inform the process to finish the data use project and release the data.

<details>
<summary>Example: QuestionnaireResponse</summary>

```
<QuestionnaireResponse xmlns="http://hl7.org/fhir">
   <meta>
   </meta>
   <questionnaire value="http://medizininformatik-initiative.de/fhir/Questionnaire/release-merged-data-set|1.1"></questionnaire>
   <status value="in-progress"></status>
   <author>
      <type value="Organization"></type>
      <identifier>
         <system value="http://dsf.dev/sid/organization-identifier"></system>
         <value value="Test_DMS"></value>
      </identifier>
   </author>
   <item>
      <linkId value="business-key"></linkId>
      <text value="The business-key of the process execution"></text>
      <answer>
         <valueString value="b720773b-24ab-4052-a83e-97c7da548c2d"></valueString>
      </answer>
   </item>
   <item>
      <linkId value="user-task-id"></linkId>
      <text value="The user-task-id of the process execution"></text>
      <answer>
         <valueString value="edbd728a-4fe7-11ef-8648-0242c0a8c00a"></valueString>
      </answer>
   </item>
   <item>
      <linkId value="display"></linkId>
      <text value="&quot;Test_PROJECT_Bundle&quot; merged data-set release: This user-task releases the merged data-set for the project &quot;Test_PROJECT_Bundle&quot; and the german health research platform."></text>
   </item>
   <item>
      <linkId value="data-set-url"></linkId>
      <text value="Please type the URL where the merged data-set can be accessed by researchers."></text>
      <answer>
         <valueUri value="http://example.org/foo"></valueUri>
      </answer>
   </item>
   <item>
      <linkId value="release"></linkId>
      <text value="To confirm the release of the merged data-set please type in the project identifier."></text>
      <answer>
         <valueString value="Test_PROJECT_Bundle"></valueString>
      </answer>
   </item>
</QuestionnaireResponse>
```

</details>

## Archive Data

After mergin and storing the data, the `dsf-plugin-transit-dmu` will create a archive server to store the data long term.
Depending on the environment used, the FHIR-Stores will be created automatically or need to be manually created.

<details>
<summary>Kubernetes</summary>

<br>
The `dsf-plugin-transit-fhirstorecontroller` will automatically edit Helm charts to create a archive server.
Once Kubernetes synchronises with these Helm charts, a new pod containing the archive server should be deployed.

</details>

<details>
<summary>Docker</summary>

<br>
The `dsf-plugin-transit-dmu` will create a `QuestionnaireResponse` for the Questionnaire `http://datamanagementunit.eu/fhir/Questionnaire/confirm-archive-url | 1.0` in the DSF-FHIR server.
A NGINX-Server has to be manually deployed in your testing environment before the `QuestionnaireResponse`can be filled out.
The `QuestionnaireResponse` can to be filled out manually via the DSF User Interface.
To do this, open the DSF User Interface and display the `QuestionnaireResponses` sorted by lastUpdated or open the following URL `[FHIR-Base]/QuestionnaireResponse?_sort=-_lastUpdated`.
Select the right `QuestionnaireResponse` and fill out the field for the project identifier and the archive server url.

</details>


## Finish process

Finally the `dsf-plugin-transit-dmu` will generate another `QuestionnaireResponse` to request the deletion of the project specific FHIR-Store.
This `QuestionnaireResponse` has to be filled out manually via the DSF User Interface. To do this, open the DSF User Interface and display the 
`QuestionnaireResponses` sorted by lastUpdated or open the following URL `[FHIR-Base]/QuestionnaireResponse?_sort=-_lastUpdated`.

Select the right `QuestionnaireResponse` for the Questionnaire `http://medizininformatik-initiative.de/fhir/Questionnaire/store-deletion-confirmation | 1.0` and fill out the field for the `project identifier`.
Then decide via the radio buttons (Yes/No) if the project specific FHIR-Store should be deleted.
Afterwards the process will complete itself regardless.