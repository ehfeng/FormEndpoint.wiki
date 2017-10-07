Model Schema

FormValidation (data types)
- key
- datatype(string)
  'boolean', 'string', 'integer', 'email', 'url', 'enum', 'multiple', 'date', 'datetime', 'file', 'range'
- options: for enum, multiple, range, file
  ['one','two']

```
User
∟ Post (optionally associated with Form)
∟ Form
  ∟ FormValidation
  ∟ FormDestination (refers to a Destination)
∟ Email(Destination)
∟ Webhook(Destination)
∟ Database(Destination)
∟ GoogleSheet(Destination)
```