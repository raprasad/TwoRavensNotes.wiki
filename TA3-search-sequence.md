# ta3-main 
 
### API endpoint
 
1. Register flask url
    - /ta3_search/register-listener
        - GET with `web_url` and optional `name`
 
# Flask app

- Standalone python file
- Prints feedback to the Terminal for use by evaluators

### API endpoints

1. `/message`
   - POST with a `message` key
   - POST['messsage'] value is printed to the screen
1. `/exit/success`
   - POST with a `message` key
   - zero return code
   - shuts down flask app (`sys.exit(0)`)
1. `/exit/fail`
   - POST with a `message` key
   - non-zero return code
   - shuts down flask app (`sys.exit(-1)`)
