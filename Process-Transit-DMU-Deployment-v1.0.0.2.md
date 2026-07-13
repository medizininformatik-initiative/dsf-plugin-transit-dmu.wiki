Deploying the data-sharing process plugin to the DSF involves copying the process jar-file and configuring environment variables for the business process engine (BPE).

## Prerequisites

- A DSF installation of version 2.0.0 or higher. An installation guide can be found [here](https://dsf.dev/operations/latest/install.html).
- MII Process Data Sharing version 1.1.0.0 can be found [here](https://github.com/medizininformatik-initiative/mii-process-data-sharing/releases#release-v1.1.0.0)
- gPAS version 2024.3.0 can be found [here](https://hub.docker.com/r/mosaicgreifswald/gpas?tag=2024.3.0)


## Deployment

- Add the [mii-transit-dmst-1.0.0.2.jar ](https://github.com/medizininformatik-initiative/dsf-plugin-transit-dmu/releases/download/v1.0.0.2/mii-transit-dmst-1.0.0.2.jar) to the DSF BPE folder `/opt/bpe/process`:

  ```
   wget https://github.com/medizininformatik-initiative/dsf-plugin-transit-dmu/releases/download/v1.0.0.2/mii-transit-dmst-1.0.0.2.jar 
  ```

- Make sure the process is readable by the bpe user or group, for example by executing:

    ```
    sudo chmod 440 mii-transit-dmst-1.0.0.2.jar 
    sudo chown root:bpe mii-transit-dmst-1.0.0.2.jar 
    ```

## Configuration

- The configuration of the store-controller process is described [here](Process-Transit-Store_controller-Configuration-v1.0.x.x).


## Preparations & Starting the Store Controller Process

- How to prepare the DMS Kubernetes Environment before starting the Transit process at a DMS is described [here](Process-Transit-DMU-Start-v1.0.0.2).