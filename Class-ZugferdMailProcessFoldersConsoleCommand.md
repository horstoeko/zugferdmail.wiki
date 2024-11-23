## Summary

Class representing a console command for processing messages in folders of an email account

## Methods

### getDefaultName <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_No summary available._

#### Signature

```php
public static function getDefaultName(): string|null;

```

#### Returns


### getDefaultDescription

#### Summary

#### Signature

```php
public function getDefaultDescription(): void;

```

#### Returns


### __construct

#### Summary

_No summary available._

#### Signature

```php
public function __construct(?string $name = null): void;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :heavy_check_mark: | The name of the command; passing null means it must be set in configure()

#### Returns


### ignoreValidationErrors

#### Summary

_Ignores validation errors._

_This is mainly useful for the help command._

#### Signature

```php
public function ignoreValidationErrors(): void;

```

#### Returns


### setApplication

#### Summary

#### Signature

```php
public function setApplication(?Symfony\Component\Console\Application $application = null): void;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| application | Symfony\Component\Console\Application | :heavy_check_mark: |

#### Returns


### setHelperSet

#### Summary

#### Signature

```php
public function setHelperSet(Symfony\Component\Console\Helper\HelperSet $helperSet): void;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| helperSet | Symfony\Component\Console\Helper\HelperSet | :x: |

#### Returns


### getHelperSet

#### Summary

_Gets the helper set._

#### Signature

```php
public function getHelperSet(): \HelperSet|null;

```

#### Returns


### getApplication

#### Summary

_Gets the application instance for this command._

#### Signature

```php
public function getApplication(): \Application|null;

```

#### Returns


### isEnabled

#### Summary

_Checks whether the command is enabled or not in the current environment._

_Override this to check for x or y and return false if the command cannot<br/>run properly under the current conditions._

#### Signature

```php
public function isEnabled(): bool;

```

#### Returns


### run

#### Summary

_Runs the command._

_The code to execute is either defined directly with the<br/>setCode() method or by overriding the execute() method<br/>in a sub-class._

#### Signature

```php
public function run(
  Symfony\Component\Console\Input\InputInterface $input,
  Symfony\Component\Console\Output\OutputInterface $output
): int;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| input | Symfony\Component\Console\Input\InputInterface | :x: |
| output | Symfony\Component\Console\Output\OutputInterface | :x: |

#### Returns


### complete

#### Summary

_Adds suggestions to $suggestions for the current completion input (e.g. option or argument)._

#### Signature

```php
public function complete(
  Symfony\Component\Console\Completion\CompletionInput $input,
  Symfony\Component\Console\Completion\CompletionSuggestions $suggestions
): void;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| input | Symfony\Component\Console\Completion\CompletionInput | :x: |
| suggestions | Symfony\Component\Console\Completion\CompletionSuggestions | :x: |

#### Returns


### setCode

#### Summary

_Sets the code to execute when running this command._

_If this method is used, it overrides the code defined<br/>in the execute() method._

#### Signature

```php
public function setCode(callable $code): static;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| code | callable | :x: | A callable(InputInterface $input, OutputInterface $output)

#### Returns


### mergeApplicationDefinition

#### Summary

_Merges the application definition with the command definition._

_This method is not part of public API and should not be used directly._

#### Signature

```php
public function mergeApplicationDefinition(bool $mergeArgs = true): void;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| mergeArgs | bool | :x: | Whether to merge or not the Application definition arguments to Command definition arguments

#### Returns


### setDefinition

#### Summary

_Sets an array of argument and option instances._

#### Signature

```php
public function setDefinition(mixed $definition): static;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| definition | mixed | :x: | An array of argument and option instances or a definition instance

#### Returns


### getDefinition

#### Summary

_Gets the InputDefinition attached to this Command._

#### Signature

```php
public function getDefinition(): \InputDefinition;

```

#### Returns


### getNativeDefinition

#### Summary

_Gets the InputDefinition to be used to create representations of this Command._

_Can be overridden to provide the original command representation when it would otherwise<br/>be changed by merging with the application InputDefinition.<br/><br/>This method is not part of public API and should not be used directly._

#### Signature

```php
public function getNativeDefinition(): \InputDefinition;

```

#### Returns


### addArgument

#### Summary

_Adds an argument._

#### Signature

```php
public function addArgument(string $name, ?int $mode = null, string $description = '', mixed $default = null): static;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: |
| mode | int | :heavy_check_mark: | The argument mode: InputArgument::REQUIRED or InputArgument::OPTIONAL
| description | string | :x: |
| default | mixed | :x: | The default value (for InputArgument::OPTIONAL mode only)

#### Returns


### addOption

#### Summary

_Adds an option._

#### Signature

```php
public function addOption(
  string $name,
  mixed $shortcut = null,
  ?int $mode = null,
  string $description = '',
  mixed $default = null
): static;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: |
| shortcut | mixed | :x: | The shortcuts, can be null, a string of shortcuts delimited by | or an array of shortcuts
| mode | int | :heavy_check_mark: | The option mode: One of the InputOption::VALUE_* constants
| description | string | :x: |
| default | mixed | :x: | The default value (must be null for InputOption::VALUE_NONE)

#### Returns


### setName

#### Summary

_Sets the name of the command._

_This method can set both the namespace and the name if<br/>you separate them by a colon (:)<br/><br/>    $command->setName('foo:bar');_

#### Signature

```php
public function setName(string $name): static;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: |

#### Returns


### setProcessTitle

#### Summary

_Sets the process title of the command._

_This feature should be used only when creating a long process command,<br/>like a daemon._

#### Signature

```php
public function setProcessTitle(string $title): static;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| title | string | :x: |

#### Returns


### getName

#### Summary

_Returns the command name._

#### Signature

```php
public function getName(): string|null;

```

#### Returns


### setHidden

#### Summary

_No summary available._

#### Signature

```php
public function setHidden(bool $hidden): static;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| hidden | bool | :x: | Whether or not the command should be hidden from the list of commands<br/>The default value will be true in Symfony 6.0

#### Returns


### isHidden

#### Summary

_No summary available._

#### Signature

```php
public function isHidden(): bool;

```

#### Returns


### setDescription

#### Summary

_Sets the description for the command._

#### Signature

```php
public function setDescription(string $description): static;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| description | string | :x: |

#### Returns


### getDescription

#### Summary

_Returns the description for the command._

#### Signature

```php
public function getDescription(): string;

```

#### Returns


### setHelp

#### Summary

_Sets the help for the command._

#### Signature

```php
public function setHelp(string $help): static;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| help | string | :x: |

#### Returns


### getHelp

#### Summary

_Returns the help for the command._

#### Signature

```php
public function getHelp(): string;

```

#### Returns


### getProcessedHelp

#### Summary



#### Signature

```php
public function getProcessedHelp(): string;

```

#### Returns


### setAliases

#### Summary

_Sets the aliases for the command._

#### Signature

```php
public function setAliases(iterable $aliases): static;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| aliases | iterable | :x: | An array of aliases for the command

#### Returns


### getAliases

#### Summary

_Returns the aliases for the command._

#### Signature

```php
public function getAliases(): array;

```

#### Returns


### getSynopsis

#### Summary

_Returns the synopsis for the command._

#### Signature

```php
public function getSynopsis(bool $short = false): string;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| short | bool | :x: | Whether to show the short version of the synopsis (with options folded) or not

#### Returns


### addUsage

#### Summary

_Add a command usage example, it'll be prefixed with the command name._

#### Signature

```php
public function addUsage(string $usage): static;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| usage | string | :x: |

#### Returns


### getUsages

#### Summary

_Returns alternative usages of the command._

#### Signature

```php
public function getUsages(): array;

```

#### Returns


### getHelper

#### Summary

_Gets a helper instance by name._

#### Signature

```php
public function getHelper(string $name): mixed;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: |

#### Returns


### getLogMessagesFromMessageBag

#### Summary

_Returns an array of all log messages_

#### Signature

```php
public function getLogMessagesFromMessageBag(): array;

```

#### Returns


### hasNoLogMessagesInMessageBag

#### Summary

_Returns true if __no__ log messages are present otherwise false_

#### Signature

```php
public function hasNoLogMessagesInMessageBag(): bool;

```

#### Returns


### hasLogMessagesInMessageBag

#### Summary

_Returns true if log messages are present otherwise false_

#### Signature

```php
public function hasLogMessagesInMessageBag(): bool;

```

#### Returns


### getLogSecondaryMessagesFromMessageBag

#### Summary

_Returns an array of all log messages_

#### Signature

```php
public function getLogSecondaryMessagesFromMessageBag(): array;

```

#### Returns


### hasNoLogSecondaryMessagesInMessageBag

#### Summary

_Returns true if __no__ log messages are present otherwise false_

#### Signature

```php
public function hasNoLogSecondaryMessagesInMessageBag(): bool;

```

#### Returns


### hasLogSecondaryMessagesInMessageBag

#### Summary

_Returns true if log messages are present otherwise false_

#### Signature

```php
public function hasLogSecondaryMessagesInMessageBag(): bool;

```

#### Returns


### getWarningMessagesFromMessageBag

#### Summary

_Returns an array of all warning messages_

#### Signature

```php
public function getWarningMessagesFromMessageBag(): array;

```

#### Returns


### hasNoWarningMessagesInMessageBag

#### Summary

_Returns true if __no__ warning messages are present otherwise false_

#### Signature

```php
public function hasNoWarningMessagesInMessageBag(): bool;

```

#### Returns


### hasWarningMessagesInMessageBag

#### Summary

_Returns true if warning messages are present otherwise false_

#### Signature

```php
public function hasWarningMessagesInMessageBag(): bool;

```

#### Returns


### getErrorMessagesFromMessageBag

#### Summary

_Returns an array of all error messages_

#### Signature

```php
public function getErrorMessagesFromMessageBag(): array;

```

#### Returns


### hasNoErrorMessagesInMessageBag

#### Summary

_Returns true if __no__ error messages are present otherwise false_

#### Signature

```php
public function hasNoErrorMessagesInMessageBag(): bool;

```

#### Returns


### hasErrorMessagesInMessageBag

#### Summary

_Returns true if error messages are present otherwise false_

#### Signature

```php
public function hasErrorMessagesInMessageBag(): bool;

```

#### Returns


### getSuccessMessagesFromMessageBag

#### Summary

_Returns an array of all success messages_

#### Signature

```php
public function getSuccessMessagesFromMessageBag(): array;

```

#### Returns


### hasNoSuccessMessagesInMessageBag

#### Summary

_Returns true if __no__ success messages are present otherwise false_

#### Signature

```php
public function hasNoSuccessMessagesInMessageBag(): bool;

```

#### Returns


### hasSuccessMessagesInMessageBag

#### Summary

_Returns true if success messages are present otherwise false_

#### Signature

```php
public function hasSuccessMessagesInMessageBag(): bool;

```

#### Returns


### getAllMessagesFromMessageBag

#### Summary

_Returns all messages from message container_

#### Signature

```php
public function getAllMessagesFromMessageBag(): array;

```

#### Returns


### getHasAnyMessageInMessageBag

#### Summary

_Returns true if there are any messages in messagebag, otherwise false_

#### Signature

```php
public function getHasAnyMessageInMessageBag(): bool;

```

#### Returns

