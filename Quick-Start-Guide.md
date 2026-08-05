# Quick Start Guide

## Prerequisites

- A **DSF** installation of version 2.0.0 or higher. An installation guide can be found [here](https://dsf.dev/operations/latest/install.html).
- **MII Process Data Sharing** version 1.1.0.0 can be found [here](https://github.com/medizininformatik-initiative/mii-process-data-sharing/releases#release-v1.1.0.0)
- **gPAS** version 2024.3.0 can be found [here](https://hub.docker.com/r/mosaicgreifswald/gpas?tag=2024.3.0)
- **Fhir-Server for Inbox** (needed for mii-process-data-sharing)
- **Fhir-Server for Projektfile** (Metadata for Projekts)

## Step 1: Deploy Processes
Three processes have to be deployed in DSF for the dsf-plugin-transit-dmu to work.
1. [mii-process-data-sharing](https://github.com/medizininformatik-initiative/mii-process-data-sharing)<br>
   Needed is the "Data-Sharing: Merge Process" for a DMS
2. [dsf-plugin-transit-fhirstorecontroller](https://github.com/medizininformatik-initiative/dsf-plugin-transit-fhirstorecontroller)
3. [dsf-plugin-transit-dmu](https://github.com/medizininformatik-initiative/dsf-plugin-transit-dmu)

All Process-jar-Files have to be deployed to the `/opt/bpe/process` folder in DSF-BPE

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

## Step 3: Set up Helm Charts (Kubernetes only)
The **dsf-plugin-transit-dmu** modifies the repository containing the Kubernetes Helm charts to create archive servers for projects. This process relies on a predefined Helm chart directory structure, as the required paths are currently hardcoded and cannot be configured. If a different directory layout is required or preferred, the `setUpGit()` method in the `de.fraunhofer.isst.health.transit.service.merge.CreateArchiveStore` class must be adapted accordingly.

Default structure:

```text
dmu-argocd-charts                            # Project
└── development                              # folder with same name as the branch
    ├── dmu                                  # Folder for dmu helm-charts
    │   ├── charts                           # Folder where helm-charts of archives will we created
    │   └── templates                        # Folder with templates
    │       └── archives                     # Folder for archive templates
    │           └── file-storage-cm.yaml     # ConfigMap for archives
    └── Chart.yaml                           # Metadaten des Charts
```

<details>
<summary>file-storage-cm.yaml</summary>

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: "nginx-archives-configmap"
data:
  default.conf: |
    limit_req_zone $binary_remote_addr zone=one:10m rate=1r/s;
    limit_conn_zone $binary_remote_addr zone=addr:50m;
    
    server {
        listen       80;
        listen  [::]:80;
        server_name  localhost;
    
        server_tokens off;

        client_max_body_size 700m;
        connection_pool_size 256;
        client_body_buffer_size 1024k;
        client_header_buffer_size 8k;
    
        limit_rate 0;
        limit_req zone=one burst=5;
        
        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   /usr/share/nginx/html;
        }
    
        location ~ "/upl/([0-9a-zA-Z-./_]*)$" {
                alias /usr/share/nginx/html/$1;
                client_body_temp_path /tmp/upl_tmp;
                dav_methods PUT MKCOL COPY MOVE;
                create_full_put_path on;
                dav_access group:rw all:rw;
                client_max_body_size 0;
                proxy_buffering off;
                sendfile on;
                tcp_nopush on;
        }
        location ~ "/dl/([0-9a-zA-Z-./_]*)$" {
            set ${DOLLAR}filename $1;
            alias   /usr/share/nginx/html/$1;
            sendfile            on;
            sendfile_max_chunk  1m;
            tcp_nopush          on;
            tcp_nodelay         on;
            add_header Content-disposition "attachment; filename=$1";
        }
        location = /health {
            access_log off;
            add_header 'Content-Type' 'application/json';
            return 200 '{"status":"UP"}';
        }
    }
```

</details>

<details>
<summary>Example: Chart.yaml</summary>
<br>
This is an example for the Chart.yaml with one created archive-server:

```
apiVersion: v2
name: dmu
description: A Helm chart for dmu
type: application
version: 1.0.0
appVersion: 1.0.0

dependencies:
  - name: hapi-fhir-jpaserver
    version: 0.17.0
    repository: https://hapifhir.github.io/hapi-fhir-jpaserver-starter
    alias: hapi-inbox
  - name: archives-61312185-8271-4255-bb19-879bf4ff9a2f
    version: 1.0.0
```

</details>

## Step 4: Test Processes
The documentation describing the steps required for testing the process is not yet available, but a link to it will be provided here once it becomes available.