# Application Programming Interface

<details> <summary><strong>Document Metadata</strong></summary> <br>

<strong>Category</strong>: Development & Integration<br>
<strong>Audience</strong>: Developers, System Integrators<br>
<strong>Difficulty</strong>: Intermediate<br>
<strong>Time Required</strong>: 1–2 hours (initial setup)<br>
<strong>Prerequisites</strong>: <a href="https://docs.connexcs.com/getting-started/">Getting Started</a>, <a href="https://docs.connexcs.com/ide/">Developer knowledge</a><br>
<strong>Related Topics</strong>: <a href="https://docs.connexcs.com/ide/">IDE</a>, <a href="https://docs.connexcs.com/setup/integrations/api/">API Integration</a>, <a href="https://docs.connexcs.com/setup/integrations/opaque-tokens/">Opaque Tokens</a><br>
<strong>Next Steps</strong>: <a href="https://docs.connexcs.com/setup/integrations/api/">API Integration Setup</a>, <a href="https://docs.connexcs.com/apps/introduction/">Apps Platform</a><br>

</details>

An **API (Application Programming Interface)** allows for more intricate control over your system. It's either through customization or the use of third-party applications.

ConnexCS has two distinct APIs. Each is accessible through a different URL, but both follow the same specifications.

The API is **Restful JSON** accessible over HTTPS. It makes distinctions about `GET`, `POST`, `PUT` and `DELETE` and follows **CRUD** (CREATE, READ, UPDATE, and DELETE).

 Requests take advantage of request variables, while _JSON Documents_ may sometimes post where they require a more complex request.

 A _JSON Document_ will always be returned and HTTPS Layer handles the errors.

## Switch Administration

The switch API provides **full administrative capabilities**.

This means that every function accomplished through our web interface is available through our API.

You can find API Specification here: <https://api-docs.connexcs.com/>

## Customer Administration

The API lets you perform customer-facing operations like communicating with the switch, information about current balances, and managing Call Detail Records (CDRs).  

You can find the specifications for the customer-facing API operations here: <https://portal.test.connexcs.com/api/docs/>

Each Customer Portal also serves this documentation on its own domain, at `https://<portal-domain>/api/docs`.

### Authentication

The Customer Portal API uses [**Opaque Tokens**](https://docs.connexcs.com/setup/integrations/opaque-tokens/). Customers create a token in the Customer Portal and send it in the `Authorization` header of each request:

```http
Authorization: Bearer <opaque-token>
```

!!! warning "Basic Auth is no longer supported"
    The Customer Portal API no longer accepts Basic Auth (a username and password sent with each request). Update any integration that still uses it to send an opaque token instead.

    This only affects API requests. Customers can still log in to the Customer Portal with their username and password.

To view supported integrations, go to [**API Integrations**](https://docs.connexcs.com/setup/integrations/api/).
