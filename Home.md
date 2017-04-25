## Classes

<dl>
<dt><a href="#T3Service">T3Service</a></dt>
<dd><p>Authentication module for the T3 speech services.</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#onSuccess">onSuccess</a> : <code>function</code></dt>
<dd><p>Function called on successful authentication attempts.</p>
</dd>
<dt><a href="#onError">onError</a> : <code>function</code></dt>
<dd><p>Function called on failed authentication attempts.</p>
</dd>
</dl>

<a name="T3Service"></a>

## T3Service
Authentication module for the T3 speech services.

**Kind**: global class  

* [T3Service](#T3Service)
    * [new T3Service(config)](#new_T3Service_new)
    * [.isAuthenticated](#T3Service+isAuthenticated) ⇒ <code>boolean</code>
    * [.login(username, password, responseHandlers)](#T3Service+login)

<a name="new_T3Service_new"></a>

### new T3Service(config)
Constructs a T3 client with the supplied configuration.


| Param | Type | Description |
| --- | --- | --- |
| config | <code>Object</code> | Configuration for the authentication procedure. |
| config.endpoint | <code>string</code> | Full URL to the T3 auth service. |
| [config.proxy] | <code>string</code> | Optional proxy endpoint. |
| config.customer | <code>string</code> | Identifier of the customer/tenant. |
| config.app | <code>string</code> | Identifier of the calling application. |
| config.secret | <code>string</code> | The shared secret to use during authentication. |
| [config.verbose] | <code>boolean</code> | Whether to output detailed logging to stderr. |

<a name="T3Service+isAuthenticated"></a>

### t3Service.isAuthenticated ⇒ <code>boolean</code>
Gets whether a successful login has taken place.

**Kind**: instance property of [<code>T3Service</code>](#T3Service)  
**Returns**: <code>boolean</code> - Whether the client has a valid T3 token.  
**Todo**

- [ ] Check token expiration.

<a name="T3Service+login"></a>

### t3Service.login(username, password, responseHandlers)
Attempts the authentication procedure.

**Kind**: instance method of [<code>T3Service</code>](#T3Service)  

| Param | Type | Description |
| --- | --- | --- |
| username | <code>string</code> | A string containing the username to authenticate. |
| password | <code>string</code> | A string containing the user's password. |
| responseHandlers | <code>Object</code> | An object that contains callbacks for authentication results. |
| responseHandlers.onSuccess | [<code>onSuccess</code>](#onSuccess) | Function to call if authentication is successful. |
| responseHandlers.onError | [<code>onError</code>](#onError) | Function to call in case of error. |

<a name="onSuccess"></a>

## onSuccess : <code>function</code>
Function called on successful authentication attempts.

**Kind**: global typedef  

| Param | Type | Description |
| --- | --- | --- |
| response | <code>Object</code> | An object created from the body of the successful response. |
| response.Value | <code>string</code> | The authenticated user's username. |
| response.AdditionalValues | <code>Array</code> | An array of arbitrary key-value pairs. |
| response.FirstName | <code>string</code> | The user's first name, if available. |
| response.LastName | <code>string</code> | The user's last name, if available. |
| response.Phone | <code>string</code> | The user's phone number, if available. |
| response.Created | <code>string</code> | The time at which this token was created. |
| response.UserData | <code>string</code> | An identifier for this user (eg. an email address). |
| response.T3Token | <code>string</code> | The authentication token to use for other T3 services. |

<a name="onError"></a>

## onError : <code>function</code>
Function called on failed authentication attempts.

**Kind**: global typedef  

| Param | Type | Description |
| --- | --- | --- |
| error | <code>Object</code> | An Error object containing information about the failure. |

