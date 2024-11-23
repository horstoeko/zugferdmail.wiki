## Summary

Class representing the mail account definition for the Zugferd MailReader

## Methods

### __construct

#### Summary

_Constructor_

#### Signature

```php
public function __construct(): \ZugferdMailAccount;

```

### getIdentifier

#### Summary

_Returns the account identifier_

#### Signature

```php
public function getIdentifier(): \ZugferdMailAccount;

```

### setIdentifier

#### Summary

_Sets the account identifier_

#### Signature

```php
public function setIdentifier(string $identifier = ''): \ZugferdMailAccount;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| identifier | string | :x: |

### getHost

#### Summary

_Returns the account's host_

#### Signature

```php
public function getHost(): \ZugferdMailAccount;

```

### setHost

#### Summary

_Sets the account's host_

#### Signature

```php
public function setHost(string $host): \ZugferdMailAccount;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| host | string | :x: |

### getPort

#### Summary

_Returns the account's port_

#### Signature

```php
public function getPort(): \ZugferdMailAccount;

```

### setPort

#### Summary

_Sets the account's port_

#### Signature

```php
public function setPort(int $port): \ZugferdMailAccount;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| port | int | :x: |

### getProtocol

#### Summary

_Returns the protocol to use_

#### Signature

```php
public function getProtocol(): \ZugferdMailAccount;

```

### setProtocol

#### Summary

_Sets the protocol to use_

#### Signature

```php
public function setProtocol(string $protocol): \ZugferdMailAccount;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| protocol | string | :x: |

### getEncryption

#### Summary

_Returns the encryption to use_

#### Signature

```php
public function getEncryption(): \ZugferdMailAccount;

```

### setEncryption

#### Summary

_Set the encryption to use_

#### Signature

```php
public function setEncryption(mixed $encryption): \ZugferdMailAccount;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| encryption | mixed | :x: |

### getValidateCert

#### Summary

_Returns true if the SSL certificates should be validated, otherwise fals_

#### Signature

```php
public function getValidateCert(): \ZugferdMailAccount;

```

### setValidateCert

#### Summary

_Set to true if SSL ceritificates should be validates, otherwise to fals_

#### Signature

```php
public function setValidateCert(bool $validateCert): \ZugferdMailAccount;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| validateCert | bool | :x: |

### getUsername

#### Summary

_Returns the account's username_

#### Signature

```php
public function getUsername(): \ZugferdMailAccount;

```

### setUsername

#### Summary

_Sets the accounts user name_

#### Signature

```php
public function setUsername(string $username): \ZugferdMailAccount;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| username | string | :x: |

### getPassword

#### Summary

_Returns the account's password_

#### Signature

```php
public function getPassword(): \ZugferdMailAccount;

```

### setPassword

#### Summary

_Sets the account's password_

#### Signature

```php
public function setPassword(string $password): \ZugferdMailAccount;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| password | string | :x: |

### getAuthentication

#### Summary

_Returns the authentication method_

#### Signature

```php
public function getAuthentication(): \ZugferdMailAccount;

```

### setAuthentication

#### Summary

_Sets the account's authentication methid_

#### Signature

```php
public function setAuthentication(?string $authentication): \ZugferdMailAccount;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| authentication | string | :heavy_check_mark: |

### getTimeout

#### Summary

_Returns the account's timeout_

#### Signature

```php
public function getTimeout(): \ZugferdMailAccount;

```

### setTimeout

#### Summary

_Sets the account's timeout_

#### Signature

```php
public function setTimeout(int $timeout): \ZugferdMailAccount;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| timeout | int | :x: |

### getFoldersTowatch

#### Summary

_Returns folders to watch for_

#### Signature

```php
public function getFoldersTowatch(): \ZugferdMailAccount;

```

### setFoldersToWatch

#### Summary

_Sets folders to watch for_

#### Signature

```php
public function setFoldersToWatch(array $folders): \ZugferdMailAccount;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| folders | array | :x: |

### addFolderToWatch

#### Summary

_Add a folder to watch_

#### Signature

```php
public function addFolderToWatch(string $folderPath): \ZugferdMailAccount;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| folderPath | string | :x: |

### getMimeTypesToWatch

#### Summary

_Returns a list of attachment mimetypes to watch_

#### Signature

```php
public function getMimeTypesToWatch(): \ZugferdMailAccount;

```

### setMimeTypesToWatch

#### Summary

_Sets a list of attachment mimetypes to watch_

#### Signature

```php
public function setMimeTypesToWatch(array $mimeTypesToWatch): \ZugferdMailAccount;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| mimeTypesToWatch | array | :x: |

### addMimeTypeToWatch

#### Summary

_Add a mimetype to watch_

#### Signature

```php
public function addMimeTypeToWatch(string $mimeTypesToWatch): \ZugferdMailAccount;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| mimeTypesToWatch | string | :x: |

### getHandlers

#### Summary

_Returns a list of handlers when a document was found_

#### Signature

```php
public function getHandlers(): \ZugferdMailAccount;

```

### getCallbacks

#### Summary

_Returns a list of callbacks when a document was found_

#### Signature

```php
public function getCallbacks(): \ZugferdMailAccount;

```

### setHandlers

#### Summary

_Sets multiuple handlers to run when a document was found_

#### Signature

```php
public function setHandlers(array $handlers): \ZugferdMailAccount;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| handlers | array | :x: |

### setCallbacks

#### Summary

_Sets multiple callbacks to run when a document was found_

#### Signature

```php
public function setCallbacks(array $callbacks): \ZugferdMailAccount;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| callbacks | array | :x: |

### addHandler

#### Summary

_Addd a handler to call when a document was found_

#### Signature

```php
public function addHandler(?horstoeko\zugferdmail\handlers\ZugferdMailHandlerAbstract $handler): \ZugferdMailAccount;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| handler | horstoeko\zugferdmail\handlers\ZugferdMailHandlerAbstract | :heavy_check_mark: |

### addCallback

#### Summary

_Add a callback to call when a docuemnt was found_

#### Signature

```php
public function addCallback(callable $callback): \ZugferdMailAccount;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| callback | callable | :x: |

### getUnseenMessagesOnlyEnabled

#### Summary

_Returns true if only unssen messages are visible, otherwise false_

#### Signature

```php
public function getUnseenMessagesOnlyEnabled(): \ZugferdMailAccount;

```

### setUnseenMessagesOnlyEnabled

#### Summary

_Activate or deactivate the filter for only unseen messages_

#### Signature

```php
public function setUnseenMessagesOnlyEnabled(bool $unseenMessagesOnly): \ZugferdMailAccount;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| unseenMessagesOnly | bool | :x: |

### activateUnseenMessagesOnly

#### Summary

_Activate the filtering only of unseen messages_

#### Signature

```php
public function activateUnseenMessagesOnly(): \ZugferdMailAccount;

```

### deactivateUnseenMessagesOnly

#### Summary

_Deactivate the filtering only of unseen messages_

#### Signature

```php
public function deactivateUnseenMessagesOnly(): \ZugferdMailAccount;

```

### getAccountDefinition

#### Summary

_Returns the account definitoon_

#### Signature

```php
public function getAccountDefinition(): \ZugferdMailAccount;

```
