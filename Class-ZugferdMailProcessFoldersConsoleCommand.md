## Summary

Class representing a console command for processing messages in folders of an email account

## Methods

### getDefaultName

#### Summary

#### Signature

```php
public function getDefaultName(): void
{
}

```

### getDefaultDescription

#### Summary

#### Signature

```php
public function getDefaultDescription(): void
{
}

```

### __construct

#### Summary

_No summary available._

#### Signature

```php
public function __construct(?string $name = null): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | The name of the command; passing null means it must be set in configure()

### ignoreValidationErrors

#### Summary

_Ignores validation errors._

_This is mainly useful for the help command._

#### Signature

```php
public function ignoreValidationErrors(): void
{
}

```

### setApplication

#### Summary

#### Signature

```php
public function setApplication(?Symfony\Component\Console\Application $application): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| application | Symfony\Component\Console\Application | :heavy_check_mark: |

### setHelperSet

#### Summary

#### Signature

```php
public function setHelperSet(Symfony\Component\Console\Helper\HelperSet $helperSet): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| helperSet | Symfony\Component\Console\Helper\HelperSet | :x: |

### getHelperSet

#### Summary

_Gets the helper set._

#### Signature

```php
public function getHelperSet(): void
{
}

```

### getApplication

#### Summary

_Gets the application instance for this command._

#### Signature

```php
public function getApplication(): void
{
}

```

### isEnabled

#### Summary

_Checks whether the command is enabled or not in the current environment._

_Override this to check for x or y and return false if the command cannot<br/>run properly under the current conditions._

#### Signature

```php
public function isEnabled(): void
{
}

```

### run

#### Summary

_Runs the command._

_The code to execute is either defined directly with the<br/>setCode() method or by overriding the execute() method<br/>in a sub-class._

#### Signature

```php
public function run(
  Symfony\Component\Console\Input\InputInterface $input,
  Symfony\Component\Console\Output\OutputInterface $output,
): int
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| input | Symfony\Component\Console\Input\InputInterface | :x: |
| output | Symfony\Component\Console\Output\OutputInterface | :x: |

#### Returns

Returns a value of type __int__

### complete

#### Summary

_Supplies suggestions when resolving possible completion options for input (e.g. option or argument)._

#### Signature

```php
public function complete(
  Symfony\Component\Console\Completion\CompletionInput $input,
  Symfony\Component\Console\Completion\CompletionSuggestions $suggestions,
): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| input | Symfony\Component\Console\Completion\CompletionInput | :x: |
| suggestions | Symfony\Component\Console\Completion\CompletionSuggestions | :x: |

### setCode

#### Summary

_Sets the code to execute when running this command._

_If this method is used, it overrides the code defined<br/>in the execute() method._

#### Signature

```php
public function setCode(callable $code): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| code | callable | :x: | A callable(InputInterface $input, OutputInterface $output)

#### Returns

Returns a value of type __$this__

### mergeApplicationDefinition

#### Summary

_Merges the application definition with the command definition._

_This method is not part of public API and should not be used directly._

#### Signature

```php
public function mergeApplicationDefinition(bool $mergeArgs = true): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| mergeArgs | bool | :x: | Whether to merge or not the Application definition arguments to Command definition arguments

### setDefinition

#### Summary

_Sets an array of argument and option instances._

#### Signature

```php
public function setDefinition(Symfony\Component\Console\Input\InputDefinition|array $definition): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| definition | Symfony\Component\Console\Input\InputDefinition|array | :x: |

#### Returns

Returns a value of type __$this__

### getDefinition

#### Summary

_Gets the InputDefinition attached to this Command._

#### Signature

```php
public function getDefinition(): void
{
}

```

### getNativeDefinition

#### Summary

_Gets the InputDefinition to be used to create representations of this Command._

_Can be overridden to provide the original command representation when it would otherwise<br/>be changed by merging with the application InputDefinition.<br/><br/>This method is not part of public API and should not be used directly._

#### Signature

```php
public function getNativeDefinition(): void
{
}

```

### addArgument

#### Summary

_Adds an argument._

#### Signature

```php
public function addArgument(
  string $name,
  ?int $mode = null,
  string $description = '',
  mixed $default = null,
  Closure|array $suggestedValues = [],
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: |
| mode | int | :heavy_check_mark: | The argument mode: InputArgument::REQUIRED or InputArgument::OPTIONAL
| description | string | :x: |
| default | mixed | :heavy_check_mark: | The default value (for InputArgument::OPTIONAL mode only)
| suggestedValues | Closure|array | :x: | The values used for input completion

#### Returns

Returns a value of type __$this__

### addOption

#### Summary

_Adds an option._

#### Signature

```php
public function addOption(
  string $name,
  array|string|null $shortcut = null,
  ?int $mode = null,
  string $description = '',
  mixed $default = null,
  Closure|array $suggestedValues = [],
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: |
| shortcut | array|string|null | :heavy_check_mark: | The shortcuts, can be null, a string of shortcuts delimited by | or an array of shortcuts
| mode | int | :heavy_check_mark: | The option mode: One of the InputOption::VALUE_* constants
| description | string | :x: |
| default | mixed | :heavy_check_mark: | The default value (must be null for InputOption::VALUE_NONE)
| suggestedValues | Closure|array | :x: | The values used for input completion

#### Returns

Returns a value of type __$this__

### setName

#### Summary

_Sets the name of the command._

_This method can set both the namespace and the name if<br/>you separate them by a colon (:)<br/><br/>    $command->setName('foo:bar');_

#### Signature

```php
public function setName(string $name): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: |

#### Returns

Returns a value of type __$this__

### setProcessTitle

#### Summary

_Sets the process title of the command._

_This feature should be used only when creating a long process command,<br/>like a daemon._

#### Signature

```php
public function setProcessTitle(string $title): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| title | string | :x: |

#### Returns

Returns a value of type __$this__

### getName

#### Summary

_Returns the command name._

#### Signature

```php
public function getName(): void
{
}

```

### setHidden

#### Summary

_No summary available._

#### Signature

```php
public function setHidden(bool $hidden = true): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| hidden | bool | :x: | Whether or not the command should be hidden from the list of commands

#### Returns

Returns a value of type __$this__

### isHidden

#### Summary

_No summary available._

#### Signature

```php
public function isHidden(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### setDescription

#### Summary

_Sets the description for the command._

#### Signature

```php
public function setDescription(string $description): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| description | string | :x: |

#### Returns

Returns a value of type __$this__

### getDescription

#### Summary

_Returns the description for the command._

#### Signature

```php
public function getDescription(): void
{
}

```

### setHelp

#### Summary

_Sets the help for the command._

#### Signature

```php
public function setHelp(string $help): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| help | string | :x: |

#### Returns

Returns a value of type __$this__

### getHelp

#### Summary

_Returns the help for the command._

#### Signature

```php
public function getHelp(): void
{
}

```

### getProcessedHelp

#### Summary

_Returns the processed help for the command replacing the command.name and<br/>command.full_name patterns with the real values dynamically._

#### Signature

```php
public function getProcessedHelp(): void
{
}

```

### setAliases

#### Summary

_Sets the aliases for the command._

#### Signature

```php
public function setAliases(iterable $aliases): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| aliases | iterable | :x: | An array of aliases for the command

#### Returns

Returns a value of type __$this__

### getAliases

#### Summary

_Returns the aliases for the command._

#### Signature

```php
public function getAliases(): void
{
}

```

### getSynopsis

#### Summary

_Returns the synopsis for the command._

#### Signature

```php
public function getSynopsis(bool $short = false): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| short | bool | :x: | Whether to show the short version of the synopsis (with options folded) or not

### addUsage

#### Summary

_Add a command usage example, it'll be prefixed with the command name._

#### Signature

```php
public function addUsage(string $usage): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| usage | string | :x: |

#### Returns

Returns a value of type __$this__

### getUsages

#### Summary

_Returns alternative usages of the command._

#### Signature

```php
public function getUsages(): void
{
}

```

### getHelper

#### Summary

_Gets a helper instance by name._

#### Signature

```php
public function getHelper(string $name): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: |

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
