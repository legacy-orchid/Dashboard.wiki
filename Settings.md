
## Usage

```php
use Settings;

//Add settings for key => value
Settings::set($key,$value);

// Get settings,
Settings::get($key, $default);

// Remove 
Settings::forget($key);