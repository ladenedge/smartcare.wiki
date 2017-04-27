## Classes

<dl>
<dt><a href="#SmartCare">SmartCare</a></dt>
<dd><p>Authentication module for the T3 speech services.</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#AuthToken">AuthToken</a> : <code>Object</code></dt>
<dd><p>Result of a successful login command.</p>
</dd>
<dt><a href="#Action">Action</a> : <code>Object</code></dt>
<dd><p>Result of a successful search command.</p>
</dd>
<dt><a href="#onSuccess">onSuccess</a> : <code>function</code></dt>
<dd><p>Function called on successful authentication attempts.</p>
</dd>
<dt><a href="#onError">onError</a> : <code>function</code></dt>
<dd><p>Function called on failed authentication attempts.</p>
</dd>
</dl>

<a name="SmartCare"></a>

## SmartCare
Authentication module for the T3 speech services.

**Kind**: global class  

* [SmartCare](#SmartCare)
    * [new SmartCare(config)](#new_SmartCare_new)
    * [.isAuthenticated](#SmartCare+isAuthenticated) ⇒ <code>boolean</code>
    * [.hasActions](#SmartCare+hasActions) ⇒ <code>boolean</code>
    * [.login(username, password, responseHandlers)](#SmartCare+login)
    * [.refreshTouchmap(responseHandlers)](#SmartCare+refreshTouchmap)
    * [.search(query, responseHandlers)](#SmartCare+search)
    * [.getAccount(responseHandlers)](#SmartCare+getAccount)
    * [.getStatements(count, pdfs, responseHandlers)](#SmartCare+getStatements)

<a name="new_SmartCare_new"></a>

### new SmartCare(config)
Constructs a SmartCare client with the supplied configuration.


| Param | Type | Description |
| --- | --- | --- |
| config | <code>Object</code> | Configuration for the module. |
| config.endpoints | <code>Object</code> | Set of endpoints for individual SmartCare services.  Only those endpoints that will be used are required. |
| [config.endpoints.login] | <code>string</code> | Full endpoint for the authentication service. |
| [config.endpoints.search] | <code>string</code> | Full endpoint for the T3 search service. |
| [config.endpoints.account] | <code>string</code> | Full endpoint for the account and billing service. |
| [config.endpoints.proxy] | <code>string</code> | Optional proxy endpoint. |
| config.customer | <code>string</code> | Identifier of the customer/tenant. |
| config.app | <code>string</code> | Identifier of the calling application. |
| config.secret | <code>string</code> | The shared secret to use during authentication. |
| [config.platform] | <code>string</code> | The platform on which the application is running. (Eg. 'Web', 'DesktopWeb'.) |
| [config.name] | <code>string</code> | A name or identifier for the calling application. |
| [config.verbose] | <code>boolean</code> | Whether to output detailed logging to stderr. |

<a name="SmartCare+isAuthenticated"></a>

### smartCare.isAuthenticated ⇒ <code>boolean</code>
Gets whether a successful login has taken place.

**Kind**: instance property of [<code>SmartCare</code>](#SmartCare)  
**Returns**: <code>boolean</code> - Whether the client has a valid T3 token.  
**Todo**

- [ ] Check token expiration.

<a name="SmartCare+hasActions"></a>

### smartCare.hasActions ⇒ <code>boolean</code>
Gets whether the action/menu map is cached and current.

**Kind**: instance property of [<code>SmartCare</code>](#SmartCare)  
**Returns**: <code>boolean</code> - Whether the client has a valid T3 touchmap.  
**Todo**

- [ ] Check map expiration.

<a name="SmartCare+login"></a>

### smartCare.login(username, password, responseHandlers)
Attempts the authentication procedure.

**Kind**: instance method of [<code>SmartCare</code>](#SmartCare)  

| Param | Type | Description |
| --- | --- | --- |
| username | <code>string</code> | A string containing the username to authenticate. |
| password | <code>string</code> | A string containing the user's password. |
| responseHandlers | <code>Object</code> | An object that contains callbacks for authentication results. |
| responseHandlers.onSuccess | [<code>onSuccess</code>](#onSuccess) | Function to call if authentication is successful. |
| responseHandlers.onError | [<code>onError</code>](#onError) | Function to call in case of error. |

<a name="SmartCare+refreshTouchmap"></a>

### smartCare.refreshTouchmap(responseHandlers)
Updates the menu items and actions database (ie. the "touchmap").

**Kind**: instance method of [<code>SmartCare</code>](#SmartCare)  

| Param | Type | Description |
| --- | --- | --- |
| responseHandlers | <code>Object</code> | An object that contains callbacks for search results. |
| responseHandlers.onSuccess | [<code>onSuccess</code>](#onSuccess) | Function to call if the refresh is successful. |
| responseHandlers.onError | [<code>onError</code>](#onError) | Function to call in case of error. |

<a name="SmartCare+search"></a>

### smartCare.search(query, responseHandlers)
Searches for actions related to a query by a user.

**Kind**: instance method of [<code>SmartCare</code>](#SmartCare)  

| Param | Type | Description |
| --- | --- | --- |
| query | <code>string</code> | User's search query. |
| responseHandlers | <code>Object</code> | An object that contains callbacks for search results. |
| responseHandlers.onSuccess | [<code>onSuccess</code>](#onSuccess) | Function to call if the search is successful. |
| responseHandlers.onError | [<code>onError</code>](#onError) | Function to call in case of error. |

<a name="SmartCare+getAccount"></a>

### smartCare.getAccount(responseHandlers)
Retrieves an authenticated user's account information.

**Kind**: instance method of [<code>SmartCare</code>](#SmartCare)  

| Param | Type | Description |
| --- | --- | --- |
| responseHandlers | <code>Object</code> | An object that contains callbacks for account results. |
| responseHandlers.onSuccess | [<code>onSuccess</code>](#onSuccess) | Function to call if the lookup is successful. |
| responseHandlers.onError | [<code>onError</code>](#onError) | Function to call in case of error. |

<a name="SmartCare+getStatements"></a>

### smartCare.getStatements(count, pdfs, responseHandlers)
Retrieves an authenticated user's statements.

**Kind**: instance method of [<code>SmartCare</code>](#SmartCare)  

| Param | Type | Description |
| --- | --- | --- |
| count | <code>number</code> | The number of statements to retrieve, starting with the latest.  Must be at least 1. |
| pdfs | <code>boolean</code> | Whether to get the statements in PDF form or JSON. |
| responseHandlers | <code>Object</code> | An object that contains callbacks for statement results. |
| responseHandlers.onSuccess | [<code>onSuccess</code>](#onSuccess) | Function to call if the lookup is successful. |
| responseHandlers.onError | [<code>onError</code>](#onError) | Function to call in case of error. |

<a name="AuthToken"></a>

## AuthToken : <code>Object</code>
Result of a successful login command.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Value | <code>string</code> | The authenticated user's username. |
| AdditionalValues | <code>Array</code> | An array of arbitrary key-value pairs. |
| FirstName | <code>string</code> | The user's first name, if available. |
| LastName | <code>string</code> | The user's last name, if available. |
| Phone | <code>string</code> | The user's phone number, if available. |
| Created | <code>string</code> | The time at which this token was created. |
| UserData | <code>string</code> | An identifier for this user (eg. an email address). |
| T3Token | <code>string</code> | The authentication token to use for other T3 services. |

<a name="Action"></a>

## Action : <code>Object</code>
Result of a successful search command.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| Action | <code>string</code> | Name of the action. |
| Query | <code>string</code> | Unused. |
| Confidence | <code>number</code> | Confidence value that this action is relevant to the user. |
| Text | <code>string</code> | Original text of the user's query. |
| ConfirmationText | <code>string</code> | Confirmation text to show the user. |

<a name="onSuccess"></a>

## onSuccess : <code>function</code>
Function called on successful authentication attempts.

**Kind**: global typedef  

| Param | Type | Description |
| --- | --- | --- |
| response | [<code>AuthToken</code>](#AuthToken) \| [<code>Action</code>](#Action) \| <code>undefined</code> | An object created from the body of the successful response. |

<a name="onError"></a>

## onError : <code>function</code>
Function called on failed authentication attempts.

**Kind**: global typedef  

| Param | Type | Description |
| --- | --- | --- |
| error | <code>Object</code> | An Error object containing information about the failure. |

