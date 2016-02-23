# Migrating an e-Service to the new architecture

This guide explains how to migrate an existing e-Service to the new architecture.

## Resources

* Articles about the new architecture are located here: https://github.com/freme-project/freme-parent/wiki . Especially interesting is [How to write an e-Service](https://github.com/freme-project/freme-parent/wiki/How-to-write-an-e-Service) 

## 1. Create the maven project

Each e-Service should be a maven module in the [FREME e-Services repository](https://github.com/freme-project/e-services). The pom.xml should have the following characteristics:

* Parent artifact should be `eu.freme.e-services.e-services.parent`
* The e-Services pom.xml should not have a dependency on freme common. The parent artifact specifies a dependency on `eu.freme.common2`. This is the temporary location of the new FREME common artifact. Its source codes are located in the [architecture-update-master branch](https://github.com/freme-project/fremecommon/tree/architecture-update-master) of FREMECommon.
* You should also include all dependencies you need for your e-Service.

## 2. Resolve Java errors

Resolve all errors that originate from FREMECommon classes that
changed their names / packages.

## 3. Add REST endpoints

Move the rest endpoints from the broker to your e-Service. Maybe this also includes to resolve some java errors.

## 4. Create Spring XML configuration file

This is explained in [How to write an e-Service](https://github.com/freme-project/freme-parent/wiki/How-to-write-an-e-Service).

## 5. Update unit tests

This is explained in [How to write an e-Service](https://github.com/freme-project/freme-parent/wiki/How-to-write-an-e-Service).

## Add e-Service to the broker

Import the e-Service in the "broker-dev" package (maven dependency
and spring configuration) and it will be started on FREME live.
broker-dev is located in the [FREME packages repository](https://github.com/freme-project/freme-packages). The guide [Creating and running a FREME package](https://github.com/freme-project/freme-parent/wiki/Creating-and-running-a-FREME-package) explains the procedure.
