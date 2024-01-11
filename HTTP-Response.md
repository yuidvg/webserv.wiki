# Format
```
HTTP-Resoponse = status-line CRLF
                   *( field-line CRLF )
                   CRLF
                   [ message-body ]
status-line = HTTP-version SP status-code SP
field-line = field-name ":" OWS field-value OWS
field-name = token
token = 1*tchar
tchar = "!" / "#" / "$" / "%" / "&" / "'" / "*"
         / "+" / "-" / "." / "^" / "_" / "`" / "|" / "~"
         / DIGIT / ALPHA; any VCHAR, except delimiters
status-code = 3DIGIT
```
`status-code` is in range of 100 to 599, inclusive.
## field-name
[Host](https://datatracker.ietf.org/doc/html/rfc9110#field.host) and [Connection](https://datatracker.ietf.org/doc/html/rfc9110#field.connection) fields ought to be recognized by all HTTP implementations
## field-value
Field values containing CR, LF, or NUL characters are invalid and dangerous, due to the varying ways that implementations might parse and interpret those characters; a recipient of CR, LF, or NUL within a field value MUST either reject the message or replace each of those characters with SP before further processing or forwarding of that message. Field values containing other CTL characters are also invalid.

# Content
Request Method | Response content is a representation of:
-- | --
GET | the target resource
POST | the status of, or results obtained from, the action
DELETE | the status of the action

## Headers
### Content-Type
The "Content-Type" header field indicates the media type of the associated representation: either the representation enclosed in the message content or the [selected representation](https://datatracker.ietf.org/doc/html/rfc9110#selected.representation), as determined by the message semantics.<br><br>
Expression
```
Content-Type = media-type
media-type = type "/" subtype parameters
type = token
subtype = token
```
Example: `Content-Type: text/html; charset=ISO-8859-4`

### Location
Required when 3xx status. Indicates the url to redirect.
Expression: `Location = URI-reference`<br>
Example: `Location: http://www.example.net/index.html`

### Allow
Required when [405 (Method Not Allowed)](https://datatracker.ietf.org/doc/html/rfc9110#status.405) status. Indicates the methods allowed.<br>
Expression: `Allow = #method`<br>
Example: `Allow: GET, POST, DELETE`