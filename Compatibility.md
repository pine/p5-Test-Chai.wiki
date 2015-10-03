Compatibility with Test::Chai (ported) and [Chai](http://chaijs.com/) (original).

## Syntax

## Assertions
Test::Chai implements over 83 % APIs in [Chai](http://chaijs.com/).

|name|Chai|Test::Chai|Note|
|----|:--:|:--------:|---|
|to, be, been|○|○|
|is, and, has, have|○|○|
|with, that, which, at|○|○|
|of, same|○|○|
|not|○|○|
|deep|○|○|
|any|○|○|
|all|○|○|
|an, a|○|○|
|include, includes|○|○|
|contain, contains|○|○|
|ok|○|○|
|true|○|○|
|false|○|○|
|**null**|○||[Note](#assert_null)|
|undefined|○|○|
|**undef**||○|
|NaN|○|○|
|exist|○|○|
|empty|○|○|
|**arguments, Arguments**|○||[Note](#assert_arguments)|
|equal, equals, eq|○|○|
|eq, eql|○|○|
|above, gt, greaterThan|○|○|
|least, gte|○|○|
|below, lt, lessThan|○|○|
|most, lte|○|○|
|within|○|○|
|instanceof, instanceOf|○|○|
|property|○|○|
|**ownProperty**|○||[Note](#assert_own_property)|
|**haveOwnProperty**|○||[Note](#assert_own_property)|
|**ownPropertyDescriptor**|○||[Note](#assert_property_descriptor)|
|**haveOwnPropertyDescriptor**|○||[Note](#assert_property_descriptor)|
|length, lengthOf|○|○|
|match, matches|○|○|
|string|○|○|
|keys, key|○|○|
|throw, throws, Throw|○|○||
|respondTo, respondsTo|○|○|
|itself|○|○|
|satisfy, satisfies|○|○|
|closeTo|○|○|
|members|○|○|
|change, changes|○|○|
|increase, increases|○|○|
|decrease, decreases|○|○|
|**extensible**|○||
|**sealed**|○||
|**frozen**|○||

### Note
#### <a name="assert_null"> null
Perl doesn't have null value.

#### <a name="assert_arguments"> arguments, Arguments
Perl doesn't have arguments object.

#### <a name="assert_own_property"> ownProperty, haveOwnProperty
Perl doesn't have JavaScript's prototype chain.

#### <a name="assert_property_descriptor"> ownPropertyDescriptor, haveOwnPropertyDescriptor
Perl doesn't have JavaScript's prototype chain.