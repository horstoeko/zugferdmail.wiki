## Summary

Class representing the mail account definition for the Zugferd MailReader

## Methods

### __construct

#### Summary

_Constructor_

#### Signature

```php
public function __construct(): void;

```

#### Returns


### getIdentifier

#### Summary

_Returns the account identifier_

#### Signature

```php
public function getIdentifier(): string;

```

#### Returns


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

#### Returns


### getHost

#### Summary

_Returns the account's host_

#### Signature

```php
public function getHost(): string;

```

#### Returns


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

#### Returns


### getPort

#### Summary

_Returns the account's port_

#### Signature

```php
public function getPort(): int;

```

#### Returns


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

#### Returns


### getProtocol

#### Summary

_Returns the protocol to use_

#### Signature

```php
public function getProtocol(): string;

```

#### Returns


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

#### Returns


### getEncryption

#### Summary

_Returns the encryption to use_

#### Signature

```php
public function getEncryption(): string|bool;

```

#### Returns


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

#### Returns


### getValidateCert

#### Summary

_Returns true if the SSL certificates should be validated, otherwise fals_

#### Signature

```php
public function getValidateCert(): bool;

```

#### Returns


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

#### Returns


### getUsername

#### Summary

_Returns the account's username_

#### Signature

```php
public function getUsername(): string;

```

#### Returns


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

#### Returns


### getPassword

#### Summary

_Returns the account's password_

#### Signature

```php
public function getPassword(): string;

```

#### Returns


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

#### Returns


### getAuthentication

#### Summary

_Returns the authentication method_

#### Signature

```php
public function getAuthentication(): string|null;

```

#### Returns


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

#### Returns


### getTimeout

#### Summary

_Returns the account's timeout_

#### Signature

```php
public function getTimeout(): int;

```

#### Returns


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

#### Returns


### getFoldersTowatch

#### Summary

_Returns folders to watch for_

#### Signature

```php
public function getFoldersTowatch(): array;

```

#### Returns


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

#### Returns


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

#### Returns


### getMimeTypesToWatch

#### Summary

_Returns a list of attachment mimetypes to watch_

#### Signature

```php
public function getMimeTypesToWatch(): array;

```

#### Returns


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

#### Returns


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

#### Returns


### getHandlers

#### Summary

_Returns a list of handlers when a document was found_

#### Signature

```php
public function getHandlers(): array;

```

#### Returns


### getCallbacks

#### Summary

_Returns a list of callbacks when a document was found_

#### Signature

```php
public function getCallbacks(): array;

```

#### Returns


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

#### Returns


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

#### Returns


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

#### Returns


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

#### Returns


### getUnseenMessagesOnlyEnabled

#### Summary

_Returns true if only unssen messages are visible, otherwise false_

#### Signature

```php
public function getUnseenMessagesOnlyEnabled(): bool;

```

#### Returns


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

#### Returns


### activateUnseenMessagesOnly

#### Summary

_Activate the filtering only of unseen messages_

#### Signature

```php
public function activateUnseenMessagesOnly(): \ZugferdMailAccount;

```

#### Returns


### deactivateUnseenMessagesOnly

#### Summary

_Deactivate the filtering only of unseen messages_

#### Signature

```php
public function deactivateUnseenMessagesOnly(): \ZugferdMailAccount;

```

#### Returns


### getAccountDefinition

#### Summary

_Returns the account definitoon_

#### Signature

```php
public function getAccountDefinition(): array;

```

#### Returns

