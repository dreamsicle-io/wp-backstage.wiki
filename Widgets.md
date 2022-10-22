WP Backstage can create new custom widgets with deeply integrated custom fields.

## Add

```php
WP_Backstage_Widget::add(
    'wp_backstage_widget',
    array(
        'title'       => __( 'Test Widget', 'wp_backstage_examples' ),
        'description' => __( 'A test custom widget containing all field types.', 'wp_backstage_examples' ),
        'fields'      => array(),
    )
);
```