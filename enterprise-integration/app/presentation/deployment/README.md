# On prem deployment
- [Introducing the deployment](#introducing-the-deployment)
- [Understanding the deployment architecture](#understanding-the-deployment-architecture)
- [Reviewing infrastructure and connectivity](#reviewing-infrastructure-and-connectivity)
- [Clarifying roles and responsibilities](#clarifying-roles-and-responsibilities)
- [Executing the deployment](#executing-the-deployment)
- [Validating the solution and handing over](#validating-the-solution-and-handing-over)

## Introducing the deployment

***How will the GFC application be deployed in the EAC environment, and what are we aiming to achieve?***

The objective of this deployment is to make the GFC application available within the EAC data centre, allowing authorised operators to securely access the application, manage flexibility data, and initiate control commands.

The proposed approach is a single-tenant deployment, hosted within the EAC infrastructure.

The application will use the existing Head-End System, or HES, infrastructure for communicating switching commands to the meters.

***Does this mean we are introducing a completely new system for meter communication?***

No. The intention is to integrate with the customer's existing HES infrastructure.

The GFC application will manage the operator-facing functionality and coordinate the control operations, while the existing HES ActiveMQ messaging infrastructure will be used to communicate with the connected systems.

This approach allows us to introduce the GFC application while making use of the existing communication infrastructure.

## Understanding the deployment architecture

***Can you walk us through the proposed architecture and explain how the different components interact?***

Let's look at the deployment architecture.

The solution is divided across two virtual machines hosted within the EAC data centre.

The first virtual machine hosts the GFC application. This is the application layer through which operators access the system using a browser.

The second virtual machine hosts the application database, PostgreSQL 16, where the application data is stored.

Operators access the GFC application through the customer-provided URL. The application is exposed through the customer's reverse proxy.

Once an operator signs in, the application provides access to the functionality and data permitted for that user.

The GFC application communicates with the database to retrieve and store application information.

When an operator initiates a switching command, the application forwards the command to the customer's existing HES ActiveMQ infrastructure.

***Why are we separating the application and database across two virtual machines?***

The proposed architecture separates the application layer from the data layer.

This gives each component its own allocated infrastructure and keeps the database independently hosted from the application services.

It also establishes a clear separation of responsibilities for installation, operation, and maintenance.

So, at a high level, operators interact with the GFC application, the application uses PostgreSQL for data storage, and switching commands are communicated through the existing HES ActiveMQ.

## Reviewing infrastructure and connectivity

***What infrastructure will EAC need to provide to support this deployment?***

The deployment requires two virtual machines.

The first is the application VM, with 8 vCPUs, 32 GB of RAM, and 100 GB of disk space. It will run Ubuntu 24.04 LTS.

The second is the data VM, with 12 vCPUs, 32 GB of RAM, and 200 GB of disk space. It will also run Ubuntu 24.04 LTS.

These are the proposed infrastructure specifications for the deployment.

***What network connectivity is required between these components?***

There are three important connectivity requirements.

First, operators must be able to access the application through the customer-provided URL and reverse proxy.

Second, the application VM must be able to communicate securely with the database VM using TLS.

Third, the application VM must be able to connect to the customer's HES ActiveMQ endpoint using the agreed TCP/SSL connectivity.

EAC will need to provide the required network paths, firewall rules, endpoints, certificates, and queue information.

***How will communication be secured?***

The application will be accessed over HTTPS through the customer-provided reverse proxy.

Communication between the application and PostgreSQL will use TLS.

The connection between the GFC application and HES ActiveMQ will use the agreed TCP/SSL configuration.

This ensures that the communication paths required by the deployment are configured for secure connectivity.

## Clarifying roles and responsibilities

***Who is responsible for providing and maintaining the infrastructure, and who manages the application?***

The responsibilities are divided between EAC and Eykon.

EAC is responsible for providing and operating the underlying infrastructure.

This includes provisioning the two virtual machines, maintaining the operating systems, managing OS patching, providing the reverse proxy, DNS and TLS certificates, and ensuring the required network connectivity to the HES ActiveMQ infrastructure.

Eykon is responsible for the GFC application deployment and its application-level configuration.

This includes installing and upgrading the GFC application, configuring the Keycloak realm and client, installing and managing PostgreSQL 16 on the data VM, and configuring the IEC 61968 connector to communicate with the customer's ActiveMQ.

***What happens if the application needs to be upgraded later?***

Eykon will provide the application upgrade packages and the associated deployment procedures.

The packages will be delivered as offline installation or upgrade packages, so the deployment process does not depend on direct internet access from the customer environment.

EAC will continue to manage the underlying infrastructure, while Eykon will manage application upgrades through the agreed process.

This gives both teams a clear ownership boundary.

## Executing the deployment

***How do we move from the initial infrastructure setup to a fully working application?***

The deployment is organised into a series of phases.

Let's walk through them in sequence.

The first phase is prerequisites.

EAC provisions the two virtual machines and prepares the required firewall rules and network connectivity. This includes connectivity from the application VM to PostgreSQL and to the HES ActiveMQ endpoint.

The second phase is package handover.

Eykon prepares and delivers the required versioned offline installation packages.

The third phase is application installation.

Eykon installs the application components and configures the connection to PostgreSQL over TLS.

The fourth phase is HES integration.

Eykon configures the application to communicate with the customer's HES ActiveMQ infrastructure. EAC and the HES team support verification of the connection, endpoint details, and queue names.

***How will we know that the application and the HES integration are working together?***

That is covered in the pilot acceptance phase.

During this phase, we validate the complete operator journey.

An operator opens the application URL and signs in.

The application verifies the user's access and provides the appropriate functionality and data.

We then initiate a switching command and verify that the command is successfully communicated through the HES ActiveMQ infrastructure towards the meters.

This is an important step because it validates not just that the application is installed, but that the end-to-end control flow is working.

## Validating the solution and handing over

***Once the pilot is successful, what needs to happen before the system is handed over?***

Following successful pilot acceptance, Eykon provides the operational documentation and handover procedures.

This includes procedures for starting and stopping the application, performing backup and restore operations, and carrying out future application upgrades.

The intention is to ensure that the teams have the necessary instructions to operate and maintain the deployed solution.

***Who takes care of the system after the deployment is complete?***

The steady-state responsibilities remain divided between EAC and Eykon.

EAC maintains the virtual machines, operating systems, OS patches, reverse proxy, and the infrastructure connectivity to HES ActiveMQ.

Eykon remains responsible for application-level maintenance and delivering future application upgrades through the agreed process.

***So, what does a successful deployment ultimately look like?***

A successful deployment means that the GFC application is installed and accessible within the EAC environment.

Authorised operators can sign in, access the application, and work with the available flexibility data.

The application can communicate securely with its database and successfully send switching commands through the customer's existing HES ActiveMQ infrastructure.

With the pilot validated and the operational procedures handed over, the solution is ready to move into the agreed steady-state operating model.

That brings us to the end of the Cyprus deployment plan.
