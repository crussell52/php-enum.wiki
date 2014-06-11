# Features 

This page discusses the features of this project. Each feature is explained in terms of problem/solution instead of in a simple list.

## Representation of a set of related, complex constants which share the same structure.

At bare minimum, this is what php-enum offers.  There are times where a simple value is not enough to describe an immutable constant. For example a set of available RGBColors which are used for a chat program. 

We could create some class constants that identify what colors are available, such as this:

```php
// Class Constants
class RGBColors
{
  const YELLOW = 1;
  const WHITE = 2;
  ...
}

```

But that doesn't really help us represent the color itself -- just identify it.  We still need some other sort of mapping between each identifier and the red, blue, and green values of each.  Very messy. Very difficult to maintain. Enter php-enum!  Each value of an Enum implementation can contain a series of meaningful, immutable, values which help to represent the entity.

```php
/**
 * php-enum implementation _instead of_ class constants.
 *
 * Enum names are represented as dynamic methods. They do not exist
 * in code thanks to the __callStatic() magic method. To help IDEs
 * we SHOULD use the @method annotation to declare all possible values.
 *
 * @method static RGBColor YELLOW()
 * @method static RGBColor WHITE()
 * ...
 */
class RGBColor
{
  // Bring in core functionality
  use crusell52/enum/TEnum;

  // Define getters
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