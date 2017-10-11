Models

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