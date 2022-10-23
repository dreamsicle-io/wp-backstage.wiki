Create standardized and deployable WordPress objects like post types with meta boxes and custom fields, taxonomy terms with custom fields, options pages with custom fields and widgets with custom fields; and extend existing WordPress objects like pages, posts, attachments, categories, tags, users and nav menu items.

## Getting Started

### Initialize a configuration

Setting up backstage is simple. Create a function in the `functions.php` file of the theme, and hook it to the `after_setup_theme` hook.

```php
function wp_backstage_init() {

	// Place backstage configurations here.

}

add_action( 'after_setup_theme', 'wp_backstage_init', 10 );
```

### Working Example

See the following example of a working configuration. This example will create a custom post type with a single custom meta box containing a single text field. Ensure to prefix the function with the theme's prefix and replace all text domains with the theme's text domain. Once this is placed, visit "Settings -> Permalinks" in the WordPress admin dashboard and hit "Save" to flush the WordPress rewrite rules.

```php
function wp_backstage_init() {

	WP_Backstage_Post_Type::add(
		'wp_backstage_post',
		array(
			'menu_name'     => __( 'Test Posts', 'wp_backstage_examples' ),
			'singular_name' => __( 'Test Post', 'wp_backstage_examples' ),
			'plural_name'   => __( 'Test Posts', 'wp_backstage_examples' ),
			'description'   => __( 'This is a test non-hierarchical post type.', 'wp_backstage_examples' ),
			'singular_base' => 'test-post',
			'archive_base'  => 'test-posts',
			'rest_base'     => 'test-posts',
			'taxonomies'    => array( 'category', 'post_tag' ),
			'glance_item'   => true,
			'meta_boxes'    => array(
				array(
					'id'          => 'wp_backstage_post_fields',
					'title'       => __( 'All Fields', 'wp_backstage_examples' ),
					'description' => __( 'These extra meta fields control further details about the test post. <a href="#">Example Link</a>', 'wp_backstage_examples' ),
					'context'     => 'normal',
					'priority'    => 'high',
					'fields'      => array(
						array(
							'type'        => 'text',
							'name'        => 'wp_backstage_text_field',
							'label'       => __( 'Text', 'wp_backstage_examples' ),
							'description' => __( 'Enter some text.', 'wp_backstage_examples' ),
							'has_column'  => true,
							'is_sortable' => true,
						),
					),
				),
			),
		)
	);
}

add_action( 'after_setup_theme', 'wp_backstage_init', 10 );
```

## Declare Theme Support

A theme can declare support for WP Backstage. This provides a place to enable feature flags for the plugin. The first parameter must be set to `wp-backstage` while the second parameter is an array of arguments.

```php
add_theme_support( 'wp-backstage', array() );
```

### Theme Support Arguments

- **tests-enabled** `bool` ― Whether the bundled test configuration is enabled or not.

## Plugin Dependencies

This plugin currently requires that the [Gutenberg Editor](https://wordpress.org/gutenberg) be disabled. To accomplish this in the cleanest possible way, two plugins should be installed.

- [Classic Editor](https://wordpress.org/plugins/classic-editor) by [WordPress Contributors](https://profiles.wordpress.org/wordpressdotorg)
- [Classic Widgets](https://wordpress.org/plugins/classic-widgets) by [WordPress Contributors](https://profiles.wordpress.org/wordpressdotorg)
