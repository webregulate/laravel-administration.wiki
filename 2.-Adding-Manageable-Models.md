WRLA uses the ManageableModel class to define how a model can be managed through the administration section. To create a new ManageableModel use the artisan command:
```bash
php artisan wrla:manageable-model
```
.... it will first ask you for a FQCN model name for your new Manageable Model, but it should be the same name as either an existing model in your project, or will be created by this command. We will input "ExampleModel" as an example. This will present you with 3 further step by step options as seen below:

![image](https://github.com/Zephni/wr-laravel-administration/assets/4312475/32b3e27b-2d55-4475-92a3-8e00a67b55ce)

## Setting up a ManageableModel (MM)
Each Manageable Model has 3 abstract methods that are set up by like the below by default:
* mainSetup() - This is for setting the:
    * Base model class
    * Display name
    * URL alias
    * Icon - see [https://fontawesome.com/v5/search](https://fontawesome.com/v5/search)
    * Default example below:
```php
public final static function mainSetup(): void
{
    static::setBaseModelClass(\App\Models\ExampleModel::class);
    static::setDisplayName();
    static::setUrlAlias('example-model');
    static::setIcon('fa fa-question-circle');
}
```

* globalSetup() - This is for setting the:
    * Child navigation items of this Manageable Model that displays in the admin navigation
    * Browse filters that can be applied on the browse page
    * Browse actions, or "buttons" that appear on the browse page, but not tied to a specific instance
    * Default example below:
---php
public final static function globalSetup(): void
{
    // Navigation
    static::setChildNavigationItems(parent::getDefaultChildNavigationItems());

    // Browse filters
    static::setBrowseFilters(static::getDefaultBrowseFilters());

    // Browse actions
    static::setBrowseActions(static::getDefaultBrowseActions());
}
---

* instanceSetup() - This is for setting the:
     * Browse columns and values that display on the browse page
     * Item actions that display next to each item on the browse and edit pages
     * Manageable fields that are modifiable by the user on creation and edit pages
     * Default example below:
```php
public final function instanceSetup(): void
{
    // Browse columns
    $this->setBrowseColumns([
        'id' => 'Id',
        // 'name' => 'Name',
        // 'something_else' => BrowseColumn::make($this, 'something_else')
    ]);

    // Item actions
    $this->setInstanceActions(parent::getDefaultItemActions());

    // Manageable fields
    $this->setManageableFields([
        // Text::make($this, 'name')
        //     ->required()
        //     ->validation('string|max:255')
        //     ->setAttribute('placeholder', 'John Doe'), 
    ]);
}
```