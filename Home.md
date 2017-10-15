Credentials are user-level auth tokens.
Destination are destinations. Some are associated with credentials.

GoogleSheet
- Destination: OAuth token
- EndpointDestination: Specific sheet

Postgres
- Destination: Database
- EndpointDestination: Table

Webhook
- Destination: Nothing
- EndpointDestination: URL

Slack
- Destination: OAuth
- EndpointDestination: Channel

```
User
∟ Post (optionally associated with Form)
∟ Endpoint
  ∟ EndpointValidation
  ∟ EndpointDestination (refers to a Destination)
∟ GoogleSheet(Destination)
∟ Email(Destination)
∟ Webhook(Destination)
∟ Database(Destination)
```

```
Event (i.e. successful delivery)
- created (datetime)
- type (str): "successful delivery"
- actor_id (int): <Post.id>
- data (JSON) {"destination", "status_code"}
```