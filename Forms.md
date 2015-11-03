Forms are documents which are classified and recognised by GlyphX.  So, in order to process any document a form need to be created and processed.
Forms APIs allows to create, update and delete forms programatically.
All the APIs have to be aunthenticated either using [Basic Auth](authentication#basic-auth) or [Session Auth](authentication#session-auth)

## List Forms ##
Gets all the forms belonging to the user
```
GET /forms/
```

### View Type ###
[List view](views#list-view]

### Headers ###
**For Session Auth
```
Content-Type=application/json
sessionid=<valid sessionid>
```

**For Basic Auth
```
Content-Type=application/json
```
