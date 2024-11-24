## Summary

Class representing the config for the Zugferd MailReader

## Methods

### getDateFormatIdentifier

#### Summary

_Get the date format to use_

#### Signature

```php
public function getDateFormatIdentifier(): string
{
}

```

#### Returns

Returns a value of type __string__

### setDateFormatIdentifier

#### Summary

_Set the date format to use<br/>Allowed values: "d-M-Y", "d-M-y", "d M y"_

#### Signature

```php
public function setDateFormatIdentifier(string $dateFormatIdentifier): \ZugferdMailConfig
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| dateFormatIdentifier | string | :x: |

#### Returns

Returns a value of type __\ZugferdMailConfig__

### getMessageKeyIdentifier

#### Summary

_Get the message key identifier to use_

#### Signature

```php
public function getMessageKeyIdentifier(): string
{
}

```

#### Returns

Returns a value of type __string__

### setMessageKeyIdentifier

#### Summary

_Set the message key identifier to use<br/>Allowed values: "id", "list", "uid"_

#### Signature

```php
public function setMessageKeyIdentifier(string $messageKeyIdentifier): \ZugferdMailConfig
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| messageKeyIdentifier | string | :x: |

#### Returns

Returns a value of type __\ZugferdMailConfig__

### getUblSupportEnabled

#### Summary

_Returns true if the UBL-Syntax support is enabled_

#### Signature

```php
public function getUblSupportEnabled(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### setUblSupportEnabled

#### Summary

_Activate or deactivate support for UBL-Syntax_

#### Signature

```php
public function setUblSupportEnabled(bool $ublSupportEnabled): \ZugferdMailConfig
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| ublSupportEnabled | bool | :x: |

#### Returns

Returns a value of type __\ZugferdMailConfig__

### activateUblSupport

#### Summary

_Activate the UBL-Syntax support_

#### Signature

```php
public function activateUblSupport(): \ZugferdMailConfig
{
}

```

#### Returns

Returns a value of type __\ZugferdMailConfig__

### deactivateUblSupport

#### Summary

_Deactivate the UBL-Syntax support_

#### Signature

```php
public function deactivateUblSupport(): \ZugferdMailConfig
{
}

```

#### Returns

Returns a value of type __\ZugferdMailConfig__

### getSymfonyValidationEnabled

#### Summary

_Returns true if the Symfony validation is enabled_

#### Signature

```php
public function getSymfonyValidationEnabled(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### setSymfonyValidationEnabled

#### Summary

_Activate or deactivate Symfony validation_

#### Signature

```php
public function setSymfonyValidationEnabled(bool $symfonyValidationEnabled): \ZugferdMailConfig
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| symfonyValidationEnabled | bool | :x: |

#### Returns

Returns a value of type __\ZugferdMailConfig__

### activateSymfonyValidation

#### Summary

_Activate the Symfony validation_

#### Signature

```php
public function activateSymfonyValidation(): \ZugferdMailConfig
{
}

```

#### Returns

Returns a value of type __\ZugferdMailConfig__

### deactivateSymfonyValidation

#### Summary

_Deactivate the Symfony validation_

#### Signature

```php
public function deactivateSymfonyValidation(): \ZugferdMailConfig
{
}

```

#### Returns

Returns a value of type __\ZugferdMailConfig__

### getXsdValidationEnabled

#### Summary

_Returns true if the XSD validation is enabled_

#### Signature

```php
public function getXsdValidationEnabled(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### setXsdValidationEnabled

#### Summary

_Activate or deactivate XSD validation_

#### Signature

```php
public function setXsdValidationEnabled(bool $xsdValidationEnabled): \ZugferdMailConfig
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| xsdValidationEnabled | bool | :x: |

#### Returns

Returns a value of type __\ZugferdMailConfig__

### activateXsdValidation

#### Summary

_Activate the XSD validation_

#### Signature

```php
public function activateXsdValidation(): \ZugferdMailConfig
{
}

```

#### Returns

Returns a value of type __\ZugferdMailConfig__

### deactivateXsdValidation

#### Summary

_Deactivate the XSD validation_

#### Signature

```php
public function deactivateXsdValidation(): \ZugferdMailConfig
{
}

```

#### Returns

Returns a value of type __\ZugferdMailConfig__

### getKositValidationEnabled

#### Summary

_Returns true if the Kosit validation is enabled_

#### Signature

```php
public function getKositValidationEnabled(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### setKositValidationEnabled

#### Summary

_Activate or deactivate Kosit validation_

#### Signature

```php
public function setKositValidationEnabled(bool $kositValidationEnabled): \ZugferdMailConfig
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| kositValidationEnabled | bool | :x: |

#### Returns

Returns a value of type __\ZugferdMailConfig__

### activateKositValidation

#### Summary

_Activate the Kosit validation_

#### Signature

```php
public function activateKositValidation(): \ZugferdMailConfig
{
}

```

#### Returns

Returns a value of type __\ZugferdMailConfig__

### deactivateKositValidation

#### Summary

_Deactivate the Kosit validation_

#### Signature

```php
public function deactivateKositValidation(): \ZugferdMailConfig
{
}

```

#### Returns

Returns a value of type __\ZugferdMailConfig__

### addAccount

#### Summary

_Add an account definition_

#### Signature

```php
public function addAccount(
  string $identifier,
  string $host,
  int $port,
  string $protocol,
  mixed $encryption,
  bool $validateCert,
  string $username,
  string $password,
  ?string $authentication = null,
  int $timeout = 30,
  array $foldersToWatch = [],
  array $mimeTypesToWatch = [],
): \ZugferdMailAccount
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| identifier | string | :x: |
| host | string | :x: |
| port | int | :x: |
| protocol | string | :x: |
| encryption | mixed | :x: |
| validateCert | bool | :x: |
| username | string | :x: |
| password | string | :x: |
| authentication | string | :heavy_check_mark: |
| timeout | int | :x: |
| foldersToWatch | array | :x: |
| mimeTypesToWatch | array | :x: |

#### Returns

Returns a value of type __\ZugferdMailAccount__

### addAccountObject

#### Summary

_Add an mail account object_

#### Signature

```php
public function addAccountObject(horstoeko\zugferdmail\config\ZugferdMailAccount $account): \ZugferdMailConfig
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| account | horstoeko\zugferdmail\config\ZugferdMailAccount | :x: |

#### Returns

Returns a value of type __\ZugferdMailConfig__

### removeAccount

#### Summary

_Remove an account definition by it's identifier_

#### Signature

```php
public function removeAccount(string $identifier): \ZugferdMailConfig
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| identifier | string | :x: |

#### Returns

Returns a value of type __\ZugferdMailConfig__

### getAccounts

#### Summary

_Get the list of defined accounts_

#### Signature

```php
public function getAccounts(): array
{
}

```

#### Returns

Returns a value of type __\ZugferdMailAccount[]__

### makeClientManager

#### Summary

_Build the client manager_

#### Signature

```php
public function makeClientManager(): \ClientManager
{
}

```

#### Returns

Returns a value of type __\ClientManager__

### loadFromFile <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Loads a configuration from a file. The file must exist._

#### Signature

```php
public static function loadFromFile(string $filename): \ZugferdMailConfig
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| filename | string | :x: |

#### Returns

Returns a value of type __\ZugferdMailConfig__

### saveToFile

#### Summary

_Save the configuration to a file_

#### Signature

```php
public function saveToFile(string $filename): \ZugferdMailConfig
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| filename | string | :x: |

#### Returns

Returns a value of type __\ZugferdMailConfig__
