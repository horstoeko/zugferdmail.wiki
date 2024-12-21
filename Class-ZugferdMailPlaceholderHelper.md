## Summary

Class representing placeholder parser

## Methods

### fromArray <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Factory, init mapping table from an array_

#### Signature

```php
public static function fromArray(array $arr): \ZugferdMailPlaceholderHelper
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| arr | array | :x: |

#### Returns

Returns a value of type __\ZugferdMailPlaceholderHelper__

### fromZugferdDocumentReader <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Factory, init mapping table from ZugferdDocumentReader instance_

#### Signature

```php
public static function fromZugferdDocumentReader(
  horstoeko\zugferd\ZugferdDocumentReader $document,
): \ZugferdMailPlaceholderHelper
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| document | horstoeko\zugferd\ZugferdDocumentReader | :x: |

#### Returns

Returns a value of type __\ZugferdMailPlaceholderHelper__

### addPlaceholder

#### Summary

_Add a placeholder with it's value to internal mapping table_

#### Signature

```php
public function addPlaceholder(string $placeholderName, mixed $placeHolderValue): \ZugferdMailPlaceholderHelper
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| placeholderName | string | :x: |
| placeHolderValue | mixed | :x: |

#### Returns

Returns a value of type __\ZugferdMailPlaceholderHelper__

### parseString

#### Summary

_Parses placeholders in $subject by the internal mapping table_

#### Signature

```php
public function parseString(string $subject): string
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| subject | string | :x: |

#### Returns

Returns a value of type __string__
