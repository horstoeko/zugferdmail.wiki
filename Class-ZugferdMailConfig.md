## Summary

Class representing the config for the Zugferd MailReader

## Methods

### getDateFormatIdentifier

#### Summary

_Get the date format to use_

#### Signature

```php
public function getDateFormatIdentifier(): array;

```

### setDateFormatIdentifier

#### Summary

_Set the date format to use<br/>Allowed values: "d-M-Y", "d-M-y", "d M y"_

#### Signature

```php
public function setDateFormatIdentifier(string $dateFormatIdentifier): array;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| dateFormatIdentifier | string | :x: |

### getMessageKeyIdentifier

#### Summary

_Get the message key identifier to use_

#### Signature

```php
public function getMessageKeyIdentifier(): array;

```

### setMessageKeyIdentifier

#### Summary

_Set the message key identifier to use<br/>Allowed values: "id", "list", "uid"_

#### Signature

```php
public function setMessageKeyIdentifier(string $messageKeyIdentifier): array;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| messageKeyIdentifier | string | :x: |

### getUblSupportEnabled

#### Summary

_Returns true if the UBL-Syntax support is enabled_

#### Signature

```php
public function getUblSupportEnabled(): array;

```

### setUblSupportEnabled

#### Summary

_Activate or deactivate support for UBL-Syntax_

#### Signature

```php
public function setUblSupportEnabled(bool $ublSupportEnabled): array;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| ublSupportEnabled | bool | :x: |

### activateUblSupport

#### Summary

_Activate the UBL-Syntax support_

#### Signature

```php
public function activateUblSupport(): array;

```

### deactivateUblSupport

#### Summary

_Deactivate the UBL-Syntax support_

#### Signature

```php
public function deactivateUblSupport(): array;

```

### getSymfonyValidationEnabled

#### Summary

_Returns true if the Symfony validation is enabled_

#### Signature

```php
public function getSymfonyValidationEnabled(): array;

```

### setSymfonyValidationEnabled

#### Summary

_Activate or deactivate Symfony validation_

#### Signature

```php
public function setSymfonyValidationEnabled(bool $symfonyValidationEnabled): array;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| symfonyValidationEnabled | bool | :x: |

### activateSymfonyValidation

#### Summary

_Activate the Symfony validation_

#### Signature

```php
public function activateSymfonyValidation(): array;

```

### deactivateSymfonyValidation

#### Summary

_Deactivate the Symfony validation_

#### Signature

```php
public function deactivateSymfonyValidation(): array;

```

### getXsdValidationEnabled

#### Summary

_Returns true if the XSD validation is enabled_

#### Signature

```php
public function getXsdValidationEnabled(): array;

```

### setXsdValidationEnabled

#### Summary

_Activate or deactivate XSD validation_

#### Signature

```php
public function setXsdValidationEnabled(bool $xsdValidationEnabled): array;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| xsdValidationEnabled | bool | :x: |

### activateXsdValidation

#### Summary

_Activate the XSD validation_

#### Signature

```php
public function activateXsdValidation(): array;

```

### deactivateXsdValidation

#### Summary

_Deactivate the XSD validation_

#### Signature

```php
public function deactivateXsdValidation(): array;

```

### getKositValidationEnabled

#### Summary

_Returns true if the Kosit validation is enabled_

#### Signature

```php
public function getKositValidationEnabled(): array;

```

### setKositValidationEnabled

#### Summary

_Activate or deactivate Kosit validation_

#### Signature

```php
public function setKositValidationEnabled(bool $kositValidationEnabled): array;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| kositValidationEnabled | bool | :x: |

### activateKositValidation

#### Summary

_Activate the Kosit validation_

#### Signature

```php
public function activateKositValidation(): array;

```

### deactivateKositValidation

#### Summary

_Deactivate the Kosit validation_

#### Signature

```php
public function deactivateKositValidation(): array;

```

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
  array $mimeTypesToWatch = []
): array;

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

### addAccountObject

#### Summary

_Add an mail account object_

#### Signature

```php
public function addAccountObject(horstoeko\zugferdmail\config\ZugferdMailAccount $account): array;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| account | horstoeko\zugferdmail\config\ZugferdMailAccount | :x: |

### removeAccount

#### Summary

_Remove an account definition by it's identifier_

#### Signature

```php
public function removeAccount(string $identifier): array;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| identifier | string | :x: |

### getAccounts

#### Summary

_Get the list of defined accounts_

#### Signature

```php
public function getAccounts(): array;

```

### makeClientManager

#### Summary

_Build the client manager_

#### Signature

```php
public function makeClientManager(): array;

```

### loadFromFile <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Loads a configuration from a file. The file must exist._

#### Signature

```php
public static function loadFromFile(string $filename): array;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| filename | string | :x: |

### saveToFile

#### Summary

_Save the configuration to a file_

#### Signature

```php
public function saveToFile(string $filename): array;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| filename | string | :x: |
