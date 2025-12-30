## Summary

Class representing the mail account definition for the Zugferd MailReader

## Methods

### __construct

#### Summary

_Constructor_

#### Signature

```php
public function __construct(): void
{
}

```

### getIdentifier

#### Summary

_Returns the account identifier_

#### Signature

```php
public function getIdentifier(): string
{
}

```

#### Returns

Returns a value of type __string__

### setIdentifier

#### Summary

_Sets the account identifier_

#### Signature

```php
public function setIdentifier(string $identifier = ''): \ZugferdMailAccount
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| identifier | string | :x: |

#### Returns

Returns a value of type __\ZugferdMailAccount__

### getHost

#### Summary

_Returns the account's host_

#### Signature

```php
public function getHost(): string
{
}

```

#### Returns

Returns a value of type __string__

### setHost

#### Summary

_Sets the account's host_

#### Signature

```php
public function setHost(string $host): \ZugferdMailAccount
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| host | string | :x: |

#### Returns

Returns a value of type __\ZugferdMailAccount__

### getPort

#### Summary

_Returns the account's port_

#### Signature

```php
public function getPort(): int
{
}

```

#### Returns

Returns a value of type __int__

### setPort

#### Summary

_Sets the account's port_

#### Signature

```php
public function setPort(int $port): \ZugferdMailAccount
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| port | int | :x: |

#### Returns

Returns a value of type __\ZugferdMailAccount__

### getProtocol

#### Summary

_Returns the protocol to use_

#### Signature

```php
public function getProtocol(): string
{
}

```

#### Returns

Returns a value of type __string__

### setProtocol

#### Summary

_Sets the protocol to use_

#### Signature

```php
public function setProtocol(string $protocol): \ZugferdMailAccount
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| protocol | string | :x: |

#### Returns

Returns a value of type __\ZugferdMailAccount__

### getEncryption

#### Summary

_Returns the encryption to use_

#### Signature

```php
public function getEncryption(): string|bool
{
}

```

#### Returns

Returns a value of type __string|bool__

### setEncryption

#### Summary

_Set the encryption to use_

#### Signature

```php
public function setEncryption(mixed $encryption): \ZugferdMailAccount
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| encryption | mixed | :x: |

#### Returns

Returns a value of type __\ZugferdMailAccount__

### getValidateCert

#### Summary

_Returns true if the SSL certificates should be validated, otherwise fals_

#### Signature

```php
public function getValidateCert(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### setValidateCert

#### Summary

_Set to true if SSL ceritificates should be validates, otherwise to fals_

#### Signature

```php
public function setValidateCert(bool $validateCert): \ZugferdMailAccount
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| validateCert | bool | :x: |

#### Returns

Returns a value of type __\ZugferdMailAccount__

### getUsername

#### Summary

_Returns the account's username_

#### Signature

```php
public function getUsername(): string
{
}

```

#### Returns

Returns a value of type __string__

### setUsername

#### Summary

_Sets the accounts user name_

#### Signature

```php
public function setUsername(string $username): \ZugferdMailAccount
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| username | string | :x: |

#### Returns

Returns a value of type __\ZugferdMailAccount__

### getPassword

#### Summary

_Returns the account's password_

#### Signature

```php
public function getPassword(): string
{
}

```

#### Returns

Returns a value of type __string__

### setPassword

#### Summary

_Sets the account's password_

#### Signature

```php
public function setPassword(string $password): \ZugferdMailAccount
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| password | string | :x: |

#### Returns

Returns a value of type __\ZugferdMailAccount__

### getAuthentication

#### Summary

_Returns the authentication method_

#### Signature

```php
public function getAuthentication(): string|null
{
}

```

#### Returns

Returns a value of type __string|null__

### setAuthentication

#### Summary

_Sets the account's authentication methid_

#### Signature

```php
public function setAuthentication(?string $authentication): \ZugferdMailAccount
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| authentication | string | :heavy_check_mark: |

#### Returns

Returns a value of type __\ZugferdMailAccount__

### getTimeout

#### Summary

_Returns the account's timeout_

#### Signature

```php
public function getTimeout(): int
{
}

```

#### Returns

Returns a value of type __int__

### setTimeout

#### Summary

_Sets the account's timeout_

#### Signature

```php
public function setTimeout(int $timeout): \ZugferdMailAccount
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| timeout | int | :x: |

#### Returns

Returns a value of type __\ZugferdMailAccount__

### getFoldersTowatch

#### Summary

_Returns folders to watch for_

#### Signature

```php
public function getFoldersTowatch(): array
{
}

```

#### Returns

Returns a value of type __string[]__

### setFoldersToWatch

#### Summary

_Sets folders to watch for_

#### Signature

```php
public function setFoldersToWatch(array $folders): \ZugferdMailAccount
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| folders | array | :x: |

#### Returns

Returns a value of type __\ZugferdMailAccount__

### addFolderToWatch

#### Summary

_Add a folder to watch_

#### Signature

```php
public function addFolderToWatch(string $folderPath): \ZugferdMailAccount
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| folderPath | string | :x: |

#### Returns

Returns a value of type __\ZugferdMailAccount__

### getMimeTypesToWatch

#### Summary

_Returns a list of attachment mimetypes to watch_

#### Signature

```php
public function getMimeTypesToWatch(): array
{
}

```

#### Returns

Returns a value of type __string[]__

### setMimeTypesToWatch

#### Summary

_Sets a list of attachment mimetypes to watch_

#### Signature

```php
public function setMimeTypesToWatch(array $mimeTypesToWatch): \ZugferdMailAccount
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| mimeTypesToWatch | array | :x: |

#### Returns

Returns a value of type __\ZugferdMailAccount__

### addMimeTypeToWatch

#### Summary

_Add a mimetype to watch_

#### Signature

```php
public function addMimeTypeToWatch(string $mimeTypesToWatch): \ZugferdMailAccount
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| mimeTypesToWatch | string | :x: |

#### Returns

Returns a value of type __\ZugferdMailAccount__

### getHandlers

#### Summary

_Returns a list of handlers when a document was found_

#### Signature

```php
public function getHandlers(): array
{
}

```

#### Returns

Returns a value of type __\ZugferdMailHandlerAbstract[]__

### getCallbacks

#### Summary

_Returns a list of callbacks when a document was found_

#### Signature

```php
public function getCallbacks(): array
{
}

```

#### Returns

Returns a value of type __callable[]__

### getHandlersNoDocumentFound

#### Summary

_Returns a list of handlers which are called in case when no documents were found_

#### Signature

```php
public function getHandlersNoDocumentFound(): array
{
}

```

#### Returns

Returns a value of type __\ZugferdMailHandlerAbstract[]__

### getCallbacksNoDocumentFound

#### Summary

_Returns a list of callbacks which are called in case when no documents were found_

#### Signature

```php
public function getCallbacksNoDocumentFound(): array
{
}

```

#### Returns

Returns a value of type __callable[]__

### setHandlers

#### Summary

_Sets multiuple handlers to run when a document was found_

#### Signature

```php
public function setHandlers(array $handlers): \ZugferdMailAccount
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| handlers | array | :x: |

#### Returns

Returns a value of type __\ZugferdMailAccount__

### setCallbacks

#### Summary

_Sets multiple callbacks to run when a document was found_

#### Signature

```php
public function setCallbacks(array $callbacks): \ZugferdMailAccount
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| callbacks | array | :x: |

#### Returns

Returns a value of type __\ZugferdMailAccount__

### addHandler

#### Summary

_Addd a handler to call when a document was found_

#### Signature

```php
public function addHandler(?horstoeko\zugferdmail\handlers\ZugferdMailHandlerAbstract $handler): \ZugferdMailAccount
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| handler | horstoeko\zugferdmail\handlers\ZugferdMailHandlerAbstract | :heavy_check_mark: |

#### Returns

Returns a value of type __\ZugferdMailAccount__

### addCallback

#### Summary

_Add a callback to call when a docuemnt was found_

#### Signature

```php
public function addCallback(callable $callback): \ZugferdMailAccount
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| callback | callable | :x: |

#### Returns

Returns a value of type __\ZugferdMailAccount__

### setHandlersNoDocumentFound

#### Summary

_Sets multiuple handlers which are called in the case when no documents were found_

#### Signature

```php
public function setHandlersNoDocumentFound(array $handlers): \ZugferdMailAccount
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| handlers | array | :x: |

#### Returns

Returns a value of type __\ZugferdMailAccount__

### setCallbacksNoDocumentFound

#### Summary

_Sets multiple callbacks which are called in the case when no documents were found_

#### Signature

```php
public function setCallbacksNoDocumentFound(array $callbacks): \ZugferdMailAccount
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| callbacks | array | :x: |

#### Returns

Returns a value of type __\ZugferdMailAccount__

### addHandlerNoDocumentFound

#### Summary

_Addd a handler to call in the case when no documents were found_

#### Signature

```php
public function addHandlerNoDocumentFound(
  ?horstoeko\zugferdmail\handlers\ZugferdMailHandlerAbstract $handler,
): \ZugferdMailAccount
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| handler | horstoeko\zugferdmail\handlers\ZugferdMailHandlerAbstract | :heavy_check_mark: |

#### Returns

Returns a value of type __\ZugferdMailAccount__

### addCallbackNoDocumentFound

#### Summary

_Add a callback to call in the case when no documents were found_

#### Signature

```php
public function addCallbackNoDocumentFound(callable $callback): \ZugferdMailAccount
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| callback | callable | :x: |

#### Returns

Returns a value of type __\ZugferdMailAccount__

### getUnseenMessagesOnlyEnabled

#### Summary

_Returns true if only unssen messages are visible, otherwise false_

#### Signature

```php
public function getUnseenMessagesOnlyEnabled(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### setUnseenMessagesOnlyEnabled

#### Summary

_Activate or deactivate the filter for only unseen messages_

#### Signature

```php
public function setUnseenMessagesOnlyEnabled(bool $unseenMessagesOnly): \ZugferdMailAccount
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| unseenMessagesOnly | bool | :x: |

#### Returns

Returns a value of type __\ZugferdMailAccount__

### activateUnseenMessagesOnly

#### Summary

_Activate the filtering only of unseen messages_

#### Signature

```php
public function activateUnseenMessagesOnly(): \ZugferdMailAccount
{
}

```

#### Returns

Returns a value of type __\ZugferdMailAccount__

### deactivateUnseenMessagesOnly

#### Summary

_Deactivate the filtering only of unseen messages_

#### Signature

```php
public function deactivateUnseenMessagesOnly(): \ZugferdMailAccount
{
}

```

#### Returns

Returns a value of type __\ZugferdMailAccount__

### getAccountDefinition

#### Summary

_Returns the account definitoon_

#### Signature

```php
public function getAccountDefinition(): array
{
}

```

#### Returns

Returns a value of type __array__
