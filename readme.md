# CAP Workzone Minimal Setup Example

This project demonstrates the **fastest way to create a CAP application that can run inside SAP Workzone**.

The goal of this repository is to show a **minimal setup** using only a few commands and one additional UI module.

---

## How This Project Was Created

The project was created using the following steps.

### 1. Initialize a new CAP project

```bash
cds init managed-approuter-demo
```

This creates the standard CAP project structure:

```
app/
db/
srv/
```

---

### 2. Add required capabilities

```bash
cds add mta, tiny-sample, xsuaa, workzone
```

This command adds the following components to the project:

- **MTA configuration** for SAP BTP deployment
- **Tiny sample data model**
- **XSUAA authentication**
- **Workzone integration**
- **Managed Approuter configuration**

---

### 3. Add a Fiori UI module

After creating the CAP project, a **Fiori application** was added using the following option in SAP Business Application Studio / VS Code:

```
Create MTA Module → Fiori Application
```

This generates a UI module inside the `app/` folder and connects it to the CAP service.

---

## Result

With only these steps the project contains:

- CAP backend service
- Managed Approuter
- XSUAA authentication
- SAP Workzone integration
- Fiori UI module
- MTA deployment configuration

---

## Run Locally

```bash
cds watch
```

---

## Deployment

The application can be deployed directly to SAP BTP using:

```bash
cds up
```

`cds up` automatically performs the following steps:

- Builds the CAP project
- Generates the MTA archive
- Deploys the application to SAP BTP
- Creates the required service instances (such as XSUAA)

This provides the fastest way to deploy the application without manually running `mbt build` and `cf deploy`.

## Purpose

Many examples of **CAP + Workzone** setups are quite complex.  
This repository focuses on a **minimal reproducible example** that can be created in only a few steps.