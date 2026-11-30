# Java example

Java 11+, standard library only (`java Client.java` runs it without a build step).

```sh
export AVATARLOOKUP_API_KEY=YOUR_API_KEY
MODE=image java Client.java
```

`MODE` is one of `image`. Optional environment variables: SERVICE_TYPE, IDENTIFIER, IDENTIFIERS, FILE, COUNTRY, TASK_ID, API_BASE_URL.
Keep the key on a trusted server and never commit it.
