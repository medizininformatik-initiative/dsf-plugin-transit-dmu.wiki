**!!! Work in Progress !!!**

# Quick Start Guide

## Prerequisites

- A DSF installation of version 2.0.0 or higher. An installation guide can be found [here](https://dsf.dev/operations/latest/install.html).
- MII Process Data Sharing version 1.1.0.0 can be found [here](https://github.com/medizininformatik-initiative/mii-process-data-sharing/releases#release-v1.1.0.0)
- gPAS version 2024.3.0 can be found [here](https://hub.docker.com/r/mosaicgreifswald/gpas?tag=2024.3.0)
- Fhir-Server for Inbox (needed for mii-process-data-sharing)
- Fhir-Server for Projektfile (Metadata for Projekts)

<!--
### DSF (2.1)<br>

File-Structure for Helm-Charts:
```text
dms-fhir/
├── Chart.yaml          # Metadata about the chart
├── values.yaml         # Default configuration values
├── allowlist/
   └── bundle.xml
├── secrets/
└── templates/          # The actual manifest templates
   ├── bundle-xml-config-map.yaml 
   ├── deployment.yaml
   ├── dms-fhir-pg-cluster.yaml
   ├── ingress.yaml
   ├── log4j2-configmap.yaml 
   ├── sealed-secrets.yaml 
   └── service.yaml 
```

<details>
<summary>Deployment-Example</summary>

```
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ required "Missing .Values.name" .Values.name }}
  labels:
    app: "{{ .Values.name }}-deployment"
    chart: "{{ .Chart.Name }}-{{ .Chart.Version }}"
spec:
  replicas: {{ .Values.replicaCount }}
  revisionHistoryLimit: 1
  strategy:
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
    type: RollingUpdate
  selector:
    matchLabels:
      app: "{{ .Chart.Name }}-selector"
  template:
    metadata:
      labels:
        app: "{{  .Chart.Name }}-selector"
        version: "{{ .Values.appConfig.version }}"
    spec:
      terminationGracePeriodSeconds: 90
      containers:
        - name: "{{ .Values.name }}"
          image: "{{ .Values.container.image }}:{{ .Values.appConfig.version }}"
          imagePullPolicy: {{ .Values.container.pullPolicy }}
          readinessProbe:
            initialDelaySeconds: 60
            periodSeconds: 10
            timeoutSeconds: 5
            tcpSocket:
              port: 8080
          env:
            - name: DEV_DSF_SERVER_AUTH_CLIENT_CERTIFICATE_HEADER
              value: ssl-client-cert
            - name: "TZ"
              value: "Europe/Berlin"
            - name: "HTTPS_SERVER_NAME_PORT"
              value: {{ .Values.appConfig.httpsServerNamePort }}
            - name: "DEV_DSF_FHIR_SERVER_FQDN"
              value: {{ .Values.appConfig.orgHighmedDSFFHIRServer.fqdn }}
            - name: "DEV_DSF_FHIR_SERVER_BASE_URL"
              value: {{ .Values.appConfig.fhirServerBase }}
            - name: "DEV_DSF_FHIR_SERVER_ORGANIZATION_IDENTIFIER_VALUE"
              value: {{ .Values.appConfig.organization.identifier }}
            - name: "DEV_DSF_FHIR_SERVER_ORGANIZATION_THUMBPRINT"
              value: {{ .Values.appConfig.organization.thumbprint}}
            - name: "DEV_DSF_FHIR_SERVER_ORGANIZATION_FULLURL"
              value: {{ .Values.appConfig.organization.fullUrl}}
            - name: "DEV_DSF_FHIR_SERVER_ENDPOINT_FULLURL"
              value: {{ .Values.appConfig.endpoint.fullUrl}}
            - name: "DEV_DSF_FHIR_DB_URL"
              value: jdbc:postgresql://{{ .Values.appConfig.postgresqlURL }}/{{ .Values.appConfig.postgresqlDatabase }}
            - name: "DEV_DSF_FHIR_DB_USER_PASSWORD"
              valueFrom:
                secretKeyRef:
                  name: {{.Values.appConfig.postgresqlDatabaseSecretName}}
                  key: password
            - name: "DEV_DSF_FHIR_DB_LIQUIBASE_USERNAME"
              valueFrom:
                secretKeyRef:
                  key:  username
                  name: {{ .Values.appConfig.postgresqlDatabaseSecretName }}
            - name: "DEV_DSF_FHIR_DB_LIQUIBASE_PASSWORD"
              valueFrom:
                secretKeyRef:
                  key:  password
                  name: {{ .Values.appConfig.postgresqlDatabaseSecretName }}
            - name: "DEV_DSF_FHIR_DB_USER_PERMANENT_DELETE_PASSWORD"
              valueFrom:
                secretKeyRef:
                  name: {{.Values.appConfig.postgresqlDatabaseSecretName}}
                  key: password
            - name: "DEV_DSF_SERVER_AUTH_TRUST_CLIENT_CERTIFICATE_CAS"
              value: /opt/fhir/secrets/ssl_ca_certificate_file.pem
            - name: "DEV_DSF_FHIR_CLIENT_TRUST_SERVER_CERTIFICATE_CAS"
              value: /opt/fhir/secrets/ssl_ca_certificate_file.pem
            - name: "DEV_DSF_FHIR_CLIENT_CERTIFICATE"
              value: /opt/fhir/secrets/client_certificate.pem
            - name: "DEV_DSF_FHIR_CLIENT_CERTIFICATE_PRIVATE_KEY"
              value: /opt/fhir/secrets/client_certificate_private_key.pem
            - name: "DEV_DSF_FHIR_SERVER_ROLECONFIG"
              value: |
                - webbrowser_test_user:
                    thumbprint: {{ .Values.appConfig.organization.thumbprint }}
                    dsf-role:
                      - CREATE
                      - READ
                      - UPDATE
                      - DELETE
                      - SEARCH
                      - HISTORY
                      - PERMANENT_DELETE
                    practitioner-role:
                      - http://dsf.dev/fhir/CodeSystem/practitioner-role|DSF_ADMIN
          ports:
            - containerPort: {{ .Values.service.port }}
          resources: {{- toYaml .Values.container.resources | nindent 12 }}
          volumeMounts:
            - name: log4j2-config
              mountPath: /opt/fhir/conf/log4j2.xml
              subPath: "log4j2.xml"
            - name: dms-fhir-secret-volume
              mountPath: "/opt/fhir/secrets/ssl_certificate_file.pem"
              subPath: ssl_certificate_file.pem
            - name: dms-fhir-secret-volume
              mountPath: "/opt/fhir/secrets/ssl_certificate_key_file.pem"
              subPath: ssl_certificate_key_file.pem
            - name: dms-bpe-secret-volume
              mountPath: "/opt/fhir/secrets/client_certificate.pem"
              subPath: client_certificate.pem
            - name: dms-bpe-secret-volume
              mountPath: "/opt/fhir/secrets/client_certificate_private_key.pem"
              subPath: client_certificate_private_key.pem
            - name: ca-secret-volume
              mountPath: "/opt/fhir/secrets/ssl_ca_certificate_file.pem"
              subPath: "ssl_ca_certificate_file.pem"
            - name: bundle-xml-volume
              mountPath: "/opt/fhir/conf/bundle.xml"
              subPath: "bundle.xml"
      volumes:
        - name: log4j2-config
          configMap:
            name: "{{ .Values.name }}-log4j2-config"
        - name: bundle-xml-volume
          configMap:
            name: bundle-xml
            items:
              - key: "bundle.xml"
                path: bundle.xml
        - name: dms-bpe-secret-volume
          secret:
            secretName: dms-bpe-secret-volume
            items:
              - key: "tls.crt"
                path: "client_certificate.pem"
              - key: "tls.key"
                path: "client_certificate_private_key.pem"
        - name: dms-fhir-secret-volume
          secret:
            secretName: dms-fhir-secret-volume
            items:
              - key: "tls.crt"
                path: "ssl_certificate_file.pem"
              - key: "tls.key"
                path: "ssl_certificate_key_file.pem"
        - name: ca-secret-volume
          secret:
            secretName: "ssl-ca-certificate-file"
            items:
              - key: "ca.crt"
                path: "ssl_ca_certificate_file.pem"
```
</details>

<details>
<summary>Values-Example</summary>

```
name: dms-fhir
replicaCount: 1

container:
  image: ghcr.io/datasharingframework/fhir
  pullPolicy: Always
  resources: {}

appConfig:
  version: 2.1.0
  ingressUrl: 
  certificateName: {name of SecretVolume containing the Certificate}
  postgresqlDatabase: dmsfhir
  postgresqlURL: {URL of Postgresql Server}
  postgresqlDatabaseSecretName: dsf-fhir-postgres-app
  postgresqlPassword: {Postgresql Password}
  organization:
    type: DMS
    identifier: {Organization_Identifier}
    fullUrl: {fullURL of the Organization FHIR-Resource}
    thumbprint: {Certificate Thumprint}
  endpoint:
    fullUrl: {fullURL of the Endpoint FHIR-Resource belonging to the Organization}
  fhirServerBase: {BaseURL of dsf-fhir Server}
  orgHighmedDSFFHIRServer:
    fqdn: {???}
  httpsServerNamePort: {BaseURL of dsf-fhir Server}:443

imagePullSecrets:
  - name: {???}

service:
  enabled: true
  port: 8080
  type: ClusterIP
```
</details>

<details>
<summary>Chart-Example</summary>

```
apiVersion: v2
description: A Helm chart for dms fhir
name: dms-fhir
version: 0.0.1
```
</details>


### gPAS (2024.3.0)
### Fhir-Server for Inbox (needed for mii-process-data-sharing)
### Fhir-Server for Projektfile (Metadata for Projekts)

## Requiered Images for Docker-Deployment
-->

## Step 1: Deploy Processes
Three processes have to be deployed in DSF for the dsf-plugin-transit-dmu to work.
1. [mii-process-data-sharing](https://github.com/medizininformatik-initiative/mii-process-data-sharing)<br>
   Needed is the "Data-Sharing: Merge Process" for a DMS
2. [dsf-plugin-transit-fhirstorecontroller](https://github.com/medizininformatik-initiative/dsf-plugin-transit-fhirstorecontroller)
3. [dsf-plugin-transit-dmu](https://github.com/medizininformatik-initiative/dsf-plugin-transit-dmu)

All Process-jar-Files have to be deployed to the `/opt/bpe/process` folder in DSF

## Step 2: DSF Configuration for Processes
More information regarding the configuration can be found [here](Process-Transit-DMU-Configuration-v1.0.0.2).


## Test Processes
The documentation describing the steps required for testing the process is not yet available, but a link to it will be provided here once it becomes available.