# Features 

This page discusses the features of this project. Each feature is explained in terms of problem/solution.

## Representation of a set of related, complex constants which share the same structure.

A set of simple values, such as _behavior options_, can be easily expressed using a set of constants:

```php
class DataProvider 
{
    const OPTION_TRIM_WHITEPSACE = 1;
    const OPTION_NULLIFY_EMPTY_STRING = 2;
    const OPTION_EXCEPTION_IF_MISSING = 4;

    public function getDataValue($key, $options = 0) { ... }
}
```

This is a sufficient solution since we just need to _identify_ each option. `getDataValue()` simply needs to react differently based on which options are given. If it receives an unknown option, it would (typically) just be ignored.

However, this solution does not work as well for defining a set of available colors for use in a chat application. We could use class constants to define identifiers for each available color but that doesn't really help us represent the color. Enter php-enum!

```php
/**
 * php-enum implementation instead of class constants.
 *
 * Enum names are represented as dynamic methods. They do not exist
 * in code thanks to the __callStatic() magic method. We SHOULD
 * always declare them using phpDoc annotations so that they appear 
 * as part of exported docs and to provide code completion in our
 * IDE. 
 *
 * @method static ChatColor LIGHT_RED()
 * @method static ChatColor DARK_BROWN()
 * ...
 */
class ChatColor
{
  // Bring in core functionality
  use crusell52/enum/TEnum;

  

  // Define getters
  public function getHexCode() { ... }
  public function getRed() { ... }
  ...
}

// Invoking RGBColor::YELLOW() provides an instance of RBGColor which
// represents the color yellow.
$color = RGBColor::YELLOW();

// Because we have an instance of RGBColor, we can get the amount of 
// red, green, and blue which define the color yellow.
$color->getRed();   // 255
$color->getGreen(); // 255
$color->getBlue();  // 0

``` 

## Ability to operate on internal values

When working with rgb colors for web-development it would be extremely useful to be able to convert one to an html color code (e.g. #ffff00).  With simple "identifiers" in the form of constants, this involves a big, long messy mapping and a utility method for performing the lookup and generating the html code.

But, because every Enum value is an object instance of the Enum implentation, it can expose useful methods.

```php

class RGBColor
{
  ...
  public function getHtmlCode() { ... }
}

$color = RBGColor::YELLOW();
$color->getHtmlCode(); // #ffff00

```

## Ability to type-hint

It's reasonable to say that our fictional chat program has some methods that must take in an available color. Identifiers offered by constants seem sufficient here:

```php
/**
 * @param string
 * @param int
 */
function generateMessage($text, $color);
```

But how do you constrain it to the list of available colors?  Your options are limited. You could get fancy and use reflection to see if the value is one of your class constants.... Or you can use an Enum implementation and type-hinting.

```php
/**
 * @param string
 * @param RGBColor
 */
function generateMessage($text, RGBColor $color);
```

Now you ** know ** that you are always receiving one of the available colors.

# Comparisons and logic switching

Logic is kind of important for what we do. Identifiers make it easy for us to do stuff like if statments and switch blocks. The good news is, it's easy with Enum values too!

There is a rule built into php-enum that says every time an Enum value is retrieved it must be identical to all other retrieved values by the same name.  What does that mean?  Simply put:

```php
RGBColor::YELLOW() === RGBColor::YELLOW()
```

That means we can do conditionals and switch blocks just fine!

```php
// Use in conditional
if ($color === RGBColor::BLUE()) { ... }

// Use in switch block
switch ($color)
{
  case RGBColor::YELLOW():
    ...
    break;
}
```

# Ability to loop over all available values.

Want to paint a help screen which lists all of the available colors? Again, we find ourselves in Reflection-land if we use a identifiers defined by class constants. But, php-enum makes it easy!

```php
foreach (RGBColor::getValues() as $color)
{
  echo '<div style="background-color:' . $color->getHtmlCode() . '">' . $color->getName() . '</div>';
}
```

# Simple implementation

It's not very useful if it is difficult to create.  Thanks to PHP >= 5.4 traits, implementation is pretty simple. Here is an implementation stub that provides all of the functionality discussed in this article.

```php

class RGBColor
{
  use crussell52\enum\TEnum;

/**
 * @method static Color RED()
 * @method static Color GREEN()
 * @method static Color BLUE()
 * @method static Color YELLOW()
 * @method static Color WHITE()
 * @method static Color BLACK()
 */
class RGBColor
{
  use TEnum;

  private $_red;
  private $_green;
  private $_blue;

  protected static function _initializeDefinitions()
  {
    // Definition provides red, green, and blue value (in that order)
    self::$_definitions = [
        'RED' => [255, 0, 0],
        'GREEN' => [0, 255, 0],
        ...
    ];
  }

  protected function _populate(array $args)
  {
    // Definition provides red, green, and blue value (in that order)
    $this->_red = $args[0];
    $this->_green = $args[1];
    $this->_blue = $args[2];
  }

  public function getRedValue() { ... }
  
  public function getGreenValue() { ... }
  
  public function getBlueValue() { ... }
  
  public function getHtmlCode() { ... }

}
```