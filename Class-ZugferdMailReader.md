## Summary

Class representing the mail reader

## Methods

### __construct

#### Summary

_Constructor_

#### Signature

```php
public function __construct(horstoeko\zugferdmail\config\ZugferdMailConfig $config): void
{
}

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
public function getAllAvailableRootFolders(): array
{
}

```

#### Returns

Returns a value of type __array__

### checkAllAccounts

#### Summary

_Check all defined accounts_

#### Signature

```php
public function checkAllAccounts(): \ZugferdMailReader
{
}

```

#### Returns

Returns a value of type __\ZugferdMailReader__

### getLogMessagesFromMessageBag

#### Summary

_Returns an array of all log messages_

#### Signature

```php
public function getLogMessagesFromMessageBag(): array
{
}

```

#### Returns

Returns a value of type __array__

### hasNoLogMessagesInMessageBag

#### Summary

_Returns true if __no__ log messages are present otherwise false_

#### Signature

```php
public function hasNoLogMessagesInMessageBag(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### hasLogMessagesInMessageBag

#### Summary

_Returns true if log messages are present otherwise false_

#### Signature

```php
public function hasLogMessagesInMessageBag(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getLogSecondaryMessagesFromMessageBag

#### Summary

_Returns an array of all log messages_

#### Signature

```php
public function getLogSecondaryMessagesFromMessageBag(): array
{
}

```

#### Returns

Returns a value of type __array__

### hasNoLogSecondaryMessagesInMessageBag

#### Summary

_Returns true if __no__ log messages are present otherwise false_

#### Signature

```php
public function hasNoLogSecondaryMessagesInMessageBag(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### hasLogSecondaryMessagesInMessageBag

#### Summary

_Returns true if log messages are present otherwise false_

#### Signature

```php
public function hasLogSecondaryMessagesInMessageBag(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getWarningMessagesFromMessageBag

#### Summary

_Returns an array of all warning messages_

#### Signature

```php
public function getWarningMessagesFromMessageBag(): array
{
}

```

#### Returns

Returns a value of type __array__

### hasNoWarningMessagesInMessageBag

#### Summary

_Returns true if __no__ warning messages are present otherwise false_

#### Signature

```php
public function hasNoWarningMessagesInMessageBag(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### hasWarningMessagesInMessageBag

#### Summary

_Returns true if warning messages are present otherwise false_

#### Signature

```php
public function hasWarningMessagesInMessageBag(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getErrorMessagesFromMessageBag

#### Summary

_Returns an array of all error messages_

#### Signature

```php
public function getErrorMessagesFromMessageBag(): array
{
}

```

#### Returns

Returns a value of type __array__

### hasNoErrorMessagesInMessageBag

#### Summary

_Returns true if __no__ error messages are present otherwise false_

#### Signature

```php
public function hasNoErrorMessagesInMessageBag(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### hasErrorMessagesInMessageBag

#### Summary

_Returns true if error messages are present otherwise false_

#### Signature

```php
public function hasErrorMessagesInMessageBag(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getSuccessMessagesFromMessageBag

#### Summary

_Returns an array of all success messages_

#### Signature

```php
public function getSuccessMessagesFromMessageBag(): array
{
}

```

#### Returns

Returns a value of type __array__

### hasNoSuccessMessagesInMessageBag

#### Summary

_Returns true if __no__ success messages are present otherwise false_

#### Signature

```php
public function hasNoSuccessMessagesInMessageBag(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### hasSuccessMessagesInMessageBag

#### Summary

_Returns true if success messages are present otherwise false_

#### Signature

```php
public function hasSuccessMessagesInMessageBag(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getAllMessagesFromMessageBag

#### Summary

_Returns all messages from message container_

#### Signature

```php
public function getAllMessagesFromMessageBag(): array
{
}

```

#### Returns

Returns a value of type __array__

### getHasAnyMessageInMessageBag

#### Summary

_Returns true if there are any messages in messagebag, otherwise false_

#### Signature

```php
public function getHasAnyMessageInMessageBag(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### clearMessageBag

#### Summary

_Clear the message bag_

#### Signature

```php
public function clearMessageBag(): static
{
}

```

#### Returns

Returns a value of type __static__
