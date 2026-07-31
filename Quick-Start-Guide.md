**!!! Work in Progress !!!**

# Quick Start Guide

## Prerequisites

- A DSF installation of version 2.0.0 or higher. An installation guide can be found [here](https://dsf.dev/operations/latest/install.html).
- MII Process Data Sharing version 1.1.0.0 can be found [here](https://github.com/medizininformatik-initiative/mii-process-data-sharing/releases#release-v1.1.0.0)
- gPAS version 2024.3.0 can be found [here](https://hub.docker.com/r/mosaicgreifswald/gpas?tag=2024.3.0)
- Fhir-Server for Inbox (needed for mii-process-data-sharing)
- Fhir-Server for Projektfile (Metadata for Projekts)

## Step 1: Deploy Processes
Three processes have to be deployed in DSF for the dsf-plugin-transit-dmu to work.
1. [mii-process-data-sharing](https://github.com/medizininformatik-initiative/mii-process-data-sharing)<br>
   Needed is the "Data-Sharing: Merge Process" for a DMS
2. [dsf-plugin-transit-fhirstorecontroller](https://github.com/medizininformatik-initiative/dsf-plugin-transit-fhirstorecontroller)
3. [dsf-plugin-transit-dmu](https://github.com/medizininformatik-initiative/dsf-plugin-transit-dmu)

All Process-jar-Files have to be deployed to the `/opt/bpe/process` folder in DSF

## Step 2: DSF Configuration for Processes
More information regarding the configuration can be found [here](Process-Transit-DMU-Configuration-v1.0.0.2).

<details>
<summary>Example: Kubernetes</summary>
<br>
The following lines must be added to the environment variables in the deployment.yaml file of the DSF-BPE.

```
          env:
            - name: "EU_DATAMANAGEMENTUNIT_TRANSIT_FILESTORAGE_PATH"
              value: "Defines the Path where the results will be stored"
            - name: "EU_DATAMANAGEMENTUNIT_TRANSIT_FILESTORAGE_URL"
              value: "A URL where the file can be downloaded by the HRP (filename will be added at the end)"
            - name: "EU_DATAMANAGEMENTUNIT_TRANSIT_GPAS_URL"
              value: "The base address of the Gpas server to read/store Pseudonyms"
            - name:  "DEV_DSF_BPE_FHIR_CLIENT_CONNECTIONS_CONFIG"
              value: |
                projectfile:
                  base-url: The base address of the DMS ProjectFile FHIR server to read/store project meta data
            - name: "EU_DATAMANAGEMENTUNIT_STORE_KUBERNETES"
              value: "true"
            - name: "EU_DATAMANAGEMENTUNIT_STORE_GIT_URL"
              value: "The base address of the Git Repository containing the helm-charts"
            - name: "EU_DATAMANAGEMENTUNIT_STORE_GIT_BRANCH"
              value: "The branch of the git repository containing the helm-charts"
            - name: "EU_DATAMANAGEMENTUNIT_STORE_GIT_USERNAME"
              valueFrom:
                secretKeyRef:
                  name: the name of the secret containing the username of the git repository
                  key: username
            - name: "EU_DATAMANAGEMENTUNIT_STORE_GIT_CREDENTIALS"
              valueFrom:
                secretKeyRef:
                  name: the name of the secret containing the password of the git repository
                  key: password
            - name: "EU_DATAMANAGEMENTUNIT_STORE_HOSTNAME"
              value: "The base address of the Fhir Stores which are managed by the fhir-store-controller"
```

</details>

<details>
<summary>Example: Docker</summary>
<br>
The following lines must be added to the environment variables in the docker-compose.yml file of the DSF-BPE.

```
    environment:
      EU_DATAMANAGEMENTUNIT_TRANSIT_FILESTORAGE_PATH: "Defines the Path where the results will be stored"
      EU_DATAMANAGEMENTUNIT_TRANSIT_FILESTORAGE_URL: "A URL where the file can be downloaded by the HRP (filename will be added at the end)"
      EU_DATAMANAGEMENTUNIT_TRANSIT_GPAS_URL: "The base address of the Gpas server to read/store Pseudonyms"
      DEV_DSF_BPE_FHIR_CLIENT_CONNECTIONS_CONFIG: |
        projectfile:
          base-url: The base address of the DMS ProjectFile FHIR server to read/store project meta data

```
</details>

## Step 3: Test Processes
The documentation describing the steps required for testing the process is not yet available, but a link to it will be provided here once it becomes available.