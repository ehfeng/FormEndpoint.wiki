Credentials are user-level auth tokens.
Destination are destinations. Some are associated with credentials.

GoogleSheet
- Credential: OAuth token
- Destination: Specific sheet

Postgres
- Credential: Database
- Destination: Table

Webhook
- Credential: Nothing
- Destination: URL

Slack
- Credential: OAuth
- Destination: Channel

```
User
∟ Post (optionally associated with Form)
∟ Endpoint
  ∟ EndpointValidation
  ∟ Destination (refers to a Destination)
∟ GoogleSheet(Credential)
∟ Email(Credential)
∟ Webhook(Credential)
∟ Database(Credential)
```

```
Event (i.e. successful delivery)
- created (datetime)
- type (str): "successful delivery"
- actor_id (int): <Post.id>
- data (JSON) {"destination", "status_code"}
```