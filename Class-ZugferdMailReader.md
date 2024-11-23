## Summary

Class representing the mail reader

## Methods

### __construct

#### Summary

_Constructor_

#### Signature

```php
public function __construct(horstoeko\zugferdmail\config\ZugferdMailConfig $config): void;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| config | horstoeko\zugferdmail\config\ZugferdMailConfig | :x: |

### getAllAvailableRootFolders

#### Summary

_List available folders for each defined account_

#### Signature

```php
public function getAllAvailableRootFolders(): array;

```

### checkAllAccounts

#### Summary

_Check all defined accounts_

#### Signature

```php
public function checkAllAccounts(): \ZugferdMailReader;

```

### getLogMessagesFromMessageBag

#### Summary

_Returns an array of all log messages_

#### Signature

```php
public function getLogMessagesFromMessageBag(): array;

```

### hasNoLogMessagesInMessageBag

#### Summary

_Returns true if __no__ log messages are present otherwise false_

#### Signature

```php
public function hasNoLogMessagesInMessageBag(): bool;

```

### hasLogMessagesInMessageBag

#### Summary

_Returns true if log messages are present otherwise false_

#### Signature

```php
public function hasLogMessagesInMessageBag(): bool;

```

### getLogSecondaryMessagesFromMessageBag

#### Summary

_Returns an array of all log messages_

#### Signature

```php
public function getLogSecondaryMessagesFromMessageBag(): array;

```

### hasNoLogSecondaryMessagesInMessageBag

#### Summary

_Returns true if __no__ log messages are present otherwise false_

#### Signature

```php
public function hasNoLogSecondaryMessagesInMessageBag(): bool;

```

### hasLogSecondaryMessagesInMessageBag

#### Summary

_Returns true if log messages are present otherwise false_

#### Signature

```php
public function hasLogSecondaryMessagesInMessageBag(): bool;

```

### getWarningMessagesFromMessageBag

#### Summary

_Returns an array of all warning messages_

#### Signature

```php
public function getWarningMessagesFromMessageBag(): array;

```

### hasNoWarningMessagesInMessageBag

#### Summary

_Returns true if __no__ warning messages are present otherwise false_

#### Signature

```php
public function hasNoWarningMessagesInMessageBag(): bool;

```

### hasWarningMessagesInMessageBag

#### Summary

_Returns true if warning messages are present otherwise false_

#### Signature

```php
public function hasWarningMessagesInMessageBag(): bool;

```

### getErrorMessagesFromMessageBag

#### Summary

_Returns an array of all error messages_

#### Signature

```php
public function getErrorMessagesFromMessageBag(): array;

```

### hasNoErrorMessagesInMessageBag

#### Summary

_Returns true if __no__ error messages are present otherwise false_

#### Signature

```php
public function hasNoErrorMessagesInMessageBag(): bool;

```

### hasErrorMessagesInMessageBag

#### Summary

_Returns true if error messages are present otherwise false_

#### Signature

```php
public function hasErrorMessagesInMessageBag(): bool;

```

### getSuccessMessagesFromMessageBag

#### Summary

_Returns an array of all success messages_

#### Signature

```php
public function getSuccessMessagesFromMessageBag(): array;

```

### hasNoSuccessMessagesInMessageBag

#### Summary

_Returns true if __no__ success messages are present otherwise false_

#### Signature

```php
public function hasNoSuccessMessagesInMessageBag(): bool;

```

### hasSuccessMessagesInMessageBag

#### Summary

_Returns true if success messages are present otherwise false_

#### Signature

```php
public function hasSuccessMessagesInMessageBag(): bool;

```

### getAllMessagesFromMessageBag

#### Summary

_Returns all messages from message container_

#### Signature

```php
public function getAllMessagesFromMessageBag(): array;

```

### getHasAnyMessageInMessageBag

#### Summary

_Returns true if there are any messages in messagebag, otherwise false_

#### Signature

```php
public function getHasAnyMessageInMessageBag(): bool;

```

### clearMessageBag

#### Summary

_Clear the message bag_

#### Signature

```php
public function clearMessageBag(): static;

```
