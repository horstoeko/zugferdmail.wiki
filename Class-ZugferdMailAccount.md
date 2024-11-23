## Summary

Class representing the mail account definition for the Zugferd MailReader

## Methods

### __construct

#### Summary

_Constructor_

#### Signature

```php
public function __construct(): array;

```

### getIdentifier

#### Summary

_Returns the account identifier_

#### Signature

```php
public function getIdentifier(): array;

```

### setIdentifier

#### Summary

_Sets the account identifier_

#### Signature

```php
public function setIdentifier(string $identifier = ''): array;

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
public function getHost(): array;

```

### setHost

#### Summary

_Sets the account's host_

#### Signature

```php
public function setHost(string $host): array;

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
public function getPort(): array;

```

### setPort

#### Summary

_Sets the account's port_

#### Signature

```php
public function setPort(int $port): array;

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
public function getProtocol(): array;

```

### setProtocol

#### Summary

_Sets the protocol to use_

#### Signature

```php
public function setProtocol(string $protocol): array;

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
public function getEncryption(): array;

```

### setEncryption

#### Summary

_Set the encryption to use_

#### Signature

```php
public function setEncryption(mixed $encryption): array;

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
public function getValidateCert(): array;

```

### setValidateCert

#### Summary

_Set to true if SSL ceritificates should be validates, otherwise to fals_

#### Signature

```php
public function setValidateCert(bool $validateCert): array;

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
public function getUsername(): array;

```

### setUsername

#### Summary

_Sets the accounts user name_

#### Signature

```php
public function setUsername(string $username): array;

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
public function getPassword(): array;

```

### setPassword

#### Summary

_Sets the account's password_

#### Signature

```php
public function setPassword(string $password): array;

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
public function getAuthentication(): array;

```

### setAuthentication

#### Summary

_Sets the account's authentication methid_

#### Signature

```php
public function setAuthentication(?string $authentication): array;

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
public function getTimeout(): array;

```

### setTimeout

#### Summary

_Sets the account's timeout_

#### Signature

```php
public function setTimeout(int $timeout): array;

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
public function getFoldersTowatch(): array;

```

### setFoldersToWatch

#### Summary

_Sets folders to watch for_

#### Signature

```php
public function setFoldersToWatch(array $folders): array;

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
public function addFolderToWatch(string $folderPath): array;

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
public function getMimeTypesToWatch(): array;

```

### setMimeTypesToWatch

#### Summary

_Sets a list of attachment mimetypes to watch_

#### Signature

```php
public function setMimeTypesToWatch(array $mimeTypesToWatch): array;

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
public function addMimeTypeToWatch(string $mimeTypesToWatch): array;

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
public function getHandlers(): array;

```

### getCallbacks

#### Summary

_Returns a list of callbacks when a document was found_

#### Signature

```php
public function getCallbacks(): array;

```

### setHandlers

#### Summary

_Sets multiuple handlers to run when a document was found_

#### Signature

```php
public function setHandlers(array $handlers): array;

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
public function setCallbacks(array $callbacks): array;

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
public function addHandler(?horstoeko\zugferdmail\handlers\ZugferdMailHandlerAbstract $handler): array;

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
public function addCallback(callable $callback): array;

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
public function getUnseenMessagesOnlyEnabled(): array;

```

### setUnseenMessagesOnlyEnabled

#### Summary

_Activate or deactivate the filter for only unseen messages_

#### Signature

```php
public function setUnseenMessagesOnlyEnabled(bool $unseenMessagesOnly): array;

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
public function activateUnseenMessagesOnly(): array;

```

### deactivateUnseenMessagesOnly

#### Summary

_Deactivate the filtering only of unseen messages_

#### Signature

```php
public function deactivateUnseenMessagesOnly(): array;

```

### getAccountDefinition

#### Summary

_Returns the account definitoon_

#### Signature

```php
public function getAccountDefinition(): array;

```
