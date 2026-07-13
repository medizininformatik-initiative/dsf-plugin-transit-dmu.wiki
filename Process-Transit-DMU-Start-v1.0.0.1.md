This page lists the necessary resources that can be used to prepare a Git Repository with 
the Kubernetes Helm Chart before triggering a  process at a DMS. The following needs to be present beforehand:

**DMS:**

- A Git Repository Holding the Helm Charts Templates
- A Kubernetes Environment with the Cloud Native Postgres Operator
- A CI/CD pipeline that actively deploys the changes in the Helm Charts (e.g, ArgoCD)

It is important to differentiate between the *DSF FHIR server*, the *DMS FHIR stores*, the *Project File FHIR server* 
and *File Storage*. 
- The DSF FHIR server contains all FHIR resources of the DSF needed for process flow 
- The DMS FHIR stores are Project specific stores that hold the actual data sent by DICS that contains the FHIR 
resources (i.e. the actual data)
- The Project File FHIR Server stores the metadata of each Project that was processed by Transit DMU
- The File Storage server containes the Data that is provided to the Researchers
 

## DMS: Prepare The Git Repository

The git repository structure should be as follows:

```text
fhir-stores/
├── Chart.yaml          # Metadata about the chart
├── values.yaml         # Default configuration values
└── templates/          # The actual manifest templates
```

In the [examples folder](https://github.com/medizininformatik-initiative/dsf-plugin-transit-fhirstorecontroller/tree/develop/examples/fhir-stores) there is an example helm chart.

## DMS: Start Trigger Transit

### Commandline

To start the Transit Trigger, a Task resource like the following example has to be sent to the DMS DSF FHIR server. Please replace all placeholders in the form `<REPLACE-WITH-...`>.

To send the Task resource to the DMS DSF FHIR server, the following cURL command could be used:

```shell
curl \
--cert client-certificate.pem \
--key client-certificate_private-key.pem \
-H "Accept: application/fhir+xml" -H "Content-Type: application/fhir+xml" \
-d @task.xml \
https://<dsf-fhir-base-url>/fhir/Task
```

*Notice: On Windows you need to remove the `\` multi-line command seperators.*

The individual parts of the command have the following meaning:

* `task.xml` contains the corresponding Task resource from below
* `client-certificate.pem` contains your client-certificate
* `client-certificate_private-key.pem` contains the private-key belonging to your client-certificate
* `<dsf-fhir-base-url>` needs to be replaced with the base url of your DSF FHIR server


### Task: Transit Trigger

```xml
<Task xmlns="http://hl7.org/fhir">
    <meta>
        <profile value="http://datamanagementunit.eu/fhir/StructureDefinition/task-start-transit|1.0"/>
    </meta>
    <instantiatesCanonical value="http://datamanagementunit.eu/bpe/Process/transitTrigger|1.0"/>
    <status value="requested"/>
    <intent value="order"/>
    <authoredOn value="2025-05-14T10:00:00+01:00"/>
    <requester>
        <type value="Organization"></type>
        <identifier>
            <system value="http://dsf.dev/sid/organization-identifier"></system>
            <value value="<REPLACE-WITH-DMS-IDENTIFIER>"></value>
        </identifier>
    </requester>
    <restriction>
        <recipient>
            <type value="Organization"></type>
            <identifier>
                <system value="http://dsf.dev/sid/organization-identifier"></system>
                <value value="<REPLACE-WITH-DMS-IDENTIFIER>"></value>
            </identifier>
        </recipient>
    </restriction>
    <input>
        <type>
            <coding>
                <system value="http://dsf.dev/fhir/CodeSystem/bpmn-message"/>
                <code value="message-name"/>
            </coding>
        </type>
        <valueString value="startTransit"/>
    </input>
    <input>
        <type>
            <coding>
                <system value="http://datamanagementunit.eu/fhir/CodeSystem/dmu-tools"></system>
                <code value="timer-interval"></code>
            </coding>
        </type>
        <valueString value="<REPLACE-WITH-LOOP-TIIMER>"></valueString>
    </input>
</Task>
```