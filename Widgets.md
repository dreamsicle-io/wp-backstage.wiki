WP Backstage can create new custom widgets with deeply integrated custom fields. A great deal of effort was put into making the entire system work both on the Widgets page as well as inside the WordPress customizer.

## Arguments

- **title** `string` ― the widget's title.
- **description** `string` ― the widget's description.
- **fields** `array` ― the widget's fields.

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

## Render Widget Content

Rendering the widget is done by attaching a function to the dynamic `wp_backstage_widget_output_{widget}` action. Given a widget with the slug `wp_backstage_widget`, this hook would be `wp_backstage_widget_output_wp_backstage_widget`. This function 

```php
function wp_backstage_widget_render( $args = array(), $instance = array() ) { ?>
	<textarea readonly><?php print_r( $instance ); ?></textarea>
<?php }

add_action( 'wp_backstage_widget_output_wp_backstage_widget', 'wp_backstage_widget_render', 10, 2 );
```

**Parameters**:
- **$args** `array` ― An array of the widget's arguments.
- **$instance** `array` ― An array of the saved widget instance settings.