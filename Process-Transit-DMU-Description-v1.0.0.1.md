The Transit DMU process can be used by a Data Management Site (DMS) to automate the merging and pseudonymisation of 
Fhir Resources sent by DICs in the context of a Research Project.
The infrastructure and communication messages on which the process is based can be seen in the following figure. 
The organizations use the [Data Sharing Framework (DSF)](https://dsf.dev) for deployment and execution of the process.

*** Notice: The current version of the process was designed to work in the NUM Kubernetes Environment. 
The Process depends also on the Fhir Store Controller for the creation of Hapi Fhir Servers. ***

## Transit DMU: 

The Transit DMU Process is used at a DMS to prepare a Merged Bundle of data and create a URL where the 
Data can be reached by a Researcher. This process performs the following steps:

<picture>
  <source srcset="figures/transit_v1.0.0.1.png">
  <img alt="Store-Controller: Process Figure" src="figures/transit.png">
</picture>

- Start the Transit DMU process at the DMS.
- Extract the Project Metadata information (Project Identifier, Researchers, DICS, etc.)
  from the starting task, create a Project File based on this information.
- Request the Fhir Store controller process for the creation of a Fhir Store specific to
  the Project.
- Wait for the answer from the store controller with the Fhir Store URL.
- Process received data by the Data Sharing Merge Process, Pseudonymised it using GPAS. 
- Store the results in the Specific Fhir Store for this Project.
- Merge the processed resources to a final project result when a request was received by the Merge Process from the HRP.
- Store the Merge data in the public facing Nginx Server and get the related URL.
- Update the related QuestionnaireResponse with the created URL.
- Archive the data.
- Manually indicate if the Fhir Store should be deleted.

## Transit DMU: Transit Trigger

The Transit DMU: Transit Trigger Process is used at a DMS to periodically check for new Tasks or Data received by the Data Sharing Process: Merge. 
This process performs the following steps:

<picture>
  <source srcset="figures/transit_v1.0.0.1.png">
  <img alt="Store-Controller: Process Figure" src="figures/transit-trigger.png">
</picture>

- Start the Transit Trigger Process at the DMS.
- Check if new Merge Task, Data in the CDS FHIR store or CloseProject Task have been received.
- If so sent the relevant notification to the downstream steps in the Transit Dmu Process.
