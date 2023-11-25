# Platform Architecture Design

## Stakeholders
In the architecture of the enterprise platform, three key stakeholders play distinct roles: the customer, the customer agent, and the custodian.

### Customer
The customer interacts with the platform through a dedicated web portal, offering a suite of functionalities that enhance user experience:

Place an Order: Facilitates the initiation of new service requests.
Track Order Status: Provides real-time updates on the status of placed orders.
View Delivered Documents: Allows access to previously delivered documents.
View Order History: Offers a comprehensive overview of past orders.

### Customer Agent
The customer agent engages with the system through an agent web portal, designed to streamline their workflow with features including, but not limited to:

Get Next Work Item: Efficiently manages and prioritizes tasks.
Contact Custodian: Facilitates seamless communication with custodians.
Log Call: Records and archives customer interactions.
Log Note: Documents important notes related to customer interactions.
View Documents: Accesses relevant documents required for customer interactions.
Publish Documents: Disseminates critical documents to customers.

### Custodian
The custodian interacts with the platform via a dedicated portal equipped with features tailored to their responsibilities:

Receive Notifications: Receives timely notifications through email and/or SMS.
Deliver Documents: Manages the secure delivery of documents to customers.

This architectural design delineates the roles and responsibilities of each stakeholder, contributing to a comprehensive understanding of the enterprise platform's functionality and interaction points. As this document resides in the "enterprise-platform" repository, it serves as a vital reference for architects and developers involved in the ongoing evolution and maintenance of the platform.

```mermaid
%% Context Diagram
graph TD
  subgraph Customer
    A[Customer Web Portal]
  end

  subgraph CustomerAgent
    B[Agent Web Portal]
  end

  subgraph Custodian
    C[Custodian Portal]
  end

  A -->|Interacts with| B
  B -->|Interacts with| C
```mermaid
%% Containers Diagram
graph TD
  subgraph Customer
    A[Customer Web Portal]
  end

  subgraph CustomerAgent
    B[Agent Web Portal]
  end

  subgraph Custodian
    C[Custodian Portal]
  end

  subgraph Platform
    D[APIs and Services]
  end

  A -->|Sends Requests to| D
  B -->|Interacts with| D
  C -->|Interacts with| D
%% Components Diagram
```mermaid
graph TD
  subgraph Customer
    A[Customer Web Portal]
  end

  subgraph CustomerAgent
    B[Agent Web Portal]
  end

  subgraph Custodian
    C[Custodian Portal]
  end

  subgraph Platform
    D[Order Management]
    E[Document Management]
    F[Communication Services]
  end

  A -->|Initiates| D
  A -->|Views Status and History| D
  A -->|Views Documents| E

  B -->|Manages Work Items| D
  B -->|Logs Calls and Notes| F
  B -->|Views and Publishes Documents| E

  C -->|Receives Notifications| F
  C -->|Manages Document Delivery| E
%% Code Diagram (Not detailed in this example)
```mermaid
graph TD
  subgraph Platform
    A[Order Management Code]
    B[Document Management Code]
    C[Communication Services Code]
  end
