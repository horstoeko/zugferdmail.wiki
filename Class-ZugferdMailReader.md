## Summary

Class representing the mail reader

## Methods

### __construct

#### Summary

_Constructor_

#### Signature

```php
public function __construct(horstoeko\zugferdmail\config\ZugferdMailConfig $config): array;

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
public function checkAllAccounts(): array;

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
public function hasNoLogMessagesInMessageBag(): array;

```

### hasLogMessagesInMessageBag

#### Summary

_Returns true if log messages are present otherwise false_

#### Signature

```php
public function hasLogMessagesInMessageBag(): array;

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
public function hasNoLogSecondaryMessagesInMessageBag(): array;

```

### hasLogSecondaryMessagesInMessageBag

#### Summary

_Returns true if log messages are present otherwise false_

#### Signature

```php
public function hasLogSecondaryMessagesInMessageBag(): array;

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
public function hasNoWarningMessagesInMessageBag(): array;

```

### hasWarningMessagesInMessageBag

#### Summary

_Returns true if warning messages are present otherwise false_

#### Signature

```php
public function hasWarningMessagesInMessageBag(): array;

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
public function hasNoErrorMessagesInMessageBag(): array;

```

### hasErrorMessagesInMessageBag

#### Summary

_Returns true if error messages are present otherwise false_

#### Signature

```php
public function hasErrorMessagesInMessageBag(): array;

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
public function hasNoSuccessMessagesInMessageBag(): array;

```

### hasSuccessMessagesInMessageBag

#### Summary

_Returns true if success messages are present otherwise false_

#### Signature

```php
public function hasSuccessMessagesInMessageBag(): array;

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
public function getHasAnyMessageInMessageBag(): array;

```

### clearMessageBag

#### Summary

_Clear the message bag_

#### Signature

```php
public function clearMessageBag(): array;

```
