# Features 

This page discusses the features of this project. Each feature is explained in terms of problem/solution.

## Representation of a set of complex constants which share the same structure.

This is the primary feature of php-enum.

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

However, this familiar solution does not work for defining a _complex constant_.

Consider a chat application which allows the user to pick 1 of 10, predefined chat colors. Identification of the color, while important, would not be enough on its own. This is where php-enum can help.

The `ChatColor` is considered a _complex constant_ because all of its attributes are constant. That is to say, the red, green, and blue values for the _light red_ chat color are **always** 255, 76, and 76 respectively. There is nothing that happens at run-time which can alter those values. All attributes of the `ChatColor` are immutable; they are constant.

We can easily represent the full set of available `ChatColor` options using php-enum:

```php
/** 
 * Enum names are represented as dynamic methods. They do not exist
 * in code thanks to the __callStatic() magic method. We SHOULD
 * always declare them using phpDoc annotations so that they appear 
 * as part of exported docs and to provide code completion in our
 * IDE. 
 *
 * @method static ChatColor LIGHT_RED()
 * @method static ChatColor DARK_BROWN()
 * @method ...
 */
class ChatColor
{
  // Bring in core functionality
  use crusell52/enum/TEnum;

  // Define properties of a chat color
  private $_redValue;
  private $_greenValue;
  private $_blueValue;

  // Provide definitions for each ChatColor
  protected static function _initializeDefinitions()
  {
    self::$_definitions = [
        'LIGHT_RED' => [255, 76, 76],
        'DARK_BROWN' => [115, 29, 29],
        ...
    ];
  }

  // Provide mapper which sets properties.
  protected function _populate(array $args)
  {
    // Definition provides red, green, and blue value (in that order)
    $this->_redValue = $args[0];
    $this->_greenValue = $args[1];
    $this->_blueValue = $args[2];
  }
  
  // Define getters, but not setters. These are complex constants so they
  // MUST be immutable.
  public function getRedValue() { ... }
  public function getBlueValue() { ... }
  public function getGreenValue() { ... }
}
```

We've now represented a set of complex constants, each of which can be used like any other object. Invoking `ChatColor::LIGHT_RED()` provides an instance of ChatColor.

```php
$color = ChatColor::LIGHT_RED();
```
Because we now have an instance of ChatColor, we can access its details just like any other object!

```php
$color->getRed();   // 255
$color->getGreen(); // 255
$color->getBlue();  // 0
```


## Ability to operate on internal values.

Since every item given by the above php-enum is a `ChatColor` instance, we can also add in methods which interact with the defined properties.  For example, we can add in a method which provides the HTML hex code based on the RGB value.

```php
class ChatColor
{
    ...
    public function getHTMLHexCode() {
        // Algorithm from: 
        // http://bavotasan.com/2011/convert-hex-color-to-rgb-using-php/
        $hex = "#";
        $hex .= str_pad(dechex($rgb[0]), 2, "0", STR_PAD_LEFT);
        $hex .= str_pad(dechex($rgb[1]), 2, "0", STR_PAD_LEFT);
        $hex .= str_pad(dechex($rgb[2]), 2, "0", STR_PAD_LEFT);

        return $hex; // returns the hex value including the number sign (#)
    }
}

## Ability to type-hint

It's reasonable to say that our fictional chat application has some methods that must operate based on a chat color.

If we were using class constants to identify our chat colors, we would have something like this:
```php
/**
 * Generate a chat message using the given text and chat color.
 *
 * @param string
 * @param int
 */
function generateMessage($text, $color);
```

By now we realize that it would be better if we just pass in an instance of `ChatColor`, so that `generateMessage()` has access to all of the color's attributes.  But there is another advantage here.  We can now *type hint* so that we absolutely know that the received value is one of the available chat colors without any additional defensive checks:
```php
/**
 * Generate a chat message using the given text and chat color.
 *
 * @param string
 * @param ChatColor
 */
function generateMessage($text, ChatColor $color);
```

# Comparisons and logic switching

Logic is kind of important for what we programmers do. Identifiers make it easy for us to do stuff like `if` statements and `switch` blocks. The good news is, it's just as easy with php-enum values too!

Since all attributes of a php-enum are immutable, we can easily perform comparisons:

```php
ChatColor::LIGHT_RED() == ChatColor::LIGHT_RED(); // Always true
```

That means we can do conditionals and switch blocks just fine...
```php
// Use in conditional
if ($color === ChatColor::LIGHT_RED()) { ... }

// Use in switch block
switch ($color)
{
    case ChatColor::LIGHT_RED():
        ...
        break;
    case ChatColor::DARK_BROWN():
        ...
        break;
}
```

** Important Note **

**tldr;** Never use PHP's _identical_ operator (`===`) when comparing php-enum values. Instead, use the _equals_ operator (`==`).

Internally, php-enum will re-use the same instance every time a specific enum value is requested. So, _identical_ comparisons will often evaluate to `true`:

```php
ChatColor::LIGHT_RED() === ChatColor::LIGHT_RED(); // true

$color1 = ChatColor::DARK_BROWN();
$color2 = ChatColor::DARK_BROWN();
$color1 === $color2; // true
```

However, a deserialized enum value will never be considered _identical_ to any other enum value:
```php
$color1 = ChatColor::DARK_BROWN();

$colorSerial = serialize($color);
$color2 = unserialize($colorSerial);

$color1 === $color1;  // false
$color2 === ChatColor::DARK_BROWN(); // false
````

This is an unavoidable situation due to the limitations of user-land code's influence on the deserialization process. For this reason, the  _equals_ operator (`==`) should always be used when comparing enum values.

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