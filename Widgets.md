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

## Enabling the Classic Widgets Experience

In WordPress 5.8+, the Block Editor (Gutenberg) is now used to manage widgets. Since [WP Backstage v3.7.0](https://github.com/dreamsicle-io/wp-backstage/releases/tag/3.7.0), the widget component is supported in this new experience. It is possible to return to the classic widgets experience either using a filter, or by installing the official Classic Widgets plugin.

### Using a Filter

```php
add_filter( 'use_widgets_block_editor', '__return_false', 10 );
```

### Using a Plugin

- [Classic Widgets](https://wordpress.org/plugins/classic-widgets) by [WordPress Contributors](https://profiles.wordpress.org/wordpressdotorg)